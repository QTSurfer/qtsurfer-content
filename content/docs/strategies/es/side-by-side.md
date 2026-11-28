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

param rsiBajo  = 30  "Sobrevendido"
param rsiAlto = 70  "Sobrecomprado"

instruments */usdt

setup:
  rsi(14) window m1 {
    if (actual < rsiBajo)  emitBuy(price);
    if (actual > rsiAlto) emitSell(price);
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

    @StrategyProperty(name = "rsiBajo", description = "Sobrevendido", defaultValue = "30")
    private int rsiBajo;

    @StrategyProperty(name = "rsiAlto", description = "Sobrecomprado", defaultValue = "70")
    private int rsiAlto;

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
            double precio = indicators.getValue("price");
            if (actual < rsiBajo)  emitBuy(precio);
            if (actual > rsiAlto) emitSell(precio);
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

```java
import com.wualabs.qtsurfer.engine.core.instrument.Instrument;
import com.wualabs.qtsurfer.engine.core.state.StateStore;
import com.wualabs.qtsurfer.engine.indicators.helpers.WindowTimeRTIndicator.WindowTime;
import com.wualabs.qtsurfer.engine.indicators.helpers.group.InstrumentGroupRTIndicator;
import com.wualabs.qtsurfer.engine.strategy.AbstractTickerStrategy;
import com.wualabs.qtsurfer.engine.strategy.AbstractWindowListener;
import com.wualabs.qtsurfer.engine.strategy.StrategyProperty;

public class EmaCross extends AbstractTickerStrategy {

    @StrategyProperty(name = "rapida", description = "EMA rápida", defaultValue = "9")
    private int rapida;

    @StrategyProperty(name = "lenta", description = "EMA lenta", defaultValue = "21")
    private int lenta;

    @Override
    public boolean acceptInstrument(Instrument instrument) {
        return instrument.quote().equalsIgnoreCase("usdt");
    }

    @Override
    protected void setupIndicators(InstrumentGroupRTIndicator indicators) {
        indicators
            .addPrice()
            .ema(rapida)
            .ema(lenta)
            .window("price", WindowTime.s5, new CrossListener(this, indicators));
    }

    private class CrossListener extends AbstractWindowListener {

        CrossListener(AbstractTickerStrategy s, InstrumentGroupRTIndicator ind) {
            super(s, ind);
        }

        @Override
        public void onChange(StateStore store, double prev, double precio) {
            double r = indicators.getValue("ema" + rapida);
            double l = indicators.getValue("ema" + lenta);
            if (r > l && !store.is("largo")) {
                store.set("largo");
                emitBuy(precio);
            }
            if (r < l && store.is("largo")) {
                store.unset("largo");
                emitSell(precio);
            }
        }
    }
}
```

</div>

La marca es la misma llamada en las dos, `store.set("long")`, porque un cuerpo es Java llano también en QTScript. Los nombres de los dos indicadores se construyen con los parámetros: `ema` con el periodo registra `ema9` y `ema21` por defecto, y el cuerpo los lee con `value("ema" + fast)` en QTScript y `indicators.getValue("ema" + fast)` en Java.

## Dónde encaja cada una

QTScript es la ruta más corta cuando una estrategia son unos pocos indicadores y las reglas de sus ventanas. Java es la ruta cuando necesita cada tick, otros instrumentos, un indicador propio o tipos auxiliares. Un fichero QTScript que se queda pequeño es una clase Java sin la ceremonia, así que pasarse nunca es un callejón sin salida. [La página de estrategias](/docs/strategies) tiene el panorama completo, y los [ejemplos de QTScript](/docs/strategies/qtscript/examples) y los [ejemplos de Java](/docs/strategies/java/examples) tienen más estrategias para leer.
