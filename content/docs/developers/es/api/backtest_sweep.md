---
title: Barridos de parámetros
description: Ejecuta cuadrículas de parámetros, clasifica ensayos y valida resultados con pliegues walk-forward.
order: 5.4
upstreamRepository: QTSurfer/qtsurfer-api
upstreamCommit: 52b72b30370b9bec7dee106975da35399f20854f
upstreamPath: docs/backtest_sweep.md
lastUpdated: '2026-12-14T00:18:39Z'
---

Ejecuta una estrategia sobre una cuadrícula de parámetros en lugar de un único conjunto fijo de
valores, sondea una clasificación ordenada, valida opcionalmente al ganador fuera de muestra con
pliegues walk-forward, e inspecciona qué parámetros movieron realmente el objetivo.

Los cinco endpoints comparten `{exchangeId}/{type}/executeSweep/{requestId}` (`requestId` es el
`jobId` de `POST /backtest/{exchangeId}/{type}/prepare` — un barrido reutiliza el mismo conjunto
de datos preparado, nunca uno nuevo). `{type}` es `ticker` o `kline`; un barrido kline, walk-forward
incluido, corre sobre barras de la cadencia con la que se preparó la petición (consulta
[Fuentes de datos](backtest_execute#data-sources)). `funding` se puede preparar pero aún no
barrer:

| Método | Ruta | Propósito |
|---|---|---|
| `POST` | `.../executeSweep/{requestId}` | Enviar un barrido |
| `GET` | `.../executeSweep/{requestId}/{sweepId}` | Sondear el progreso y la clasificación |
| `DELETE` | `.../executeSweep/{requestId}/{sweepId}` | Cancelar un barrido en curso |
| `GET` | `.../executeSweep/{requestId}/{sweepId}/sensitivity` | Marginales y mapas de calor |
| `GET` | `.../executeSweep/{requestId}/{sweepId}/runs/{runIx}/equityCurve` | La curva de un ensayo seleccionado — consulta la [guía compartida de curvas de equity](equity_curves#sweeps-select-retain-and-fetch-curves) |

## Enviar un barrido

`POST .../executeSweep/{requestId}`

### Cuerpo de la petición — `ExecuteSweepRequest`

| Campo | Tipo | Por defecto | Notas |
|---|---|---|---|
| `strategyId` | string | — | obligatorio |
| `sweep` | [`SweepSpecRequest`](#sweep--sweepspecrequest) | — | obligatorio — la propia cuadrícula |
| `baseConfig` | [`SweepBaseConfig`](#baseconfig--sweepbaseconfig) | — | configuración de backtest compartida por todos los ensayos |
| `walkForward` | [`WalkForwardRequest`](#walk-forward-validation) | — | activa la validación fuera de muestra en lugar de un barrido plano |
| `equityCurve` | [`EquityCurveRequest`](equity_curves#sweeps-select-retain-and-fetch-curves) | `{mode: "auto"}` | selecciona las curvas de ensayo retenidas y su transformación de respuesta por defecto |
| `storeSignals` | boolean | `false` | almacena señales de cada ensayo; deja `false` para barridos normales |
| `shards` | entero ≥ 0 | `0` | número de shards horizontales solicitado; `0` lo elige automáticamente |
| `minTradeFloor` | entero ≥ 0 | `30` | los ensayos por debajo de este número de operaciones se marcan (`belowTradeFloor`) pero permanecen en los resultados |
| `offset` | string | — | adjunta todos los ensayos tarde: una duración después del primer punto de datos o una fecha y hora ISO-8601, tal como la admite un [backtest](backtest_execute#attaching-late-as-live-does) |
| `offsets` | array de string, 2–16 | — | ejecuta la cuadrícula en varios adjuntados tardíos en un solo barrido, cada valor tal como lo admite `offset`, y clasifica cada vector de parámetros por el peor de ellos. No con `offset` ni con `walkForward`; consulta [Varios desfases de adjuntado en un barrido](#several-attach-offsets-in-one-sweep) |
| `attachDelay` | string | `0s` | una duración desde el aviso hasta el primer punto de datos; se suma a `offset`, o a cada uno de `offsets` |

#### `sweep` — `SweepSpecRequest`

| Campo | Tipo | Por defecto | Notas |
|---|---|---|---|
| `params` | mapa de string → [`SweepAxis`](#params--map-of-sweepaxis) | — | obligatorio, ≥ 1 entrada — un eje por parámetro barrido |
| `sampler` | `grid` \| `random` \| `lhs` | `grid` | `grid` ejecuta todas las combinaciones y está sujeto al límite de cuadrícula de tu plan, consulta [Qué tamaño puede tener una cuadrícula](#how-large-a-grid-may-be) |
| `objective` | `sharpe` \| `sortino` \| `pnl` \| `maxdd` | `sharpe` | |
| `samples` | entero ≥ 1 | — | número de muestras para `random`/`lhs`; se ignora con `grid` |
| `seed` | int64 | — | semilla de reproducibilidad. Si se omite → el servidor genera una (`L64X128MixRandom` de Java) y devuelve el valor efectivo en `ExecuteSweepAccepted.seed` |

##### `params` — mapa de `SweepAxis`

Cada propiedad de estrategia barrida obtiene un eje, expresado como un rango numérico o como una
lista explícita:

```json
"rsiPeriod":       {"from": 7, "to": 28, "step": 1},
"useTrendFilter":  {"values": [true, false]}
```

- **rango** — `from`, `to`, `step` (todos obligatorios, `step` > 0)
- **enumerado** — `values` (≥ 1 elemento, cada uno `number` o `boolean`)

##### Qué tamaño puede tener una cuadrícula

Un barrido con el muestreador `grid` ejecuta todas las combinaciones de sus ejes, y el número de
combinaciones es el producto de los tamaños de los ejes. Tu plan fija la cuadrícula completa más grande
que puede ejecutar: `maxSweepCartesian` en [`GET /account`](account), 100 en el plan gratuito y mayor en
los de pago. Una cuadrícula por encima de ese número se rechaza con `400`, y el mensaje pide el
muestreador `random` o `lhs`. Esos dos ejecutan solo `samples` combinaciones, sea cual sea el tamaño del
espacio del que muestrean, y no están sujetos al límite de cuadrícula del plan. Un techo de toda la
plataforma sobre el número de combinaciones de un barrido se aplica a todos los planes y a todos los
muestreadores. Con [`offsets`](#several-attach-offsets-in-one-sweep) ambos cuentan las ejecuciones: las combinaciones por el número de
desfases.

```json
"sweep": {"sampler": "random", "samples": 200, "params": {"rsiPeriod": {"from": 2, "to": 40, "step": 1},
                                                       "atrMultiplier": {"from": 0.5, "to": 5, "step": 0.1}}}
```

#### `baseConfig` — `SweepBaseConfig`

Se aplica de forma idéntica a todos los ensayos del barrido.

| Campo | Tipo | Por defecto | Notas |
|---|---|---|---|
| `initialFunding` | número > 0 | `100` | |
| `feeRate` | número ≥ 0 | `0.001` | |
| `buyFeeRate` / `sellFeeRate` | número ≥ 0 | — | sobrescribe `feeRate` por lado |
| `feeLeg` | `RECEIVED` \| `QUOTE` \| `BASE` | `RECEIVED` | |
| `percentAmountToLock` | número, 0 &lt; n ≤ 100 | — | |
| `emulator` | objeto `{kind, params}` | — | cómo se ejecutan las órdenes, consulta [Emulador de ejecución](#execution-emulator) |

#### Emulador de ejecución

Sin `emulator`, una orden se ejecuta al precio de la señal y paga las comisiones de arriba, sea cual sea su tamaño. Con él eliges
cómo se ejecutan las órdenes. Un emulador se aplica a todos los ensayos del barrido, walk-forward incluido. [`execute`](backtest_execute#executing-a-backtest)
acepta el mismo objeto en su `baseConfig`, así que una fila de un barrido así se reproduce enviándolo de nuevo. Una ejecución en vivo
lo acepta en su bloque [`paper`](live_paper#execution-emulator).

| `kind` | Para | Ejecuta |
|---|---|---|
| `classic` | cualquier mercado | al precio de la señal, con modelo de comisión y deslizamiento a elegir |
| `amm` | pools de DEX | contra la pool: cuanto mayor la orden, peor su precio; las comisiones de la pool, en el activo de cotización |
| `auto` | cuando conoces el mercado, no los detalles | `{venue: "cex"}` es `classic`; `{venue: "dex", protocol: "pumpCurve" \| "pumpSwap"}` es `amm` |

Con `amm`, o `auto` en un DEX, deja fuera `feeRate`, `buyFeeRate`, `sellFeeRate` y `feeLeg`: las comisiones las fija la pool. Una
tasa distinta de la predeterminada, o `feeLeg: BASE`, es `400`; los valores predeterminados se aceptan y no tienen efecto.
`initialFunding` va en el activo de cotización y aquí importa, porque el tamaño de una orden mueve su precio.

```json
"baseConfig": {"initialFunding": 1, "emulator": {"kind": "amm", "params": {"pool": "pumpCurve"}}}
```

El resultado trae `emulator` con todos los valores predeterminados rellenados; enviarlo de nuevo repite la ejecución.

**Parámetros de `classic`**

| Parámetro | Por defecto | Significado |
|---|---|---|
| `feeModel` | `fixed` | `fixed` (una tasa por lado) o `makerTaker` |
| `buyFeeRate` / `sellFeeRate` | las tasas de la ejecución | con `fixed` |
| `makerRate` / `takerRate` | — | obligatorios con `makerTaker` |
| `slippageBps` | `0` | puntos básicos que una ejecución se mueve en tu contra |

**Parámetros de `amm`**

| Parámetro | Por defecto | Significado |
|---|---|---|
| `pool` | — (obligatorio) | `pumpCurve` (la curva de bonding de pump.fun), `pumpSwap` o `constantProduct` |
| `landing` | `nextClose` en un barrido y en `/execute`; `worstOfNext` en una ejecución paper | dónde se ejecuta una orden: el cierre de la barra siguiente; `worstOfNext`, el máximo de la barra siguiente para una compra y el mínimo para una venta, el peor precio que ofreció la barra siguiente; `nextOpen`; o `immediate`, al precio de la señal. Nómbralo para elegir otro; el emulador devuelto con el resultado lleva el valor con el que se ejecutó |
| `maxSlippagePct` | sin límite | una orden cuyo precio medio sea peor que el de la señal en más de esto se rechaza y solo paga la comisión de red |
| `networkFee` | `0.000005` | comisión fija por orden, en SOL |
| `barPrice` | `average` | qué es el cierre de una barra: el precio medio de su último intercambio, o `spot` |
| `barVolume` | `quoteVolume` | qué columna contiene los SOL negociados en la barra: `quoteVolume`; `volume`, para velas cuyo `volume` es la cantidad en SOL; o `none`. Solo con `barPrice: average` |
| `graduation` | `refuse` | solo `pumpCurve`: cuando la curva se completa, rechazar sus órdenes (`refuse`) o seguir con ellas como una pool de PumpSwap (`continue`) |
| `decimals` | `6` | decimales del token |
| `totalSupply` | el de pump.fun | con el precio, la capitalización que elige el tramo de comisión de `pumpSwap` |
| `curveFeeBps` | `125` | comisión de `pumpCurve` |
| `feeTiers` | los tramos del programa | comisión de `pumpSwap` por capitalización en SOL, `fromMarketCap:bps,...`, ascendente desde 0 |
| `poolK` / `virtualQuote` | lo que entrega una curva de pump.fun | constante de la pool y reserva virtual de cotización de `pumpSwap` |
| `baseReserve` / `quoteReserve` / `feeBps` | reservas obligatorias, comisión `0` | solo `constantProduct` |

El precio de la pool se reconstruye a partir del precio de cada barra: los datos no necesitan ningún estado de la pool.

#### `equityCurve` — `EquityCurveRequest`

La selección, retención, valores por defecto de transformación, respuestas con puntero y
sobrescrituras en el momento de la lectura están documentados en la [guía compartida de curvas de
equity](equity_curves#sweeps-select-retain-and-fetch-curves).

### Ejemplo

```bash
curl -X POST "https://api.qtsurfer.net/v1/backtest/binance/ticker/executeSweep/$PREPARE_JOB_ID" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "strategyId": "2ul144qe9tlwzu5anhwvc6",
    "sweep": {
      "sampler": "grid",
      "objective": "sharpe",
      "params": {
        "rsiPeriod": {"from": 7, "to": 28, "step": 1},
        "useTrendFilter": {"values": [true, false]}
      }
    }
  }'
```

`ExecuteSweepAccepted` (`202`):

```json
{
  "sweepId": "swp_95e47a7f0966ce11",
  "requestId": "5ikYAMIO...",
  "totalRuns": 44,
  "gridSize": 44,
  "shards": 1,
  "seed": 487221,
  "queued": true
}
```

`gridSize` es el número de vectores de parámetros en que se expande la cuadrícula. `totalRuns` es el mismo número, salvo que el envío
llevara [`offsets`](#several-attach-offsets-in-one-sweep), que ejecutan cada vector una vez en cada desfase: entonces es `gridSize` por el
número de desfases. En un barrido [walk-forward](#walk-forward-validation) sigue siendo el tamaño de la cuadrícula, y
`walkForward.totalRuns` es lo que cuesta el barrido.

`queued: false` significa que ya existía un barrido idéntico y esta llamada no encoló un
duplicado — las peticiones de preparación y ejecución son idempotentes, indexadas por su cuerpo. El
`sweepId` también depende del motor: tras una actualización del motor el mismo cuerpo es un barrido
nuevo, que se calcula de nuevo.

Errores: `400` especificación inválida (incluida una lista `offsets` que no se puede admitir), un `type` que aún no se puede barrer
(`funding`), o la cuadrícula expandida, multiplicada por sus desfases, excede el límite del servidor ·
`404` `requestId` no encontrado o expirado · `402` la estrategia usa los indicadores pro y tu plan no los incluye,
consulta [los indicadores pro y tu plan](/docs/strategies/qtscript#the-pro-indicators-and-your-plan) · `409` la estrategia, tal como se
compiló, ya no funciona con la versión actual de la plataforma (una versión quitó algo a lo que llama): no se encola
nada; registra la estrategia de nuevo y envíala otra vez · `429` capacidad de barridos o límite de concurrencia por
usuario alcanzado.

## Sondear el progreso y la clasificación

`GET .../executeSweep/{requestId}/{sweepId}`

| Parámetro de consulta | Tipo | Por defecto | Notas |
|---|---|---|---|
| `objective` | `sharpe` \| `sortino` \| `pnl` \| `maxdd` | el objetivo propio del barrido | reordena la clasificación por un objetivo distinto al que se usó al enviarlo |
| `order` | `ranked` \| `natural` | `ranked` | `natural` devuelve todas las filas, sin truncar, en orden estable por `runIx` — úsalo para materializar filas de ensayo duraderas |
| `ranking` | `plateau` \| `raw` | `plateau` | cómo se ordena la vista `ranked`; se ignora cuando `order=natural` |
| `offset` | string | — | solo para un barrido enviado con [`offsets`](#several-attach-offsets-in-one-sweep): lee el barrido en este único desfase. Un valor que no es ninguno de los desfases del barrido es `400`. Sin efecto en un barrido enviado sin `offsets` |

`ranking=plateau` ordena por **puntuación de meseta** — el objetivo de la ejecución *peor* en el
vecindario inmediato de un punto de parámetros — en lugar del objetivo bruto, de modo que un pico
que no sobrevive a un pequeño desplazamiento de los parámetros ya no gana por defecto. Pasa
`ranking=raw` para el orden antiguo, sin ajustar.

### Respuesta — `ExecuteSweepResult`

| Campo | Notas |
|---|---|
| `status` | `RUNNING` \| `COMPLETED` \| `PARTIAL` \| `CANCELLED` |
| `ranking` | qué ordenación se aplicó **realmente** — no siempre la solicitada (un barrido sin cuadrícula almacenada no puede ordenarse por meseta y recae en `raw`) |
| `pbo`, `pboSplits` | probabilidad de sobreajuste del backtest, validación cruzada combinatoria simétrica sobre todo el barrido. `> ~0,5` → el barrido está seleccionando ruido. Presente solo cuando termina el último shard, y solo para un barrido sin walk-forward. Con `offsets` se calcula por desfase: el más alto en la vista `robust`, el propio de ese desfase con `?offset=` |
| `failReason` | por qué el barrido produjo menos de lo que debería — la causa reportada por el *primer* shard que falló, no una lista exhaustiva. Convierte una clasificación vacía con `done: 0` en una respuesta (por ejemplo, `"Failed to load/configure strategy"`) en lugar de un misterio |
| `progress` | [`SweepProgress`](#progress--sweepprogress) |
| `leaderboardSize` | total de filas disponibles actualmente |
| `truncated` | `true` solo cuando la vista `ranked` excede su límite de visualización |
| `leaderboard` | array de [`SweepRunRow`](#leaderboard-rows--sweeprunrow) |
| `walkForward` | presente solo para un barrido walk-forward — consulta [más abajo](#walk-forward-validation) |
| `emulator` | el [emulador de ejecución](#execution-emulator) tal como se aplicó, solo en un barrido que pidió uno |
| `view`, `offsets`, `gridSize`, `attaches` | solo para un barrido enviado con [`offsets`](#several-attach-offsets-in-one-sweep): `view` es `robust` o, con `?offset=`, `offset`; `offsets` son los del barrido, ordenados, cada uno escrito de una única forma; `gridSize` es el número de vectores de parámetros; `attaches` tiene un `{offset, attachedAt, pbo, pboSplits}` por desfase, en el orden de `offsets`, sin lo que aún no se conoce |
| `state` | la misma forma [`JobState`](backtest_execute#response--preparejobstate) que lleva el resultado de una ejecución simple — no una imitación, el mismo tipo. Ver más abajo cómo se relaciona con el `status` de arriba |

`state.status` es un **vocabulario distinto** del propio campo `status` del barrido de arriba
(`New` / `Started` / `Completed` / `Aborted` / `Failed`, derivado de él — `PARTIAL` y `CANCELLED`
se convierten ambos en `Aborted`, ya que el `PARTIAL` de un barrido ya es terminal, a diferencia
del `Partial` no terminal en el que puede estar un job simple). `state.completed` son ticks reales
procesados en un barrido plano; en un barrido walk-forward siempre vale `0`.

`state.size` es una estimación de partida — el rango solicitado frente a la cadencia objetivo de la
preparación, fijada antes de cargar dato alguno en lugar de medirse sobre él — tanto en una
ejecución simple como en un barrido plano, de modo que `completed / size` es una proporción de
progreso utilizable desde el momento en que arranca el job. El valor de un barrido plano es la suma
de la estimación propia de cada shard (el tamaño por ejecución de ese shard multiplicado por su
porción de vectores), la misma forma aditiva que ya usa `state.completed`. Un `0` significa que el
contexto de preparación del job es anterior a este campo, nunca un valor inventado ocupando el
lugar de uno real. En un barrido `walkForward`, `state.size` sigue valiendo siempre `0`, la misma
exclusión de alcance que `state.completed` ya tiene ahí — no construyas sobre él una barra de
progreso por pliegues.

#### `progress` — `SweepProgress`

Divide los shards (o, en un barrido walk-forward, los pliegues): cada unidad está terminada,
fallida, reintentándose, o aún sin empezar.

| Campo | Notas |
|---|---|
| `done`, `total` | filas/unidades completadas frente al total |
| `aborted` | **ejecuciones** individuales que se ejecutaron y abortaron (a nivel de fila) |
| `shardCount`, `pendingShards` | total de shards y los que aún quedan pendientes. En un barrido cancelado, `pendingShards: 0` es lo que indica que las ejecuciones en curso han terminado — consulta [`CANCELLED` llega antes de que el barrido se haya drenado](#cancelled-comes-before-the-sweep-has-drained) |
| `failedShards` | shards/pliegues completos que fallaron y **no** se reintentarán — distinto de `aborted`, que cuenta ejecuciones malas, no unidades ausentes |
| `retrying` | unidades cuyo último intento tuvo un error transitorio y están en cola para reintentar — todavía no es un fallo |
| `notStarted` | unidades que no han reportado nada; si persiste junto a un `stalledSeconds` en aumento, merece investigarse |
| `stalledSeconds` | segundos desde que algo avanzó por última vez; omitido en un barrido terminado |
| `etaSeconds` | segundos restantes aproximados. Es una estimación, no una cuenta atrás: puede quedarse corta además de larga, sobre todo en su primera cifra y en los últimos segundos, y larga cuando parte del barrido pasó tiempo esperando para reintentar. Omitido, nunca `0`, cuando no se puede calcular |

#### Filas de la clasificación — `SweepRunRow`

| Campo | Notas |
|---|---|
| `runIx` | índice determinista de base cero en la expansión de la cuadrícula, estable entre shards y ordenaciones |
| `rank` | presente solo en la vista `ranked` |
| `plateauScore`, `neighbourCount` | la puntuación de meseta es el objetivo del peor vecino; `neighbourCount: 0` significa que el punto no tenía vecinos con los que compararse — la puntuación no está respaldada, no confirmada. Léelos siempre juntos |
| `deflatedSharpe` | probabilidad de que el Sharpe de esta ejecución refleje una ventaja real y no la mejor tirada entre todos los vectores probados. `> ~0,95` sobrevive a la corrección por pruebas múltiples; `≤ 0,5` es indistinguible del mejor de un montón de lanzamientos de moneda. **Ausente, no cero**, cuando el estadístico no es calculable de forma significativa: una ejecución abortada, un barrido con demasiado pocos ensayos para establecer dispersión alguna, menos de 3 retornos por periodo, o una serie de retornos degenerada (casi constante) |
| `offset`, `attachedAt` | solo en un barrido enviado con [`offsets`](#several-attach-offsets-in-one-sweep): el desfase con el que se ejecutó la fila y el instante al que se resolvió (milisegundos epoch, presente una vez leídos los datos) |
| `vectorIx`, `offsetsDone`, `complete`, `byOffset` | solo en las entradas de la [vista `robust`](#reading-the-result): la posición del vector en la cuadrícula, los desfases para los que tiene resultado, si son todos, y su fila en cada uno |
| `params`, `sharpe`, `sortino`, `pnl`, `pnlPct`, `cagr`, `maxDdPct`, `trades`, `winRate` | los resultados propios del ensayo |
| `grossProfit`, `grossLoss`, `averageWin`, `averageLoss`, `payoffRatio`, `profitFactor`, `expectancy`, `recoveryFactor` | el resultado de las operaciones del ensayo, con las [reglas del backtest](backtest_execute): un ratio que no puede definirse está ausente. Un barrido ejecutado antes de que se calcularan estos campos no tiene ninguno de ellos |
| `belowTradeFloor`, `aborted`, `runtimeMs` | en una entrada `robust`, `belowTradeFloor` y `aborted` son `true` cuando cualquiera de los desfases del vector los tiene |
| `refusedOrders` | solo cuando el mercado simulado rechazó órdenes en esta ejecución: un `{reason, count, firstDetail}` por motivo. Un ensayo sin operaciones y sin `refusedOrders` decidió no operar; con él, sus órdenes se rechazaron (una compra [`amm`](#execution-emulator) a un precio que la pool no admite, por ejemplo) |
| `equityCurve` | presente cuando este ensayo completado tiene una curva retenida. Puede llevar solo una URL, o una URL más los puntos en línea; para distinguirlo mira `points`/`equities`, no la presencia del objeto o de la URL. Consulta [Curvas de equity](equity_curves#sweeps-select-retain-and-fetch-curves) |

### Ejemplo

```bash
curl "https://api.qtsurfer.net/v1/backtest/binance/ticker/executeSweep/$PREPARE_JOB_ID/$SWEEP_ID" \
  -H "Authorization: Bearer $TOKEN"
```

```json
{
  "status": "RUNNING",
  "ranking": "plateau",
  "progress": {
    "done": 31, "total": 44, "aborted": 0,
    "shardCount": 1, "pendingShards": 0,
    "failedShards": 0, "retrying": 0, "notStarted": 1,
    "etaSeconds": 12
  },
  "leaderboardSize": 31,
  "truncated": false,
  "leaderboard": [
    {
      "runIx": 12, "rank": 1,
      "params": {"rsiPeriod": 16, "useTrendFilter": true},
      "sharpe": 1.84, "plateauScore": 1.61, "neighbourCount": 6,
      "sortino": 2.10, "pnl": 812.40, "pnlPct": 8.12, "cagr": 0.31,
      "maxDdPct": 6.4, "trades": 118, "winRate": 0.576,
      "belowTradeFloor": false, "aborted": false, "runtimeMs": 842
    }
  ],
  "state": {
    "contextId": "swp_95e47a7f0966ce11",
    "status": "Started", "size": 0, "completed": 31,
    "startTime": "2026-03-18T13:21:28.958Z", "endTime": null
  }
}
```

Errores: `404` barrido no encontrado o expirado.

### Un barrido que se adjunta tarde

Con `offset` (y `attachDelay`), cada ensayo se adjunta donde lo haría un [backtest](backtest_execute#attaching-late-as-live-does) con los
mismos campos: en el primer punto de datos situado en el adjuntado o después, sin ver nada de lo anterior. Todos los ensayos de un
barrido se adjuntan en el mismo punto. Con `walkForward`, los pliegues dividen los datos desde el adjuntado en adelante. El envío
devuelve `offset` y `attachDelay` escritos de una única forma; el resultado añade `attachedAt` (milisegundos epoch) una vez leídos los
datos. Un `offset` es un adjuntado tardío: para ejecutar la misma cuadrícula en varios de ellos en un solo barrido, envía
[`offsets`](#several-attach-offsets-in-one-sweep).

### Varios desfases de adjuntado en un barrido

Una estrategia adjuntada tarde se encuentra con un mercado distinto en cada adjuntado, y una cuadrícula ajustada sobre un solo `offset`
encuentra los parámetros que van bien a ese momento. Envía `offsets` en lugar de `offset` para ejecutar la misma cuadrícula en varios
adjuntados en un solo barrido, y lee cada vector de parámetros por cómo le fue en el desfase que menos le convino. Una captura de un
token desde su primer segundo, con un proveedor que avala los tokens entre 6 y 14 minutos después de su nacimiento, se ejecuta en `6m`,
`10m` y `14m`.

```bash
curl -X POST "https://api.qtsurfer.net/v1/backtest/user/ticker/executeSweep/$PREPARE_JOB_ID" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "strategyId": "2ul144qe9tlwzu5anhwvc6",
    "sweep": {"sampler": "grid", "objective": "sharpe",
              "params": {"rsiPeriod": {"from": 7, "to": 28, "step": 1},
                         "useTrendFilter": {"values": [true, false]}}},
    "offsets": ["14m", "6m", "10m"],
    "attachDelay": "2s"
  }'
```

```json
{
  "sweepId": "swp_3c1b7e90a4d25f68",
  "requestId": "5ikYAMIO...",
  "totalRuns": 132,
  "gridSize": 44,
  "shards": 1,
  "seed": 487221,
  "queued": true,
  "offsets": ["6m", "10m", "14m"],
  "attachDelay": "2s"
}
```

Qué se acepta:

- `offsets` son de 2 a 16 valores, cada uno de los que admite `offset`: todos duraciones o todos fechas y horas ISO-8601, y una lista que
  mezcla las dos cosas es `400`. `0s` es un valor como cualquier otro, el primer punto de datos. `attachDelay` se suma a cada desfase.
- `offsets` junto con `offset` es `400`, y también lo es `offsets` con `walkForward`.
- Los desfases se ordenan por lo que resuelven, y dos formas de escribir un mismo valor (`90m`, `1h30m`) cuentan una vez. Los mismos
  desfases en otro orden o escritos de otra forma son el mismo barrido, y el envío los devuelve ordenados, cada uno de una única forma.
  Menos de dos valores distintos es `400`.
- Cada vector de parámetros se ejecuta una vez en cada desfase, sobre los mismos datos, así que el barrido hace tantas ejecuciones como el
  tamaño de la cuadrícula por el número de desfases: `totalRuns`, donde `gridSize` es la cuadrícula sola. El límite de cuadrícula de tu
  plan y el techo de la plataforma sobre las ejecuciones de un barrido cuentan ambos `totalRuns`, y un barrido que supere cualquiera de
  los dos es `400`, y dice cuántos vectores, desfases y ejecuciones pidió.
- `runIx` es `offsetIx × gridSize + vectorIx`: `offsetIx` es la posición del desfase en `offsets`, desde cero, y `vectorIx` la posición
  del vector en la cuadrícula, que es la misma en todos los desfases.
- Una fecha y hora anterior al comienzo de los datos, o un desfase más allá del final del rango, es `400`, como para `offset`. Un desfase
  que descartan los datos pero no su rango (una captura que termina antes) hace fallar el barrido antes de que empiece ninguna
  ejecución, y `failReason` nombra el desfase.

#### Leer el resultado

Por defecto el resultado es la vista `robust` (`view: "robust"`), que clasifica vectores de parámetros, no ejecuciones:

- Cada entrada de la clasificación es un vector. Sus campos propios son la fila del **peor desfase** del vector: el desfase donde puntuó
  peor en el objetivo, que es el Sharpe, Sortino o PnL más bajo y, para `maxdd`, la mayor caída. `runIx`, `offset` y `attachedAt` son los
  de esa fila, así que un cliente que lee solo los campos de nivel superior de una entrada lee una fila válida, y la peor. Un valor que
  no es un número cuenta como el peor.
- `byOffset` guarda la fila del vector en cada desfase que ha terminado, en el orden de `offsets`: `offset`, `attachedAt`, `runIx`,
  `sharpe`, `sortino`, `pnl`, `pnlPct`, `cagr`, `maxDdPct`, `trades`, `winRate`, `belowTradeFloor` y `aborted`. `vectorIx` es la posición
  del vector en la cuadrícula, `offsetsDone` los desfases para los que tiene resultado, y `complete` dice si son todos.
- `aborted` y `belowTradeFloor` son `true` en una entrada cuando cualquiera de sus desfases los tiene.
- El orden son tres grupos. Primero los vectores que terminaron en todos los desfases, luego los vectores a los que aún les falta alguno
  (`complete: false`, clasificados con los desfases terminados hasta ahora, así que pueden moverse cuando llegue el resto), y luego los
  vectores con una ejecución abortada en cualquier desfase. Dentro de un grupo el orden es el de `ranking`, sobre las filas del peor
  desfase. `rank` recorre los grupos en secuencia.
- `leaderboardSize` y `truncated` cuentan vectores. `deflatedSharpe` se calcula sobre las filas del peor desfase y se corrige por cada
  ejecución que hizo el barrido, los vectores por los desfases.
- `offsets`, `gridSize` y `attaches` están en el nivel superior, y `attaches` lleva el `attachedAt` de cada desfase y su propio `pbo` y
  `pboSplits`: el PBO se calcula sobre las ejecuciones de un solo desfase cada vez. El `pbo` de nivel superior es el más alto de ellos.
- `equityCurve` con `topN` o `topPct` elige vectores según esta clasificación, y un vector elegido conserva la curva de cada uno de sus
  desfases: el `runIx` de una fila de `byOffset` la abre, como [para cualquier ensayo](equity_curves#sweeps-select-retain-and-fetch-curves).

Otras dos vistas:

- `?offset=14m` lee el barrido solo en ese desfase (`view: "offset"`), como se leería un barrido enviado solo con ese `offset`: las filas
  de ese desfase, clasificadas con puntuaciones de meseta, `deflatedSharpe` sobre la cuadrícula de ese desfase y el `pbo` de ese desfase,
  con `offset` y `attachedAt` en el nivel superior. El valor se empareja por lo que resuelve (`90m` encuentra `1h30m`); uno que no es
  ninguno de los desfases del barrido es `400`, y el mensaje lista los desfases que sí lo son. Las filas conservan su `runIx`.
- `order=natural` sigue plano: una fila por ejecución, de todos los desfases, en `runIx` ascendente, y cada fila lleva su `offset` y su
  `attachedAt`.

```json
{
  "status": "COMPLETED",
  "view": "robust",
  "ranking": "plateau",
  "offsets": ["6m", "10m", "14m"],
  "attachDelay": "2s",
  "gridSize": 44,
  "attaches": [
    {"offset": "6m",  "attachedAt": 1765966562000, "pbo": 0.31, "pboSplits": 70},
    {"offset": "10m", "attachedAt": 1765966802000, "pbo": 0.38, "pboSplits": 70},
    {"offset": "14m", "attachedAt": 1765967042000, "pbo": 0.47, "pboSplits": 70}
  ],
  "pbo": 0.47,
  "pboSplits": 70,
  "progress": {
    "done": 132, "total": 132, "aborted": 0,
    "shardCount": 1, "pendingShards": 0,
    "failedShards": 0, "retrying": 0, "notStarted": 0
  },
  "leaderboardSize": 44,
  "truncated": false,
  "leaderboard": [
    {
      "runIx": 100, "rank": 1, "vectorIx": 12, "offsetsDone": 3, "complete": true,
      "offset": "14m", "attachedAt": 1765967042000,
      "params": {"rsiPeriod": 16, "useTrendFilter": true},
      "sharpe": 0.92, "plateauScore": 0.74, "neighbourCount": 6,
      "sortino": 1.18, "pnl": 301.20, "pnlPct": 3.01, "cagr": 0.11,
      "maxDdPct": 9.8, "trades": 64, "winRate": 0.531,
      "belowTradeFloor": false, "aborted": false, "runtimeMs": 790,
      "byOffset": [
        {"offset": "6m",  "attachedAt": 1765966562000, "runIx": 12,  "sharpe": 1.84, "sortino": 2.10, "pnl": 812.40,
         "pnlPct": 8.12, "cagr": 0.31, "maxDdPct": 6.4, "trades": 118, "winRate": 0.576,
         "belowTradeFloor": false, "aborted": false},
        {"offset": "10m", "attachedAt": 1765966802000, "runIx": 56,  "sharpe": 1.31, "sortino": 1.62, "pnl": 544.70,
         "pnlPct": 5.45, "cagr": 0.19, "maxDdPct": 7.9, "trades": 91, "winRate": 0.549,
         "belowTradeFloor": false, "aborted": false},
        {"offset": "14m", "attachedAt": 1765967042000, "runIx": 100, "sharpe": 0.92, "sortino": 1.18, "pnl": 301.20,
         "pnlPct": 3.01, "cagr": 0.11, "maxDdPct": 9.8, "trades": 64, "winRate": 0.531,
         "belowTradeFloor": false, "aborted": false}
      ]
    }
  ],
  "state": {
    "contextId": "swp_3c1b7e90a4d25f68",
    "status": "Completed", "size": 0, "completed": 132,
    "startTime": "2026-03-18T13:21:28.958Z", "endTime": "2026-03-18T13:21:51.204Z"
  }
}
```

### Una estrategia que hace `detach`

Una prueba cuya estrategia pide dejar su fuente con `detach` deja de leer ahí, como un [backtest](backtest_execute#a-strategy-can-end-its-backtest-early)
: su fila cuenta las operaciones de lo que leyó y se clasifica como cualquier otra. En un barrido de rejilla, `state.completed` suma los puntos de datos que
recibieron las pruebas, así que puede estar por debajo de `state.size` mientras el barrido está `COMPLETED`; `progress` cuenta pruebas y está completo de las dos maneras.

## Validación walk-forward

Añade `walkForward` al cuerpo de `executeSweep` para comprobar si los parámetros ganadores siguen
funcionando, no solo cuáles ganaron. Los datos se dividen en pliegues secuenciales; cada uno
optimiza la cuadrícula completa sobre su propia ventana y se puntúa **solo** en la ventana
inmediatamente posterior — datos sobre los que no se eligió a su ganador. Omite el bloque y nada
del barrido cambia, incluida la forma de la respuesta.

El coste es la razón de que sea opcional: `folds × totalRuns` backtests, así que 4 pliegues sobre
una cuadrícula de 500 puntos son 2004 ejecuciones donde el barrido plano son 500. Una petición que
exceda el presupuesto de barridos del servidor es un `400`.

### `WalkForwardRequest`

| Campo | Tipo | Por defecto | Notas |
|---|---|---|---|
| `folds` | entero ≥ 2 | — | obligatorio. 2 es un mínimo estructural, no una elección de ajuste: `paramDrift` compara los ganadores de pliegues consecutivos, y un único pliegue no tiene pareja con la que compararse |
| `inSamplePct` | entero, 10–90 | `66` | proporción de la sesión sobre la que optimiza cada pliegue; el resto es donde se puntúa a su ganador |

### Ejemplo

```bash
curl -X POST "https://api.qtsurfer.net/v1/backtest/binance/ticker/executeSweep/$PREPARE_JOB_ID" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "strategyId": "2ul144qe9tlwzu5anhwvc6",
    "sweep": {"sampler":"grid","objective":"sharpe",
              "params":{"rsiPeriod":{"from":7,"to":28,"step":1}}},
    "walkForward": {"folds": 4}
  }'
# → 202 {"sweepId":"swp_...","walkForward":{"folds":4,"inSamplePct":66,"totalRuns":92}}
```

`ExecuteSweepAccepted.walkForward` (`WalkForwardAccepted`: `folds`, `inSamplePct`, `totalRuns`)
confirma el plan de pliegues en el momento en que se acepta el barrido — antes de que termine
ningún pliegue — así que es seguro bifurcar la lógica mientras se sondea si un barrido es
walk-forward o una cuadrícula plana.

### Forma del resultado — `WalkForwardResult`

En `getSweepResult`, `ExecuteSweepResult.walkForward` está presente solo para un barrido
walk-forward, y su **presencia**, no su contenido, es lo que lo identifica como tal:

| Campo | Notas |
|---|---|
| `folds`, `inSamplePct` | pliegues solicitados y proporción dentro de muestra resuelta |
| `completedFolds` | pliegues terminados hasta ahora; `0` mientras el primero sigue en curso |
| `paramDrift` | distancia media normalizada en la cuadrícula entre ganadores de pliegues consecutivos. Bajo = el parámetro significa algo; ganadores que saltan por la cuadrícula en cada pliegue = el barrido está ajustándose al ruido. **Ausente no es cero** — se omite cuando no puede calcularse (menos de dos pliegues terminados), porque `0` es en sí misma una lectura con significado aquí |
| `results` | una [`WalkForwardFold`](#walkforwardfold) por cada pliegue completado, del más antiguo al más reciente |

#### `WalkForwardFold`

| Campo | Notas |
|---|---|
| `foldIx` | posición en la secuencia, del más antiguo al más reciente |
| `inSampleFrom`, `inSampleTo`, `outOfSampleTo` | índices de ventana dentro de la sesión preparada |
| `params` | el vector que ganó la ventana de optimización de este pliegue |
| `inSampleSharpe` | cómo puntuó ese ganador en la ventana sobre la que se eligió — solo está ahí para compararla con `outOfSample`, ya que cualquier cuadrícula produce un ganador halagador dentro de muestra |
| `outOfSample` | una fila [`SweepRunRow`](#leaderboard-rows--sweeprunrow) completa — el número honesto |
| `vectorsRun` | vectores evaluados dentro de muestra antes de elegir al ganador |

Cuando `walkForward` está presente, la `leaderboard` de nivel superior pasa a tener una fila por
pliegue completado — el ganador fuera de muestra de ese pliegue, con `runIx` llevando el índice
del pliegue en lugar de una posición en la cuadrícula — en lugar de una fila por punto de
parámetros. `ranking` es siempre `raw`, y no se reporta puntuación de meseta, DSR ni `pbo`: las
puntuaciones fuera de muestra ya son el número honesto.

## Sensibilidad de parámetros

`GET .../executeSweep/{requestId}/{sweepId}/sensitivity`

| Parámetro de consulta | Tipo | Notas |
|---|---|---|
| `objective` | `sharpe` \| `sortino` \| `pnl` \| `maxdd` | por defecto, el objetivo propio del barrido |
| `offset` | string | solo para un barrido enviado con [`offsets`](#several-attach-offsets-in-one-sweep): agrega las ejecuciones de este único desfase, emparejado por valor como en el resultado; un valor que no es ninguno de los desfases del barrido es `400`. Sin él, cada vector de parámetros cuenta una vez, en su peor desfase |

Agregado directamente a partir de las filas almacenadas del barrido — sin reejecución, sin
llamada al motor — así que funciona sobre un barrido todavía en curso (los agregados describen
entonces lo que haya terminado hasta el momento). Las ejecuciones abortadas se excluyen siempre:
una ejecución que lanzó una excepción no midió nada, y contarla como un mal resultado inventaría
evidencia contra un valor que nunca se probó de verdad. `404` si el barrido es desconocido o ha
expirado.

Una clasificación dice qué punto ganó; no puede decir si un eje importó en absoluto. La
sensibilidad responde a eso con dos vistas:

- **Marginal** — un eje, colapsando todos los demás: para cada valor, agrega todas las ejecuciones
  que lo usaron, cualesquiera que fueran los demás parámetros. Una marginal plana significa que el
  eje fue irrelevante en el rango barrido. Que `best`, `mean` y `worst` discrepen ya es en sí una
  señal — un `best` alto con un `mean` pobre solo funciona en compañía específica, una interacción
  invisible tras un único número.
- **Mapa de calor** — lo mismo, sobre un *par* de ejes, de modo que la interacción se hace visible
  directamente. Cuadrático en el número de ejes (`N` ejes → `N(N-1)/2` superficies), por lo que
  esto es un endpoint separado en lugar de campos en la respuesta de sondeo —
  `heatmapsTruncated: true` significa que al menos una superficie se dejó fuera para mantenerse
  dentro del presupuesto de respuesta.

### `SweepSensitivity`

| Campo | Notas |
|---|---|
| `rowsAnalysed` | filas disponibles en el momento del cálculo; crece mientras el barrido sigue en curso. Para un barrido enviado con `offsets` y sin `offset`, vectores en lugar de ejecuciones |
| `view`, `offset` | solo para un barrido enviado con `offsets`: `robust` (cada vector en su peor desfase de los terminados hasta ahora, dejando fuera el vector que tenga una ejecución abortada en cualquier desfase) u `offset`, con el `offset` pedido |
| `marginals` | array de `{param, points: [{value, count, best, mean, worst}]}` |
| `heatmaps` | array de `{paramA, paramB, cells: [{valueA, valueB, count, best, mean}]}` |
| `heatmapsTruncated` | `true` cuando se descartó una superficie de dos parámetros para mantenerse dentro del presupuesto |

### Ejemplo

```bash
curl "https://api.qtsurfer.net/v1/backtest/binance/ticker/executeSweep/$PREPARE_JOB_ID/$SWEEP_ID/sensitivity" \
  -H "Authorization: Bearer $TOKEN"
```

```json
{
  "sweepId": "swp_95e47a7f0966ce11",
  "status": "COMPLETED",
  "objective": "sharpe",
  "rowsAnalysed": 44,
  "marginals": [
    {
      "param": "rsiPeriod",
      "points": [
        {"value": 7,  "count": 4, "best": 0.94, "mean": 0.62, "worst": 0.31},
        {"value": 16, "count": 4, "best": 1.84, "mean": 1.53, "worst": 1.22},
        {"value": 28, "count": 4, "best": 0.77, "mean": 0.55, "worst": 0.28}
      ]
    }
  ],
  "heatmaps": [
    {
      "paramA": "rsiPeriod",
      "paramB": "useTrendFilter",
      "cells": [
        {"valueA": 16, "valueB": true, "count": 1, "best": 1.84, "mean": 1.84}
      ]
    }
  ],
  "heatmapsTruncated": false
}
```

Representado, `heatmaps[0]` de arriba se ve así (ilustrativo — la respuesta solo lleva los
números; trazarlos es cosa del cliente):

![Sharpe medio por rsiPeriod × useTrendFilter, un mapa de calor 8×2 con pico de 1,84 para rsiPeriod 16 con useTrendFilter true](/img/docs/sweep-sensitivity-heatmap.svg)

## Cancelar un barrido

`DELETE .../executeSweep/{requestId}/{sweepId}`

Solicita la cancelación entre vectores de parámetros — las filas ya completadas siguen siendo
legibles.

```json
{"status": "cancelling", "sweepId": "swp_95e47a7f0966ce11"}
```

Errores: `404` barrido no encontrado.

### `CANCELLED` llega antes de que el barrido se haya drenado

Cancelar es una solicitud, no una parada. El barrido informa `status: CANCELLED` (y `state.status:
Aborted`) en cuanto se acepta la solicitud, mientras las ejecuciones que ya estaban en curso siguen hasta
terminar. En esa ventana:

- `progress.pendingShards` es mayor que `0`;
- `progress.done` y la clasificación todavía pueden crecer después de que leas `CANCELLED` por primera vez;
- las filas que llegan tarde son ejecuciones reales y terminadas, no parciales.

Así que `CANCELLED` por sí solo no significa que la clasificación esté completa. Si guardas las filas, o
tratas toda ejecución que no tienes como «no ejecutada», sigue leyendo hasta que `progress.pendingShards`
sea `0`. La espera está acotada por lo que tarda una sola ejecución, así que dale un límite generoso en
lugar de esperar indefinidamente. Un barrido que termina `PARTIAL` ya es terminal cuando lo informa; esto
se aplica a `CANCELLED`.

## Visualizar a un ganador: curva de equity

La [guía compartida de curvas de equity](equity_curves) cubre los modos de retención de un
barrido, los punteros de la clasificación, los parámetros de consulta en el momento de la
lectura, las transformaciones de respuesta, los metadatos, el trazado, y la vía de reproducción
manual cuando no se retuvo la curva de un ensayo.