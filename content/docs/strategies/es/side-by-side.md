---
title: Java y QTScript, en paralelo
description: Las mismas dos estrategias escritas en Java y en QTScript, para comparar qué te pide cada lenguaje y ver que la plataforma las ejecuta igual.
order: 1
lastUpdated: '2026-11-28T20:22:41Z'
---

Dos estrategias, cada una escrita dos veces. Las dos versiones de cada una se registran con el mismo `POST /strategy`, y la plataforma las trata igual desde ese momento. Elige un lenguaje en las pestañas: la elección se mantiene en las demás pestañas de la página y en las siguientes páginas que las tengan.

## RSI de reversión

Comprar cuando el RSI de 14 periodos de una ventana de un minuto está por debajo de un nivel, y vender cuando está por encima de otro. Los dos niveles son parámetros, y la estrategia acepta todos los pares cotizados en USDT.

<div data-code-tabs>

```qtscript
strategy "RSI reversion"

param rsiLow  = 30  "Oversold"
param rsiHigh = 70  "Overbought"

instruments */usdt

setup:
  rsi(14) window m1 {
    if (actual < rsiLow)  emitBuy(price);
    if (actual > rsiHigh) emitSell(price);
  }
```

```java
import com.wualabs.qtsurfer.engine.core.instrument.Instrument;
import com.wualabs.qtsurfer.engine.core.state.StateStore;
import com.wualabs.qtsurfer.engine.indicators.helpers.WindowTimeRTIndicator.WindowTime;
import com.wualabs.qtsurfer.engine.indicators.helpers.group.InstrumentGroupRTIndicator;
import com.wualabs.qtsurfer.engine.strategy.AbstractTickerStrategy;
import com.wualabs.qtsurfer.engine.strategy.AbstractWindowListener;
import com.wualabs.qtsurfer.engine.strategy.StrategyProperty;

public class RsiReversion extends AbstractTickerStrategy {

    @StrategyProperty(name = "rsiLow", description = "Oversold", defaultValue = "30")
    private int rsiLow;

    @StrategyProperty(name = "rsiHigh", description = "Overbought", defaultValue = "70")
    private int rsiHigh;

    @Override
    public boolean acceptInstrument(Instrument instrument) {
        return instrument.quote().equalsIgnoreCase("usdt");
    }

    @Override
    protected void setupIndicators(InstrumentGroupRTIndicator indicators) {
        indicators
            .addPrice()
            .rsi(14)
            .window("rsi14", WindowTime.m1, new RsiListener(this, indicators));
    }

    private class RsiListener extends AbstractWindowListener {

        RsiListener(AbstractTickerStrategy s, InstrumentGroupRTIndicator ind) {
            super(s, ind);
        }

        @Override
        public void onChange(StateStore store, double prev, double actual) {
            double price = indicators.getValue("price");
            if (actual < rsiLow)  emitBuy(price);
            if (actual > rsiHigh) emitSell(price);
        }
    }
}
```

</div>

Lo que el fichero QTScript deja fuera es la ceremonia: los imports de paquetes, la clase y su clase base, la anotación de cada parámetro, el filtro de instrumentos como método, y la clase del listener con su constructor. La decisión en sí, dos comparaciones y dos señales, son las mismas dos líneas `if` en las dos; Java solo lee antes el precio.

## Cruce de EMA con una marca de posición

Dos medias móviles leídas por nombre, y una marca en el store que comparten las ventanas del instrumento, de modo que la estrategia compra una sola vez cuando la rápida cruza por encima de la lenta y vende una sola vez cuando vuelve a cruzar.

<div data-code-tabs>

```qtscript
strategy "EMA cross"

param fast = 9  "Fast EMA"
param slow = 21 "Slow EMA"

instruments */usdt

setup:
  ema(fast)
  ema(slow)
  window price s5 {
    double f = value("ema" + fast);
    double s = value("ema" + slow);
    if (f > s && !store.is("long")) {
      store.set("long");
      emitBuy(price);
    }
    if (f < s && store.is("long")) {
      store.unset("long");
      emitSell(price);
    }
  }
```

```java
import com.wualabs.qtsurfer.engine.core.instrument.Instrument;
import com.wualabs.qtsurfer.engine.core.state.StateStore;
import com.wualabs.qtsurfer.engine.indicators.helpers.WindowTimeRTIndicator.WindowTime;
import com.wualabs.qtsurfer.engine.indicators.helpers.group.InstrumentGroupRTIndicator;
import com.wualabs.qtsurfer.engine.strategy.AbstractTickerStrategy;
import com.wualabs.qtsurfer.engine.strategy.AbstractWindowListener;
import com.wualabs.qtsurfer.engine.strategy.StrategyProperty;

public class EmaCross extends AbstractTickerStrategy {

    @StrategyProperty(name = "fast", description = "Fast EMA", defaultValue = "9")
    private int fast;

    @StrategyProperty(name = "slow", description = "Slow EMA", defaultValue = "21")
    private int slow;

    @Override
    public boolean acceptInstrument(Instrument instrument) {
        return instrument.quote().equalsIgnoreCase("usdt");
    }

    @Override
    protected void setupIndicators(InstrumentGroupRTIndicator indicators) {
        indicators
            .addPrice()
            .ema(fast)
            .ema(slow)
            .window("price", WindowTime.s5, new CrossListener(this, indicators));
    }

    private class CrossListener extends AbstractWindowListener {

        CrossListener(AbstractTickerStrategy s, InstrumentGroupRTIndicator ind) {
            super(s, ind);
        }

        @Override
        public void onChange(StateStore store, double prev, double price) {
            double f = indicators.getValue("ema" + fast);
            double s = indicators.getValue("ema" + slow);
            if (f > s && !store.is("long")) {
                store.set("long");
                emitBuy(price);
            }
            if (f < s && store.is("long")) {
                store.unset("long");
                emitSell(price);
            }
        }
    }
}
```

</div>

La marca es la misma llamada en las dos, `store.set("long")`, porque un cuerpo es Java llano también en QTScript. Los nombres de los dos indicadores se construyen con los parámetros: `ema` con el periodo registra `ema9` y `ema21` por defecto, y el cuerpo los lee con `value("ema" + fast)` en QTScript y `indicators.getValue("ema" + fast)` en Java.

## Dónde encaja cada una

QTScript es la ruta más corta cuando una estrategia son unos pocos indicadores y las reglas de sus ventanas. Java es la ruta cuando necesita cada tick, otros instrumentos, un indicador propio o tipos auxiliares. Un fichero QTScript que se queda pequeño es una clase Java sin la ceremonia, así que pasarse nunca es un callejón sin salida. [La página de estrategias](/docs/strategies) tiene el panorama completo, y los [ejemplos de QTScript](/docs/strategies/qtscript/examples) y los [ejemplos de Java](/docs/strategies/java/examples) tienen más estrategias para leer.
