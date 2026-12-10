---
title: Patrones de QTScript
description: Aplica filtros, salidas, transiciones de estado y puertas reutilizables en una estrategia QTScript.
order: 9
upstreamRepository: QTSurfer/strategy-skills
upstreamCommit: 2372b154f764f12b51725281b8a0a6f784136ca4
upstreamPath: skills/qtsurfer-qtscript-strategy/references/patterns.md
lastUpdated: '2026-12-10T18:34:35Z'
---

Patrones que se repiten en estrategias que han corrido de verdad, escritos como ficheros `.qtscript` completos: pega uno, cambia los números
y compila. Son la versión QTScript de los [patrones de estrategias en Java](/docs/strategies/java/patterns), con los
mismos nombres donde la idea es la misma. El lenguaje está en [la guía de QTScript](/docs/strategies/qtscript); las estrategias completas, una por fuente de datos, están en
[los ejemplos](/docs/strategies/qtscript/examples).

Todos los ficheros son una estrategia `ticker` que lee `price`, y cada número es un `param`, así que un barrido puede buscarlo. Los valores son
puntos de partida, no recomendaciones: salen de una estrategia sobre un feed de un segundo, y otro instrumento u otro periodo de ventana
quiere el suyo. Ninguno de estos ficheros es una estrategia para ejecutar tal cual: cada uno muestra una pieza, y un backtest de ella sola sobre
un día no será rentable. Los cuerpos son Java llano, como en todo QTScript; `store` es el estado propio del instrumento (consulta
[Dentro de un cuerpo](/docs/strategies/qtscript#inside-a-body)).

## Cadena de filtrado de ruido

Convierte un indicador en bruto en una señal limpia y suavizada:

```
señal en bruto
  → clamp (dentro de ±banda → 0)     suprime el micro-ruido
    → cambio porcentual               tasa de cambio de lo que queda
      → media condicional             solo un cambio distinto de cero la mueve
```

La versión en Java de este patrón usa un `clamp` con una función y un `conditional`, y QTScript no puede escribir ninguno de los dos en una línea
de `setup:`. La distancia sigue siendo una línea de `setup:`; las tres etapas se escriben en el cuerpo, y la media se guarda en el `store`:

```qtscript
strategy "Noise filtering chain"

param bandaRuido  = 0.1  "La distancia dentro de +/- esto es ruido (porcentaje)"
param largoMedia    = 20   "Longitud de la media, contada en cambios distintos de cero"
param entraSobre = 0.05 "Cambio suavizado que abre una posición"

setup:
  ema(60)
  ema(500)
  distance("distEmas", "ema60", "ema500")
  window distEmas s1 {
    // 1. clamp: dentro de la banda la distancia es ruido y se lee como 0
    double limpia = Math.abs(actual) <= bandaRuido ? 0.0 : actual;

    // 2. cambio porcentual de la distancia limpia
    double antes = (Double) store.getState("limpia", 0.0);
    store.setState("limpia", limpia);
    double cambio = antes == 0.0 ? 0.0 : (limpia - antes) / Math.abs(antes) * 100.0;

    // 3. media condicional: un cambio nulo la deja donde estaba
    double suave = (Double) store.getState("suave", 0.0);
    if (cambio != 0.0) {
      suave += 2.0 / (largoMedia + 1) * (cambio - suave);
      store.setState("suave", suave);
    }

    if (suave > entraSobre && !store.is("largo")) {
      store.set("largo");
      emitBuy(price);
    }
    if (suave < -entraSobre && store.is("largo")) {
      store.unset("largo");
      emitSell(price);
    }
  }
```

**Por qué:** la distancia entre dos EMA es demasiado ruidosa para decidir con ella tal como llega. Alimentar la media solo con cambios reales evita
que los largos tramos en los que nada se mueve la diluyan con ceros.

---

## Análisis de la distancia entre EMA

Usa la **distancia entre EMA** como señal principal en lugar de los valores en bruto de las EMA. Una distancia es una derivada: mide el
impulso de la tendencia, no la tendencia en sí.

```qtscript
strategy "EMA distance entry"

param distEntrada = 0.35 "Distancia a medio plazo necesaria para entrar (porcentaje)"
param rachaMinima = 300  "Subidas consecutivas necesarias de la EMA macro"

setup:
  ema(60)
  ema(500)
  ema(2500)
  ema(7500)
  distance("distCorta", "ema60", "ema500")     // impulso a corto plazo
  distance("distLarga", "ema500", "ema2500")    // tendencia a medio plazo
  gain("gananciaMacro", "ema7500")                 // tendencia alcista macro
  window distCorta s1 {
    if (store.is("largo")) {
      if (actual < 0) {                              // el impulso a corto plazo ha girado
        store.unset("largo");
        emitSell(price);
      }
      return;
    }
    if (value("distLarga") < distEntrada) return;       // la tendencia está ahí
    if (actual <= prev) return;                      // y el impulso sube
    long rachaMacro = ((GainRTIndicator) indicators.getExisting("gananciaMacro")).getPeriodCount();
    if (rachaMacro < rachaMinima) return;             // y el panorama macro también
    store.set("largo");
    emitBuy(price);
  }
```

**Puerta de entrada:** `longDist >= entryDist` y `shortDist` subiendo y la racha macro `>= minStreak`. El valor de un `gain` es el
tamaño de su última subida, no un recuento: la racha de subidas consecutivas es el propio contador del indicador, `getPeriodCount()`, que un
cuerpo lee a través de `indicators` con la conversión que usan las estrategias en Java. Una condición de impulso, una condición de
tendencia y una protección contra falsos positivos es la regla práctica de una puerta: un solo indicador rara vez merece una operación por sí
solo.

Las EMA largas necesitan mucho recorrido para asentarse (la de 7500 ticks son dos horas de datos de un segundo): deja que un backtest empiece bastante antes
del rango que te interesa.

---

## Variantes de salida con trailing

Las tres comparten aquí la misma entrada, un cruce de EMA, para que solo cambie la salida.

### Trailing de punto medio

Vende cuando la ganancia retrocede hasta el punto medio entre el umbral mínimo y la ganancia máxima. Se calibra solo al tamaño
del movimiento.

<div data-qts-demo data-sample="ticker-range" data-params="umbralTrailing:0.1..2:0.05">

```qtscript
strategy "Midpoint trailing exit"

param umbralTrailing = 0.5 "Ganancia por debajo de la cual no se aplica el trailing (porcentaje)"

setup:
  ema(20)
  ema(50)
  window price s1 {
    if (!store.is("largo")) {
      if (value("ema20") > value("ema50")) {
        store.set("largo");
        store.setState("precioCompra", price);
        store.setState("gananciaMaxima", 0.0);
        emitBuy(price);
      }
      return;
    }
    double precioCompra = (Double) store.getState("precioCompra", price);
    double pctGanancia = (price - precioCompra) / precioCompra * 100.0;
    double maximo = Math.max((Double) store.getState("gananciaMaxima", 0.0), pctGanancia);
    store.setState("gananciaMaxima", maximo);
    double disparo = maximo - (maximo - umbralTrailing) / 2.0;
    if (pctGanancia > umbralTrailing && pctGanancia <= disparo) {
      store.unset("largo");
      emitSell(price);
    }
  }
```

</div>

### Trailing de pico

Más simple, y bueno para scalps más rápidos: vende cuando el precio cae un porcentaje fijo desde el precio más alto desde la entrada.

<div data-qts-demo data-sample="ticker-trend" data-params="trailingPorc:0.1..3:0.05">

```qtscript
strategy "Peak trailing exit"

param trailingPorc = 1.0 "Caída desde el máximo que cierra la posición (porcentaje)"

setup:
  ema(20)
  ema(50)
  window price s1 {
    if (!store.is("largo")) {
      if (value("ema20") > value("ema50")) {
        store.set("largo");
        store.setState("precioMaximo", price);
        emitBuy(price);
      }
      return;
    }
    double maximo = Math.max((Double) store.getState("precioMaximo", price), price);
    store.setState("precioMaximo", maximo);
    if ((maximo - price) / maximo * 100.0 >= trailingPorc) {
      store.unset("largo");
      emitSell(price);
    }
  }
```

</div>

### Reinicio por ganancia de la EMA

Vende cuando la EMA de salida deja de subir: el impulso se ha agotado. El contador de racha lee 0 en las primeras ventanas tras la entrada, así que se
da a la posición unas cuantas ventanas antes de que se aplique la salida.

```qtscript
strategy "EMA gain exit"

param ventanasMantener = 3 "Ventanas que se mantiene la posición antes de que se aplique la salida"

setup:
  ema(20)
  ema(50)
  gain("gananciaSalida", "ema50")
  window price s1 {
    if (!store.is("largo")) {
      if (value("ema20") > value("ema50")) {
        store.set("largo");
        store.reset("mantenidas");
        emitBuy(price);
      }
      return;
    }
    long racha = ((GainRTIndicator) indicators.getExisting("gananciaSalida")).getPeriodCount();
    if (store.inc("mantenidas") > ventanasMantener && racha == 0) {
      store.unset("largo");
      emitSell(price);
    }
  }
```

---

## Stop-loss condicional

Un stop-loss que tiene en cuenta el contexto macro y evita saltar durante una caída sana: solo se dispara cuando la posición está perdiendo **y** la
tendencia macro también se está debilitando.

```qtscript
strategy "Conditional stop-loss"

param distEntrada = 0.2  "Distancia a medio plazo que abre una posición (porcentaje)"
param perdidaMax   = 0.5  "Pérdida que arma el stop (porcentaje)"
param distDebil  = 0.01 "Distancia macro por debajo de la cual la tendencia se considera que se debilita (porcentaje)"

setup:
  ema(500)
  ema(2500)
  distance("distLarga", "ema500", "ema2500")
  window price s1 {
    if (!store.is("largo")) {
      if (value("distLarga") >= distEntrada) {
        store.set("largo");
        store.setState("precioCompra", price);
        emitBuy(price);
      }
      return;
    }
    double precioCompra = (Double) store.getState("precioCompra", price);
    double pctGanancia = (price - precioCompra) / precioCompra * 100.0;
    if (pctGanancia < 0 && Math.abs(pctGanancia) >= perdidaMax && value("distLarga") < distDebil) {
      store.unset("largo");
      emitSell(price);
    }
  }
```

**Por qué:** un stop simple vende cada caída de una tendencia que sigue sana. Exigir que el contexto macro también sea débil reduce los
falsos stops en mercados volátiles pero con tendencia. El coste es que se deja correr una pérdida con una tendencia macro fuerte: combínalo
con una salida que no dependa del macro (un trailing, arriba) si eso importa.

---

## Protección de reentrada (el estado «fail»)

Bloquea nuevas entradas tras una operación perdedora hasta que el contexto macro se haya reiniciado por completo. La ventana de entrada y la comprobación de reinicio son dos
ventanas del mismo instrumento, y hablan a través del `store`:

```qtscript
strategy "Re-entry protection"

param stopPorc = 1.0 "Pérdida que cierra la posición y arma el bloqueo (porcentaje)"

setup:
  ema(200)
  ema(1000)
  window price s1 {
    if (!store.is("largo")) {
      if (store.is("fallo")) return;                 // bloqueado hasta que se reinicie el contexto macro
      if (value("ema200") > value("ema1000")) {
        store.set("largo");
        store.setState("precioCompra", price);
        emitBuy(price);
      }
      return;
    }
    double precioCompra = (Double) store.getState("precioCompra", price);
    if ((price - precioCompra) / precioCompra * 100.0 <= -stopPorc) {
      store.unset("largo");
      store.set("fallo");
      emitSell(price);
    }
  }
  window ema200 m1 {
    // el reinicio: la EMA corta ha caído bajo la larga, ha pasado un ciclo entero
    if (store.is("fallo") && actual < value("ema1000")) store.unset("fallo");
  }
```

**Por qué:** evita el «revenge trading» tras un stop. Exigir `ema200 < ema1000` antes de que se levante el bloqueo hace que se complete un ciclo
macro entero antes de que la estrategia pueda volver a entrar, en lugar de reentrar en el mismo mercado en caída un minuto después.

---

## Estado compartido entre ventanas

Todas las ventanas de un instrumento comparten un `store`: una ventana de entrada puede poner una marca y una ventana de salida con otro periodo la lee
de inmediato, sin nada que conectar. Aquí las dos ventanas son secciones con nombre, cada una con su propio periodo:

<div data-qts-demo data-sample="ticker-downtrend" data-params="caidaSalida:0.05..2:0.05">

```qtscript
strategy "Entry and exit windows"

param caidaSalida = 0.3 "Caída desde el precio de entrada que cierra la posición (porcentaje)"

setup:
  ema(10)
  window ema10 Entrada
  window price Salida

window Entrada s1 {
  if (actual > prev && !store.is("enPosicion")) {
    store.set("enPosicion");
    store.setState("entrada", price);
    emitBuy(price);
  }
}

window Salida s5 {
  if (!store.is("enPosicion")) return;
  double entrada = (Double) store.getState("entrada", price);
  if ((entrada - price) / entrada * 100.0 >= caidaSalida) {
    store.unset("enPosicion");
    emitSell(price);
  }
}
```

</div>

**Por qué:** la decisión de entrada y la de salida rara vez quieren el mismo reloj. El store es lo único que comparten, y es
el del propio instrumento, así que dos instrumentos que ejecutan esta estrategia nunca ven la marca del otro. El estado que pertenece a la estrategia
entera es `$globalStore` (consulta [El almacén global](/docs/strategies/qtscript#the-global-store-globalstore)).

---

## Puerta de volatilidad

Evita entradas en periodos de poca actividad, y durante el calentamiento del propio indicador de volatilidad, cuando sus valores aún
no significan nada:

```qtscript
strategy "Volatility gate"

param ventanaVol = 30    "Ticks sobre los que se mide la volatilidad"
param volMinima    = 0.01  "Volatilidad (porcentaje) por debajo de la cual el mercado está demasiado tranquilo"
param calentamiento    = 120   "Ventanas que se saltan mientras el indicador se asienta"

setup:
  ema(20)
  ema(100)
  percentVolatility(ventanaVol)
  isLessThan("tranquilo", "pvol" + ventanaVol, volMinima)
  window ema20 s1 {
    if (store.inc("ventanas") < calentamiento) return;   // calentamiento: aún no se decide nada
    if (isValue("tranquilo")) return;                // el mercado no está lo bastante activo
    if (actual > value("ema100") && !store.is("largo")) {
      store.set("largo");
      emitBuy(price);
    }
    if (actual < value("ema100") && store.is("largo")) {
      store.unset("largo");
      emitSell(price);
    }
  }
```

**Por qué:** un cruce en un mercado que apenas se mueve es sobre todo spread y redondeo. Leer la puerta como una condición
(`isValue`, consulta [Una condición: `isValue`](/docs/strategies/qtscript#a-condition-isvalue)) la deja en una sola línea en la ventana de entrada, y el contador de ventanas hace el
trabajo del `clampUpdates(n)` de Java: se ignoran las primeras `warmup` ventanas.

---

## Lo que se queda en Java

Dos patrones del catálogo de Java no tienen versión QTScript, porque QTScript no tiene `update()` y el cuerpo de una ventana trabaja con un solo
instrumento:

- **Estrategias entre instrumentos (de todo el mercado)**: leer los indicadores de otro instrumento necesita la clase completa y `update(Ticker)`.
  Un backtest solo ve el instrumento para el que se preparó, así que una estrategia así es una estrategia en vivo. Lo que tiene QTScript es
  `$globalStore`, el estado compartido por toda la estrategia, que basta para un recuento o una marca entre instrumentos pero no para leer
  sus indicadores.
- **Actividad de instrumentos por OPS** (operaciones por segundo y por instrumento): cuenta cada tick, y una ventana solo se dispara cuando se cierra su
  periodo.

Los dos están en los [patrones de estrategias en Java](/docs/strategies/java/patterns).
