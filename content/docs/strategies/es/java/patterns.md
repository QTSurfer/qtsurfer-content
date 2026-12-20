---
title: Patrones de estrategia
description: Aplica filtros, salidas, transiciones de estado y cálculos a nivel de mercado reutilizables.
order: 4
lastUpdated: '2026-12-11T16:14:22Z'
upstreamRepository: QTSurfer/strategy-skills
upstreamCommit: ff3263a86165d70cf31a346f97469046844d0e82
upstreamPath: skills/qtsurfer-java-strategy/references/patterns.md
---

Patrones probados extraídos de estrategias en producción y de backtests heredados.

## Cadena de filtrado de ruido

El patrón de procesamiento de señal más sofisticado del código base. Convierte un indicador crudo
en una señal limpia y suavizada:

```
señal cruda
  → clamp(±umbral → 0)              suprime micro-ruido
    → percentChange                 convierte a tasa de cambio
      → conditional(≠0, EMA(n))     solo alimenta la EMA con cambios distintos de cero
```

```java
indicators
    .ema("ema60", 60)
    .ema("ema500", 500)
    .distance("distemas", "ema60", "ema500")
    .clamp("distemasLimpia", "distemas", v -> Math.abs(v) <= 0.1, 0.0)
    .percentChange("cambioDistemas", "distemasLimpia")
    .conditional("suaveDistemas", "cambioDistemas", ind -> ind.getValue() != 0, new EmaRTIndicator(500))
    .window("suaveDistemas", WindowTime.s1, new DetectorListener(this, indicators));
```

La media es una instancia propia (`com.wualabs.qtsurfer.engine.indicators.averages.EmaRTIndicator`): una vista de solo
lectura de un indicador registrado ignora lo que se le da. Sin rama alternativa el resultado conserva su valor mientras el
cambio es 0.

**Por qué:** las señales crudas de distancia entre EMA tienen demasiado ruido para decisiones
fiables. El condicional evita que el relleno con ceros diluya la EMA cuando no hay un cambio
significativo.

---

## Análisis de distancia entre EMA

Usa la **distancia entre EMA** como señal principal en lugar de los valores crudos de EMA. La
distancia es una derivada — mide el momento de la tendencia, no la tendencia en sí.

```java
indicators
    .ema("ema60", 60)
    .ema("ema500", 500)
    .ema("ema2500", 2500)
    .ema("ema7500", 7500)
    .distance("distCorta", "ema60", "ema500")   // momento a corto plazo
    .distance("distLarga", "ema500", "ema2500") // tendencia a medio plazo
    .gain("subidaLarga", "ema7500");              // tendencia alcista macro

// El valor de una subida es su tamaño. La racha es su contador:
long rachaMacro = ((GainRTIndicator) indicators.getExisting("subidaLarga")).getPeriodCount();
```

**Puerta de entrada:** `distLarga >= 0,35` Y `distCorta` en subida Y racha macro >= 300, con la racha leída en el
listener en cada cambio (`GainRTIndicator` está en `com.wualabs.qtsurfer.engine.indicators.helpers`).

---

## Variantes de salida con trailing

Cada variante es el cuerpo de `onChange` en un listener que extiende `AbstractWindowListener` (`store` es su primer parámetro,
`indicators` es un campo propio del listener). La entrada guarda en el `store`, al comprar, lo que necesita la salida, como dice
la primera línea de cada variante.

### Trailing al punto medio

```java
// La entrada guardó store.setState("precioCompra", precio) y store.setState("pctGananciaMax", 0.0) al comprar.
double pctGananciaMin = 0.5;                       // ganancia por debajo de la cual no se aplica el trailing (porcentaje)
double precio = indicators.getValue("price");
double precioCompra = store.getState("precioCompra", precio);
double pctGananciaMax = store.getState("pctGananciaMax", 0.0);

double pctGanancia = (precio - precioCompra) / precioCompra * 100;
if (pctGanancia > pctGananciaMax) {
    pctGananciaMax = pctGanancia;
    store.setState("pctGananciaMax", pctGananciaMax);
}
double disparador = pctGananciaMax - (pctGananciaMax - pctGananciaMin) / 2;
if (pctGanancia > pctGananciaMin && pctGanancia <= disparador) {
    emitSell(precio);
}
```

Vende cuando la ganancia retrocede hasta el punto medio entre el umbral mínimo y la ganancia
máxima. Se autocalibra a la magnitud del movimiento.

### Trailing al pico

