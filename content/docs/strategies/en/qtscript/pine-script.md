---
title: QTScript for Pine Script users
description: How QTScript compares with Pine Script v6, how to port a strategy from one to the other, and what changes the result when you do.
order: 7.6
---

QTScript organises a strategy around **windows on indicators**; Pine Script organises it around **the bars of a chart**.
Most of what follows comes from that difference: when a condition is evaluated, which data it sees, and at what price an
order is filled. If you write Pine Script for TradingView, this page shows where each familiar piece lives in QTScript,
and what to check so that a ported strategy does what the original did.

What it says about Pine Script comes from TradingView's own documentation, checked in December 2026, and links to it.
Plan figures on TradingView's side change over time: follow the links for the current ones.

## Side by side

| | QTScript | Pine Script v6 |
|---|---|---|
| **The file** | Sections (`strategy`, `param`, `setup:`, windows) around bodies in braces, and each body is plain Java. The file compiles to a Java class. See [The parts of a file](/docs/strategies/qtscript#the-parts-of-a-file) | A language of its own built on series. A script declares itself with `indicator()` or `strategy()`. See [Declaration statements](https://www.tradingview.com/pine-script-docs/language/declaration-statements/) |
| **When the logic runs** | Each window runs when its period closes: `s1` to `m5`, or any whole number of seconds, and several periods in one file. `actual` and `prev` are the indicator's value now and when the previous window closed. See [Windows](/docs/strategies/qtscript#windows) | A strategy runs once per bar, when the bar closes, unless it asks to recalculate on every realtime update. `close[1]` is the previous bar's close. See [Execution model](https://www.tradingview.com/pine-script-docs/language/execution-model/) |
| **Data** | Tick-by-tick tickers or candles, from the platform's market data or your own datasets, centralized exchanges and DEX pools. One run can trade several instruments at once | The chart's symbol and timeframe, plus other symbols and timeframes through `request.security()`. The strategy trades the chart's symbol. See [Other timeframes and data](https://www.tradingview.com/pine-script-docs/concepts/other-timeframes-and-data/) |
| **Orders** | `emitBuy()` and `emitSell()` send a market order. A signal you build yourself can be a limit order, carry a fixed, stop-limit or trailing protective stop, and order flags. See [Orders beyond market](#orders-beyond-market) | `strategy.entry()`, `strategy.exit()`, `strategy.order()` and `strategy.close()`, with market, limit, stop and stop-limit orders. See [Strategies](https://www.tradingview.com/pine-script-docs/concepts/strategies/) |
| **How orders fill** | At the signal price by default, or through an [execution emulator](/docs/developers/api/backtest_sweep#execution-emulator) that prices a DEX pool, its fees and the move an order of that size causes, the same in a backtest, a sweep and paper trading | A broker emulator that fills an order at the next price it can, the open of the next bar by default, and assumes a path inside each bar. See [Strategies](https://www.tradingview.com/pine-script-docs/concepts/strategies/) |
| **Backtest and optimisation** | Backtests over the data you prepare, [parameter sweeps](/docs/developers/api/backtest_sweep) (grid, random or Latin hypercube) and walk-forward validation out of sample, by API, SDK or [MCP](/docs/developers/mcp-server) | The Strategy Tester on the chart, with metrics and a list of trades. You change the inputs in the interface and it recalculates |
| **Live** | A [live run](/docs/developers/api/live) pushes its signals over a WebSocket, takes parameter changes and commands while it runs, and can trade them on a [paper account](/docs/developers/api/live_paper) | Alerts on a script's conditions or on simulated fills, which can call an external system through a webhook. See [Alerts](https://www.tradingview.com/pine-script-docs/concepts/alerts/) |
| **Where it runs** | On the platform, through the API, the SDKs or MCP. A QTScript file is one step from a full Java strategy | On TradingView |

## The same strategy in both

An EMA cross, long only. In Pine Script:

```pine
//@version=6
strategy("EMA cross", overlay = true)

fast = input.int(9, "Fast EMA")
slow = input.int(21, "Slow EMA")

f = ta.ema(close, fast)
s = ta.ema(close, slow)

if ta.crossover(f, s)
    strategy.entry("long", strategy.long)
if ta.crossunder(f, s)
    strategy.close("long")
```

In QTScript, running here in your browser on a sample series (move the periods and it runs again):

<div data-qts-demo data-sample="btcusdt-1d" data-params="fast:2..30,slow:10..80">

```qtscript
strategy "EMA cross" kline

param fast = 9  "Fast EMA"
param slow = 21 "Slow EMA"

setup:
  ema(fast)
  ema(slow)
  window close m1 {
    double f = value("ema" + fast);
    double s = value("ema" + slow);
    if (f > s && !store.is("long")) {
      store.set("long");
      emitBuy(close);
    }
    if (f < s && store.is("long")) {
      store.unset("long");
      emitSell(close);
    }
  }
```

</div>

What moved where: the indicators are declared once under `setup:` instead of computed on every bar; the logic sits in a
window instead of the top level of the script; and the position is a mark in `store` that the strategy keeps itself,
where Pine Script tracks it for you.

## Equivalences

| Pine Script v6 | QTScript |
|---|---|
| `input.int(9, "Fast EMA")` | `param fast = 9 "Fast EMA"` |
| `ta.ema(close, 9)` | `ema(9)` under `setup:`, read as `value("ema9")` |
| `ta.sma(close, 20)` | `sma("sma20", 20, false)`, see [What changes the result](#what-changes-the-result-when-you-port) |
| `ta.rsi(close, 14)` | `rsi(14, false)` |
| `close`, `close[1]` of the indicator a window is on | `actual`, `prev` |
| `ta.crossover(a, b)` | `prev < b && actual >= b` in a window on `a` |
| `strategy.entry("long", strategy.long)` | `emitBuy(close)` |
| `strategy.close("long")` | `emitSell(close)` |
| `strategy.entry(..., limit = price)` | a built signal with `OrderKind.limit`, see [below](#orders-beyond-market) |
| `strategy.exit(..., stop = price)` | `setStopPrice(price)` on the entry signal |
| `strategy.exit(..., trail_points = ..., trail_offset = ...)` | `setTrailPercent(percent)` on the entry signal |
| `default_qty_type = strategy.percent_of_equity` | `percentAmountToLock` of the run, or `emitBuy(price, sizePercent)`, see [Sizing](/docs/strategies/qtscript#sizing) |
| `var` | a key in `store` (one instrument) or [`$globalStore`](/docs/strategies/qtscript#the-global-store-globalstore) (the whole strategy) |
| `request.security()` | none in QTScript: another instrument's indicators need a [Java strategy](/docs/strategies/java/strategy_coding) |
| `calc_on_every_tick = true` | none in QTScript: logic on every tick needs a Java strategy |

## Orders beyond market

`emitBuy()` and `emitSell()` are a shorthand for the common case: a market order at the price you pass. A body is Java,
so it can also build the signal, configure it, and emit it once. This one enters with a limit order half a percent under
the close and arms a protective stop 3% under it:

```qtscript
strategy "Limit entry" kline

setup:
  ema(9) window m1 {
    if (close > actual && !store.is("long")) {
      store.set("long");
      BuySignal buy = createBuySignal(close * 0.995);
      buy.setOrderKind(OrderKind.limit);
      buy.setStopPrice(close * 0.97);
      emitSignal(buy);
    }
  }
```

The guide covers this in [Configuring an order before emitting it](/docs/strategies/qtscript#configuring-an-order-before-emitting-it). The options a signal takes (limit orders, fixed, stop-limit and trailing stops, flags such as `GTC` or `IOC`, partial
sells) are listed in [Customizing buy and sell signals](/docs/strategies/java/strategy_coding#customizing-buy-and-sell-signals).
An order that rests, such as a limit or a stop, is filled against the data that follows it, in a backtest as in a sweep.

## Speed and timing

There is no single number to compare: the two run in different places, on different data, under different limits.
What can be compared is when each one reacts, what it sees, and what bounds a test.

| | QTScript | Pine Script v6 |
|---|---|---|
| **When the strategy reacts** | When a window closes: every second at the shortest (`s1`), or at the period you choose. A Java strategy can react to every tick | When a bar closes, by default. With `calc_on_every_tick` it recalculates on every realtime update, which history does not have |
| **What a backtest reads** | Every tick of a ticker dataset, or every candle of a candle dataset | The bars of the chart: open, high, low and close, with an assumed path inside each bar. Lower-timeframe bars through the bar magnifier on Premium and Ultimate plans |
| **How much history** | The range you prepare, up to your plan's limit on the length of a range ([plans](/docs/developers/api/account#getting-your-tier-and-limits)) | The chart's bars: from 5,000 to 40,000 depending on the plan, and up to 2 million with Deep Backtesting on Premium and Ultimate. See [Limitations](https://www.tradingview.com/pine-script-docs/writing/limitations/) |
| **How long a test may take** | A backtest runs as a job; each result reports `iops`, the data points it processed per second | A time limit for the calculation, set by the plan, 500 ms for any loop on one bar, and at most 9,000 orders (1,000,000 with Deep Backtesting). See [Limitations](https://www.tradingview.com/pine-script-docs/writing/limitations/) |
| **Many parameter values** | A sweep runs the combinations in parallel and ranks them, and walk-forward checks the winners out of sample | One set of inputs per calculation: change them and it recalculates |
| **Getting the signal out** | Pushed over the run's WebSocket as it happens, and executed on its paper account. A run's `stats` report how many updates per second it is taking (`opsPerSecond`) | An alert sends a webhook: the receiving server must answer within three seconds, alerts stop if more than 15 fire in three minutes, and delivery can fail. See [Webhook alerts](https://www.tradingview.com/support/solutions/43000529348-how-to-configure-webhook-alerts/) and [Alerts FAQ](https://www.tradingview.com/pine-script-docs/faq/alerts/) |

## What changes the result when you port

The rule can be the same and the numbers still differ. Check these three before comparing a backtest on each side:

1. **How the indicator is computed.** In QTScript, `sma(n)` and `rsi(n)` without more are built on blocks of `n` updates,
   so their value holds for a block and moves in steps. `rsi(14, false)` is the RSI with Wilder's smoothing, the method
   `ta.rsi` uses, and `sma("sma20", 20, false)` slides like `ta.sma`. See [the RSI demo](demo#rsi-coming-back-from-an-extreme).
2. **When the signal is emitted.** A window that closes every minute on one-minute candles reads one value per candle,
   as Pine Script does at the bar's close. A window on a shorter or longer period than the data reads more or fewer.
3. **At what price the order fills.** Pine Script fills at the next price it can, by default the open of the next bar.
   QTScript fills at the signal price unless the run names an [execution emulator](/docs/developers/api/backtest_sweep#execution-emulator);
   with `amm` on a pool the order pays the pool's fee and moves the price by its own size.

## Choosing

Pine Script fits when you want to build and look at an indicator or a strategy on a chart. QTScript fits when you want
to test on tick data, sweep parameters and validate out of sample, run the strategy live on several instruments, or
measure it on a DEX pool with the cost an order really has there.

## Going further

- [QTScript](/docs/strategies/qtscript): the language in one page.
- [Try QTScript in the browser](demo): more strategies to run and change here.
- [QTScript examples](examples) and [patterns](patterns): strategies to start from.
- [Java strategies](/docs/strategies/java/strategy_coding): when a strategy needs every tick, another instrument or its own classes.
