---
title: Paper trading en ejecuciones en vivo
description: Ejecuta en simulación las señales de una ejecución en vivo — configúralo, y lee sus cuentas, su curva de equity y sus KPIs.
order: 5.46
upstreamRepository: QTSurfer/qtsurfer-api
upstreamCommit: a621fd7e89098259fae199b1071fc33163f5156f
upstreamPath: docs/live_paper.md
lastUpdated: '2026-12-30T12:55:53Z'
---

Arranca una [ejecución en vivo](live) con un bloque `paper` y sus hints se ejecutan en simulación
desde el primer tick, exactamente como los ejecutaría un backtest: las órdenes se llenan, las
posiciones se abren y se cierran, y la ejecución acumula equity y los mismos KPIs que reporta un
backtest. No se envía nada a un exchange. Sin el bloque, la ejecución no tiene paper trading.

| Método | Ruta | Propósito |
|---|---|---|
| `POST` | `/strategy/{strategyId}/live` | Arrancar una ejecución — con un bloque `paper` para hacerle paper trading |
| `GET` | `/live/{runId}/paper` | Cada cuenta paper: equity, posiciones abiertas, KPIs |
| `GET` | `/live/{runId}/paper/equity` | La curva de equity de una cuenta, con la forma de cualquier [curva de equity](equity_curves) |
| `GET` | `/live/{runId}/signals?type=paper` | Elementos paper intercalados en las señales de la ejecución (solo con `output: mix`) |

Ambas rutas paper siguen la misma regla de acceso que las señales de una ejecución: su dueño, o
cualquiera si la ejecución es `public`. Una ejecución arrancada sin bloque `paper` responde `404` en
las dos.

## Arrancar una ejecución con paper trading

```
POST /v1/strategy/6bsh31ikwkuivhtgcoa6s4/live
{
  "sources": [{"venueType": "cex", "exchange": "binance", "segment": "spot", "type": "ticker",
               "instruments": ["BTC/USDT", "ETH/USDT"]}],
  "paper": {"initialFunding": 1000, "feeRate": 0.001, "entryPct": 20}
}

201
{
  "strategyId": "6bsh31ikwkuivhtgcoa6s4",
  "runId": "6TzAPiPpsOWwBLdLBZCxwH",
  "stage": "SANDBOX",
  "state": "STARTING",
  …
  "paper": {"initialFunding": 1000.0, "buyFeeRate": 0.001, "sellFeeRate": 0.001, "feeLeg": "RECEIVED",
            "entryPct": 20.0, "output": "separate"}
}
```