```java
// La entrada guardó store.setState("precioMax", precio) al comprar.
double precio = indicators.getValue("price");
double precioMax = store.getState("precioMax", precio);
if (precio > precioMax) {
    precioMax = precio;
    store.setState("precioMax", precioMax);
}
double caidaDesdePico = (precioMax - precio) / precioMax * 100;
if (caidaDesdePico >= 1.0) emitSell(precio); // caída del 1% desde el pico
```

Más simple. Bueno para operaciones rápidas de scalping.

### Reinicio por ganancia de EMA

```java
// setupIndicators registró:  .ema("emaSalida", 50).gain("gananciaSalida", "emaSalida")
// y el fichero importa com.wualabs.qtsurfer.engine.indicators.helpers.GainRTIndicator
GainRTIndicator gananciaEmaSalida = (GainRTIndicator) indicators.getExisting("gananciaSalida");
if (gananciaEmaSalida.getPeriodCount() == 0) emitSell(indicators.getValue("price"));
```

Vende cuando la EMA de salida deja de subir (el momento se ha agotado). Requiere un
`GainRTIndicator` que envuelva la EMA de salida.

---

## Stop-loss condicional

Un stop-loss consciente del macro contexto que evita saltar durante caídas saludables:

```java
// En onChange. La entrada guardó store.setState("precioCompra", precio) al comprar; "distLarga" es la
// distancia a medio plazo de «Análisis de distancia entre EMA» más arriba, registrada en setupIndicators.
double precio = indicators.getValue("price");
double precioCompra = store.getState("precioCompra", precio);
double distLarga = indicators.getValue("distLarga");

double pctGanancia = (precio - precioCompra) / precioCompra * 100;
if (pctGanancia < 0
        && Math.abs(pctGanancia) >= 0.5            // pérdida > 0.5%
        && distLarga < 0.01) {                     // tendencia macro debilitándose
    emitSell(precio);
    store.set("fallido");
}
```

Solo se activa cuando el contexto macro también es débil. Reduce los stops en falso en mercados
volátiles pero con tendencia de fondo.

---

## Protección de reentrada (estado `"fallido"`)

Bloquea nuevas entradas tras una operación perdedora hasta que el contexto macro se reinicie por
completo:

```java
// Listener de entrada, en onChange:
if (store.is("fallido")) return;  // bloquea hasta que se reinicie el macro
// ...condiciones de entrada...

// Comprobación de reinicio macro aparte, en el onChange de otra ventana del mismo grupo
// ("ema200" y "ema1000" registradas en setupIndicators):
double emaLargaValor = indicators.getValue("ema200");
double emaMuyLargaValor = indicators.getValue("ema1000");
if (store.is("fallido") && emaLargaValor < emaMuyLargaValor) {
    store.unset("fallido");
}
```

Evita el revenge trading tras un stop-loss. La condición de reinicio (`emaLargaValor < emaMuyLargaValor`)
asegura que se complete un ciclo macro entero antes de permitir la reentrada.

---

## Actividad de instrumento basada en OPS

Rastrea las operaciones por segundo de cada instrumento para identificar monedas dormidas que
despiertan. El reloj es el tiempo de evento del tick (`ticker.timestamp()`, en milisegundos), que también es el reloj virtual
de un backtest; `System` no está disponible para una estrategia.

```java
import com.wualabs.qtsurfer.engine.core.Ticker;
import java.util.HashMap;
import java.util.Map;

// Campos de la estrategia, por símbolo del instrumento
private final Map<String, long[]> ventanaOps = new HashMap<>();   // { inicio de la ventana en ms, ticks contados en ella }
private final Map<String, Double> ultimasOps = new HashMap<>();   // operaciones por segundo de la última ventana

@Override
public void update(Ticker ticker) {
    super.update(ticker);
    String simbolo = ticker.instrument().symbol();
    long ahora = ticker.timestamp();

    long[] ventana = ventanaOps.computeIfAbsent(simbolo, s -> new long[] {ahora, 0});
    ventana[1]++;
    if (ahora - ventana[0] > 1000) {
        ultimasOps.put(simbolo, ventana[1] / ((ahora - ventana[0]) / 1000.0));
        ventana[0] = ahora;
        ventana[1] = 0;
    }
    // ops bajas + pico repentino = candidata a pump
}
```

**Patrón:** ordena todos los instrumentos por ops ascendente. Las monedas con &lt; 0,1 ops/s que
de repente se disparan son candidatas a pump.

---

## Filtro de entrada multietapa

Todas las estrategias probadas en producción usan de 2 a 3 etapas de confirmación independientes
antes de entrar:

