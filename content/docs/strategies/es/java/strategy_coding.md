---
title: Programar estrategias en Java
description: Emite señales de operación e información, configura órdenes y adjunta metadatos de gráfico.
order: 6
upstreamRepository: QTSurfer/qtsurfer-api
upstreamCommit: 5ba18c757205847724d6e68eb2dad3646807f3eb
upstreamPath: docs/strategy_coding.md
lastUpdated: '2026-12-22T11:25:28Z'
---

Una estrategia de QTSurfer consume datos de mercado, actualiza indicadores y estado, y emite señales.
Esta guía cubre la emisión de señales — el punto donde una observación se convierte en una instrucción
de operar o en un dato para inspeccionar más tarde — y [recibir un comando](#receiving-commands) desde
fuera de una ejecución en vivo.

Para la API completa de clases, usa el [Javadoc del motor][engine-javadoc], en particular el
[paquete de señales de estrategia][signal-javadoc]. Para redactar con ayuda de un agente, instala
la skill mantenida [`qtsurfer-java-strategy`][strategy-skill]:

```bash
npx skills add QTSurfer/strategy-skills --skill qtsurfer-java-strategy
```

La skill también cubre cómo elegir una clase base de estrategia, configurar indicadores y gestionar
el estado por instrumento. Una vez listo el fuente, [compílalo y valídalo a través de la
API](/docs/developers/api/strategy).

Los helpers de señal de esta guía no están atados a una clase Java: los cuerpos `{ }` de una
estrategia [QTScript](/docs/strategies/qtscript) (beta) — una forma compacta de escribir una estrategia que deja
fuera la clase, los imports y el listener — llaman a `emitBuy`, `emitSell`, `emitInfo` y
`emitSignal` exactamente como se muestra aquí.

## Señales de ejecución y señales de información

Estas familias de señales tienen efectos distintos:

| Señal | Propósito | ¿Causa una operación? |
|---|---|---|
| `BuySignal` | Expresa una instrucción de compra y su configuración de orden | Sí |
| `SellSignal` | Expresa una instrucción de venta y su configuración de orden | Sí |
| `InfoStrategySignal` | Registra indicadores, diagnósticos o metadatos de visualización | No |

Las tres están en `com.wualabs.qtsurfer.engine.strategy.event.signal`, y una estrategia que nombra una la importa
desde ahí: `import com.wualabs.qtsurfer.engine.strategy.event.signal.InfoStrategySignal;`, igual que `BuySignal`
más abajo. Si solo usas `emitBuy`, `emitSell` y `emitInfo`, que nunca nombran el tipo, no hace falta ningún import.

Una señal de información etiquetada `BUY` sigue siendo solo información. A la inversa,
`emitBuy(price)` emite una señal de compra ejecutable aunque no lleve metadatos de gráfico
adjuntos.

El [ejemplo del README](https://github.com/QTSurfer/qtsurfer-api/blob/848593e88be3b80078c6f98d7cb582f22fd87853/README.md#strategy-example) emite deliberadamente ambas. Publica una
señal de información en cada actualización de ventana para poder inspeccionar la serie de
indicadores, pero solo emite una compra o venta cuando cruzan las medias móviles. `createInfoSignal()` y los helpers `emit` pertenecen
al listener de ventana, así que esto es el `onChange` de un listener que extiende `AbstractWindowListener` (consulta [Helpers de señal](#signal-helpers)):

```java
import com.wualabs.qtsurfer.engine.core.state.StateStore;
import com.wualabs.qtsurfer.engine.strategy.event.signal.InfoStrategySignal;

@Override
public void onChange(StateStore store, double prev, double actual) {
    double price = indicators.getValue("price");
    double fast = indicators.getValue("fast");
    double slow = indicators.getValue("slow");

    InfoStrategySignal signal = createInfoSignal();
    signal.set("fast", fast);
    signal.set("slow", slow);

    boolean wasBullish = store.is("bullish");
    boolean isBullish = fast > slow;

    if (isBullish && !wasBullish) {
        store.set("bullish");
        emitBuy(price);
    } else if (!isBullish && wasBullish) {
        store.unset("bullish");
        emitSell(price);
    }

    emitSignal(signal);
}
```

## Helpers de señal

Dentro de un `AbstractWindowListener`, el listener ya conoce su estrategia y su instrumento:

| Helper | Resultado |
|---|---|
| `emitBuy(price)` | Crea y emite de inmediato una `BuySignal` de mercado |
| `emitSell(price)` | Crea y emite de inmediato una `SellSignal` de mercado |
| `emitBuy(price, sizePercent)` | Como `emitBuy(price)`, con la entrada tomando `sizePercent` de los fondos de la cuenta (consulta [Dimensionado](#sizing)) |
| `emitSell(price, sizePercent)` | Como `emitSell(price)`, cerrando `sizePercent` de la posición abierta en la ejecución de varias largas (consulta [Dimensionado](#sizing)) |
| `createBuySignal(price)` | Crea una señal de compra para personalizarla antes de emitirla |
| `createSellSignal(price)` | Crea una señal de venta para personalizarla antes de emitirla |
| `createInfoSignal()` | Crea una señal de información para rellenarla antes de emitirla |
| `emitInfo(key, values...)` | Crea, rellena y emite de inmediato una señal de información |
| `emitSignal(signal)` | Emite una señal creada o personalizada por el listener |

A nivel de la clase de estrategia, los helpers de operación equivalentes reciben el instrumento de
forma explícita: `emitBuy(instrument, price)`, `emitSell(instrument, price)`,
`createBuySignal(instrument, price)` y `createSellSignal(instrument, price)`. Usa
`createInfoStrategySignal(instrument)` cuando construyas ahí una señal de información.

El `price` que se pasa a los helpers de operación inmediatos es el precio de referencia actual de
la estrategia. La señal es `market` por defecto; cuando una señal cambia a `limit`, ese precio pasa
a ser su precio límite.

## Personalizar señales de compra y venta

Los helpers inmediatos aceptan deliberadamente solo un precio. Para configurar una orden, crea su
señal, fija las opciones necesarias y emítela exactamente una vez:

```java
import com.wualabs.qtsurfer.engine.exchange.trade.OrderFlag;
import com.wualabs.qtsurfer.engine.strategy.event.signal.BuySignal;
import com.wualabs.qtsurfer.engine.strategy.event.signal.MarketHintSignal.OrderKind;

BuySignal buy = createBuySignal(price);
buy.setOrderKind(OrderKind.limit);
buy.setMaxTries(3);
buy.setFlags(OrderFlag.GTC);
buy.set("reason", "ema-cross");
emitSignal(buy);
```

`BuySignal` y `SellSignal` heredan estas opciones de [`MarketHintSignal`][market-hint-javadoc], la
clase base común y referencia autorizada de sus métodos:

| Método | Significado |
|---|---|
| `setOrderKind(OrderKind.market)` | Orden a mercado; es el valor por defecto |
| `setOrderKind(OrderKind.limit)` | Orden límite al `price` de la señal |
| `setMaxTries(n)` | Número máximo de intentos para una compra límite; `n` debe ser positivo |
| `setFlags(flags...)` | Indicadores de orden como `FOK`, `IOC` o `GTC`; el soporte real depende del exchange |
| `setSellPercent(percent)` | Porcentaje de la posición a cerrar; pensado para ejecución multi-entrada, por defecto `100` |
| `setSizePercent(percent)` | Parte de los fondos de la cuenta que bloquea esta entrada, por encima de 0 y hasta 100; en una venta, lo mismo que `setSellPercent` |
| `setStopPrice(price)` | Stop de protección fijo que se arma tras ejecutarse la entrada |
| `setStopLimitPrice(price)` | Precio límite opcional para ese stop fijo; sin él, el stop sale a mercado |
| `setTrailPercent(percent)` | Stop de protección dinámico, expresado como porcentaje desde el extremo de precio favorable en curso |
| `setStopCondition(condition)` | Predicado en vivo que condiciona un stop fijo o dinámico gestionado por el motor |
| `set(key, values...)` | Metadatos arbitrarios de analítica, procedencia o visualización que viajan con la señal |

Trata `stop` y `stopTrailing` como tipos de orden gestionados por el motor. El código de la
estrategia debe expresar el riesgo de protección en la señal de entrada con `setStopPrice` o
`setTrailPercent`, en lugar de emitir una orden de stop independiente.

### Stops de protección

Una entrada en largo puede armar un stop fijo como parte de la misma señal:

```java
BuySignal buy = createBuySignal(price);
buy.setStopPrice(price * 0.95);
emitSignal(buy);
```

Usa también `setStopLimitPrice` cuando la salida de protección deba ser stop-limit en lugar de
stop-market. Un stop dinámico sigue el extremo favorable y se dispara tras el retroceso
porcentual configurado:

```java
BuySignal buy = createBuySignal(price);
buy.setTrailPercent(2.0);
emitSignal(buy);
```

Los mismos campos se aplican de forma simétrica a una entrada en corto. Una condición de stop la
evalúa el motor de forma repetida y puede suprimir el stop hasta que una condición más amplia de la
estrategia lo permita. Es lógica de estrategia en vivo, no datos de señal serializables.

## Dimensionado

Una estrategia dice cuándo y en qué sentido, y puede decir cuánto de la cuenta toma una entrada. `emitBuy(price)` y
`emitSell(price)` llevan un precio y nada más, y entonces el tamaño de cada entrada es un ajuste de la ejecución,
`percentAmountToLock`: la parte de los fondos de la cuenta que bloquea una entrada, en porcentaje, por encima de 0 y hasta
100, y nunca más que el saldo que está libre. Las entradas abiertas en una cuenta bloquean la misma parte cada una: con `10`
en una cuenta de 100, dos entradas abiertas bloquean 10 cada una.

Dentro de un listener de ventana, `emitBuy(price, sizePercent)` es la misma llamada con un tamaño propio para esa entrada, en
porcentaje de los fondos de la cuenta, por encima de 0 y hasta 100 (un valor fuera de ese rango lanza una
`IllegalArgumentException`). Gana a `percentAmountToLock` para esa entrada, y nunca bloquea más que el saldo que está libre:

```java
emitBuy(price, 5);   // esta entrada toma el 5 % de los fondos de la cuenta
```

En el nivel de la clase de la estrategia no hay forma con tamaño: crea la señal con `createBuySignal(instrument, price)`, llama a
`setSizePercent(percent)` sobre ella y emítela con `emitSignal`.

`emitSell(price, sizePercent)` dice cuánto de la posición abierta cierra esa venta, en porcentaje (es `setSellPercent`). Solo importa en la
ejecución de varias largas (`ExecutionMode.LONG_MULTI`), donde las entradas se apilan: cada venta cierra esa parte de lo que sigue abierto, así
que dos ventas de 50 cierran la mitad y luego la mitad del resto, tres cuartos en total. En la ejecución larga por defecto una
venta cierra la posición sea cual sea el tamaño que lleve.

Dónde se da depende de la ejecución: `baseConfig` en un [backtest](/docs/developers/api/backtest_execute) o un
[barrido](/docs/developers/api/backtest_sweep), el bloque `paper` en una [ejecución en vivo en papel](/docs/developers/api/live_paper). Si se omite, un
backtest pone todo el saldo libre en cada entrada y la cuenta en papel de una ejecución en vivo bloquea el 10 %.
Para ver cómo se comporta una estrategia con otro tamaño, vuelve a ejecutarla con otro `percentAmountToLock`; la
clase no cambia.

## Información y metadatos de gráfico

`createInfoSignal()` es azúcar sintáctico local al listener: crea una `InfoStrategySignal` ya
vinculada a la estrategia y el instrumento actuales. Rellénala con `set` y emítela cuando esté
lista:

```java
import com.wualabs.qtsurfer.engine.strategy.event.signal.InfoStrategySignal;

// en el onChange de un listener que extiende AbstractWindowListener,
// con price, fast y slow leídos de los indicadores
InfoStrategySignal signal = createInfoSignal();
signal.set("price", price);
signal.set("fast", fast);
signal.set("slow", slow);
emitSignal(signal);
```

`set` almacena un valor directamente. Una lista par de pares nombre/valor crea un objeto anidado
bajo la clave dada, que es por lo que los marcadores de gráfico usan esta forma:

```java
signal.set("_m",
    "position", "belowBar",
    "shape", "arrowUp",
    "color", "#26a69a",
    "text", "BUY");
```

Las posiciones de marcador que usa la visualización estándar son `aboveBar`, `belowBar` e `inBar`;
las formas portables son `circle`, `arrowUp`, `arrowDown` y `square`. Prefijar una propiedad con
`_` la reserva como metadato de control en lugar de una serie normal representada, tal como hace
`_m` aquí.

Todo lo que haces `set` en una señal es su `data`, y se publica con la señal en una ejecución en vivo: quien
pueda leer la ejecución puede leerlo, así que en una ejecución `public` es público. Una señal cuyo `data` pese
más de 8 KiB (8.192 bytes de su JSON) no se empuja por el canal WebSocket; `GET /live/{runId}/signals` la
devuelve entera de todos modos.

Para un único valor, `emitInfo` es la forma más corta:

```java
emitInfo("zscore", zscore);
```

También acepta pares nombre/valor anidados:

```java
emitInfo("averages", "fast", fast, "slow", slow);
```

`emitInfo` acepta los mismos argumentos en un cuerpo [QTScript](/docs/strategies/qtscript#inside-a-body) — el
[README](https://github.com/QTSurfer/qtsurfer-api/blob/1234ca1a762e589f51b4679af889ca6cba5802cb/README.md#the-same-strategy-in-qtscript)
muestra el ejemplo de media móvil de arriba con sus marcadores de gráfico escritos así.

Usa la forma más larga `createInfoSignal()` cuando un evento necesite varios valores de primer
nivel o metadatos de marcador. Las señales de información son útiles para explicar una decisión,
pero nunca sustituyen al `emitBuy` o `emitSell` correspondiente cuando la estrategia tiene que
operar.

## Listeners de ventana y el valor anterior

Un listener de ventana se dispara una vez cuando cierra su periodo, y `onChange` recibe el valor del indicador en ese
momento, `actual`, y el que tenía cuando cerró la ventana **anterior**, `prev`: el `close[1]` de otras herramientas.
Un cruce, o cualquier otra cosa que compare un cierre con el anterior, no necesita guardar nada en el `StateStore`.

Esto entra cuando el RSI vuelve a subir por encima de 30, una sola vez, en la ventana en la que ocurre:

```java
import com.wualabs.qtsurfer.engine.core.state.StateStore;
import com.wualabs.qtsurfer.engine.indicators.helpers.WindowTimeRTIndicator.WindowTime;
import com.wualabs.qtsurfer.engine.indicators.helpers.group.InstrumentGroupRTIndicator;
import com.wualabs.qtsurfer.engine.strategy.AbstractTickerStrategy;
import com.wualabs.qtsurfer.engine.strategy.AbstractWindowListener;

public class RsiReentry extends AbstractTickerStrategy {

    @Override
    protected void setupIndicators(InstrumentGroupRTIndicator indicators) {
        indicators
            .addPrice()
            .rsi(14)
            .window("rsi14", WindowTime.m1, new Reentry(this, indicators));
    }

    private class Reentry extends AbstractWindowListener {

        public Reentry(AbstractTickerStrategy strategy, InstrumentGroupRTIndicator indicators) {
            super(strategy, indicators);
        }

        @Override
        public void onChange(StateStore store, double prev, double actual) {
            if (prev < 30 && actual >= 30) emitBuy(indicators.getValue("price"));
        }
    }
}
```

En una estrategia kline, una ventana sobre `close` te da el cierre de la barra anterior como `prev`, que es lo que
necesita el rango verdadero junto a los `high` y `low` de la propia barra. Los campos de la barra también son
indicadores, y se registran a partir de un `KlineValueSource`:

```java
import com.wualabs.qtsurfer.engine.core.KlineInterval;
import com.wualabs.qtsurfer.engine.core.state.StateStore;
import com.wualabs.qtsurfer.engine.indicators.core.KlineValueSource;
import com.wualabs.qtsurfer.engine.indicators.helpers.WindowTimeRTIndicator.WindowTime;
import com.wualabs.qtsurfer.engine.indicators.helpers.group.InstrumentGroupRTIndicator;
import com.wualabs.qtsurfer.engine.strategy.AbstractKlineStrategy;
import com.wualabs.qtsurfer.engine.strategy.AbstractWindowListener;

public class TrueRange extends AbstractKlineStrategy {

    @Override
    public KlineInterval getInterval() {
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
prepararon los datos, así que `KlineInterval.s1` sirve para cualquier ejecución; a una estrategia `kline` de
[QTScript](/docs/strategies/qtscript#candles) se le escribe este método.

La primera vez que se dispara una ventana no hay una ventana anterior con la que comparar: `prev` es el valor que
tenía el indicador cuando se abrió esa primera ventana. Una regla que necesite dos cierres reales debe dejar pasar
el primer disparo, y un indicador con periodo de calentamiento, como un RSI o una EMA, tampoco se ha asentado en sus
primeras ventanas. Reserva el `StateStore` para lo que una ventana no te puede dar: una marca, un contador, un valor
de varias ventanas atrás. Un listener que solo necesita el store, `prev` y `actual` puede ser una lambda; uno que
emite una señal extiende `AbstractWindowListener`, como arriba.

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

La misma estrategia en QTScript, sin `isTrue`, está en [Una condición: `isValue`](/docs/strategies/qtscript#a-condition-isvalue).

## El almacén global

`store` es el de un instrumento. El estado de la estrategia entera (un recuento entre todos los instrumentos, una marca que pone un comando)
va en el **almacén global**: `getStateStore()` sin argumento, en la estrategia, lo devuelve. Nunca es `null` ni un `Optional`, a diferencia de
`getStateStore(Instrument)`, que es el de un instrumento. Un listener de ventana que extiende `AbstractWindowListener` llega al mismo almacén
con `getGlobalState()`.

Es un espacio de nombres propio: una clave puesta en uno nunca se ve a través del otro. Es memoria, como cualquier `StateStore`: un reinicio
lo vacía. La plataforma lo enlaza al arrancar la estrategia, así que léelo desde un listener, `update()`, `handle(CommandRequest)`, `onAttach` u
`onDetach`, no desde el constructor.

```java
@Override
public void handle(CommandRequest request) {
    getStateStore().set("flatten");            // the strategy's own store
}

// in a listener that extends AbstractWindowListener
@Override
public void onChange(StateStore store, double prev, double actual) {
    if (getGlobalState().is("flatten")) {
        return;
    }
    store.set("seen");                         // this instrument's store
}
```

[QTScript](/docs/strategies/qtscript#the-global-store-globalstore) escribe el mismo almacén como `$globalStore`.

## Leer indicadores desde update()

Una estrategia que sobrescribe `update()` en lugar de usar ventanas avanza ella misma los indicadores con
`updateIndicators(instrument, source)`. Devuelve el mapa de indicadores del instrumento, un
`InstrumentMapRTIndicator`, no un indicador: escribe `var`, o este tipo, y lee cada indicador de él por su nombre.

```java
import com.wualabs.qtsurfer.engine.core.Ticker;
import com.wualabs.qtsurfer.engine.core.instrument.Instrument;
import com.wualabs.qtsurfer.engine.indicators.helpers.group.InstrumentMapRTIndicator;

@Override
public void update(Ticker ticker) {
    Instrument instrument = ticker.instrument();
    updateInstrument(instrument, ticker.timestamp());
    InstrumentMapRTIndicator indicators = updateIndicators(instrument, ticker);

    if (!indicators.getReadOnlyExisting("emaSlow").isReady()) return;   // espera al calentamiento

    double fast = indicators.getValue("emaFast");
    double slow = indicators.getValue("emaSlow");
    // ...
}
```

`getReadOnlyExisting(name)` devuelve una vista de solo lectura: lee el valor del indicador vivo e ignora
`update(...)`, sin dar error, así que nada en `update()` puede cambiar por accidente el valor de un indicador
compartido, que es lo que quiere una estrategia que solo lee valores. `getExisting(name)` devuelve el indicador vivo:
un `update` o un `reset` sobre él cambia la serie para todos los que la leen, y nada lo avisa. Las dos lanzan una
excepción si no hay ningún indicador con ese nombre. No escribas el tipo del mapa como `RichRTIndicator`, la interfaz
para escribir un indicador propio: el mapa no la implementa, y el compilador responde `incompatible types`. El
`cannot find symbol` para `getExisting` que le sigue es una consecuencia, y la respuesta lo dice debajo.
`RTIndicator` sí compila, porque el mapa lo es, pero oculta `getExisting` y `getReadOnlyExisting`, que solo tiene el
mapa.

`updateIndicators` por sí solo no publica señales: una estrategia que lo llama desde su propio `update()` opera con
normalidad y deja vacías las señales que guarda un backtest. Para conservarlas, llama primero a
`super.update(ticker)`, que ya hace `updateInstrument` y `updateIndicators`, y lee los indicadores con
`getRTIndicator(instrument, name)`. Devuelve el indicador vivo dentro de un `Optional`, no una vista de solo lectura;
`.map(RTIndicator::ro)` da la vista.

## Recibir comandos

El dueño de una ejecución en vivo puede indicarle un comando desde fuera — `POST /live/{runId}/commands`
— mientras sigue corriendo, sin reiniciarla. Para actuar sobre uno, implementa `CommandRequestHandler`:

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

Un comando es siempre una cadena simple, y es transitorio. También puede llevar un objeto `properties`
de tu elección, junto a `command` en el cuerpo de la petición — no `params`, que sigue siendo lo que
fija una ejecución al arrancar y lo que cambia `PUT /live/{runId}/params`. Cada propiedad aterriza como
una entrada de primer nivel en el propio mapa de `CommandRequest`, así que lee una directamente de
`request` por su nombre — `request.get("<clave>")` — ninguna clave está prohibida, ya que el texto del
comando se guarda aparte (`getCommand()` lo lee, sin verse afectado por nada de esto). Un valor conserva
el tipo JSON con el que llegó, así que asignarlo a un campo `String` cuando quien llama envió un número
o un objeto lanza un `ClassCastException` dentro de `handle`; un cuerpo `onCommand` de QTScript lee el
mismo valor con `$command.<clave>` en su lugar, que siempre lo ensancha a un `String` (`null` para una
clave ausente, nunca un fallo de conversión). Un comando, y sus propiedades, no se guardan como parte de
la ejecución: una ejecución reiniciada no los reproduce, y un
comando de antes del reinicio simplemente no le llega.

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

**Ni un campo `@StrategyProperty` ni un `StateStore` escrito desde dentro de `handle` son duraderos.**
Ambos cambian de inmediato, en memoria, igual que cualquier otra asignación, pero ninguno se escribe en
el conjunto de parámetros guardado de la ejecución — una ejecución que se reinicia (o una que arranca
después, y nunca corrió `handle` para ese comando) parte de lo último que fijó `PUT /live/{runId}/params`,
no de lo que asignó un comando. La única escritura duradera es una llamada real a
`PUT /live/{runId}/params`, desde fuera de la ejecución — una estrategia no puede llamar a su propia API
REST desde dentro de `handle`.

Una ejecución cuya estrategia no implementa `CommandRequestHandler` responde todos los comandos con un
`409` — implementar la interfaz es lo que hace que `POST /live/{runId}/commands` haga algo.

Una estrategia QTScript también la implementa, mediante su propia sección `onCommand { }` (consulta
[QTScript](/docs/strategies/qtscript#handling-a-command)) — la plataforma reconoce la clase generada como
`CommandRequestHandler` de la misma forma que reconoce esta.

Consulta [Comandos](/docs/developers/api/live#commands) para la forma de la petición/respuesta y los códigos de error.

## Adjuntar y quitar una fuente

Una ejecución en vivo puede arrancar sin ninguna fuente de datos de mercado, y que su propietario le adjunte una, se la quite
y vuelva a adjuntar ([Adjuntar y quitar una fuente](/docs/developers/api/live#attaching-and-detaching-a-source)). Una estrategia
recibe aviso de cada cosa mediante dos métodos de `Strategy`, vacíos a menos que los sobrescribas:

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
`instrumentList()`; `isWarmingUp()`; `getData(String)` (el texto que llevaba bajo esa clave exacta, mayúsculas incluidas, el aviso que hizo el adjuntado,
`""` cuando no llevaba ninguno), `hasData(String)`, `getDataCount()` y `getDataKey(int)` (las claves, en orden ascendente de sus caracteres, las mayúsculas antes que las minúsculas), todos
vacíos en un adjuntado que no viene de un aviso (consulta [Qué lee la estrategia de un
aviso](/docs/developers/api/signals#what-the-strategy-reads-from-a-notice)); en un backtest o un barrido responden desde el
`attachContext` de la petición, y están vacíos sin él (consulta [Datos del aviso en un backtest o un barrido](#notice-data-in-a-backtest-or-a-sweep));
y `getReason()`, nunca `null`: `""` en un adjuntado y, en un quitado, uno de
`REASON_OWNER`, `REASON_REFUSED`, `REASON_POOL_GONE`, `REASON_CAPACITY`, `REASON_FUNDS` o `REASON_STRATEGY` (como texto: `"OWNER"`, ...). Una
fuente retirada por falta de datos, y una pool `dex` de un par que la ejecución ya lee (`SAME_PAIR` en el adjuntado), llegan como `REASON_REFUSED`.

El `data` es lo que el proveedor de un [canal de señales](/docs/developers/api/signals) puso en el aviso que adjuntó la fuente: valores que
se leen como texto, también un número o un booleano ([cómo se escriben](/docs/developers/api/signals#the-values-of-data)). Una estrategia que lee una puntuación que envía el proveedor, entra solo en las fuentes que pasan
su umbral, dimensiona la entrada según la puntuación y sale por objetivo o por stop:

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
entrega su primera vela, justo antes de ella ([El instrumento de una pool](/docs/developers/api/live#the-instrument-of-a-pool)). Adjuntada con
`resolveInstrument: false`, corre enseguida y el instrumento es un provisional, `<dirección>/<exchange>:<segmento>`; `onDetach` lleva
entonces el par si la pool entregó uno. Empareja los dos métodos por `getId()`, el mismo en los dos.

Los dos métodos corren en el mismo hilo que `update()`, justo antes del primer evento de mercado de la fuente nueva (o,
en un quitado, antes del primer evento que la ejecución ya no lee), así que ven el estado de la estrategia exactamente como
estaba en ese punto y pueden llamar a cualquier cosa que pueda `update()`, un `emitBuy`/`emitSell` incluido. Una señal
emitida mientras `isWarmingUp()` es true se descarta, como cualquier señal sobre tiempo reproducido. Una `RuntimeException`
que lancen se captura y se cuenta, como en `update()`.

Los indicadores de un instrumento nuevo empiezan vacíos: una fuente adjuntada con `warmFrom` reproduce esos segundos del
flujo a la estrategia antes de su primer evento en vivo, como al arrancar, y `isWarmingUp()` te dice que viene. La memoria de
la estrategia (campos, un `StateStore`) dura mientras la ejecución tiene al menos una fuente adjuntada; cuando se quita la
última se libera, y el siguiente adjuntado empieza limpio. Un backtest llama a `onAttach` una vez antes de su primer evento,
con su propia fuente (y el `attachContext` de la petición, si envió uno), y a `onDetach` una vez después del último, también cuando termina antes que sus datos
(cancelado, sin tiempo o fallado).

`onDetach` corre cuando se quita una fuente mientras la ejecución sigue: por ti, o por la plataforma, con el motivo que dice por qué. **No**
corre cuando la ejecución se detiene o falla: una detención no es un punto de los datos de la ejecución, así que nada de lo
que un gancho emitiera entonces podría atarse a los eventos que la ejecución había leído. Para actuar antes de que termine
una ejecución, cerrando sus posiciones abiertas por ejemplo, envíale un comando ([Recibir comandos](#receiving-commands)) y detén la ejecución una vez
aplicado el comando.

### Datos del aviso en un backtest o un barrido

Un backtest no tiene aviso, así que los datos salen de su petición: `attachContext`, un mapa con las reglas del
`data` de un aviso (hasta 32 entradas, claves como `risk.score`; un valor enviado como número o booleano se
[lee como texto](/docs/developers/api/signals#the-values-of-data)). La estrategia lo lee en `onAttach`
con los mismos cuatro métodos que en vivo, `getData`, `hasData`, `getDataCount` y `getDataKey`, y un barrido da el mismo mapa
a cada ejecución de su cuadrícula, en cada desfase y en cada pliegue ([un backtest](/docs/developers/api/backtest_execute#notice-data-in-a-backtest),
[un barrido](/docs/developers/api/backtest_sweep#notice-data-in-a-sweep)). Sin `attachContext` responden `""`, `false` y `0`. Los demás campos del
contexto (`getId()`, `getExchange()`, los instrumentos) son los que les da un backtest, con `attachContext` o sin él.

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

Ejecútala con `"attachContext": {"risk.score": "72"}` y nunca entra; con `"risk.score": "40"`, o sin
`attachContext`, opera. La misma estrategia en QTScript está en [Datos del aviso en un backtest o un
barrido](/docs/strategies/qtscript#notice-data-in-a-backtest-or-a-sweep).

### Una estrategia que deja una fuente

Una estrategia que ha acabado con una fuente pide a la plataforma que la quite ([Una estrategia que deja una
fuente](/docs/developers/api/live#a-strategy-that-leaves-a-source)):

```java
@Override
public void update(Kline kline) {
    super.update(kline);
    if (seenLongEnough(kline)) {
        detach(kline.getInstrument()); // the source that reads this instrument
    }
}
```

`detach(Instrument)` termina la fuente que lee el instrumento; `detach(StrategyContext)`, llamado desde `onAttach` u `onDetach`, termina
el adjuntado que describe el contexto, por su id; en un listener de ventana, `detach()` termina la fuente del instrumento de la ventana. La
petición se aplica antes del siguiente evento y a `onDetach` se le dice `REASON_STRATEGY`. Un backtest, o una ejecución de barrido, deja de leer ahí también y
termina `Completed` con los resultados de lo que leyó ([Backtests](/docs/developers/api/backtest_execute#a-strategy-can-end-its-backtest-early)). Llamado desde
`onDetach`, `detach` está permitido y no hace nada: la fuente ya se está yendo.

`detach` no cierra nada ni cancela nada: la estrategia cierra su posición, y resuelve sus órdenes, antes de irse. Vende primero, haz `detach` después:

```java
Instrument instrument = kline.getInstrument();
emitSignal(new SellSignal(this, instrument, price)); // close what the strategy holds first
detach(instrument);                                  // then leave the source
```

Una estrategia QTScript hace lo mismo con `onAttach { }` y `onDetach { }` - consulta
[QTScript](/docs/strategies/qtscript#attaching-and-detaching-a-source).

## Los indicadores pro

Los [indicadores pro](/docs/strategies/qtscript#the-pro-indicators-uses) vienen con los planes Pro y Elite. En Java son los métodos de `Pro`,
en `com.wualabs.qtsurfer.engine.indicators.pro`: `Pro.on(indicators)` recibe el grupo de indicadores que recibe
`setupIndicators`, y cada llamada registra un indicador pro con los mismos nombres, formas e ids que lista la
[tabla de QTScript](/docs/strategies/qtscript#the-pro-indicators-uses). `Pro.on(indicators).adx(14)` registra `adx14` y, a su lado,
`adx14PlusDI` y `adx14MinusDI`. Una ventana va sobre el principal (`adx14`), y el listener lee los demás por nombre.

Treinta y seis de los setenta y seis leen barras enteras (la [tabla de QTScript](/docs/strategies/qtscript#the-pro-indicators-uses) dice cuáles), así que úsalos en una estrategia kline. Esta compra cuando el
ADX dice que hay tendencia y la línea plus está por encima de la minus, y vende cuando está por debajo:

```java
import com.wualabs.qtsurfer.engine.core.KlineInterval;
import com.wualabs.qtsurfer.engine.core.state.StateStore;
import com.wualabs.qtsurfer.engine.indicators.core.KlineValueSource;
import com.wualabs.qtsurfer.engine.indicators.helpers.WindowTimeRTIndicator.WindowTime;
import com.wualabs.qtsurfer.engine.indicators.helpers.group.InstrumentGroupRTIndicator;
import com.wualabs.qtsurfer.engine.indicators.pro.Pro;
import com.wualabs.qtsurfer.engine.strategy.AbstractKlineStrategy;
import com.wualabs.qtsurfer.engine.strategy.AbstractWindowListener;

public class AdxTrend extends AbstractKlineStrategy {

  @Override
  public KlineInterval getInterval() {
    return KlineInterval.s1;
  }

  @Override
  protected void setupIndicators(InstrumentGroupRTIndicator indicators) {
    indicators.addPrice();
    indicators.add("open", KlineValueSource.Open);
    indicators.add("high", KlineValueSource.High);
    indicators.add("low", KlineValueSource.Low);
    indicators.add("close", KlineValueSource.Close);
    indicators.add("volume", KlineValueSource.Volume);
    Pro.on(indicators).adx(14);
    indicators.window("adx14", WindowTime.m1, new TrendListener(this, indicators));
  }

  private class TrendListener extends AbstractWindowListener {

    TrendListener(AbstractKlineStrategy strategy, InstrumentGroupRTIndicator indicators) {
      super(strategy, indicators);
    }

    @Override
    public void onChange(StateStore store, double prev, double actual) {
      double close = indicators.getValue("close");
      double plus = indicators.getValue("adx14PlusDI");
      double minus = indicators.getValue("adx14MinusDI");
      if (actual > 20 && plus > minus) emitBuy(close);
      if (actual > 20 && plus < minus) emitSell(close);
    }
  }
}
```

En una estrategia `ticker`, un indicador pro no se rechaza. Para los treinta y seis que leen barras enteras, los valores no son
los de la barra y no significan nada, y validar o ejecutar la estrategia devuelve un aviso del motor que lo dice; los otros
cuarenta leen el cierre, así que significan algo ahí y no emiten aviso.

Registrar una estrategia que los usa se acepta en cualquier plan, y la respuesta de `POST /strategy` lleva
`requires: ["indicators.pro"]`. Ejecutarla en un plan que no los incluye se rechaza con `402`, al validarla, al lanzar un
backtest o un barrido con ella y al lanzar una ejecución en vivo con ella. El mensaje nombra la primera llamada que hace la
estrategia y la línea de tu fuente, aquí `strategy uses pro indicators (Pro.adx, line 25); your plan: free`. La comprobación
lee la estrategia compilada, así que cualquier otra mención de una clase del paquete pro cuenta igual, y entonces el mensaje
nombra la clase. El estado, el cuerpo y el `upgradeUrl` son los que describe
[la guía de QTScript](/docs/strategies/qtscript#the-pro-indicators-and-your-plan).

## Ver también

- [QTScript (beta)](/docs/strategies/qtscript) — las mismas estrategias escritas sin la ceremonia.
- [Estrategias](/docs/developers/api/strategy) — compila, valida, lista y recupera una estrategia, en cualquiera de los
  dos lenguajes.

[engine-javadoc]: https://www.qtsurfer.com/docs/developers/java-api
[market-hint-javadoc]: https://www.qtsurfer.com/docs/developers/java-api/reference/latest/com/wualabs/qtsurfer/engine/strategy/event/signal/MarketHintSignal.html
[signal-javadoc]: https://www.qtsurfer.com/docs/developers/java-api/reference/latest/com/wualabs/qtsurfer/engine/strategy/event/signal/package-summary.html
[strategy-skill]: https://github.com/QTSurfer/strategy-skills