El bloque acepta los campos del `baseConfig` de un backtest y quiere decir lo mismo con ellos, así que la economía de un backtest
pasa a una ejecución en vivo en un solo objeto, `emulator` incluido ([abajo](#execution-emulator)), más `output` y `accounts`, que
solo tiene una ejecución en vivo. Tres valores por defecto y límites son propios de una ejecución con paper trading, y se dicen donde se
describe cada campo: la cota superior de `initialFunding`, el valor por defecto de `entryPct` y lo que hace un `emulator`
omitido:

| campo | por defecto | significado |
|---|---|---|
| `initialFunding` | `100` | Capital inicial de cada cuenta, en la moneda de cotización de esa cuenta: un número, o [un importe por moneda](#funds-by-currency). Como máximo 1.000.000.000, una cota que el `baseConfig.initialFunding` de un backtest no tiene. Con `accounts: instrument` es el capital de CADA cuenta de instrumento, nunca el total de la ejecución. |
| `feeRate` | `0.001` | Comisión de ambos lados (0.001 = 0,1 %). |
| `buyFeeRate` / `sellFeeRate` | `feeRate` | Comisiones por lado; sustituyen a `feeRate`. |
| `feeLeg` | `RECEIVED` | En qué activo se cobran las comisiones: `RECEIVED`, `QUOTE` o `BASE`. |
| `entryPct` | `10` con `accounts: currency`; `100` con `accounts: instrument` | Parte de los fondos de la cuenta que bloquea cada entrada, en porcentaje (0–100], nunca más que el saldo que está libre. Omitido, se aplica el tamaño propio de la estrategia cuando lo fija, y si no el valor por defecto del modo de cuenta: una cuenta compartida reserva la mayor parte de sus fondos para los demás pares, una cuenta por instrumento bloquea todo lo libre, como hace un backtest (consulta [Dimensionado](#starting-a-run-with-paper-trading) y [Una cuenta por instrumento](#one-account-per-instrument)). |
| `output` | `separate` | `separate`, o `mix` para escribir además los elementos paper en las señales de la ejecución (ver [abajo](#output-separate-or-mix)). |
| `accounts` | `currency` | `currency`: una cuenta compartida por moneda de cotización. `instrument`: una cuenta aislada por instrumento, cada una con su propio `initialFunding` (ver [Una cuenta por instrumento](#one-account-per-instrument)). |
| `emulator` | ninguno | Cómo ejecutan sus órdenes las cuentas: `{kind, params}`, el mismo objeto que el [`baseConfig.emulator`](backtest_sweep#execution-emulator) de un barrido. Omitido: la curva de una pool para una ejecución sobre pools de Solana, la ejecución por defecto en otro caso (ver [abajo](#execution-emulator)), mientras que un backtest sin ninguno tiene siempre la ejecución por defecto. |

El `GET /strategy/{strategyId}/live` de la propia ejecución devuelve el bloque tal como se aceptó:
`feeRate` resuelto en `buyFeeRate`/`sellFeeRate`, los valores por defecto rellenados y `feeLeg` en
mayúsculas.

### Emulador de ejecución

La ejecución por defecto llena una orden de una cuenta paper al precio de la señal y cobra las
comisiones de arriba, sea cual sea su tamaño: correcto para un par líquido de un exchange, demasiado
amable para una pool DEX, donde el tamaño de una orden mueve el precio que obtiene. Por eso:

- El emulador es opcional. Sin él decide la plataforma, **al abrirse cada cuenta**, según lo que
  lee la ejecución en ese momento. Una ejecución que lee **tokens de Solana** por el feed de pump.fun
  opera sobre la bonding curve de pump.fun, y sigue como pool de PumpSwap si la curva se completa, con
  cada orden ejecutada al momento: lo mismo que `{"kind": "amm", "params": {"pool": "pumpCurve",
  "graduation": "continue", "landing": "immediate"}}`. Allí un viaje de ida y vuelta cuesta varios
  puntos porcentuales, y una fracción de punto con la ejecución por defecto: la comisión de la pool es
  del 1,25 % por lado, y el tamaño de la orden mueve el precio.
- Todo lo demás mantiene la ejecución por defecto: una ejecución en un exchange, y un bloque que fija
  comisiones propias (`feeRate` distinto del predeterminado, `buyFeeRate`, `sellFeeRate`,
  `feeLeg: BASE`). Una ejecución arrancada sin fuente decide cuando se le engancha la primera.
- `{"kind": "auto"}` equivale a omitirlo, y sus `params` son los de la pool:
  `{"kind": "auto", "params": {"maxSlippagePct": 2}}` es la curva con ese límite en una ejecución
  sobre pools y la ejecución por defecto en un exchange. `protocol` nombra la pool (`pumpCurve`, el
  predeterminado, o `pumpSwap`).
- `{"kind": "classic"}` pide la ejecución por defecto en una pool.
- Un adjuntado puede nombrar el emulador de sus propios instrumentos, en una ejecución arrancada con
  `paper.accounts: instrument`: `POST /live/{runId}/attachments` acepta `emulator`, que prevalece
  sobre el de la ejecución para los instrumentos de esa fuente. Consulta
  [Adjuntar y quitar una fuente](live#attaching-and-detaching-a-source).
- Cualquier otro que nombres es el que se ejecuta, lea lo que lea la ejecución. Nombra el emulador y
  su configuración cuando necesites tener la certeza: la elección que se hace sin él puede cambiar.
- Con `emulator` las cuentas ejecutan sus órdenes como él indica, el mismo que puede aceptar un
  barrido, así que una estrategia se puede medir en un backtest y ejecutar en paper en las mismas
  condiciones:

```json
"paper": {"initialFunding": 1, "emulator": {"kind": "amm", "params": {"pool": "pumpCurve", "graduation": "continue"}}}
```

- Cada cuenta de la ejecución opera sobre su propia instancia del emulador, fijada al arrancar la
  ejecución.
- Un emulador que pone precio a una pool (`amm`, o `auto` con `venue: dex`) cobra sus comisiones en el
  activo de cotización y trae las suyas. Deja fuera `feeRate`, `buyFeeRate`, `sellFeeRate` y `feeLeg`:
  `feeRate` en su valor por defecto y `feeLeg` como `RECEIVED` o `QUOTE` se aceptan y no tienen efecto, y cualquier `buyFeeRate` o
  `sellFeeRate`, cualquier otro `feeRate` y `feeLeg: BASE` son `400`. Los importes están en el activo de cotización de la pool, así que `initialFunding` es una
  cantidad de él.
- `GET /strategy/{strategyId}/live` devuelve el bloque tal como lo enviaste, salvo que un emulador que
  nombraste se devuelve con todos los valores por defecto rellenados (`auto` con un `venue`, como el
  tipo que eligió) y `feeLeg` como `QUOTE` para una pool.
- El parámetro `landing` de `amm` dice cuándo se ejecuta una orden: `nextClose`, el predeterminado cuando nombras el emulador y
  omites `landing`, al cierre de la barra siguiente, así que una ejecución aparece una barra después de la señal. Es también el
  predeterminado de un barrido y de `/execute`, de modo que el mismo objeto `emulator` opera igual en los tres. La elección hecha
  **sin** emulador es otra, `immediate`, al momento: para comparar una ejecución paper con un backtest, nombra el emulador en los
  dos. La ejecución conserva el valor con el que arrancó, y `GET /strategy/{strategyId}/live` lo muestra. Los demás valores están
  en [Emulador de ejecución](backtest_sweep#execution-emulator). Una orden que espera se pierde si
  la estrategia hace `detach` antes de que se ejecute, o si los datos se acaban antes. Una orden que la
  pool rechaza (su precio supera `maxSlippagePct`, o la curva se ha graduado) no se notifica: no hay
  ejecución ni operación para ella.
- Un tipo o parámetro desconocido, o un valor fuera de rango, es `400` nombrándolo, antes de que
  arranque la ejecución.

**Dimensionado.** Sin `entryPct`, cada entrada bloquea el 10 % de los fondos de la
cuenta, salvo que la estrategia fije el suyo (`emitBuy(price, sizePercent)`, consulta [Dimensionado](/docs/strategies/qtscript#sizing)).
Un backtest usa por defecto todo el saldo, pero una ejecución en vivo opera varios pares a la vez, y usar todo el saldo dejaría
que el primero se quedara con toda la cuenta. Con `20`, como arriba, la primera entrada bloquea 200 de los 1000, y una segunda
entrada abierta mientras la primera sigue abierta bloquea también 200: cada entrada toma esa parte de los fondos, y nunca más
que el saldo que está libre.

`paper.entryPct` gana a un `lockPcnt` dado en los `params` de la estrategia. En un backtest y en un barrido es al
revés: ahí el `lockPcnt` gana a `baseConfig.entryPct`.

### Qué se rechaza

Todo lo inválido es un `400`, nunca se ajusta en silencio:

```json
{"code": 400, "message": "paper.slippage is not a known field (known: [initialFunding, feeRate, buyFeeRate, sellFeeRate, feeLeg, entryPct, output, accounts, emulator])"}
{"code": 400, "message": "paper.initialFunding must be > 0"}
{"code": 400, "message": "paper.output must be one of [separate, mix]"}
{"code": 400, "message": "paper.accounts must be one of [currency, instrument]"}
{"code": 400, "message": "paper.accounts = instrument needs the instruments named, not a wildcard ('*'): it opens one account for each"}
```

**Estrategias que escuchan su propia ejecución.** Una estrategia que sobrescribe
`getExecutionCallback()` reacciona a sus fills y se detiene, y el paper trading es el único sitio
donde una ejecución en vivo ejecuta. Arrancar una sin bloque `paper` se rechaza (basta
`"paper": {}`):

```json
{"code": 400, "message": "this strategy listens to execution events (it overrides getExecutionCallback()), and paper trading is where its orders are executed: a paper block is required, e.g. \"paper\": {}"}
```

## Cuentas: una por moneda de cotización

Cada moneda de cotización que opera la ejecución tiene su propia cuenta simulada, abierta con
`initialFunding` en **su propia moneda** la primera vez que se opera uno de sus pares. Las cuentas
nunca se suman: no hay conversión entre monedas.

| `instruments` | cuentas |
|---|---|
| `["BTC/USDT", "ETH/USDT"]` | una: `USDT` (1000 USDT), compartida por ambos pares |
| `["BTC/USDT", "ETH/BTC"]` | dos: `USDT` (1000 USDT) y `BTC` (1000 BTC) |

Los pares que comparten cuenta comparten su saldo: el dimensionado siempre es un porcentaje de lo
que a esa cuenta aún le queda libre.

### Importes por moneda

El mismo número es un capital muy distinto en dos monedas, así que `initialFunding` también puede dar un
importe para cada moneda de cotización:

```json
"paper": {"initialFunding": {"USDT": 1000, "BTC": 0.02}}
```

Con `["BTC/USDT", "ETH/BTC"]` la cuenta `USDT` se abre con 1000 USDT y la cuenta `BTC` con
0.02 BTC. No se convierte nada. Funciona igual con `"accounts": "instrument"`: cada cuenta toma
el importe de su propia moneda de cotización.

- **Cada instrumento nombrado necesita un importe**, al arrancar y al
  [adjuntar una fuente](live#attaching-and-detaching-a-source), o la petición es un `400` que nombra la moneda. Una
  fuente de un exchange centralizado con `*` no nombra ningún instrumento, así que se rechaza con importes por moneda.
- **Una pool solo dice su moneda de cotización cuando responde**, así que una ejecución sobre pools no se comprueba
  al arrancar. Un instrumento cotizado en una moneda sin importe queda fuera de la simulación: no se le abre
  ninguna cuenta, no se llena nada y los demás siguen. Nombra todas las monedas de cotización que puedan tener tus pools.

Lo que quedó fuera se enumera en la ejecución, desde su primer hint `BUY` o `SELL`, lo más nuevo primero y como máximo 100:

```json
"unfunded": [{"instrument": "WETH/USDG", "currency": "USDG", "sinceMs": 1758330010000}]
```

No aparece cuando no quedó nada fuera. Con [`output: mix`](#output-separate-or-mix) cada hint `BUY` o `SELL` de
un instrumento así recibe además un elemento `refused`.

### Una cuenta por instrumento

Con `"accounts": "instrument"` en el bloque `paper`, cada instrumento tiene en cambio una cuenta propia, abierta con
`initialFunding` en la moneda de cotización del instrumento la primera vez que se opera. Cada una es una simulación
de ese instrumento solo, exactamente lo que haría un backtest suyo con la misma economía: nunca usa el saldo de otro
instrumento, así que es la forma de comparar una ejecución en vivo con un backtest de cada instrumento.

| `instruments` | `accounts: currency` (por defecto) | `accounts: instrument` |
|---|---|---|
| `["BTC/USDT", "ETH/USDT"]` | una: `USDT` (1000 USDT), compartida | dos: `BTC/USDT` (1000 USDT) y `ETH/USDT` (1000 USDT) |
| `["BTC/USDT", "ETH/BTC"]` | dos: `USDT` y `BTC` | dos: `BTC/USDT` (1000 USDT) y `ETH/BTC` (1000 BTC) |

Tres cosas que conviene saber:

- **`initialFunding` es el capital de cada cuenta, nunca el total de la ejecución.** Dos instrumentos con
  `"initialFunding": 1000` son dos cuentas de 1000, no 1000 repartidos entre ellos. Las cuentas nunca se suman, ni en
  la misma moneda ni en otra, y nada aquí informa de un total.
- **Es menos realista que la cuenta compartida.** Un exchange tiene una cartera por activo, no una por par: con una
  cuenta compartida, una ejecución `*/USDT` al 25 % por entrada puede mantener cuatro instrumentos desde una cartera
  de USDT, y lo que vende vuelve como USDT. Usa el modo aislado para preguntar «cómo le habría ido a esta estrategia
  solo con este instrumento»; usa el compartido para preguntar cómo se comporta la ejecución con una sola cartera.
- **Sin `entryPct`, una entrada bloquea todo el saldo libre**, como hace un backtest, porque nada se
  comparte. La cuenta compartida conserva su 10 % por defecto. Un valor que des gana en ambos.

Los instrumentos hay que nombrarlos: `"instruments": ["*"]`, o un par con `*` en un lado, se rechaza sea cual sea el
plan, ya que abriría una cuenta, cada una con todo el `initialFunding`, para cada instrumento del exchange. El reparto
se fija al arrancar la ejecución y se devuelve con el bloque.

## Leer una cuenta

`GET /live/{runId}/paper` devuelve cada cuenta tal como se registró por última vez. Para la
ejecución de arriba, poco después de las 01:02 UTC (BTC/USDT comprado a las 01:00:10 y vendido a las
01:01:18 con −0.41; ETH/USDT comprado a las 01:00:25 y aún abierto):

```
GET /v1/live/6TzAPiPpsOWwBLdLBZCxwH/paper

200
{
  "runId": "6TzAPiPpsOWwBLdLBZCxwH",
  "stage": "SANDBOX",
  "runInfo": {
    "engineVersions": ["x.y.z"],
    "apiVersion": "x.y.z",
    "contractVersion": "x.y.z",
    "firstDataAt": 1758326400000,
    "configHash": "sha256:0f2b8c6e4a1d93b7c5e0a8f4d2b6c1e97a3f5d8b0c2e4a6f8b1d3c5e7a9f0b24"
  },
  "accounts": [{
    "currency": "USDT",
    "initialFunding": 1000.0,
    "equity": 1000.44,
    "equityAtMs": 1758330120000,
    "equityKind": "mark",
    "realisedPnl": -0.41,
    "unrealisedPnl": 0.85,
    "totalPnl": 0.44,
    "trades": 1,
    "gaps": 0,
    "effective": {
      "emulator": {"kind": "classic"},
      "economy": {"funding": 1000.0, "buyFee": 0.001, "sellFee": 0.001, "feeLeg": "RECEIVED", "entryPct": 20.0}
    },
    "openPositions": [{
      "instrument": "ETH/USDT", "base": 0.05948, "cost": 160.0,
      "markPrice": 2704.25, "markedAtMs": 1758330120000, "unrealisedPnl": 0.85
    }],
    "kpi": {
      "totalTrades": 1, "winCount": 0, "lossCount": 1, "winRate": 0.0,
      "pnlTotal": -0.41, "pnlTotalPercent": -0.041,
      "sharpeRatio": null, "sortinoRatio": null, "cagr": -0.00041,
      "maxDrawdown": 0.41, "maxDrawdownPercent": 0.041,
      "grossProfit": 0.0, "grossLoss": 0.41, "averageLoss": 0.41, "profitFactor": 0.0,
      "expectancy": -0.41, "recoveryFactor": -1.0
    }
  }]
}
```

| campo | significado |
|---|---|
| `equity` | El último valor registrado: en la última operación cerrada (`equityKind: equity`, capital más PnL realizado), o en la última valoración a mercado (`equityKind: mark`, que además valora las posiciones abiertas a precio de mercado). Hasta que exista alguno, el capital inicial. |
| `realisedPnl` | Suma del PnL de las operaciones cerradas. |
| `unrealisedPnl` | Lo que valen sus posiciones abiertas sobre su coste en la última marca, en la moneda de la cuenta: la suma de los `unrealisedPnl` de `openPositions`. `0` cuando no mantiene nada. Ausente mientras alguna de sus posiciones no tiene marca vigente. |
| `totalPnl` | `realisedPnl` más `unrealisedPnl`; ausente cuando lo está `unrealisedPnl`. Cuando `equityKind` es `mark` y está presente, es `equity` menos `initialFunding`. |
| `trades` | Operaciones cerradas. |
| `gaps` | Posiciones abiertas que se perdieron porque la ejecución se reinició, o se promovió del sandbox a `live`, con ellas abiertas: una por instrumento cada vez (ver [Huecos](#gaps)). |
| `lostPositions` | Esas posiciones con su nombre, las más nuevas primero, como máximo 100: `instrument`, `base`, `cost` y `lostAtMs`. No aparece cuando no hay ninguna que nombrar. |
| `openPositions` | Lo que se mantiene ahora: `base` en el activo base, `cost` en la moneda de la cuenta. Se valora tal como está al precio de su instrumento en la última marca de la cuenta: `markPrice` (ese precio), `markedAtMs` (cuándo) y `unrealisedPnl` (`base` por `markPrice`, menos `cost`). Solo una posición cuyo instrumento no estaba en esa marca (abierta después) no tiene ninguno de los tres, hasta la siguiente. |
| `kpi` | Los mismos KPIs que reporta un backtest, sobre las operaciones cerradas hasta ahora; ausente hasta la primera. |
| `effective` | Con qué opera la cuenta, con todos los valores por defecto rellenados: su `emulator` y su `economy`. Consulta [Información de la ejecución](#run-info). Ausente en una cuenta que no lo ha registrado. |

`runInfo` dice qué produjo la ejecución, consulta [Información de la ejecución](#run-info).

Los KPIs usan las unidades del backtest: `winRate` y `cagr` son ratios (`0.15` = 15 %);
`pnlTotalPercent` y `maxDrawdownPercent` son porcentajes (escala 0–100); `sharpeRatio` y
`sortinoRatio` son por operación, no anualizados, y `null` hasta que hay operaciones suficientes para
calcularlos. El resultado de las operaciones (`grossProfit`, `grossLoss`, `averageWin`, `averageLoss`,
`payoffRatio`, `profitFactor`, `expectancy`, `recoveryFactor`) sigue las
[reglas del backtest](backtest_execute): un ratio que no puede definirse está ausente. En el ejemplo
ninguna operación ganó, así que no hay `averageWin` ni `payoffRatio`.

### Por instrumento

Una cuenta la comparten todos los instrumentos de su moneda de cotización, así que cada cuenta también dice qué
realizó **por instrumento**: `instruments`, una entrada por cada instrumento que ha cerrado alguna operación o
mantiene una posición ahora, en orden de instrumento. Para una ejecución con BTC/USDT y ETH/USDT en una cuenta de
1000 USDT:

```
"instruments": [
  {
    "instrument": "BTC/USDT", "trades": 3, "wins": 2, "losses": 1,
    "realisedPnl": 12.0, "contributionPct": 1.2,
    "unrealisedPnl": 0.0, "totalPnl": 12.0,
    "kpi": {
      "totalTrades": 3, "winCount": 2, "lossCount": 1, "winRate": 0.6667,
      "pnlTotal": 12.0, "pnlTotalPercent": 1.2,
      "sharpeRatio": 0.6794, "sortinoRatio": 1.7321, "cagr": 0.012,
      "maxDrawdown": 4.0, "maxDrawdownPercent": 0.396
    }
  },
  {
    "instrument": "ETH/USDT", "trades": 2, "wins": 0, "losses": 2,
    "realisedPnl": -3.0, "contributionPct": -0.3,
    "unrealisedPnl": 0.85, "totalPnl": -2.15,
    "openPosition": {
      "base": 0.05948, "cost": 160.0,
      "markPrice": 2704.25, "markedAtMs": 1758330120000, "unrealisedPnl": 0.85
    },
    "kpi": {
      "totalTrades": 2, "winCount": 0, "lossCount": 2, "winRate": 0.0,
      "pnlTotal": -3.0, "pnlTotalPercent": -0.3,
      "sharpeRatio": -1.0, "sortinoRatio": -0.7071, "cagr": -0.003,
      "maxDrawdown": 3.0, "maxDrawdownPercent": 0.3
    }
  }
]
```

| campo | significado |
|---|---|
| `instrument` | El par. |
| `trades`, `wins`, `losses` | Sus operaciones cerradas. Una operación gana si su PnL es mayor que cero, así que una operación con un PnL exactamente cero cuenta como pérdida. |
| `realisedPnl` | Suma del PnL de sus operaciones cerradas, en la moneda de la cuenta. Los `realisedPnl` de los instrumentos suman el de la cuenta. |
| `contributionPct` | `realisedPnl` como porcentaje del `initialFunding` de la cuenta (escala 0–100), de modo que las contribuciones de los instrumentos suman la rentabilidad realizada de la cuenta. |
| `openPosition` | Lo que mantiene ahora (`base` en el activo base, `cost` en la moneda de la cuenta); ausente cuando no mantiene nada. Con los mismos `markPrice`, `markedAtMs` y `unrealisedPnl` que su entrada en `openPositions` de la cuenta. Un instrumento que mantiene una posición pero aún no ha cerrado ninguna operación figura en la lista, sin `kpi`. |
| `unrealisedPnl` | Lo que vale su posición abierta sobre su coste, en la última marca; `0` cuando no mantiene nada. Ausente mientras su posición no tiene marca vigente. Sumado sobre los instrumentos es el `unrealisedPnl` de la cuenta, la parte de `equity` (en una marca) que no es capital ni realizado. |
| `totalPnl` | `realisedPnl` más `unrealisedPnl`; ausente cuando lo está `unrealisedPnl`. |
| `kpi` | Los KPIs de las operaciones cerradas de ese instrumento solas, con el `initialFunding` de la cuenta como capital, de modo que su `pnlTotalPercent` es igual a su `contributionPct`. Mismas unidades que las de la cuenta; ausente hasta su primera operación cerrada. |

**Qué es el desglose, y qué no.** Es exacto para lo que se realizó. No es cómo le habría ido al instrumento por su
cuenta: sus entradas dependieron de lo que los demás ya habían bloqueado de la misma cuenta (con
`entryPct: 20`, una entrada bloquea el 20 % de los fondos pero nunca más que lo que las otras dejaron libre, así que
una cuenta llena la dimensiona más pequeña), así que otra
combinación de instrumentos lo habría dimensionado de otra manera. Responde qué instrumento suma a la cuenta y
cuál resta.

### Cuentas por instrumento

Para una ejecución arrancada con `"accounts": "instrument"`, cada entrada de `accounts` es un instrumento y lo dice
con `instrument`; `currency` es su cotización, y dos cuentas pueden compartirla. No hay `instruments` que desglosar,
ya que la cuenta ya es un instrumento.

```
GET /v1/live/6TzAPiPpsOWwBLdLBZCxwH/paper

200
{
  "runId": "6TzAPiPpsOWwBLdLBZCxwH",
  "stage": "SANDBOX",
  "accounts": [
    {
      "currency": "USDT", "instrument": "BTC/USDT",
      "initialFunding": 1000.0, "equity": 1001.2, "equityAtMs": 1758330120000, "equityKind": "mark",
      "realisedPnl": 1.2, "unrealisedPnl": 0.0, "totalPnl": 1.2, "trades": 3, "gaps": 0, "openPositions": [],
      "kpi": {"totalTrades": 3, "winCount": 2, "lossCount": 1, "winRate": 0.6667, "pnlTotal": 1.2, "pnlTotalPercent": 0.12}
    },
    {
      "currency": "USDT", "instrument": "ETH/USDT",
      "initialFunding": 1000.0, "equity": 997.35, "equityAtMs": 1758330120000, "equityKind": "mark",
      "realisedPnl": -3.5, "unrealisedPnl": 0.85, "totalPnl": -2.65, "trades": 2, "gaps": 0,
      "openPositions": [{
        "instrument": "ETH/USDT", "base": 0.05948, "cost": 160.0,
        "markPrice": 2704.25, "markedAtMs": 1758330120000, "unrealisedPnl": 0.85
      }],
      "kpi": {"totalTrades": 2, "winCount": 0, "lossCount": 2, "winRate": 0.0, "pnlTotal": -3.5, "pnlTotalPercent": -0.35}
    }
  ]
}
```

Cada cuenta tiene su propio `initialFunding` y sus propios KPIs, calculados solo sobre sus operaciones. Su
`unrealisedPnl` y su `totalPnl` son los de cualquier cuenta (arriba): lo que vale su posición, y eso con lo que
realizó, así que aquí son los del propio instrumento. Lee `GET /live/{runId}/paper/equity?instrument=ETH/USDT` para
la curva de una de ellas (consulta [La curva de equity](#the-equity-curve)).

## Información de la ejecución

`runInfo` dice qué produjo una ejecución, de modo que se pueda distinguir una de otra, o saber que se les hizo la misma pregunta, sin
guardar la petición junto a ellas. Está en [`GET /live/{runId}/paper`](#reading-an-account), en
[`GET /live/{runId}/paper/summary`](#totals-get-liverunidpapersummary) y en cada grupo de
[`GET /live/paper/summary?groupBy=run`](#totals-get-livepapersummary). Un total sobre las ejecuciones de una estrategia, o sobre
un instrumento, no lo tiene: suma ejecuciones y no dice nada de lo que las produjo. Es el
[`runInfo` de un backtest](backtest_execute#run-info) sin `emulator` ni `economy`, que una ejecución paper tiene por cuenta (consulta
[Con qué opera una cuenta](#what-an-account-trades-on-effective)). Un campo que no aplica se omite; ninguno es nunca `null`.

| Campo | Notas |
|---|---|
| `engineVersions` | las versiones del motor que la han ejecutado, cada una una vez, en orden ascendente de versión (cada parte comparada como número, de modo que una versión que termina en 9 va antes que una que termina en 10). Más de una cuando otra versión volvió a arrancar la ejecución. Ausente, y nunca una lista vacía, para una ejecución que arrancó antes de que se registraran las versiones |
| `apiVersion` | la versión de la API que respondió |
| `contractVersion` | la versión de este contrato que implementa la API |
| `firstDataAt` | la hora de mercado del primer punto de datos que recibió la estrategia, en milisegundos epoch como la de un [backtest](backtest_execute#run-info). La reproducción de calentamiento cuenta: los datos con los que se reproduce una ejecución antes de que arranque ([`warmFrom`](live#warming-up-warmfrom)) son datos que recibió la estrategia, así que `firstDataAt` puede ser anterior al arranque de la ejecución. Cuando la ejecución arrancó más de una vez, la más temprana. Ausente hasta que la ejecución ha leído datos |
| `configHash` | una huella de la configuración: `sha256:` y 64 dígitos hexadecimales en minúsculas |

```json
"runInfo": {
  "engineVersions": ["x.y.z"],
  "apiVersion": "x.y.z",
  "contractVersion": "x.y.z",
  "firstDataAt": 1758326400000,
  "configHash": "sha256:0f2b8c6e4a1d93b7c5e0a8f4d2b6c1e97a3f5d8b0c2e4a6f8b1d3c5e7a9f0b24"
}
```

- **`configHash` dice si dos ejecuciones tienen la misma configuración.** Se compone de la estrategia y del
  [bloque `paper`](#starting-a-run-with-paper-trading) con el que arrancó. Se compone de los valores y no del texto de la petición:
  omitir un ajuste que tiene un valor por defecto y enviar ese valor por defecto dan el mismo valor (`initialFunding`, las tasas de
  comisión, `feeLeg`, `accounts` y `emulator`, donde omitirlo es `auto`), y también dos peticiones que difieren en el orden de las
  claves. La excepción es `entryPct`: omitido, el tamaño de una entrada depende de la estrategia y del modo de cuenta, así
  que no es lo mismo que enviar un valor cualquiera. Un `initialFunding` dado [por moneda](#funds-by-currency) no es la misma
  configuración que un número, aunque a todas las cuentas les toque ese número. Los instrumentos y las fuentes que lee la ejecución no entran en él: adjuntarlos
  o quitarlos nunca lo cambia, y es el mismo durante toda la vida de la ejecución, ya esté en espera o lea instrumentos. Los `params`
  de la estrategia de la ejecución, su nombre, su visibilidad, su etapa y el `output` de su bloque `paper` no entran en él, y
  tampoco las versiones del motor, de la API y del contrato, así que una actualización no lo cambia por sí sola. No es una firma, y no
  dice nada de lo que hizo la ejecución.
- **`apiVersion`, `contractVersion` y `configHash` están siempre.**
- **Una ejecución que arrancó antes de que se registraran estos datos** no tiene `engineVersions` ni `firstDataAt` hasta que vuelve a
  arrancar, y sus cuentas pueden carecer de `effective` hasta entonces. Después de ese arranque, `firstDataAt` es el primer punto de
  datos de ese arranque, no el primero de la ejecución.

### Con qué opera una cuenta: `effective`

Cada cuenta dice con qué opera: `effective`, con el `emulator` y la `economy` del [`runInfo`](backtest_execute#run-info) de un
backtest, con la misma forma y con todos los valores por defecto rellenados. El bloque `paper` con el que arrancas una ejecución dice
lo que pediste; `effective` dice lo que hace la cuenta.

| Campo | Notas |
|---|---|
| `emulator` | el [emulador de ejecución](backtest_sweep#execution-emulator) con el que opera la cuenta, con todos los valores por defecto rellenados. Para una ejecución que no nombró ninguno, o que lo dejó a cargo de sus fuentes (`auto`), el tipo que se eligió para esta cuenta cuando se abrió: `{"kind": "classic"}`, la ejecución por defecto, en un exchange, y el de la pool en una pool |
| `economy` | `funding` (el `initialFunding` propio de la cuenta, en su moneda de cotización), `buyFee`, `sellFee`, `feeLeg` y `entryPct`: la parte de la cuenta que bloquea cada entrada cuando la estrategia no la dimensiona ella misma, que es la del bloque `paper`, y sin ella el valor por defecto del modo de cuenta (10 en una cuenta compartida, `100` con una cuenta por instrumento, consulta [Dimensionado](#starting-a-run-with-paper-trading)). `buyFee` y `sellFee` son las comisiones que se cobran a la cuenta: con el emulador `classic` y su `feeModel` por defecto, `fixed`, sus propios `buyFeeRate` y `sellFeeRate` cuando sus `params` los dan, y si no, la tasa que la ejecución tiene para ese lado. Con un `feeModel` que no tiene tasa por lado (`makerTaker`) no hay `buyFee` ni `sellFee`: los `params` del `emulator` llevan las comisiones. Un emulador que valora una pool (`amm`, o `auto` con `venue: dex`) trae sus propias comisiones, así que no tiene `buyFee` ni `sellFee` y su `feeLeg` es `QUOTE` |

Con una cuenta por instrumento, cada cuenta tiene su propio `effective`.

## Totales: `GET /live/{runId}/paper/summary`

Un total por moneda de cotización, con la misma forma tanto si la ejecución tiene una cuenta compartida como una cuenta por
instrumento, de modo que un cliente nunca tiene que saber cuál. Los importes de las cuentas de una moneda se suman; los de monedas
distintas, nunca.

```
GET /v1/live/6TzAPiPpsOWwBLdLBZCxwH/paper/summary?windows=24h

200
{
  "runId": "6TzAPiPpsOWwBLdLBZCxwH",
  "stage": "SANDBOX",
  "runInfo": {
    "engineVersions": ["x.y.z"],
    "apiVersion": "x.y.z",
    "contractVersion": "x.y.z",
    "firstDataAt": 1758326400000,
    "configHash": "sha256:0f2b8c6e4a1d93b7c5e0a8f4d2b6c1e97a3f5d8b0c2e4a6f8b1d3c5e7a9f0b24"
  },
  "accountMode": "currency",
  "totals": [{
    "currency": "USDT", "accounts": 1, "capitalAllocated": 1000.0,
    "equity": 1000.44, "realisedPnl": -0.41, "unrealisedPnl": 0.85, "totalPnl": 0.44,
    "realisedPnlPct": -0.041, "totalPnlPct": 0.044,
    "trades": 1, "wins": 0, "losses": 1, "winRate": 0.0,
    "grossProfit": 0.0, "grossLoss": 0.41, "averageLoss": 0.41, "profitFactor": 0.0, "expectancy": -0.41,
    "openPositions": 1, "openCost": 160.0, "asOfMs": 1758330120000,
    "equityKind": "mark", "equityAtMs": 1758330120000, "kpi": {"totalTrades": 1, "winCount": 0, "lossCount": 1},
    "pnl": {"24h": {"fromMs": 1758243720000, "realisedPnl": -0.41, "trades": 1, "totalPnl": 0.44}}
  }]
}
```

| campo | significado |
|---|---|
| `runInfo` | qué produjo la ejecución, lo mismo que en [`GET /live/{runId}/paper`](#run-info). |
| `accountMode` | `currency` (una cuenta compartida por moneda de cotización) o `instrument` (una cuenta por instrumento). |
| `accounts` | Cuántas cuentas suma el total. |
| `capitalAllocated` | Sus `initialFunding` sumados. |
| `equity`, `realisedPnl`, `trades`, `wins`, `losses` | Sumados sobre las cuentas. |
| `unrealisedPnl`, `totalPnl` | Sumados sobre las cuentas; ausentes mientras alguna de ellas no tiene valor, y entonces el total dice `partial: true`. |
| `realisedPnlPct`, `totalPnlPct` | `realisedPnl` y `totalPnl` como porcentaje de `capitalAllocated` (escala 0–100). |
| `winRate` | `wins` entre `wins` más `losses`, una proporción. |
| `openPositions`, `openCost` | Las posiciones que se mantienen ahora y lo que costaron. |
| `asOfMs` | Hora de mercado de la última operación o marca de las cuentas. |
| `grossProfit`, `grossLoss`, `averageWin`, `averageLoss`, `payoffRatio`, `profitFactor`, `expectancy` | El resultado de las operaciones cerradas de todas las cuentas sumadas: las dos sumas brutas se suman, y las proporciones se calculan de nuevo sobre las sumas, nunca se promedian. Una proporción que no puede definirse (sin ninguna operación ganadora, sin ninguna perdedora, sin nada perdido, sin operaciones) está ausente. No hay `recoveryFactor`: necesita una caída, y las caídas no se suman. |
| `kpi`, `equityKind`, `equityAtMs` | Solo cuando el total es una cuenta compartida: los de esa cuenta. Proporciones como Sharpe, Sortino, CAGR o la caída no se suman, así que un total de varias cuentas no tiene ninguna. |

**Sobre una ventana.** `windows` (cualquiera de `1h`, `4h`, `24h`, `7d`, `30d`, separados por comas) da a cada total `pnl`, una
entrada por ventana, contada hacia atrás desde el `asOfMs` de la ejecución (hora de mercado, no la del reloj): `realisedPnl` y
`trades` de las operaciones cerradas en ella, y `totalPnl`, el PnL total ahora menos el PnL total en `fromMs`. En `fromMs` una
cuenta cuenta su equity de entonces menos su financiación, o nada ganado si no había empezado, así que una ventana más larga que la
ejecución da el `totalPnl` de la ejecución. No hay `totalPnl` mientras no hay valor ahora.

## Una lista de instrumentos: `GET /live/{runId}/paper/instruments`

Cada instrumento de la ejecución, un elemento cada uno, con la misma forma para los dos modos de cuenta, ordenado y paginado por el
servidor.

```
GET /v1/live/6TzAPiPpsOWwBLdLBZCxwH/paper/instruments?sort=totalPnl&limit=1

200
{
  "accountMode": "currency",
  "instruments": [{
    "instrument": "BTC/USDT", "currency": "USDT", "account": "shared",
    "trades": 3, "wins": 2, "losses": 1, "winRate": 0.6667,
    "realisedPnl": 12.0, "unrealisedPnl": 0.0, "totalPnl": 12.0,
    "returnPct": 1.2, "returnBasis": "account",
    "kpi": {"totalTrades": 3, "winCount": 2, "lossCount": 1}, "asOfMs": 1758330120000
  }],
  "_links": {"next": {"href": "/v1/live/6TzAPiPpsOWwBLdLBZCxwH/paper/instruments?limit=1&cursor=1&sort=totalPnl&order=desc"}}
}
```

| campo | significado |
|---|---|
| `account` | `shared` (un instrumento de una cuenta compartida) o `isolated` (una cuenta propia). |
| `trades`, `wins`, `losses`, `winRate`, `realisedPnl`, `unrealisedPnl`, `totalPnl`, `openPosition`, `kpi` | Como en [Por instrumento](#per-instrument) y [Una cuenta por instrumento](#an-account-per-instrument). |
| `returnPct` | Su PnL realizado como porcentaje (escala 0–100) de `returnBasis`: `account`, el `initialFunding` de la cuenta compartida (su `contributionPct`), u `own`, el de su propia cuenta. |
| `asOfMs` | Hora de mercado de la última operación o marca de su cuenta. |

`sort` es uno de `totalPnl` (por defecto), `realisedPnl`, `returnPct`, `trades` o `winRate`, y los elementos sin esa cifra van al
final; `order` es `desc` (por defecto) o `asc`. Filtros: `currency`, `instrument=a,b`, `open=true` (solo los que mantienen una
posición) y `minTrades`. `limit` y `_links.next` lo paginan. `windows` da a cada elemento `pnl` como para un total; para un
instrumento de una cuenta compartida, su `totalPnl` suma el cambio del valor de su posición abierta en la ventana, tal como se marcó
entonces.

## La curva de equity

`GET /v1/live/{runId}/paper/equity` devuelve la curva completa de una cuenta, de la más antigua a la más
reciente, con la misma forma que cualquier otra [curva de equity](equity_curves) de la API: `{points, meta}`
o, con `outMode=SHORT`, `{timestamps, equities, meta}`, moldeada por los mismos parámetros de consulta
`outMode`, `resample` y `differential` y descrita por el mismo `meta`. A su lado vienen la `currency` de la
cuenta y sus `gaps`. La curva se conserva durante toda la vida de la ejecución, así que, a diferencia de las
señales, no hay una ventana móvil. Es por **cuenta**, no por par: BTC/USDT y ETH/USDT comparten una.

Es una sola serie de equity corriente, hecha de dos tipos de punto:

| punto | cuándo | `equity` |
|---|---|---|
| operación cerrada | tras cada operación cerrada, de cualquier par | capital más PnL realizado |
| marca | periódicamente, mientras haya alguna posición abierta | capital más PnL realizado más las posiciones abiertas a precio de mercado |

Donde la ejecución se reinició o se promovió con posiciones abiertas y se perdieron (consulta [Huecos](#gaps)),
la curva no tiene valor ahí: ese momento figura en `gaps`, junto a la curva, y no es un punto de ella.

Para la ejecución de arriba, desde su inicio:

| hora | evento | punto |
|---|---|---|
| 01:00:10 | BTC/USDT comprado (200 USDT) | — |
| 01:00:25 | ETH/USDT comprado (160 USDT) | — |
| 01:01:00 | un minuto con ambos abiertos, −0.38 no realizado | marca 999.62 |
| 01:01:18 | BTC/USDT vendido, −0.41 | operación cerrada 999.59 |
| 01:02:00 | un minuto con ETH/USDT abierto, +0.85 no realizado | marca 1000.44 |
| 01:02:31 | ETH/USDT vendido, +0.72 | operación cerrada 1000.31 |
| 01:03:00 | nada abierto | — |
| 01:03:40 | BTC/USDT comprado otra vez (200.06 USDT) | — |
| 01:04:00 | un minuto con BTC/USDT abierto, −0.12 no realizado | marca 1000.19 |

```
GET /v1/live/6TzAPiPpsOWwBLdLBZCxwH/paper/equity

200
{
  "currency": "USDT",
  "measure": "equity",
  "points": [
    {"timestamp": 1758330060000, "equity": 999.62},
    {"timestamp": 1758330078000, "equity": 999.59},
    {"timestamp": 1758330120000, "equity": 1000.44},
    {"timestamp": 1758330151000, "equity": 1000.31},
    {"timestamp": 1758330240000, "equity": 1000.19}
  ],
  "gaps": [],
  "meta": {"inputPointCount": 5, "outputPointCount": 5, "resampled": false, "differential": false, "outMode": "ARRAY"}
}
```

Las formas compactas son las que tiene cualquier curva. La misma curva, codificada en deltas en arrays
paralelos (el primer valor sigue siendo absoluto, consulta
[decodificar datos diferenciales](equity_curves#decoding-differential-data)):

```
GET /v1/live/6TzAPiPpsOWwBLdLBZCxwH/paper/equity?outMode=SHORT&differential=true

200
{
  "currency": "USDT",
  "measure": "equity",
  "timestamps": [1758330060000, 18000, 42000, 31000, 89000],
  "equities": [999.62, -0.03, 0.85, -0.13, -0.12],
  "gaps": [],
  "meta": {"inputPointCount": 5, "outputPointCount": 5, "resampled": false, "differential": true, "outMode": "SHORT"}
}
```

Una ejecución larga tiene una curva larga. `resample` la acota (`?resample=500` son como mucho 500 puntos,
conservando el primero, el último y los extremos), y por encima de un tamaño fijado en el servidor la forma se
compacta se haya pedido lo que se haya pedido, como en cualquier curva: lee `meta.outMode`. `sinceMs` empieza
desde un momento de mercado dado, inclusive, de modo que un cliente que ya tiene una curva lea solo lo nuevo.
Una curva demasiado larga para leerla en una sola petición responde `400`; acótala con `sinceMs`, o pagínala.

**Leer la curva cruda por páginas.** El servidor compacta una curva larga y, por encima de un tamaño mayor, la
remuestrea, así que la respuesta de la curva entera no sirve para tomar todos los puntos. Para tomarlos todos,
pide páginas: da `limit` (hasta 1000, 100 por defecto) y la respuesta es una página de la curva cruda, de la más
antigua a la más reciente, con `_links.next` mientras haya más.

```
GET /v1/live/6TzAPiPpsOWwBLdLBZCxwH/paper/equity?limit=3

200
{
  "currency": "USDT",
  "measure": "equity",
  "points": [
    {"timestamp": 1758330060000, "equity": 999.62},
    {"timestamp": 1758330078000, "equity": 999.59},
    {"timestamp": 1758330120000, "equity": 1000.44}
  ],
  "gaps": [],
  "meta": {"inputPointCount": 3, "outputPointCount": 3, "resampled": false, "differential": false, "outMode": "ARRAY"},
  "_links": {"next": {"href": "/v1/live/6TzAPiPpsOWwBLdLBZCxwH/paper/equity?cursor=eyJ0cyI6MTc1ODMzMDEyMDAwMCwiaWQiOiI…&limit=3&currency=USDT"}}
}
```

Sigue `_links.next` tal cual (el cursor es opaco); una página sin `_links` es la última:

```
200
{
  "currency": "USDT",
  "measure": "equity",
  "points": [
    {"timestamp": 1758330151000, "equity": 1000.31},
    {"timestamp": 1758330240000, "equity": 1000.19}
  ],
  "gaps": [],
  "meta": {"inputPointCount": 2, "outputPointCount": 2, "resampled": false, "differential": false, "outMode": "ARRAY"}
}
```

Una página tiene la misma forma que la curva entera, así que `outMode` y `differential` se le aplican y el
enlace siguiente los conserva; cada página se decodifica por sí sola, con su propio primer valor absoluto. Una
página contiene como mucho `limit` entradas y un [hueco](#gaps) cuenta como una, así que una página con un
hueco tiene un punto menos, y el momento del hueco está en los `gaps` de esa página. `resample` no se puede
combinar con la paginación (`400`): una curva remuestreada es una sola respuesta, una paginada es la curva
cruda. Un cursor nunca pierde ni repite una entrada, ni siquiera entre dos entradas del mismo milisegundo.

**Varias cuentas.** Cada cuenta tiene su propia curva, que nunca se suma a otra. `currency` la elige, y solo se
puede omitir cuando la ejecución tiene una única cuenta (o todavía ninguna, lo que da una curva vacía). Con
varias cuentas y sin `currency`, la petición es un `400` que las enumera. Para una ejecución sobre BTC/USDT y
ETH/BTC, `?currency=BTC` es la cuenta BTC:

```
GET /v1/live/6TzAPiPpsOWwBLdLBZCxwH/paper/equity?currency=BTC

200
{
  "currency": "BTC",
  "measure": "equity",
  "points": [
    {"timestamp": 1758330060000, "equity": 999.9981},
    {"timestamp": 1758330097000, "equity": 1000.0012}
  ],
  "gaps": [],
  "meta": {"inputPointCount": 2, "outputPointCount": 2, "resampled": false, "differential": false, "outMode": "ARRAY"}
}
```

**La curva de un instrumento.** Para el desglose de arriba (consulta [Por instrumento](#per-instrument)),
`?instrument=BTC/USDT` responde el **PnL realizado acumulado** de ese instrumento, desde 0: un punto en cada una
de sus operaciones cerradas. Es la misma forma de curva, con las mismas opciones y la misma paginación, y la
respuesta dice qué son sus valores en `measure`: `equity` en la curva de una cuenta, `realisedPnl` en la de un
instrumento (la forma llama `equity` a sus valores en ambos casos). Un instrumento pertenece a la cuenta de su
moneda de cotización, así que no hace falta dar `currency`, y dar una distinta es un `400`. Los últimos valores
de las curvas de todos los instrumentos de una cuenta suman el `realisedPnl` de la cuenta. Entre medias solo
siguen la parte realizada de la propia curva de la cuenta hasta el orden en que se procesaron las operaciones: la
curva de la cuenta se registra en ese orden y esta se sirve por hora del evento, y dos instrumentos que cierran
casi a la vez pueden quedar marcados ligeramente fuera de él, así que en esos puntos las dos difieren en una
operación. Los huecos de la cuenta no se atribuyen a un instrumento, así que aquí `gaps` está vacío.

```
GET /v1/live/6TzAPiPpsOWwBLdLBZCxwH/paper/equity?instrument=BTC/USDT

200
{
  "currency": "USDT",
  "instrument": "BTC/USDT",
  "measure": "realisedPnl",
  "points": [
    {"timestamp": 1758330078000, "equity": 10.0},
    {"timestamp": 1758330190000, "equity": 6.0},
    {"timestamp": 1758330310000, "equity": 12.0}
  ],
  "gaps": [],
  "meta": {"inputPointCount": 3, "outputPointCount": 3, "resampled": false, "differential": false, "outMode": "ARRAY"}
}
```

**Con una cuenta por instrumento**, `?instrument=ETH/USDT` no pide una parte de una cuenta compartida: SELECCIONA la
cuenta que es ese instrumento, y la respuesta es la curva propia de esa cuenta, su `equity` (ya incluye sus marcas),
con el `instrument` junto a la `currency` y los `gaps` propios de la cuenta. En su lugar se puede dar `currency` solo
mientras nombre una única cuenta, `measure` no se aplica (un `400`), y con varias cuentas hay que nombrar una.

```
GET /v1/live/6TzAPiPpsOWwBLdLBZCxwH/paper/equity?instrument=ETH/USDT

200
{
  "currency": "USDT",
  "instrument": "ETH/USDT",
  "measure": "equity",
  "points": [
    {"timestamp": 1758330060000, "equity": 999.1},
    {"timestamp": 1758330120000, "equity": 996.5}
  ],
  "gaps": [],
  "meta": {"inputPointCount": 2, "outputPointCount": 2, "resampled": false, "differential": false, "outMode": "ARRAY"}
}
```

**Con lo que mantiene y aún no ha vendido.** `?instrument=ETH/USDT&measure=totalPnl` añade a cada punto el valor no
realizado de la posición abierta del instrumento: un punto en cada operación cerrada (entonces no se mantiene nada,
así que es el PnL realizado acumulado) y en cada marca mientras hay una posición abierta (lo realizado hasta
entonces, más lo que vale la posición en esa marca). La respuesta dice `"measure": "totalPnl"`. El valor por defecto
es `measure=realisedPnl`; `measure` sin `instrument` es un `400`, ya que la curva de una cuenta es `equity` y ya
incluye sus marcas.

```
GET /v1/live/6TzAPiPpsOWwBLdLBZCxwH/paper/equity?instrument=ETH/USDT&measure=totalPnl

200
{
  "currency": "USDT",
  "instrument": "ETH/USDT",
  "measure": "totalPnl",
  "points": [
    {"timestamp": 1758329950000, "equity": -1.0},
    {"timestamp": 1758330010000, "equity": -3.0},
    {"timestamp": 1758330060000, "equity": -3.4},
    {"timestamp": 1758330120000, "equity": -2.15}
  ],
  "gaps": [],
  "meta": {"inputPointCount": 4, "outputPointCount": 4, "resampled": false, "differential": false, "outMode": "ARRAY"}
}
```

Los dos primeros puntos son operaciones cerradas (−1.0, y luego −2.0 más); la posición abierta a las 01:00:25 vale
−0.4 en la marca de las 01:01:00 (−3.0 − 0.4) y +0.85 en la de las 01:02:00 (−3.0 + 0.85).

### Varias curvas en una lectura

`instruments=a,b,c` responde las curvas de varios instrumentos en una sola petición, en el orden pedido, cada una como la daría
`instrument` solo, en `curves`; `measure`, `sinceMs` y las opciones de forma se aplican a todas. Es como una tabla dibuja una curva
pequeña para cada una de sus filas. No se pagina: `limit` o `cursor`, o `instrument` con `instruments`, es un `400`, y también lo son
más curvas, o más puntos en total, de los que lee una petición (pide menos, o acota con `sinceMs`).

```
GET /v1/live/6TzAPiPpsOWwBLdLBZCxwH/paper/equity?instruments=BTC/USDT,ETH/USDT&measure=totalPnl&resample=50

200
{
  "curves": [
    {"currency": "USDT", "instrument": "BTC/USDT", "measure": "totalPnl", "points": [...], "gaps": [], "meta": {...}},
    {"currency": "USDT", "instrument": "ETH/USDT", "measure": "totalPnl", "points": [...], "gaps": [], "meta": {...}}
  ]
}
```

## PnL por intervalo: `GET /live/{runId}/paper/pnl`

Lo realizado en cada hora o día, y el PnL total al final de cada uno, sin restar los puntos de una curva.

```
GET /v1/live/6TzAPiPpsOWwBLdLBZCxwH/paper/pnl?interval=1h&sinceMs=1758326400000

200
{
  "interval": "1h", "currency": "USDT", "asOfMs": 1758330120000,
  "buckets": [
    {"fromMs": 1758326400000, "realisedPnl": 0.0, "closedTrades": 0, "wins": 0, "losses": 0, "totalPnlAtEnd": 0.0},
    {"fromMs": 1758330000000, "realisedPnl": -0.41, "closedTrades": 1, "wins": 0, "losses": 1, "totalPnlAtEnd": 0.44}
  ]
}
```

- `interval` es `1h` o `1d`; los intervalos se alinean con UTC y van de `sinceMs` a `untilMs` (por defecto, justo después del último
  punto de la ejecución). Sin `sinceMs` empieza en un intervalo reciente, nunca antes del primer punto de la ejecución. Una lectura de
  más intervalos de los que cabe en una petición es un `400`: acótala, o usa `1d`.
- `currency` elige la cuenta e `instrument` un instrumento de una cuenta compartida. En una ejecución con una cuenta por instrumento,
  `instrument` elige esa cuenta, y `currency` solo suma las cuentas de esa moneda.
- `realisedPnl`, `closedTrades`, `wins` y `losses` son los de las operaciones cerradas en el intervalo, así que el `realisedPnl` de los
  intervalos suma el de la cuenta. `totalPnlAtEnd` es el PnL total al final del intervalo, con las posiciones abiertas tal como se
  marcaron entonces.

## Entre tus ejecuciones

Tres lecturas cubren todas tus ejecuciones en papel con un número fijo de peticiones, tengas las que tengas. Admiten los mismos
filtros: `runId=a,b`, `strategyId`, `state`, `sinceMs` (ejecuciones arrancadas en ese momento o después) y `currency`, y cuentan y
listan solo las ejecuciones que tienen una cuenta en papel (en `currency`, cuando se da).

### Totales: `GET /live/paper/summary`

Los totales de tus ejecuciones en papel, agrupados como se pida, por moneda de cotización, con las reglas de los
[totales](#totals-get-liverunidpapersummary) de una ejecución: nunca entre monedas, sin las proporciones que no se suman, y
`partial: true` cuando falta un valor.

| `groupBy` | respuesta |
|---|---|
| `run` (por defecto) | `groups`: `runId`, `strategyId`, `name`, `state`, `accountMode`, [`runInfo`](#run-info), `totals`, uno por ejecución. |
| `strategy` | `groups`: `strategyId`, `runs`, `totals`, las cuentas de las ejecuciones de una estrategia sumadas. |
| `instrument` | `instruments`: `currency`, `instrument`, `runs`, `trades`, `wins`, `losses`, `winRate`, el resultado de las operaciones (de `grossProfit` a `expectancy`, como en los totales), `realisedPnl`, `unrealisedPnl`, `totalPnl`, un instrumento sumado entre todas las ejecuciones seleccionadas. |

`limit` cuenta los grupos (o elementos) que se responden y `_links.next` solo está mientras quede algo, así que ninguna página sale
vacía. Cada ejecución de `GET /live` lleva además `paper`, el primero de sus totales.

### Cuentas: `GET /live/paper/accounts`

Una entrada por cuenta, la ejecución más reciente primero y las cuentas de cada ejecución en su orden: lo que dice una cuenta de
[`GET /live/{runId}/paper`](#reading-an-account) (`currency`, `instrument` para una cuenta por instrumento, `initialFunding`,
`equity`, `realisedPnl`, `unrealisedPnl`, `totalPnl`, `trades`, `gaps` y `kpi`), con `runId`, `strategyId`, `name`, `state` y
`accountMode`. Sus posiciones abiertas y su desglose por instrumento se quedan en la lectura propia de la ejecución.

```
GET /v1/live/paper/accounts?limit=50

200
{
  "accounts": [
    {"runId": "6TzAPiPpsOWwBLdLBZCxwH", "strategyId": "0dyfzg599rfwngikrosiw2", "name": "EMA cross",
     "state": "RUNNING", "accountMode": "currency", "currency": "USDT", "initialFunding": 1000.0,
     "equity": 1000.44, "equityAtMs": 1758330120000, "equityKind": "mark", "realisedPnl": -0.41,
     "unrealisedPnl": 0.85, "totalPnl": 0.44, "trades": 1, "gaps": 0, "kpi": {"totalTrades": 1, "...": "..."}}
  ],
  "_links": {"next": {"href": "/v1/live/paper/accounts?limit=50&cursor=eyJydW4iOi..."}}
}
```

`limit` es como mucho 200. El cursor es una posición, así que una ejecución que arranques mientras paginas no mueve la página
siguiente. Un cursor cuya ejecución ya no cumple los filtros (cambió su estado mientras filtras por `state`) es un `400`: empieza de
nuevo sin él.

### Curvas: `GET /live/paper/equity`

`groupBy=currency` (el valor por defecto) da una curva por moneda de cotización: el PnL de todas las cuentas de esa moneda, sumado
sobre la cuadrícula que fija la plataforma para `interval` (`1h` o `1d`, alineada con UTC). Cada intervalo tiene los campos de
[PnL por intervalo](#pnl-per-interval-get-liverunidpaperpnl), así que `totalPnlAtEnd` es el PnL total de todas esas cuentas al final
del intervalo. Las cuentas se suman por su PnL y nunca por su equity, de modo que una ejecución que arranca más tarde no suma nada
hasta que ha ganado o perdido; `initialFunding` es la financiación de las cuentas sumadas, para una línea de equity. `fromMs` y
`untilMs` acotan la cuadrícula: por defecto termina justo después del último punto y empieza un poco antes, nunca antes de que
arrancara la primera ejecución seleccionada. Más intervalos de los que cabe en una petición, o demasiadas cuentas en demasiados
intervalos, es un `400`: acótalo.

```
GET /v1/live/paper/equity?interval=1d

200
{
  "groupBy": "currency", "interval": "1d", "asOfMs": 1758330120000,
  "curves": [
    {"currency": "USDT", "runs": 3, "accounts": 3, "initialFunding": 3000.0,
     "buckets": [{"fromMs": 1758240000000, "realisedPnl": 2.1, "closedTrades": 4, "wins": 3, "losses": 1, "totalPnlAtEnd": 2.6}]}
  ]
}
```

`groupBy=account` da una curva pequeña por cuenta, para dibujarla junto a cada fila de `GET /live/paper/accounts`: su equity en no
más de `points` puntos (50 por defecto, 200 como máximo), como pares `[epochMs, equity]`, del más antiguo al más reciente, y el último
es el más reciente de la cuenta. Se pagina como las cuentas, con el mismo orden y el mismo cursor (`limit` como mucho 50), así que
una página de cuentas y una página de curvas cubren las mismas cuentas.

```
GET /v1/live/paper/equity?groupBy=account&points=40&limit=20

200
{
  "groupBy": "account",
  "curves": [
    {"runId": "6TzAPiPpsOWwBLdLBZCxwH", "currency": "USDT", "initialFunding": 1000.0,
     "points": [[1758326400000, 1000.0], [1758330120000, 1000.44]]}
  ]
}
```

## Volver a leer solo lo que cambió

Cada lectura de paper (`/paper`, `/paper/equity`, `/paper/summary`, `/paper/instruments`, `/paper/pnl`,
`GET /live/paper/summary`, `GET /live/paper/accounts` y `GET /live/paper/equity`) lleva un `ETag`. Envíalo de vuelta en `If-None-Match` y la respuesta es `304` sin cuerpo mientras nada cambió, de modo que una página
puede consultarla con poco coste. El paper de una ejecución parada se conserva mientras exista la ejecución, y todas estas lecturas
siguen respondiendo por ella.

## Salida: `separate` o `mix`

Con `output: separate` (el valor por defecto), el paper trading queda fuera de las señales de la
ejecución: léelo con las rutas de arriba. Con `output: mix`, cada elemento paper se escribe además en
las señales de la propia ejecución, como `type: paper`, justo después de la señal que lo causó.
Fíltralos con `type`:

```
GET /v1/live/6TzAPiPpsOWwBLdLBZCxwH/signals?type=paper&limit=4

200
{
  "signals": [
    {"type": "paper", "kind": "fill",   "eventTsMs": 1758330010000,
     "instrument": {"exchange": "binance", "segment": "spot", "symbol": "BTC/USDT"},
     "data": {"side": "buy", "orderKind": "market", "price": 84389.41, "amount": 0.00237,
              "counterAmount": 200.0, "feeBase": 0.00000237, "feeQuote": 0.0}, …},
    {"type": "paper", "kind": "trade",  "eventTsMs": 1758330078000,
     "instrument": {"exchange": "binance", "segment": "spot", "symbol": "BTC/USDT"},
     "data": {"side": "long", "entryTsMs": 1758330010000, "enterAmount": 200.0,
              "exitAmount": 199.59, "pnl": -0.41}, …},
    {"type": "paper", "kind": "equity", "eventTsMs": 1758330078000, "instrument": null,
     "data": {"currency": "USDT", "equity": 999.59}, …},
    {"type": "paper", "kind": "kpi",    "eventTsMs": 1758330078000, "instrument": null,
     "data": {"currency": "USDT", "totalTrades": 1, "winRate": 0.0, "pnlTotal": -0.41, …}, …}
  ],
  "availableSinceMs": 1757725212000,
  "_links": {"next": {"href": "/v1/live/6TzAPiPpsOWwBLdLBZCxwH/signals?cursor=…&limit=4&type=paper"}}
}
```

Cada entrada tiene la forma completa de señal descrita en [Ejecución en vivo](live#signal-shape)
(`v`, `signalId`, `runId`, `stage`, `paramsVersion`, `emittedAtMs`, `order: null`, `regenerated`,
`digest`), abreviada aquí como `…`. `kind` indica qué es el elemento:

| `kind` | cuándo | `instrument` | `data` |
|---|---|---|---|
| `fill` | una orden se llenó | el par | `side` (`buy`/`sell`), `orderKind` (`market`, `limit`, `stop`, `stopTrailing`), `price`, `amount`, `counterAmount`, `feeBase`, `feeQuote` |
| `trade` | una posición se cerró | el par | `side` (`long`/`short`), `entryTsMs`, `enterAmount`, `exitAmount`, `pnl` |
| `equity` | tras cada operación cerrada | `null` | `currency`, `equity` |
| `kpi` | tras cada operación cerrada | `null` | `currency` y los KPIs de [Leer una cuenta](#reading-an-account) |
| `mark` | periódicamente mientras hay posiciones abiertas | `null` | `currency`, `equity`, `realisedPnl`, `unrealisedPnl`, `openPositions` (cuántas) y `positions`, una entrada por posición abierta: `instrument`, `base`, `cost`, `markPrice`, `unrealisedPnl` (sus `unrealisedPnl` suman el de la marca) |
| `gap` | posiciones abiertas perdidas en un reinicio o en una promoción | el par | `currency`, `base`, `cost` |
| `refused` | un hint `BUY` o `SELL` de un instrumento cuya moneda de cotización no tiene [importe](#funds-by-currency) | el par | `side` (`buy`/`sell`), `currency`, `reason` (`NO_FUNDING`) |

`equity`, `kpi` y `mark` tratan de una cuenta entera, así que su `instrument` es `null` y
`data.currency` nombra la cuenta. `type` se combina con `instrument`:
`?type=paper&instrument=ETH/USDT` devuelve solo los fills, operaciones, huecos y hints rechazados de ese par.

Los elementos paper se conservan junto con las señales de la ejecución, bajo la misma ventana móvil,
pero **nunca se empujan por el canal WebSocket**, diga lo que diga `relay`. Para el registro completo
y permanente usa las rutas paper.

## Huecos

La plataforma puede reiniciar una ejecución, por ejemplo al desplegar una versión nueva. Su paper
trading continúa desde su registro: las operaciones cerradas, el PnL realizado, la curva de equity y
los KPIs se conservan, y nada se cuenta dos veces. Las posiciones que estaban **abiertas** en el
reinicio, y cualquier orden pendiente, **pueden perderse**. La plataforma las conserva cuando puede
reconstruirlas con exactitud, volviendo a ejecutar la estrategia sobre los datos desde que arrancó la
ejecución, lo que solo es posible en una ejecución que arrancó hace poco y no ha tenido ningún hueco.
Cuando no se conservan, cada posición abierta se reporta como un `gap`, con lo que mantenía, y deja de
contarse.

```json
"gaps": [1758333600000]
```

Un hueco no es un punto de la curva: la curva enumera su momento en `gaps`, y el `gaps` de la cuenta los
cuenta.

**La cuenta nombra lo que se perdió** en `lostPositions`: una entrada por posición, las más nuevas primero, con el
`instrument`, lo que mantenía (`base`), lo que había costado (`cost`) y cuándo (`lostAtMs`):

```json
"lostPositions": [{"instrument": "ETH/USDT", "base": 0.05948, "cost": 160.0, "lostAtMs": 1758333600000}]
```

Solo aparece cuando hay algo que nombrar, guarda las 100 más recientes (`gaps` las cuenta todas) y las posiciones
perdidas antes de que la plataforma empezara a conservar este dato no se nombran. La curva no nombra ningún par: en una
cuenta compartida, la curva de un instrumento tiene un `gaps` vacío. Con `output: mix` la señal correspondiente
nombra además el par y lo que se mantenía:

```json
{"type": "paper", "kind": "gap", "instrument": {"exchange": "binance", "segment": "spot", "symbol": "ETH/USDT"},
 "data": {"currency": "USDT", "base": 0.05948, "cost": 160.0}, …}
```

**Una promoción es un reinicio para el paper trading.** Cuando una ejecución en el sandbox se promueve a `live`, su cuenta de paper
vuelve a arrancar desde su registro, como tras un reinicio. Una posición abierta en ese momento puede perderse, y entonces se reporta
como un hueco, igual que en un reinicio; una orden aún no ejecutada no se traslada, y no se reporta. Lee `gaps` en lugar de dar por
hecho lo uno o lo otro.

**Un hint no es una orden ejecutada.** Los hints `BUY` y `SELL` de las señales de una ejecución dicen lo que pidió la estrategia, no lo que
ejecutó una cuenta. Un hint `BUY` seguido de un hint `SELL`, sin ninguna operación cerrada ni posición abierta detrás, puede venir
de una posición perdida en un hueco: el `SELL` entonces no encuentra nada que cerrar, no produce ningún elemento paper, y el hint se
publica igualmente. Compara el `eventTsMs` de los hints con los momentos de los `gaps` de la cuenta, que también son horas de mercado. Una
orden que rechaza la pool de un emulador `amm` tampoco se reporta, como [arriba](#execution-emulator). Un hint sobre un
instrumento [que quedó fuera por falta de importe](#funds-by-currency) no se ejecuta, y ese sí se reporta.

Una fuente que se [quita](live#attaching-and-detaching-a-source) mientras la ejecución sigue informa de un hueco de la misma
manera: cada posición que estaba abierta en uno de los instrumentos de esa fuente es un `gap` y deja de contarse, y las demás
posiciones de la ejecución no se tocan. En una ejecución `mix`, la señal correspondiente es la misma, con `"reason": "DETACHED"`
en su `data`.
