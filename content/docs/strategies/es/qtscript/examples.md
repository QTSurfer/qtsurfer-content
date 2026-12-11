---
title: Ejemplos de QTScript
description: Usa estrategias QTScript completas, una por cada fuente de datos.
order: 10
upstreamRepository: QTSurfer/strategy-skills
upstreamCommit: 2457fa02d12fb4d24f40698c48bff9a12ee9ed22
upstreamPath: skills/qtsurfer-qtscript-strategy/references/examples.md
lastUpdated: '2026-12-10T18:34:35Z'
---

Ficheros `.qtscript` completos: cada uno es la estrategia entera, sin omitir nada. QTScript está en beta;
consulta [la guía de QTScript](/docs/strategies/qtscript) para el lenguaje y la
[guía de estrategias en Java](/docs/strategies/java/strategy_coding) para la API contra la que se escriben los cuerpos entre llaves.

## 1. RSI de reversión (ticker)

La estrategia útil más pequeña: un indicador, una ventana, dos señales.

```qtscript
strategy "RSI reversion"

param rsiBajo  = 30  "Sobrevendido"
param rsiAlto = 70  "Sobrecomprado"

instruments */usdt

setup:
  rsi(14) window m1 {
    if (actual < rsiBajo)  emitBuy(price);
    if (actual > rsiAlto) emitSell(price);
  }
```

## 2. Cruce de EMA con una marca de posición (ticker)

Dos indicadores leídos por nombre, y el store compartido por instrumento usado para emitir en el cruce una sola
vez.

<div data-qts-demo data-sample="ticker-range" data-params="rapida:2..30,lenta:10..80">

```qtscript
strategy "EMA cross"

param rapida = 9  "EMA rápida"
param lenta = 21 "EMA lenta"

instruments */usdt

setup:
  ema(rapida)
  ema(lenta)
  window price s5 {
    double r = value("ema" + rapida);
    double l = value("ema" + lenta);
    if (r > l && !store.is("largo")) {
      store.set("largo");
      emitBuy(price);
    }
    if (r < l && store.is("largo")) {
      store.unset("largo");
      emitSell(price);
    }
  }
```

</div>

`value("name")` lee cualquier indicador registrado; `store` es el mismo store que comparte cada ventana del
instrumento.

## 3. Secciones con nombre y un contador compartido (ticker)

Dos ventanas sobre indicadores y periodos distintos, con los cuerpos escritos en la columna 0 en lugar de en línea.

```qtscript
strategy "Two windows"

param rsiBajo = 30

setup:
  rsi(14) window Sobreventa
  ema(20)
  window ema20 Tendencia

window Sobreventa m1 {
  if (actual < rsiBajo && store.inc("barrasSobreventa") >= 3) {
    emitBuy(price);
  }
}

Tendencia m5 {
  store.setState("tendenciaAlza", actual > prev);
}
```

Los dos cuerpos escriben en un mismo store, así que `Trend` puede dejar un valor que `Oversold` lee en su siguiente cierre.

## 4. Cruzar un nivel con `prev` (ticker)

Una ventana te da como `prev` el valor que tenía el indicador cuando se cerró la ventana anterior, así que un cruce no
necesita nada en el store. Esta entra cuando el RSI vuelve a subir por encima de un nivel, una sola vez, en la ventana en la que
ocurre.

```qtscript
strategy "RSI re-entry"

param nivel = 30 "Nivel que se vuelve a superar"

setup:
  rsi(14) window m1 {
    if (prev < nivel && actual >= nivel) emitBuy(price);
  }
```

La primera vez que se dispara una ventana no hay ventana anterior: `prev` es el valor que tenía el indicador cuando esa
primera ventana se abrió, y un indicador con periodo de calentamiento aún no se ha asentado. Deja pasar los primeros disparos
cuando la regla necesite dos cierres reales.

## 5. Rango real desde el cierre anterior (kline)

En `kline`, una ventana sobre `close` da el cierre de la barra anterior como `prev`, que es lo que necesita el rango real
junto al `high` y el `low` de la propia barra.

```qtscript
strategy "True range" kline

setup:
  window close m1 {
    double rangoReal = Math.max(high - low, Math.max(Math.abs(high - prev), Math.abs(low - prev)));
    emitInfo("rangoReal", rangoReal);
  }
```

## 6. Ruptura del rango de la vela (kline)

En `kline` los campos de la barra están en el ámbito como variables sueltas. El ancho de la barra no está en el fichero: es
la `cadence` con la que preparas los datos (`1m`, `1h`, `1d`, …), así que la misma estrategia corre con cualquiera
de ellas.

<div data-qts-demo data-sample="btcusdt-1h" data-params="rangoMinimo:0.2..3:0.1">

```qtscript
strategy "Range breakout" kline

param rangoMinimo = 0.5 "Rango mínimo, porcentaje"

setup:
  window close m1 {
    double rango = (high - low) / low * 100.0;
    if (rango < rangoMinimo) return;
    if (close > open) emitBuy(close);
    else              emitSell(close);
  }
```

</div>

## 7. Vigilancia de la tasa de funding (funding)

Una estrategia que calcula en lugar de operar: `emitInfo` adjunta campos a una señal informativa.
En funding no hay precio: el valor es `rate`. La plataforma acepta este fichero y puede preparar los
datos de funding, pero por ahora se rechaza un backtest o un barrido sobre datos de funding.