| Estrategia | Etapa 1                        | Etapa 2                          | Etapa 3               |
| ---------- | ------------------------------- | ---------------------------------- | ----------------------- |
| S1         | Ancho de BB en [0,5, 0,6]      | Precio por encima de la EMA500    | —                        |
| S2         | Racha de ganancia de EMA >= 3  | Precio por encima de la EMA200    | Volatilidad >= 50 %     |
| S3         | Racha de EMA muy larga >= 300  | Distancia en subida 10+ ticks     | Distancia >= 0,35 %     |

**Regla general:** al menos una condición de momento + una condición de tendencia macro + una
protección contra ruido/falsos positivos.

---

## Estado compartido entre ventanas

Toda ventana construida sobre el mismo `InstrumentGroupRTIndicator` comparte un único
`StateStore` a nivel de instrumento — sin cableado adicional. Una ventana de entrada puede fijar
un flag y una ventana de salida del mismo grupo lo lee de inmediato, porque ambas llamadas a
`onChange` reciben el mismo store:

```java
indicators
    .addPrice()
    .ema("ema10", 10)
    .window("ema10", WindowTime.s1, new EntryListener(this, indicators))
    .window("price", Duration.ofMillis(100), new ExitListener(this, indicators));

// EntryListener.onChange(StateStore store, ...) { store.set("enPosicion"); ... }
// ExitListener.onChange(StateStore store, ...)  { if (store.is("enPosicion")) ... }
```

---

## Puerta de volatilidad

Evita entradas durante periodos de baja actividad:

```java
import com.wualabs.qtsurfer.engine.indicators.averages.SmaRTIndicator;
import com.wualabs.qtsurfer.engine.indicators.helpers.VolatilityRTIndicator;

int smaPeriods = 30;       // actualizaciones que abarca la media dentro de la volatilidad
int warmupPeriods = 120;   // actualizaciones que se dan como 0 mientras esa media se asienta

indicators
    .addPrice()
    .add("vlts", new VolatilityRTIndicator(new SmaRTIndicator(smaPeriods)).clampUpdates(warmupPeriods))
    // ...otros indicadores...

// En el listener de entrada:
double volatilidad = indicators.getValue("vlts");
if (volatilidad < 50.0) return; // mercado sin actividad suficiente
```

`VolatilityRTIndicator` recibe el indicador de media al que alimenta. `clampUpdates(n)` suprime las primeras N actualizaciones
(devuelve 0) para dejar que esa media se caliente antes de que los valores de volatilidad tengan sentido.

---

## Estrategias entre instrumentos (a nivel de mercado)

Una instancia de estrategia ve **todos** los instrumentos aceptados, cada uno con su propio grupo
de indicadores. Para calcular algo _entre_ instrumentos (un percentil de todo el mercado, un
ranking de fuerza relativa, una señal de cesta), sobrescribe `update(Ticker)`, llama primero a
`super.update(ticker)` para que el motor avance los indicadores del instrumento que disparó el
evento, y luego lee los indicadores de cualquier instrumento:

```java
@Override
public void update(Ticker ticker) {
    super.update(ticker);                       // el motor actualiza el grupo de ESTE instrumento
    Instrument instr = ticker.instrument();

    double z = getRTIndicator(instr, "zScoreCierre")  // indicador propio de este instrumento
        .map(RTIndicator::getValue).orElse(Double.NaN);

    List<Double> precios = new ArrayList<>();         // lee entre todos los instrumentos rastreados
    for (Instrument otro : getInstruments()) {
        getRTIndicator(otro, "price")
            .filter(RTIndicator::isReady)
            .ifPresent(ind -> precios.add(ind.getValue()));
    }
    // ... calcula una estadística de todo el mercado a partir de `precios`, luego emitSignal(...)
}
```

Helpers de `AbstractTickerStrategy`:

- `getInstruments()` — el conjunto de instrumentos que la estrategia está rastreando.
- `getRTIndicator(instrument, name)` → `Optional<RTIndicator>` — el indicador con ese nombre de
  cualquier instrumento, el vivo: leerlo no lo actualiza de nuevo, y `.map(RTIndicator::ro)` da una vista de solo
  lectura.
- Llama siempre a `super.update(ticker)` **primero** — omítelo y los indicadores nunca avanzan.

**En un backtest la estrategia ve un solo instrumento.** Un backtest corre sobre el instrumento para el que se
preparó y alimenta a la estrategia solo con los ticks de ese instrumento: `getInstruments()` lo lista únicamente a él, así
que otro instrumento que la estrategia acepte nunca recibe ticks ni tiene indicadores. Una estrategia que opera solo otro
instrumento termina igualmente `Completed`, sin operaciones ni métricas, y una estrategia entre instrumentos (una
estadística de todo el mercado, un arbitraje triangular con una pata en cada par) no puede probarse en backtest tal como
corre en vivo. Una ejecución en vivo admite varios instrumentos.
