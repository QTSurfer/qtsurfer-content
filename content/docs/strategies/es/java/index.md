---
title: Estrategias en Java
description: Construye estrategias QTSurfer con indicadores, window listeners, estado y señales.
order: 2
lastUpdated: '2026-12-30T12:55:53Z'
upstreamRepository: QTSurfer/strategy-skills
upstreamCommit: 6e7d9191e2f5dbbe24b587f29f69db5a6f521249
upstreamPath: skills/qtsurfer-java-strategy/SKILL.md
---

Una estrategia de QTSurfer es una clase Java sencilla (sin anotaciones de framework) que extiende
una clase base de estrategia — la más habitual es `AbstractTickerStrategy` (consulta [Clases base
de estrategia](#strategy-base-classes) para las variantes de kline, funding rate y multi-fuente).
Recibe datos de mercado en tiempo real, configura indicadores técnicos y emite señales de compra o
venta. El motor compila las estrategias en el servidor — no hace falta ninguna herramienta local.

> **También disponible: QTScript (`.qtscript`), en beta** — un lenguaje compacto de estrategias
> cuyos cuerpos entre llaves son Java tal cual, cubierto por la skill
> **`qtsurfer-qtscript-strategy`**. Encaja con una estrategia que es un puñado de indicadores y
> cuerpos de ventana. Todo lo que sigue continúa siendo la forma de escribir una estrategia con la
> API completa del motor — `update()`, lógica entre instrumentos, indicadores personalizados,
> tipos auxiliares — y es en lo que se expande QTScript.

## Plantilla mínima

```java
import com.wualabs.qtsurfer.engine.indicators.helpers.group.InstrumentGroupRTIndicator;
import com.wualabs.qtsurfer.engine.strategy.AbstractTickerStrategy;

public class MyStrategy extends AbstractTickerStrategy {

    @Override
    protected void setupIndicators(InstrumentGroupRTIndicator indicators) {
        // configura los indicadores aquí — se llama una vez por instrumento en el primer tick
    }
}
```

## Imports permitidos

El código de estrategia puede importar desde un conjunto fijo de paquetes — importar cualquier cosa
fuera de él falla en tiempo de ejecución (no de compilación), con un error del estilo
`<class> could not be found` a secas y sin indicación de _por qué_. Permitidos, por paquete de
primer nivel (se incluye cada subpaquete):

- `com.wualabs.qtsurfer.engine.*` — la propia API de estrategias e indicadores
- `java.lang`, `java.util` (incluidos `java.util.stream`, `java.util.function`, `java.util.regex`, `java.util.concurrent.atomic`), `java.math`
- `java.time` (incluidos `java.time.format`, `java.time.temporal`) — `Duration`, `Instant`, `LocalDate`, etc., se pueden usar sin problema, por ejemplo en `.window(name, Duration.ofSeconds(n), listener)`
- `java.text` — `DecimalFormat`/`NumberFormat` para formatear valores en mensajes de señal o logs

Bloqueados explícitamente sea cual sea el paquete: `System`, `Runtime`, `Thread`,
`Executor`/`ExecutorService`. `java.io` está bloqueado por completo — una estrategia no tiene por
qué hacer entrada/salida de ficheros o de red por su cuenta; todos los datos de mercado y la
ejecución de órdenes pasan por la API del motor de arriba.

`acceptInstrument` y `getExecutionMode` tienen valores por defecto razonables (aceptar todos los
instrumentos, modo LONG). Sobrescríbelos solo si lo necesitas:

```java
import com.wualabs.qtsurfer.engine.core.instrument.Instrument;
import com.wualabs.qtsurfer.engine.strategy.execution.ExecutionMode;

@Override
public boolean acceptInstrument(Instrument instrument) {
    return instrument.base().equals("BTC"); // filtra instrumentos aquí si hace falta
}

@Override
public ExecutionMode getExecutionMode(Instrument instrument) {
    return ExecutionMode.LONG; // LONG, SHORT, or LONG_MULTI
}
```

> Nota: el `acceptInstrument` **por defecto** _no_ es incondicional — filtra según la moneda de
> salida de la estrategia / `acceptCurrency`. Para aceptar **todos** los instrumentos sin
> condición, sobrescríbelo explícitamente devolviendo `true`.

## Nivel del lenguaje

El código de una estrategia es Java moderno corriente. Las lambdas, las referencias a método, `var`,
los records, las expresiones `switch`, el pattern matching de `instanceof` y los bloques de texto
compilan y se ejecutan, y también el `+` entre cadenas. Un window listener que solo necesita el
`StateStore` y los dos valores puede ser una lambda (consulta el [patrón de window
listener](#window-listener-pattern-recommended)); los ejemplos de abajo usan la forma que se lea
mejor.

## Configuración de indicadores

Todos los indicadores se definen en `setupIndicators` mediante el builder fluido de
`InstrumentGroupRTIndicator`. Los métodos devuelven `this` para encadenar llamadas.

```java
@Override
protected void setupIndicators(InstrumentGroupRTIndicator indicators) {
    indicators
        .addPrice()                     // fuente: precio de cierre
        .ema("emaRapida", 9)           // EMA de 9 periodos llamada "emaRapida"
        .ema("emaLenta", 21)           // EMA de 21 periodos llamada "emaLenta"
        .rsi(14)                        // RSI de 14 periodos llamado "rsi14"
        .bollinger("bb", 20, 2.0)      // Bandas de Bollinger → "bb", "bbUpper", "bbLower"
        .window("emaRapida", WindowTime.s1, new MiListener(this, indicators));
}
```

Consulta [el catálogo de indicadores](/docs/strategies/java/indicators) para verlo completo. Es la lista actualizada de qué indicadores existen, pro incluidos, y de qué calcula cada uno: consúltala antes de escribir una llamada, y antes de decirle a nadie que un indicador no existe.

Los indicadores pro (ADX, SuperTrend, Ichimoku, VWAP y el resto) están en el mismo builder mediante
`Pro.on(indicators)`, y vienen con los planes Pro y Elite; «Los indicadores pro» del catálogo tiene la llamada, un
ejemplo que compila y con qué se rechaza un plan que no los incluye (`402`).

### Valores de `WindowTime`

`WindowTime.s1`, `s5`, `s10`, `s30`, `m1`, `m3`, `m5`
Personalizado: `Duration.ofSeconds(n)` o `Duration.ofMinutes(n)`

### Leer valores de indicadores fuera de un listener

```java
import com.wualabs.qtsurfer.engine.core.instrument.Instrument;
import com.wualabs.qtsurfer.engine.core.Ticker;

@Override
public void update(Ticker ticker) {
    Instrument instrument = ticker.instrument();
    updateInstrument(instrument, ticker.timestamp());
    var ind = updateIndicators(instrument, ticker);

    if (!ind.getReadOnlyExisting("emaLenta").isReady()) return; // espera el calentamiento

    double rapido = ind.getValue("emaRapida");
    double lento = ind.getValue("emaLenta");

    if (rapido > lento) emitBuy(instrument, ticker.last());
    else                emitSell(instrument, ticker.last());
}
```

`Ticker` es un record del motor — lee sus campos con métodos de acceso: `ticker.last()`,
`ticker.bid()`, `ticker.ask()`, `ticker.instrument()`, `ticker.timestamp()`.

**`updateIndicators(...)` devuelve el mapa de indicadores del instrumento, no un indicador.** Su tipo es
`InstrumentMapRTIndicator` (`com.wualabs.qtsurfer.engine.indicators.helpers.group`): `var` lo recoge, o escríbelo
con ese import. Lee cada indicador de él por su nombre. `getReadOnlyExisting(name)` devuelve una vista de solo
lectura: lee el valor del indicador vivo e ignora `update(...)`, sin dar error, así que nada en `update()` puede
cambiar por accidente el valor de un indicador compartido, que es lo que quiere el código que solo lee valores.
`getExisting(name)` devuelve el indicador vivo: un `update` o un `reset` sobre él cambia la serie para todos los que
la leen, y nada lo avisa. Las dos lanzan una excepción si el nombre no está registrado. No escribas el tipo del mapa
como `RichRTIndicator`, la interfaz para escribir un indicador propio: el mapa no la implementa, `POST /strategy`
responde `400` con `incompatible types`, y el `cannot find symbol` para `getExisting(String)` que le sigue es una
consecuencia, no un método que falte, y la respuesta lo dice debajo. Cada diagnóstico de una fuente Java empieza por
`Line N, Column M:` del fichero que enviaste. `RTIndicator` compila, porque el mapa lo es, pero oculta `getExisting`
y `getReadOnlyExisting`, que solo tiene el mapa.

**`updateIndicators(...)` por sí solo no publica nada.** Hace avanzar los indicadores de este
instrumento, pero las series de indicadores y las marcas de compra/venta que un backtest conserva con
`storeSignals` salen de las señales que emite `super.update(ticker)`. Una estrategia que sobrescribe
`update()` y llama ella misma a `updateIndicators` opera con normalidad y deja vacías las señales
guardadas (`signalCount: 0`). Para conservarlas, llama primero a `super.update(ticker)` — que ya hace
`updateInstrument` y `updateIndicators` — y lee los indicadores con `getRTIndicator(instrument, name)`,
que no los actualiza una segunda vez. Devuelve el indicador vivo dentro de un `Optional`, no una vista de solo
lectura; `.map(RTIndicator::ro)` da la vista:

```java
@Override
public void update(Ticker ticker) {
    super.update(ticker);                      // hace avanzar los indicadores y publica sus señales
    Instrument instrument = ticker.instrument();

    var emaLenta = getRTIndicator(instrument, "emaLenta");
    var emaRapida = getRTIndicator(instrument, "emaRapida");
    if (emaLenta.isEmpty() || emaRapida.isEmpty() || !emaLenta.get().isReady()) return; // espera el calentamiento

    if (emaRapida.get().getValue() > emaLenta.get().getValue()) emitBuy(instrument, ticker.last());
    else                                                        emitSell(instrument, ticker.last());
}
```

## Patrón de window listener (recomendado)

Los listeners se disparan una vez por ventana de tiempo en lugar de en cada tick. Prefiérelo frente
a `update()` en estrategias que reaccionan al cierre de una barra.

```java
import com.wualabs.qtsurfer.engine.strategy.AbstractWindowListener;
import com.wualabs.qtsurfer.engine.core.state.StateStore;
import com.wualabs.qtsurfer.engine.indicators.helpers.WindowTimeRTIndicator.WindowTime;

public class MyStrategy extends AbstractTickerStrategy {

    @Override
    protected void setupIndicators(InstrumentGroupRTIndicator indicators) {
        indicators
            .addPrice()
            .rsi(14)
            .window("rsi14", WindowTime.m1, new SignalListener(this, indicators));
    }

    private class SignalListener extends AbstractWindowListener {

        public SignalListener(AbstractTickerStrategy strategy,
                              InstrumentGroupRTIndicator indicators) {
            super(strategy, indicators);
        }

        @Override
        public void onChange(StateStore store, double prev, double actual) {
            long count = store.inc("bars");

            if (actual < 30) emitBuy(indicators.getValue("price"));
            if (actual > 70) emitSell(indicators.getValue("price"));
        }
    }
}
```

`AbstractWindowListener` te da:

- `emitBuy(price)` / `emitSell(price)` / `emitSignal(signal)`
- `getPrevInstant()` / `getCurrInstant()` — cuándo se abrió / cerró la ventana que acaba de dispararse
- `isValue(nombre)` — si un indicador tiene un valor que no es 0, `false` hasta que lo tiene: así lee una condición un listener (mira [Condiciones e `isValue`](#conditions-and-isvalue))
- `getEngineVersion()` / `getEngineVersionMajor()` / `getEngineVersionMinor()` — la versión del
  motor en ejecución (consulta [Versión del motor](#engine-version))
- `this.instrument` — instrumento actual
- `this.indicators` — grupo de indicadores

La detección de cruces es un helper independiente, no un método del listener — consulta el
[helper de detección de cruces](#crossover-detection-helper) más abajo.

**Un listener que solo necesita el store puede ser una lambda.** `window(...)` recibe el
`OnChangeListener` del motor, una interfaz funcional con el mismo `onChange(store, prev, actual)`;
`prev` es el valor del indicador cuando se cerró la ventana anterior y `actual` su valor ahora.
Extiende `AbstractWindowListener` solo cuando el listener necesite los helpers indicados arriba
(`emitBuy(price)`, `getPrevInstant()`, …).

```java
indicators
    .addPrice()
    .ema("emaLarga", 1800)
    .window("emaLarga", WindowTime.m1, (store, prev, actual) -> {
        int subiendo = store.getState("minutosSubiendo", 0);
        store.setState("minutosSubiendo", actual > prev ? subiendo + 1 : 0);   // minutos consecutivos en que subió la EMA
    });
```

**`prev` permite un cruce, o cualquier comparación con el cierre anterior, sin estado.** Una ventana se dispara
cuando cierra su periodo, así que `prev` es el valor que tenía el indicador cuando cerró la ventana _anterior_ y
`actual` su valor ahora — el `close[1]` de otras herramientas; no hace falta guardar nada en el `StateStore`. Esto
entra cuando el RSI vuelve a subir por encima de 30, una sola vez, en la ventana en la que ocurre:

```java
private class Reentry extends AbstractWindowListener {

    public Reentry(AbstractTickerStrategy strategy, InstrumentGroupRTIndicator indicators) {
        super(strategy, indicators);
    }

    @Override
    public void onChange(StateStore store, double prev, double actual) {
        if (prev < 30 && actual >= 30) emitBuy(indicators.getValue("price"));
    }
}
// se registra con:  indicators.addPrice().rsi(14).window("rsi14", WindowTime.m1, new Reentry(this, indicators));
```

En una estrategia kline, una ventana sobre `close` te da el cierre de la barra anterior como `prev`, que es lo que
necesita el rango verdadero junto a los `high` y `low` de la propia barra. Los campos de la barra también son
indicadores, y se registran a partir de un `KlineValueSource` (`com.wualabs.qtsurfer.engine.indicators.core`):

```java
public class TrueRange extends AbstractKlineStrategy {

    @Override
    public KlineInterval getInterval() {            // com.wualabs.qtsurfer.engine.core.KlineInterval
        return KlineInterval.s1;
    }

    @Override
    protected void setupIndicators(InstrumentGroupRTIndicator indicators) {
        indicators
            .add("high", KlineValueSource.High)
            .add("low", KlineValueSource.Low)
            .add("close", KlineValueSource.Close)
            .window("close", WindowTime.m1, new Range(this, indicators));
    }

    private class Range extends AbstractWindowListener {

        public Range(AbstractKlineStrategy strategy, InstrumentGroupRTIndicator indicators) {
            super(strategy, indicators);
        }

        @Override
        public void onChange(StateStore store, double prev, double actual) {
            double high = indicators.getValue("high");
            double low = indicators.getValue("low");
            double trueRange = Math.max(high - low, Math.max(Math.abs(high - prev), Math.abs(low - prev)));
            emitInfo("trueRange", trueRange);
        }
    }
}
```

Una estrategia kline en Java tiene que sobrescribir `getInterval()`: la clase base lo deja abstracto, y una fuente
sin él se rechaza. En un backtest el ancho de barra no es lo que devuelve, sino el `cadence` con el que se
prepararon los datos, así que `KlineInterval.s1` sirve para cualquier ejecución; a una estrategia `kline` de QTScript
se le escribe este método.

La primera vez que se dispara una ventana no hay una ventana anterior con la que comparar: `prev` es el valor que
tenía el indicador cuando se abrió esa primera ventana. Una regla que necesite dos cierres reales debe dejar pasar
el primer disparo, y un indicador con periodo de calentamiento, como un RSI o una EMA, tampoco se ha asentado en sus
primeras ventanas.

`store` llega como primer parámetro de `onChange` — ya resuelto, sin nada que inicializar. Es el
mismo store que comparten todos los listeners de este instrumento (consulta [Gestión de
estado](#state-management) más abajo); `getPrevInstant()`/`getCurrInstant()` solo se resuelven
cuando el listener está registrado en una ventana (mediante `.window(...)`, como arriba) — llamarlos
en un listener enganchado a un indicador simple lanza una excepción.

## Condiciones e `isValue`

Una comparación que un listener lee como verdadera o falsa se escribe en `setupIndicators` con `isEqual`, `isNotEqual`, `isGreatThan`,
`isGreatOrEqual`, `isLessThan` o `isLessOrEqual`. Cada una recibe tres argumentos: el nombre que registra, el indicador que lee y
el número con el que compara. `isLessThan("oversold", "rsi14", 30)` registra `oversold`, que se cumple mientras `rsi14` esté por debajo de 30.
`isTrue(name, indicator, predicate)` registra una condición a partir de una función en lugar de un número.

En un `AbstractWindowListener`, `isValue("oversold")` es `true` cuando la condición se cumple y `false` cuando no. También es `false`
hasta que `rsi14` tiene un valor, y en ese tramo `indicators.getValue("oversold")` ya puede leer 1: lee una condición con
`isValue`. `isValue` acepta el nombre de cualquier indicador, no solo el de una condición, y es `true` cuando el indicador tiene un valor y ese
valor no es 0.

```java
import com.wualabs.qtsurfer.engine.core.state.StateStore;
import com.wualabs.qtsurfer.engine.indicators.helpers.WindowTimeRTIndicator.WindowTime;
import com.wualabs.qtsurfer.engine.indicators.helpers.group.InstrumentGroupRTIndicator;
import com.wualabs.qtsurfer.engine.strategy.AbstractTickerStrategy;
import com.wualabs.qtsurfer.engine.strategy.AbstractWindowListener;

public class OversoldTouch extends AbstractTickerStrategy {

    @Override
    protected void setupIndicators(InstrumentGroupRTIndicator indicators) {
        indicators
            .addPrice()
            .rsi(14)
            .isLessThan("oversold", "rsi14", 30)
            .isTrue("calm", "rsi14", v -> v > 40 && v < 60)
            .window("oversold", WindowTime.m1, new Touch(this, indicators));
    }

    private class Touch extends AbstractWindowListener {

        public Touch(AbstractTickerStrategy strategy, InstrumentGroupRTIndicator indicators) {
            super(strategy, indicators);
        }

        @Override
        public void onChange(StateStore store, double prev, double actual) {
            if (isValue("oversold") && !store.is("long")) {
                store.set("long");
                emitBuy(indicators.getValue("price"));
            }
            if (!isValue("oversold") && store.is("long")) {
                store.unset("long");
                emitSell(indicators.getValue("price"));
            }
        }
    }
}
```

La misma estrategia en QTScript, sin `isTrue`, está en «Una condición: `isValue`» de la skill de QTScript.

## Gestión de estado

La estrategia tiene además un **almacén global** para el estado que no pertenece a un solo instrumento: `getStateStore()` sin argumento lo
devuelve (nunca `null`, nunca un `Optional`), y un listener que extiende `AbstractWindowListener` llega al mismo almacén con
`getGlobalState()`. Es un espacio de nombres propio, una clave puesta en uno nunca se ve a través del otro, y es memoria como cualquier
`StateStore`. La plataforma lo enlaza al arrancar la estrategia: léelo desde un listener, `update()`, `handle(CommandRequest)`, `onAttach`
u `onDetach`, no desde el constructor. QTScript lo escribe como `$globalStore`.

`StateStore` es por instrumento y lo comparten todos los listeners del grupo de indicadores de ese
instrumento (un único store, no uno por ventana). Se crea de forma perezosa — una ventana que nadie
escucha nunca lo toca. Dentro de un window listener llega como primer parámetro de `onChange`; fuera
de un listener (por ejemplo en `update()`) accede a él con `getStateStore(instrument)`, que devuelve
`Optional<StateStore>`:

```java
@Override
public void update(Ticker ticker) {
    Instrument instrument = ticker.instrument();
    updateInstrument(instrument, ticker.timestamp());
    var ind = updateIndicators(instrument, ticker);

    StateStore store = getStateStore(instrument).orElseThrow();
    long ticks = store.inc("ticks");
    // ...
}
```

`getStateStore(instrument)` se hereda de la clase base de estrategia — siempre presente (nunca
`Optional.empty()`) para las clases base documentadas, así que `.orElseThrow()` es seguro; es
`Optional` porque el contrato subyacente de `Strategy` permite que una implementación no soporte
estado por instrumento en absoluto. Llamarlo, a diferencia del acceso al store propio de una
ventana, resuelve el store de inmediato — no espera a un listener.

```java
store.inc("count")          // contador int, devuelve el nuevo valor
store.dec("count")
store.set("enPosicion")     // flag booleano → true
store.unset("enPosicion")   // → false
store.is("enPosicion")      // lee el booleano
store.add("pnl", delta)     // acumulador double, devuelve el nuevo valor
store.setState("key", obj)  // objeto arbitrario
store.getState("key", def)  // con valor por defecto
```

## Propiedades configurables

```java
@StrategyProperty(name = "rsi.periodo", description = "Periodo del RSI", defaultValue = "14")
private int periodoRsi;

@StrategyProperty(name = "ema.rapida", description = "Periodo de la EMA rápida", defaultValue = "9")
private int periodoRapido;
```

La anotación y el campo son toda la declaración — sin getter, sin setter. Las propiedades se
inyectan antes de que se llame a `setupIndicators`, y lo mismo vale para un vector de parámetros de
`submit_sweep`: se escribe directamente en el campo.

**La clave de parámetro de `submit_sweep` es el `name` de la anotación (con puntos), NO el nombre
del campo Java.** En el ejemplo de arriba, la clave de la cuadrícula es `rsi.periodo` / `ema.rapida`,
no `periodoRsi` / `periodoRapido`:

**Deja que `defaultValue` sea el único sitio donde se escribe el valor por defecto.** Un
inicializador de campo (`private int periodoRapido = 9;`) se ejecuta _después_ de haberse aplicado el
valor por defecto de la anotación y lo sobrescribe, así que, si los dos llegan a discrepar, la
estrategia corre con el inicializador mientras la plataforma registra el valor de la anotación
junto a los resultados. Declarar el valor por defecto una sola vez, en la anotación, elimina la
duda.

Declara un setter de JavaBean solo cuando la propiedad lo necesite — validación, acotado, o
recalcular algo derivado de ella. Cuando existe un setter, todos los canales de inyección pasan por
él, así que la protección nunca se salta. El campo no puede ser `static` (su valor se compartiría
entre ensayos de un barrido corriendo en paralelo) ni `final` (nada podría asignarlo tras la
construcción); cualquiera de los dos casos necesita un setter, y una propiedad sin ninguno se
reporta como aviso en lugar de omitirse en silencio.

`min`, `max` y `step` en la anotación son pistas de rango orientativas que puede leer la cuadrícula
de parámetros de un barrido — no se validan contra ellas, son solo un rango sugerido para
prerrellenarla.

**Escribe `min`, `max` y `step` como decimales — `1.0`, no `1` — incluso en una propiedad entera.**
Son elementos `double`, y un literal entero ahí se registra sin error: el rango se descarta de las
propiedades declaradas, `validate` falla y un backtest de la estrategia falla sin decir por qué.

## Recibir comandos

El dueño de una ejecución en vivo puede indicarle un comando desde fuera — `POST /live/{runId}/commands`
con `{"command": "<texto>"}` — mientras sigue corriendo, sin reiniciarla. Para actuar sobre uno,
implementa `CommandRequestHandler`:

```java
import com.wualabs.qtsurfer.engine.strategy.event.request.CommandRequest;
import com.wualabs.qtsurfer.engine.strategy.event.request.CommandRequestHandler;

public class MyStrategy extends AbstractTickerStrategy implements CommandRequestHandler {

    @Override
    public void handle(CommandRequest request) {
        if ("flatten".equals(request.getCommand())) {
            // cierra la posición, cancela órdenes pendientes, lo que signifique "flatten" para esta estrategia
        }
    }
}
```

`handle` corre en el mismo hilo que `update()`, justo antes del evento de mercado al que apunta el
comando, así que ve el estado de la estrategia exactamente como estaba en ese momento y puede llamar a
cualquier cosa que pueda llamar `update()` — leer indicadores, emitir una señal, cambiar campos
internos. Una `RuntimeException` que lance se captura y se cuenta, igual que una de `update()`; un
`Error` desmonta la ejecución.

**Un comando es siempre una cadena simple, y es transitorio.** También puede llevar un objeto
`properties` de tu elección, junto a `command` en el cuerpo de la petición — no `params`, que sigue
siendo lo que fija una ejecución al arrancar y lo que cambia `PUT /live/{runId}/params`. Cada propiedad
aterriza como una entrada de primer nivel en el propio mapa de `CommandRequest`, así que lee una
directamente de `request` por su nombre — `request.get("<clave>")` — ninguna clave está prohibida, ya
que el texto del comando se guarda aparte (`getCommand()` lo lee, sin verse afectado por nada de esto).
Un valor conserva el tipo JSON con el que llegó, así que asignarlo a un campo `String` cuando quien
llama envió un número o un objeto lanza un `ClassCastException` dentro de `handle`; el azúcar
`$command.<clave>` de QTScript lee el mismo valor pero siempre lo ensancha a un `String`. Un comando, y
sus propiedades, no se guardan como parte de la ejecución: una réplica que se reinicia reproduce solo el
último tramo de datos de mercado, y un comando de antes de esa ventana simplemente no le llega.

Un comando no lleva instrumento asociado como sí lo hace `update()`; cuando sus propias propiedades
nombran uno, alcanza el store de ese instrumento con `getStateStore(String)`:

```java
@Override
public void handle(CommandRequest request) {
    String instrument = request.get("instrument");
    if (instrument != null) {
        getStateStore(instrument).set("flattened");
    }
}
```

**Asignar un campo `@StrategyProperty` desde dentro de `handle` no es duradero.** Cambia el valor en
memoria de esta réplica de inmediato, igual que cualquier otra asignación de campo, pero nada lo
escribe en el conjunto de parámetros guardado de la ejecución — una réplica que se reinicia (o una que
arranca después, y nunca corrió `handle` para ese comando) parte de lo último que fijó
`PUT /live/{runId}/params`, no de lo que asignó un comando. `StateStore` no es más duradero: también
es memoria, se pierde en un reinicio igual que un campo. Nada de lo que hace un comando desde dentro de
`handle` sobrevive a un reinicio por sí solo — la única escritura duradera es una llamada real a
`PUT /live/{runId}/params`, desde fuera de la ejecución (una estrategia no puede llamar a su propia API
REST desde dentro de `handle`).

Una ejecución cuya estrategia no implementa `CommandRequestHandler` responde todos los comandos con un
`409` — implementar la interfaz es lo que hace que `POST /live/{runId}/commands` haga algo.

Una estrategia QTScript también la implementa, mediante su propia sección `onCommand { }` (consulta la
skill `qtsurfer-qtscript-strategy`) — la plataforma reconoce la clase generada como
`CommandRequestHandler` de la misma forma que reconoce esta.

## Fuentes adjuntadas y quitadas

Una ejecución en vivo puede arrancar sin ninguna fuente de datos de mercado y esperar, y que su propietario le adjunte una, se
la quite y vuelva a adjuntar (`POST` y `DELETE /live/{runId}/attachments`). Una estrategia recibe aviso de cada cosa mediante
dos métodos de `Strategy`, vacíos a menos que los sobrescribas:

```java
import com.wualabs.qtsurfer.engine.core.KlineInterval;
import com.wualabs.qtsurfer.engine.strategy.AbstractKlineStrategy;
import com.wualabs.qtsurfer.engine.strategy.StrategyContext;
import java.util.HashSet;
import java.util.Set;

public class Watcher extends AbstractKlineStrategy {

    private final Set<String> watching = new HashSet<>();

    @Override
    public KlineInterval getInterval() {
        return KlineInterval.s1;
    }

    @Override
    public void onAttach(StrategyContext context) {
        for (int i = 0; i < context.getInstrumentCount(); i++) {
            watching.add(context.getInstrument(i));
        }
    }

    @Override
    public void onDetach(StrategyContext context) {
        for (int i = 0; i < context.getInstrumentCount(); i++) {
            watching.remove(context.getInstrument(i));
        }
    }
}
```

`StrategyContext` es inmutable. Lleva el `getId()`, `getExchange()` y `getSegment()` del adjuntado (`""` para un mercado
sin segmentos); `getVenueType()` (el enum `VenueType`: `CEX`, `DEX`) y `getType()` (el enum `MarketDataSource`: `Ticker`,
`KLine`, `FundingRate`), con `getVenueTypeName()` (`"cex"` o `"dex"`) y `getTypeName()` (`"ticker"`, `"kline"` o `"funding"`)
como los mismos valores en texto; `getInstrumentCount()`, `getInstrument(int)` (el símbolo), `hasInstrument(String)` e
`instrumentList()`; `isWarmingUp()`; `getData(String)` (el texto que llevaba el aviso que hizo el adjuntado bajo esa clave
exacta, mayúsculas y minúsculas incluidas, `""` cuando no llevaba ninguno), `hasData(String)`, `getDataCount()` y `getDataKey(int)` (las claves, en orden ascendente de sus caracteres, las mayúsculas antes que las minúsculas), todos
vacíos en un adjuntado que no viene de un aviso; en un backtest o un barrido responden desde el `attachContext` de la petición, y están
vacíos sin él (consulta «Datos del aviso en un backtest o un barrido» más abajo); y `getReason()`, nunca `null`: `""` en un adjuntado y, en un quitado, uno de
`REASON_OWNER`, `REASON_REFUSED`, `REASON_POOL_GONE`, `REASON_CAPACITY`, `REASON_FUNDS` o `REASON_STRATEGY` (como texto: `"OWNER"`, ...). Una
fuente retirada por falta de datos, y una pool `dex` de un par que la ejecución ya lee, llegan como `REASON_REFUSED`.

El `data` es lo que el proveedor de un canal de señales puso en el aviso que adjuntó la fuente: valores que
siempre se leen como texto. El proveedor puede enviar un texto, un número o un booleano: `37` y `37.0` se leen como `"37"`, `1.50` como `"1.5"`,
`true` como `"true"`, y un texto tal como se envió. Interpreta un número de forma defensiva, ya que un proveedor puede enviar cualquier texto en la clave.

Una clave se encuentra por su texto exacto, mayúsculas y minúsculas incluidas: `hasData("delaySec")` no encuentra `delaysec`. El
`data` de un aviso admite claves con letras de cualquier caja y guarda cada una tal como se envió; dos claves de un mismo aviso
que solo se diferencian en la caja se rechazan con un `400`. Acuerda con el proveedor una sola grafía por campo (por ejemplo
`delaySec`) y mantenla.

Una estrategia que lee una puntuación que envía el proveedor, entra solo en las fuentes que pasan su umbral,
dimensiona la entrada según la puntuación y sale por objetivo o por stop:

```java
import com.wualabs.qtsurfer.engine.core.Kline;
import com.wualabs.qtsurfer.engine.core.KlineInterval;
import com.wualabs.qtsurfer.engine.core.instrument.Instrument;
import com.wualabs.qtsurfer.engine.strategy.AbstractKlineStrategy;
import com.wualabs.qtsurfer.engine.strategy.StrategyContext;
import com.wualabs.qtsurfer.engine.strategy.event.signal.BuySignal;
import com.wualabs.qtsurfer.engine.strategy.event.signal.SellSignal;
import java.util.HashMap;
import java.util.HashSet;
import java.util.Map;
import java.util.Set;

public class ScoreGate extends AbstractKlineStrategy {

    private final double puntuacionMin = 60;       // signal.score más baja por la que vale la pena entrar
    private final double tamMinPorc = 2;           // tamaño de la entrada con la puntuación más baja que entra, porcentaje de los fondos
    private final double tamMaxPorc = 10;          // tamaño de la entrada con una puntuación de 100, porcentaje de los fondos
    private final double objetivoPorc = 5;         // ganancia sobre la entrada que vende y quita la fuente
    private final double stopPorc = 3;             // pérdida bajo la entrada que vende y quita la fuente

    private final Map<String, Integer> puntuaciones = new HashMap<>();   // por símbolo del instrumento
    private final Map<String, Double> entradas = new HashMap<>();        // el precio de cada entrada abierta
    private final Set<String> hechos = new HashSet<>();

    @Override
    public KlineInterval getInterval() {
        return KlineInterval.s1;                   // las velas que lee la estrategia
    }

    // Los datos del aviso llegan a la estrategia aquí. Un aviso sin una puntuación legible guarda -1, que nunca entra.
    @Override
    public void onAttach(StrategyContext context) {
        if (context.getInstrumentCount() == 0) {
            return;
        }
        int puntuacion = -1;
        try {
            puntuacion = (int) Double.parseDouble(context.getData("signal.score"));
        } catch (NumberFormatException noEsNumero) {
            // el proveedor envió texto (o nada) ahí: no es una puntuación
        }
        puntuaciones.put(context.getInstrument(0), puntuacion);
    }

    @Override
    public void onDetach(StrategyContext context) {
        if (context.getInstrumentCount() > 0) {
            puntuaciones.remove(context.getInstrument(0));
        }
    }

    // Entra una vez, con un tamaño que sigue a la puntuación, y sale por objetivo o por stop.
    @Override
    public void update(Kline kline) {
        super.update(kline);
        Instrument instrumento = kline.getInstrument();
        String simbolo = instrumento.symbol();
        if (hechos.contains(simbolo)) {
            return;
        }
        double precio = kline.getClose().doubleValue();
        Double entrada = entradas.get(simbolo);

        if (entrada == null) {
            int puntuacion = puntuaciones.getOrDefault(simbolo, -1);
            if (puntuacion < puntuacionMin) {
                return;
            }
            double parte = (Math.min(puntuacion, 100) - puntuacionMin) / Math.max(1.0, 100.0 - puntuacionMin);
            emitSignal(new BuySignal(this, instrumento, precio)
                    .setSizePercent(tamMinPorc + (tamMaxPorc - tamMinPorc) * parte));
            entradas.put(simbolo, precio);
            return;
        }

        double gananciaPorc = (precio / entrada - 1.0) * 100.0;
        if (gananciaPorc >= objetivoPorc || gananciaPorc <= -stopPorc) {
            emitSignal(new SellSignal(this, instrumento, precio));   // primero cierra lo que tiene la estrategia
            entradas.remove(simbolo);
            hechos.add(simbolo);
            detach(instrumento);                                     // y después deja la fuente
        }
    }
}
```

Para una fuente `dex` el adjuntado lee un instrumento, el par que llevan las velas de la pool (`Rocco/WETH`): `getInstrument(0)` es
su símbolo e `instrumentList().get(0)` el `Instrument`, que `createInfoStrategySignal` acepta. `onAttach` corre cuando la pool
entrega su primera vela, justo antes de ella (la guía de ejecución en vivo, «El instrumento de una pool»). Adjuntada con
`resolveInstrument: false`, corre enseguida y el instrumento es un provisional, `<dirección>/<exchange>:<segmento>`; `onDetach` lleva
entonces el par si la pool entregó uno. Empareja los dos métodos por `getId()`, el mismo en los dos. Un símbolo no identifica un
token: cada señal de una ejecución `dex` lleva el contrato como `instrument.id`.

Una estrategia que ha acabado con una fuente pide a la plataforma que la quite (la guía de ejecución en vivo, «Una estrategia que deja una
fuente»): `detach(Instrument)` termina la fuente que lee el instrumento; `detach(StrategyContext)`, llamado desde `onAttach` u
`onDetach`, termina el adjuntado que describe el contexto, por su id; en un listener de ventana, `detach()` termina la fuente del
instrumento de la ventana. La petición se aplica antes del siguiente evento y a `onDetach` se le dice `REASON_STRATEGY`. Un backtest, o una ejecución de barrido, deja de leer ahí también y termina `Completed` con los resultados de lo que leyó. Llamado desde
`onDetach`, `detach` está permitido y no hace nada: la fuente ya se está yendo.

`detach` no cierra nada ni cancela nada: la estrategia cierra su posición, y resuelve sus órdenes, antes de irse. Vende primero, haz `detach` después:

```java
Instrument instrument = kline.getInstrument();
emitSignal(new SellSignal(this, instrument, price)); // close what the strategy holds first
detach(instrument);                                  // then leave the source
```

Los dos métodos corren en el mismo hilo que `update()`, justo antes del primer evento de mercado de la fuente nueva (o,
en un quitado, antes del primer evento que la ejecución ya no lee), así que ven el estado de la estrategia exactamente como
estaba en ese punto y pueden llamar a cualquier cosa que pueda `update()`, un `emitBuy`/`emitSell` incluido. Una señal
emitida mientras `isWarmingUp()` es true se descarta, como cualquier señal sobre tiempo reproducido. Una `RuntimeException`
que lancen se captura y se cuenta, como en `update()`.

Los indicadores de un instrumento nuevo empiezan vacíos: una fuente adjuntada con `warmFrom` reproduce esos segundos del
flujo a la estrategia antes de su primer evento en vivo, como al arrancar, y `isWarmingUp()` te dice que viene. La memoria de
la estrategia (campos, un `StateStore`) dura mientras la ejecución tiene al menos una fuente adjuntada; cuando se quita la
última se libera, y el siguiente adjuntado empieza limpio. Un backtest llama a `onAttach` una vez antes de su primer evento,
con su propia fuente (y el `attachContext` de la petición, si envió uno), y a `onDetach` una vez después del último, también cuando termina antes que sus datos (cancelado, sin
tiempo, fallado, o porque la estrategia hizo `detach`, lo que le dice `REASON_STRATEGY`).

`onDetach` corre cuando se quita una fuente mientras la ejecución sigue: por el propietario, o por la plataforma, con el motivo que dice por qué. **No**
corre cuando la ejecución se detiene o falla: una detención no es un punto de los datos de la ejecución, así que nada de lo
que un gancho emitiera entonces podría atarse a los eventos que la ejecución había leído. Para actuar antes de que termine
una ejecución, cerrando sus posiciones abiertas por ejemplo, envíale un comando (consulta «Recibir comandos» más arriba) y detén la ejecución una vez
aplicado el comando.

Una estrategia QTScript hace lo mismo con `onAttach { }` y `onDetach { }` — consulta el skill `qtsurfer-qtscript-strategy`.

### Datos del aviso en un backtest o un barrido

Un backtest no tiene aviso, así que los datos salen de su petición: `attachContext`, un mapa con las reglas del
`data` de un aviso (hasta 32 entradas, claves como `risk.score` o `delaySec`; cada valor un texto, un número o un booleano, leído como texto de 1 a
256 caracteres). La estrategia lo lee en `onAttach`
con los mismos cuatro métodos que en vivo, `getData`, `hasData`, `getDataCount` y `getDataKey`, y un barrido da el mismo mapa
a cada ejecución de su cuadrícula, en cada desfase y en cada pliegue (la guía de backtests, «Datos del aviso en un backtest»; la guía
de barridos, «Datos del aviso en un barrido»). Sin `attachContext` responden `""`, `false` y `0`. Los demás campos del
contexto (`getId()`, `getExchange()`, los instrumentos) son los que les da un backtest, con `attachContext` o sin él.

Las claves de un `attachContext` siguen las mismas reglas que las de un aviso: letras de cualquier caja, guardadas tal como se
enviaron, y dos claves que solo se diferencian en la caja son un `400`. La estrategia encuentra una clave por su texto exacto, así
que la grafía de la petición es la que lee.

Una estrategia que no opera una fuente que su proveedor puntuó como demasiado arriesgada lee `risk.score` y lo guarda por instrumento,
entra una vez, y sale por objetivo o por stop. Una puntuación por encima de `riesgoMax` la deja fuera. Una petición sin `attachContext`, o con
una puntuación que falta o que no es un número, guarda `-1`, que no impide entrar, de modo que la misma estrategia se ejecuta sin cambios sin los datos:

```java
import com.wualabs.qtsurfer.engine.core.Kline;
import com.wualabs.qtsurfer.engine.core.KlineInterval;
import com.wualabs.qtsurfer.engine.core.instrument.Instrument;
import com.wualabs.qtsurfer.engine.strategy.AbstractKlineStrategy;
import com.wualabs.qtsurfer.engine.strategy.StrategyContext;
import com.wualabs.qtsurfer.engine.strategy.event.signal.BuySignal;
import com.wualabs.qtsurfer.engine.strategy.event.signal.SellSignal;
import java.util.HashMap;
import java.util.HashSet;
import java.util.Map;
import java.util.Set;

public class RiskGate extends AbstractKlineStrategy {

    private final double riesgoMax = 70;           // risk.score más alta con la que opera la estrategia
    private final double tamPorc = 5;              // tamaño de la entrada, porcentaje de los fondos
    private final double objetivoPorc = 5;         // ganancia sobre la entrada que vende y quita la fuente
    private final double stopPorc = 3;             // pérdida bajo la entrada que vende y quita la fuente

    private final Map<String, Integer> riesgos = new HashMap<>();    // por símbolo del instrumento
    private final Map<String, Double> entradas = new HashMap<>();    // el precio de cada entrada abierta
    private final Set<String> hechos = new HashSet<>();

    @Override
    public KlineInterval getInterval() {
        return KlineInterval.s1;                   // las velas que lee la estrategia
    }

    // El attachContext de la petición llega a la estrategia aquí, como llegan en vivo los datos de un aviso. Una puntuación
    // que falta o que no se puede leer guarda -1, que no impide entrar.
    @Override
    public void onAttach(StrategyContext context) {
        if (context.getInstrumentCount() == 0) {
            return;
        }
        int riesgo = -1;
        try {
            riesgo = (int) Double.parseDouble(context.getData("risk.score"));
        } catch (NumberFormatException noEsNumero) {
            // sin puntuación, o un texto que no lo es: la estrategia no queda condicionada
        }
        riesgos.put(context.getInstrument(0), riesgo);
    }

    @Override
    public void onDetach(StrategyContext context) {
        if (context.getInstrumentCount() > 0) {
            riesgos.remove(context.getInstrument(0));
        }
    }

    // Entra una vez, salvo que la puntuación esté por encima de riesgoMax, y sale por objetivo o por stop.
    @Override
    public void update(Kline kline) {
        super.update(kline);
        Instrument instrumento = kline.getInstrument();
        String simbolo = instrumento.symbol();
        if (hechos.contains(simbolo)) {
            return;
        }
        double precio = kline.getClose().doubleValue();
        Double entrada = entradas.get(simbolo);

        if (entrada == null) {
            if (riesgos.getOrDefault(simbolo, -1) > riesgoMax) {
                return;                            // demasiado arriesgada: esta ejecución nunca entra
            }
            emitSignal(new BuySignal(this, instrumento, precio).setSizePercent(tamPorc));
            entradas.put(simbolo, precio);
            return;
        }

        double gananciaPorc = (precio / entrada - 1.0) * 100.0;
        if (gananciaPorc >= objetivoPorc || gananciaPorc <= -stopPorc) {
            emitSignal(new SellSignal(this, instrumento, precio));   // primero cierra lo que tiene la estrategia
            entradas.remove(simbolo);
            hechos.add(simbolo);
            detach(instrumento);                                     // y después deja la fuente
        }
    }
}
```

Ejecútala con `"attachContext": {"risk.score": 72}` y nunca entra; con `"risk.score": 40`, o sin
`attachContext`, opera. La misma estrategia en QTScript está en «Datos del aviso en un backtest o un barrido» de la skill
`qtsurfer-qtscript-strategy`.

## Emisión de señales

Hay dos sobrecargas, y cuál está disponible depende de desde dónde llames — confundirlas falla al
compilar con un error de método inexistente, no en tiempo de ejecución:

| Método                                                        | Dónde está disponible                                                                                                    |
| -------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| `emitBuy(instrument, price)` / `emitSell(instrument, price)` | En cualquier punto de la propia clase de estrategia — `update()`, `onChange()` antes de delegar, métodos auxiliares       |
| `emitBuy(price)` / `emitSell(price)`                         | Solo dentro de un window listener (`AbstractWindowListener.onChange`, ver más abajo) — ahí el instrumento es implícito    |
| `emitBuy(price, sizePercent)` / `emitSell(price, sizePercent)` | Lo mismo, con el tamaño de la entrada, o de la parte de la posición que cierra la venta (consulta [Dimensionado](#sizing)) |
| `emitSignal(signal)`                                         | Señal personalizada (`BuySignal`, `SellSignal`, `InfoStrategySignal`), en cualquiera de los dos contextos                 |

### Configurar una orden antes de emitirla

Los atajos `emitBuy(price)` y `emitSell(price)` envían una orden a mercado y solo aceptan un precio. Para configurar una
orden, crea su señal, fija las opciones y emítela una sola vez. Dentro de un listener de ventana la señal se crea con
`createBuySignal(price)` / `createSellSignal(price)`; a nivel de la clase de estrategia, con `createBuySignal(instrument,
price)`:

```java
import com.wualabs.qtsurfer.engine.exchange.trade.OrderFlag;
import com.wualabs.qtsurfer.engine.strategy.event.signal.BuySignal;
import com.wualabs.qtsurfer.engine.strategy.event.signal.MarketHintSignal.OrderKind;

BuySignal compra = createBuySignal(price);
compra.setOrderKind(OrderKind.limit);
compra.setMaxTries(3);
compra.setFlags(OrderFlag.GTC);
compra.setStopPrice(price * 0.97);
emitSignal(compra);
```

| Método | Significado |
|--------|---------|
| `setOrderKind(OrderKind.market)` / `setOrderKind(OrderKind.limit)` | a mercado (el predeterminado) o límite al `price` de la señal |
| `setMaxTries(n)` | intentos de una compra límite; `n` debe ser positivo |
| `setFlags(flags...)` | flags de orden como `FOK`, `IOC`, `GTC`; el soporte depende del mercado |
| `setSellPercent(percent)` | porcentaje de la posición que se cierra; para la ejecución con varios largos, `100` por defecto |
| `setStopPrice(price)`, `setStopLimitPrice(price)` | stop de protección fijo que se arma cuando se ejecuta la entrada, y su precio límite opcional |
| `setTrailPercent(percent)` | stop de protección dinámico, como porcentaje desde el extremo favorable alcanzado |
| `setStopCondition(condition)` | predicado en vivo que habilita un stop gestionado por el motor |

Expresa el riesgo de protección en la señal de entrada con `setStopPrice` o `setTrailPercent`; no emitas una orden stop
suelta. Un cuerpo QTScript escribe el mismo código con `BuySignal`, `SellSignal`, `MarketHintSignal` y `OrderKind` ya
disponibles, así que allí no hace falta import (consulta la skill `qtsurfer-qtscript-strategy`).

### Señales de datos / analítica — `InfoStrategySignal`

Para estrategias que no operan y que emiten **campos calculados** (analítica, métricas) en lugar de
compra/venta, construye un `InfoStrategySignal`, adjúntale pares clave/valor arbitrarios y llama a
`emitSignal`. El tipo está en `com.wualabs.qtsurfer.engine.strategy.event.signal`, junto a `BuySignal` y
`SellSignal`, y una estrategia que lo nombra lo importa desde ahí —
`import com.wualabs.qtsurfer.engine.strategy.event.signal.InfoStrategySignal;`. `emitInfo(key, values…)` nunca
nombra el tipo y no necesita ningún import, y tampoco `var signal = createInfoStrategySignal(...)`:
el tipo es lo que devuelva la llamada, así que escribe `var` y deja fuera el import, como hacen los dos ejemplos de abajo.
Hay dos constructores, siguiendo la misma convención que `emitBuy`:

- **Nivel de estrategia (`update()`) — `createInfoStrategySignal(instrument)`**, instrumento explícito:

```java
// en update(Ticker ticker), con instrument = ticker.instrument() y con z y vwap leídos de los indicadores
var signal = createInfoStrategySignal(instrument);  // de AbstractTickerStrategy
signal.set("interval", "1m");
signal.set("zscore", z);
signal.set("vwap", vwap);
emitSignal(signal);
```

- **Dentro de un window listener (`AbstractWindowListener.onChange`) — `createInfoSignal()`**, instrumento implícito:

```java
// en el onChange de un listener que extiende AbstractWindowListener,
// con z y vwap leídos de los indicadores
var signal = createInfoSignal();  // el listener ya conoce su instrumento
signal.set("interval", "1m");
signal.set("zscore", z);
signal.set("vwap", vwap);
emitSignal(signal);
```

La forma del listener no recibe instrumento porque el listener ya lo conoce — la misma convención
que el azúcar sintáctico `emitBuy(price)` / `emitSell(price)` de arriba. `createInfoSignal()` solo
existe dentro del ámbito del listener; en el nivel de estrategia usa
`createInfoStrategySignal(instrument)`.

`signal.set(...)` también acepta un estilo varargs de datos de mercado para el marcador de gráfico
`_m`, por ejemplo
`signal.set("_m", "position", "belowBar", "shape", "arrowUp", "color", "#26a69a", "text", "BUY")`.

Todo lo que haces `set` en una señal es su `data`, y en una ejecución en vivo se publica con la señal:
quien pueda leer la ejecución puede leerlo, así que en una ejecución `public` es público. No pongas ahí
nada que no le enseñarías a un desconocido. Una señal cuyo `data` pese más de 8 KiB (8.192 bytes de su
JSON) no se empuja por el canal WebSocket (`GET /live/{runId}/signals` la devuelve entera de todos
modos), así que mantenlo a los pocos campos que necesita un lector.

Los suscriptores leen los campos con `signal.get("key")` / `signal.has("key")` y
`signal.getInstrument()`. Prefija el nombre de un campo con `_` para que quede fuera de los
metadatos de reporte.

## Dimensionado

Una estrategia dice cuándo y en qué sentido, y puede decir cuánto de la cuenta toma una entrada. `emitBuy(price)` y
`emitSell(price)` llevan un precio y nada más, y entonces el tamaño de cada entrada es un ajuste de la ejecución,
`entryPct` (antes `percentAmountToLock`, que se sigue aceptando): la parte de los fondos de la cuenta que bloquea una
entrada, en porcentaje, por encima de 0 y hasta 100, y nunca más que el saldo que está libre. Las entradas abiertas en una cuenta bloquean la misma parte cada una: con `10`
en una cuenta de 100, dos entradas abiertas bloquean 10 cada una.

Dentro de un listener de ventana, `emitBuy(price, sizePercent)` es la misma llamada con un tamaño propio para esa entrada, en
porcentaje de los fondos de la cuenta, por encima de 0 y hasta 100 (un valor fuera de ese rango lanza una
`IllegalArgumentException`). Gana a `entryPct` para esa entrada, y nunca bloquea más que el saldo que está libre:

```java
emitBuy(price, 5);   // esta entrada toma el 5 % de los fondos de la cuenta
```

En el nivel de la clase de la estrategia no hay forma con tamaño: crea la señal con `createBuySignal(instrument, price)`, llama a
`setSizePercent(percent)` sobre ella y emítela con `emitSignal`.

`emitSell(price, sizePercent)` dice cuánto de la posición abierta cierra esa venta, en porcentaje (es `setSellPercent`). Solo importa en la
ejecución de varias largas (`ExecutionMode.LONG_MULTI`), donde las entradas se apilan: cada venta cierra esa parte de lo que sigue abierto, así
que dos ventas de 50 cierran la mitad y luego la mitad del resto, tres cuartos en total. En la ejecución larga por defecto una
venta cierra la posición sea cual sea el tamaño que lleve.

Dónde se da depende de la ejecución: `baseConfig` en un backtest o un barrido, el bloque `paper` en una ejecución
en vivo en papel. Si se omite, un backtest pone todo el saldo libre en cada entrada, y la cuenta en papel de una
ejecución en vivo bloquea el 10 % cuando sus pares comparten una cuenta (`accounts: currency`) y todo el saldo libre con una
cuenta por instrumento (`accounts: instrument`), como hace un backtest. Para ver cómo se comporta una estrategia con otro tamaño,
vuelve a ejecutarla con otro `entryPct`; la clase no cambia.

## Helper de detección de cruces

```java
import com.wualabs.qtsurfer.engine.strategy.CrossDetector;

private final CrossDetector cruceRapidoLento = new CrossDetector(); // una instancia por par vigilado

// En onChange o update:
CrossDetector.Cross cruce = cruceRapidoLento.check(rapido, lento);
if (cruce.above()) emitBuy(precio);
if (cruce.below()) emitSell(precio);
```

Una única llamada a `check(left, right)` informa de ambas direcciones a la vez, de modo que siempre
describen el mismo tick.

## Compilar y enviar

Usa un [SDK oficial o cliente de API](/docs/developers/clients-and-sdks) para integrarlo en tu
aplicación. El flujo de MCP también está disponible para backtests asistidos por un agente.

### Enviar vía MCP

Descarga el servidor MCP desde [las releases de QTSurfer/mcp-java](https://github.com/QTSurfer/mcp-java/releases/latest)
(binario nativo o fat JAR) y configúralo en tu agente. Una vez conectado:

1. Usa `list_exchanges` → `list_instruments` para elegir un exchange e instrumento válidos.
2. Llama a `submit_backtest` con `strategyCode` = el código fuente Java completo de tu clase de estrategia.
3. Sondea `get_job_status` hasta `COMPLETED` y lee los resultados.

El motor compila la estrategia en el servidor — solo se envía el fuente `.java`.

## Clases base de estrategia

Toda estrategia extiende una clase base del motor, elegida según la fuente de datos que consume.
Las tres clases base de una sola fuente extienden `AbstractSubscriptionStrategy<T>` y comparten el
**mismo modelo** que documenta esta skill (constructor de indicadores, window listeners,
`StateStore`, emisión de señales) — solo cambia el payload de `update(...)`. Los ejemplos de aquí
usan `Ticker`, la fuente más habitual. Los tipos viven en `com.wualabs.qtsurfer.engine.core`.

| Clase base                    | Fuente                        | Manejador                                | Vía `submit_backtest`           |
| ----------------------------- | ----------------------------- | ----------------------------------------- | -------------------------------- |
| `AbstractTickerStrategy`      | `Ticker` (record)            | `update(Ticker)`                         | ✅ principal, totalmente documentada |
| `AbstractKlineStrategy`       | `Kline` (clase)               | `update(Kline)`                          | ✅                                |
| `AbstractFundingRateStrategy` | `FundingRate` (record)       | `update(FundingRate)`                    | ⚠️ solo prepare por ahora — una ejecución o un barrido se rechaza (`400`) |
| `AbstractMultiSourceStrategy` | Ticker + Kline + FundingRate | `onTicker` / `onKline` / `onFundingRate` | ⚠️ solo motor — aún no pública    |

- **`AbstractKlineStrategy`** recibe velas. En un backtest el ancho de la barra es la `cadence` con
  la que se prepararon los datos — de `1s` hasta `1q`, las mismas etiquetas que para los tickers
  (entre ellas `5s`, `3m`, `8h` y `1w`) —, sea lo que sea lo que devuelva `getInterval()` (un
  `KlineInterval`), así que una misma clase corre a cualquiera de ellos. **Solo OHLCV** — los campos
  de tamaño del libro de órdenes, vwap y cambio porcentual no están disponibles en esta vía. `Kline`
  es una clase simple, así que usa getters (`kline.getInstrument()`, `kline.getCloseTime()`), a
  diferencia del record `Ticker`.
- **`AbstractFundingRateStrategy`** recibe `update(FundingRate)` en cada actualización de la tasa
  de financiación. Los datos de funding se pueden preparar, pero un backtest o un barrido sobre ellos
  se rechaza por ahora con un `400` (`funding data can be prepared but not executed yet`) — se
  registra y compila, y todavía no se puede ejecutar mediante `submit_backtest`.
- **`AbstractMultiSourceStrategy`** declara `getRequiredSources()` → `Set<MarketDataSource>`
  (`Ticker`, `KLine`, `FundingRate`) y despacha cada una a `onTicker` / `onKline` / `onFundingRate`;
  cuando se requiere `KLine`, `getKlineInterval()` no puede ser nulo. Compila y se registra en el
  motor, pero **todavía no se puede ejecutar vía el `submit_backtest` público** — no publiques
  estrategias multi-fuente para backtest hasta que esté disponible.

## Estrategias entre instrumentos (a nivel de mercado)

Una instancia de estrategia ve **todos** los instrumentos aceptados, cada uno con su propio grupo
de indicadores. Para calcular algo _entre_ instrumentos (un percentil de todo el mercado, un
ranking de fuerza relativa, una señal de cesta), sobrescribe `update(Ticker)` y lee los indicadores
de otros instrumentos con `getInstruments()` / `getRTIndicator(...)`. Consulta [patrones de
estrategia](/docs/strategies/java/patterns) → «Estrategias entre instrumentos (a nivel de
mercado)».

**En un backtest la estrategia ve un solo instrumento.** Un backtest corre sobre el instrumento para el que se
preparó y alimenta a la estrategia solo con los ticks de ese instrumento: `getInstruments()` lo lista únicamente a él, así
que otro instrumento que la estrategia acepte nunca recibe ticks ni tiene indicadores. Una estrategia que opera solo otro
instrumento termina igualmente `Completed`, sin operaciones ni métricas, y una estrategia entre instrumentos (una
estadística de todo el mercado, un arbitraje triangular con una pata en cada par) no puede probarse en backtest tal como
corre en vivo. Una ejecución en vivo admite varios instrumentos.

## Versión del motor

Hay tres accesores disponibles sin necesidad de importar nada, tanto en la estrategia como dentro
de un window listener:

```java
private boolean versionRecorded;

@Override
public void update(Ticker ticker) {
    super.update(ticker);

    if (!versionRecorded) {                                // una vez, en el primer tick
        versionRecorded = true;
        var signal = createInfoStrategySignal(ticker.instrument());
        signal.set("engineVersion", getEngineVersion());   // la versión, como texto
        emitSignal(signal);
    }

    if (getEngineVersionMajor() >= 1) { /* ... */ }        // también getEngineVersionMinor()
}
```

El valor se lee de los propios metadatos del jar del motor cargado, así que informa del motor que
realmente está en ejecución y no del que estaba vigente cuando se compiló la estrategia. Nada de
esto lanza excepciones — cuando la versión no puede determinarse, `getEngineVersion()` devuelve
`EngineVersion.UNKNOWN` (`"unknown"`) y los accesores numéricos devuelven
`EngineVersion.UNKNOWN_COMPONENT` (`-1`), así que son seguros de llamar sin comprobación previa y
una puerta de versión falla cerrada en lugar de coincidir por accidente. La versión mayor y la
menor se resuelven juntas: comprueba una y puedes confiar en la otra.

Para el componente de parche, importa la clase del motor — deliberadamente no está reflejada en el
azúcar sintáctico:

```java
import com.wualabs.qtsurfer.engine.EngineVersion;

int patch = EngineVersion.getPatch();  // 81
```

Merece la pena emitirla (en un `InfoStrategySignal`, como arriba, en el primer tick) en
estrategias que se almacenan y se vuelven a ejecutar más tarde: las API del motor sí cambian entre
versiones, y una estrategia guardada que de repente se comporta mal es mucho más fácil de
diagnosticar cuando el motor sobre el que corrió queda registrado junto al resultado.

## Errores habituales

- **Olvidar comprobar `isReady()`** — los indicadores necesitan periodos de calentamiento.
  Compruébalo siempre antes de leer valores.
- **Mutar indicadores en `update()`** — lee con `getReadOnlyExisting()` en lugar de `getExisting()`, para que
  nada en `update()` pueda cambiar por accidente el valor de un indicador compartido; `getRTIndicator(...)`
  también devuelve el indicador vivo.
- **Escribir como un indicador lo que devuelve `updateIndicators(...)`** — es el mapa de indicadores, un
  `InstrumentMapRTIndicator`; `RichRTIndicator` se rechaza con `incompatible types`.
- **Un `setupIndicators` por clase de estrategia** — se llama una vez por instrumento, no por tick.
- **Clase o lambda para un listener** — una lambda sirve cuando el listener solo usa el `StateStore`,
  `prev` y `actual`; extiende `AbstractWindowListener` cuando necesita `emitBuy(price)`,
  `getPrevInstant()` u otros helpers.
- **Llamar a `updateIndicators(...)` en lugar de `super.update(ticker)`** — la estrategia opera, pero el
  `storeSignals` de un backtest sale vacío. Llama a `super.update(ticker)` y lee los indicadores con
  `getRTIndicator(...)` (consulta [Leer valores de indicadores fuera de un
  listener](#reading-indicator-values-outside-a-listener)).
- **`min = 1` en `@StrategyProperty`** — escribe `1.0` (consulta [Propiedades
  configurables](#configurable-properties)).
- **`emitBuy(price)` fuera de un window listener** — esa sobrecarga de un solo argumento solo existe
  en `AbstractWindowListener`; en cualquier otro sitio (`update()`, métodos auxiliares) es
  `emitBuy(instrument, price)` (consulta [Emisión de señales](#signal-emission)).
- **Usar getters de JavaBean sobre `Ticker`** — `Ticker` es un record; usa `ticker.last()` en lugar
  de `ticker.getLast()`, `ticker.instrument()` en lugar de `ticker.getInstrument()`,
  `ticker.timestamp()` en lugar de `ticker.getTimestamp().getTime()`.
- **Tratar un comando como estado guardado** — un comando es transitorio (consulta
  [Recibir comandos](#receiving-commands)): no se reproduce a una réplica entre reinicios. Todo lo que
  deba sobrevivir a uno va en un parámetro, fijado desde dentro de `handle`, no en el comando en sí.