```qtscript
strategy "Funding watch" funding

instruments ~"^[A-Z]+/USDT:USDT$"

Main m5 {
  emitInfo("funding", rate, "instrumento", instrument.symbol());
}
```

La expresión regular limita esto a perpetuos cotizados y liquidados en USDT, que es lo que ve una estrategia
de funding.

## 8. Un inicializador y el filtro nativo de instrumentos

`init` para los setters del motor, y la forma entre llaves de `instruments` cuando un patrón no basta.

```qtscript
strategy "Configured"

param ganancia = 0.5 "Ganancia porcentual mínima"

init {
  setPercentGain(ganancia);
  setMultiEntryEnabled(true);
}

instruments {
  if (instrument.quote().equalsIgnoreCase("usdt")) {
    return !instrument.base().equals("USDC");
  }
  return false;
}

setup:
  ema(12) window m1 {
    if (actual > prev) emitBuy(price);
  }
```

> `init` no puede asignar un `param`: `setPercentGain(gain)` _lee_ uno, y eso está bien. Asignar
> `gain` ahí se sobrescribiría con el valor por defecto declarado; el compilador avisa.

## 9. Indicadores pro: bandas y una nube (kline)

`uses pro.*` trae los setenta y seis indicadores pro. Treinta y seis de ellos leen barras completas y por eso van en una estrategia `kline`
(la última columna de la tabla de [la guía de QTScript](/docs/strategies/qtscript#the-pro-indicators-uses) dice cuáles). Esta usa bandas y una nube: una ventana sobre `superTrend` o `ichimoku` se engancha a la línea
principal, y el cuerpo lee las demás con `value($indicator + "…")`. Ejecutarla necesita el plan Pro o Elite; con otro
plan la respuesta es un `402`.

```qtscript
strategy "Cloud and bands" kline
uses pro.*

setup:
  superTrend(10, 3) window m5 {
    if (close > value($indicator + "Upper")) emitSell(close);
    if (close < value($indicator + "Lower")) emitBuy(close);
  }
  ichimoku() window m5 {
    if (close > value($indicator + "SenkouA") && close > value($indicator + "SenkouB")) emitBuy(close);
  }
  vwap()
  yangZhang(20)
```

## 10. Precio de entrada, stop loss y take profit (kline)

Un número que se guarda entre ventanas es un valor en el store: se escribe con `setState` y se lee con una conversión y un
valor por defecto (consulta [Dentro de un cuerpo](/docs/strategies/qtscript#inside-a-body)). Aquí el precio de entrada es la
posición: `0.0` significa sin posición.

```qtscript
strategy "RSI with stop and target" kline

param rsiBajo  = 30  "Nivel de sobreventa"
param stopPorc = 2.0 "Stop loss, porcentaje bajo la entrada"
param objetivoPorc = 4.0 "Take profit, porcentaje sobre la entrada"

setup:
  rsi(14) window m1 {
    double entrada = (Double) store.getState("entrada", 0.0);
    if (entrada == 0.0) {
      if (actual < rsiBajo) {
        store.setState("entrada", close);
        emitBuy(close);
      }
    } else if (close <= entrada * (1 - stopPorc / 100) || close >= entrada * (1 + objetivoPorc / 100)) {
      store.setState("entrada", 0.0);
      emitSell(close);
    }
  }
```

## 11. Máximo de las últimas N barras (kline)

`max` y `min` son extremos acumulados, no el extremo de las últimas N barras, así que las barras se guardan en el store:
un anillo de claves `bars` para los máximos y otro para los mínimos, y la posición `n` como valor. La barra
que se cierra se compara primero y se escribe después, de modo que se mide contra las N anteriores.

<div data-qts-demo data-sample="kline-range" data-params="barras:5..60">

```qtscript
strategy "Breakout of the last N bars" kline

param barras = 20 "Barras hacia atrás"

setup:
  window close m1 {
    int n = (Integer) store.getState("n", 0);
    if (n >= barras) {
      double maximo = -Double.MAX_VALUE;
      double minimo = Double.MAX_VALUE;
      for (int i = 0; i < barras; i++) {
        maximo = Math.max(maximo, (Double) store.getState("alto" + i, 0.0));
        minimo = Math.min(minimo, (Double) store.getState("bajo" + i, 0.0));
      }
      if (close > maximo && !store.is("largo")) {
        store.set("largo");
        emitBuy(close);
      }
      if (close < minimo && store.is("largo")) {
        store.unset("largo");
        emitSell(close);
      }
    }
    store.setState("alto" + (n % barras), high);
    store.setState("bajo" + (n % barras), low);
    store.setState("n", n + 1);
  }
```

</div>

Un `double[]` o una `List` serían más cortos, y funcionan en el servidor, pero el Laboratorio no traduce
ninguno de los dos: las claves en el store funcionan en ambos.

## 12. Un enfriamiento contado en barras (kline)

Las barras desde la última señal son un valor, no un contador: el cuerpo tiene que leer la cuenta sin moverla,
y un contador solo se lee por lo que devuelve `inc`. Empezar desde `cooldown` deja pasar la primera señal.

```qtscript
strategy "RSI with a cooldown" kline

param rsiBajo   = 30 "Nivel de sobreventa"
param enfriamiento = 15 "Barras de espera tras una señal"

setup:
  rsi(14) window m1 {
    int desde = (Integer) store.getState("desde", enfriamiento) + 1;
    store.setState("desde", desde);
    if (desde > enfriamiento && actual < rsiBajo) {
      emitBuy(close);
      store.setState("desde", 0);
    }
  }
```
