---
title: Prueba QTScript en el navegador
description: Tres estrategias QTScript que puedes ejecutar aquí, en tu navegador, sobre series de muestra, y cambiar sus parámetros para ver qué hace cada una.
order: 7.5
lastUpdated: '2026-11-29T23:06:07Z'
---

Las estrategias de esta página se ejecutan en tu navegador. El código de cada bloque lo compila el compilador de QTScript
del [Laboratorio](laboratory) y lo ejecuta el motor TypeScript sobre una serie de muestra, las mismas series que dibujan las
[páginas de indicadores](/docs/indicators). Mueve un parámetro o elige otra serie y se vuelve a ejecutar: el gráfico muestra
los indicadores de la propia estrategia y las señales sobre las que actuó, y debajo están las cifras de la ejecución.

No hace falta cuenta ni se hace ninguna petición a la plataforma. Las cifras son las de esta ejecución, sobre estas barras: un
backtest en la plataforma ejecuta el motor Java sobre los datos de mercado que preparas, y puede dar otros números.

## Rebote en las Bollinger

Compra cuando el cierre cae por debajo de la banda inferior y vende cuando vuelve por encima de la central. El periodo de las
bandas es un parámetro; el cuerpo está sobre las propias bandas, así que `$indicator` es su nombre y
`value($indicator + "Lower")` lee la banda inferior sea cual sea el periodo.

<div data-qts-demo data-sample="kline-range" data-params="periodo:5..60">

```qtscript
strategy "Bollinger bounce" kline

param periodo = 20 "Periodo de las Bollinger"

setup:
  bollinger(periodo, 2) window m1 {
    if (close < value($indicator + "Lower") && !store.is("largo")) {
      store.set("largo");
      emitBuy(close);
    }
    if (close > value($indicator) && store.is("largo")) {
      store.unset("largo");
      emitSell(close);
    }
  }
```

</div>

## Cruce de EMA

Está en largo mientras la EMA rápida está por encima de la lenta. Los dos periodos son parámetros, y los nombres de los dos
indicadores los siguen (`"ema" + rapida`), así que una ejecución con otros periodos lee las líneas correctas.

<div data-qts-demo data-sample="btcusdt-1d" data-params="rapida:2..30,lenta:10..80">

```qtscript
strategy "EMA cross" kline

param rapida = 9  "EMA rápida"
param lenta  = 21 "EMA lenta"

setup:
  ema(rapida)
  ema(lenta)
  window close m1 {
    double r = value("ema" + rapida);
    double l = value("ema" + lenta);
    if (r > l && !store.is("largo")) {
      store.set("largo");
      emitBuy(close);
    }
    if (r < l && store.is("largo")) {
      store.unset("largo");
      emitSell(close);
    }
  }
```

</div>

## El RSI que vuelve de un extremo

Compra cuando el RSI vuelve por encima de `rsiBajo` después de estar por debajo, y vende cuando vuelve por debajo de
`rsiAlto` después de estar por encima. Una ventana da `prev` y `actual`, así que el cruce es una comparación de los dos; la
marca `"largo"` evita que compre dos veces.

`rsi(14, false)` es el RSI con el suavizado de Wilder, que se mueve en cada barra, lo mismo que un `rsi(14)` sin más en la
plataforma. El `false` se escribe porque los motores anteriores a `1.0.0-alpha.44` usan por defecto medias simples por
bloques de 14 actualizaciones, cuyo valor se mantiene durante un bloque y avanza a saltos.

<div data-qts-demo data-sample="btcusdt-1h" data-params="rsiBajo:10..45,rsiAlto:55..90" data-levels="rsiBajo,rsiAlto">

```qtscript
strategy "RSI re-entry" kline

param rsiBajo = 30  "Sobrevendido"
param rsiAlto = 70  "Sobrecomprado"

setup:
  rsi(14, false) window m1 {
    if (prev < rsiBajo && actual >= rsiBajo && !store.is("largo")) {
      store.set("largo");
      emitBuy(close);
    }
    if (prev > rsiAlto && actual <= rsiAlto && store.is("largo")) {
      store.unset("largo");
      emitSell(close);
    }
  }
```

</div>

## Para seguir

- [QTScript](/docs/strategies/qtscript): el lenguaje, las partes de un fichero, las ventanas y los parámetros.
- [Ejemplos de QTScript](examples) y [patrones](patterns): más estrategias de las que partir.
- [QTScript en el Laboratorio](laboratory): escribe la tuya y ejecútala sobre tus datos.
