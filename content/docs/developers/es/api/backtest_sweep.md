---
title: Barridos de parámetros
description: Ejecuta cuadrículas de parámetros, clasifica ensayos y valida resultados con pliegues walk-forward.
order: 5.4
upstreamRepository: QTSurfer/qtsurfer-api
upstreamCommit: da9d00ab2d2846dac3d2db3f01c51fdccdef9606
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
muestreadores.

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
  "shards": 1,
  "seed": 487221,
  "queued": true
}
```

`queued: false` significa que ya existía un barrido idéntico y esta llamada no encoló un
duplicado — las peticiones de preparación y ejecución son idempotentes, indexadas por su cuerpo. El
`sweepId` también depende del motor: tras una actualización del motor el mismo cuerpo es un barrido
nuevo, que se calcula de nuevo.

Errores: `400` especificación inválida, un `type` que aún no se puede barrer (`funding`), o la
cuadrícula expandida excede el límite del servidor ·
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

`ranking=plateau` ordena por **puntuación de meseta** — el objetivo de la ejecución *peor* en el
vecindario inmediato de un punto de parámetros — en lugar del objetivo bruto, de modo que un pico
que no sobrevive a un pequeño desplazamiento de los parámetros ya no gana por defecto. Pasa
`ranking=raw` para el orden antiguo, sin ajustar.

### Respuesta — `ExecuteSweepResult`

| Campo | Notas |
|---|---|
| `status` | `RUNNING` \| `COMPLETED` \| `PARTIAL` \| `CANCELLED` |
| `ranking` | qué ordenación se aplicó **realmente** — no siempre la solicitada (un barrido sin cuadrícula almacenada no puede ordenarse por meseta y recae en `raw`) |
| `pbo`, `pboSplits` | probabilidad de sobreajuste del backtest, validación cruzada combinatoria simétrica sobre todo el barrido. `> ~0,5` → el barrido está seleccionando ruido. Presente solo cuando termina el último shard, y solo para un barrido sin walk-forward |
| `failReason` | por qué el barrido produjo menos de lo que debería — la causa reportada por el *primer* shard que falló, no una lista exhaustiva. Convierte una clasificación vacía con `done: 0` en una respuesta (por ejemplo, `"Failed to load/configure strategy"`) en lugar de un misterio |
| `progress` | [`SweepProgress`](#progress--sweepprogress) |
| `leaderboardSize` | total de filas disponibles actualmente |
| `truncated` | `true` solo cuando la vista `ranked` excede su límite de visualización |
| `leaderboard` | array de [`SweepRunRow`](#leaderboard-rows--sweeprunrow) |
| `walkForward` | presente solo para un barrido walk-forward — consulta [más abajo](#walk-forward-validation) |
| `emulator` | el [emulador de ejecución](#execution-emulator) tal como se aplicó, solo en un barrido que pidió uno |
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
| `params`, `sharpe`, `sortino`, `pnl`, `pnlPct`, `cagr`, `maxDdPct`, `trades`, `winRate` | los resultados propios del ensayo |
| `belowTradeFloor`, `aborted`, `runtimeMs` | |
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
| `rowsAnalysed` | filas disponibles en el momento del cálculo; crece mientras el barrido sigue en curso |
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