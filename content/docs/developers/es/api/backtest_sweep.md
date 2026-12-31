---
title: Barridos de parámetros
description: Ejecuta cuadrículas de parámetros, clasifica ensayos y valida resultados con pliegues walk-forward.
order: 5.4
upstreamRepository: QTSurfer/qtsurfer-api
upstreamCommit: a621fd7e89098259fae199b1071fc33163f5156f
upstreamPath: docs/backtest_sweep.md
lastUpdated: '2026-12-30T12:55:53Z'
---

Ejecuta una estrategia sobre una cuadrícula de parámetros en lugar de un único conjunto fijo de
valores, sondea una clasificación ordenada, valida opcionalmente al ganador fuera de muestra con
pliegues walk-forward, e inspecciona qué parámetros movieron realmente el objetivo.

Los seis endpoints comparten `{exchangeId}/{type}/executeSweep/{requestId}` (`requestId` es el
`jobId` de `POST /backtest/{exchangeId}/{type}/prepare` — un barrido reutiliza el mismo conjunto
de datos preparado, nunca uno nuevo). `{type}` es `ticker` o `kline`; un barrido kline, walk-forward
incluido, corre sobre barras de la cadencia con la que se preparó la petición (consulta
[Fuentes de datos](backtest_execute#data-sources)). `funding` se puede preparar pero aún no
barrer:

| Método | Ruta | Propósito |
|---|---|---|
| `POST` | `.../executeSweep/{requestId}` | Enviar un barrido |
| `POST` | `.../executeSweep/{requestId}/validate` | Comprobar un barrido sin ejecutarlo — consulta [Comprobar un barrido antes de ejecutarlo](#checking-a-sweep-before-running-it) |
| `GET` | `.../executeSweep/{requestId}/{sweepId}` | Sondear el progreso y la clasificación |
| `DELETE` | `.../executeSweep/{requestId}/{sweepId}` | Cancelar un barrido en curso |
| `GET` | `.../executeSweep/{requestId}/{sweepId}/sensitivity` | Marginales y mapas de calor |
| `GET` | `.../executeSweep/{requestId}/{sweepId}/runs/{runIx}/equityCurve` | La curva de un ensayo seleccionado — consulta la [guía compartida de curvas de equity](equity_curves#sweeps-select-retain-and-fetch-curves) |

Para ejecutar una misma cuadrícula sobre varios de tus conjuntos de datos a la vez y clasificar cada vector de parámetros teniendo en cuenta
todos ellos, consulta [Barrer una colección de conjuntos de datos](#sweeping-a-collection-of-datasets): tiene sus propias tres rutas,
`executeSweepGroup`, y cada conjunto de datos de un grupo es un barrido corriente, el de las rutas anteriores.

## Enviar un barrido

`POST .../executeSweep/{requestId}`

### Cuerpo de la petición — `ExecuteSweepRequest`

| Campo | Tipo | Por defecto | Notas |
|---|---|---|---|
| `strategyId` | string | — | obligatorio |
| `sweep` | [`SweepSpecRequest`](#sweep--sweepspecrequest) | — | obligatorio — la propia cuadrícula |
| `baseConfig` | [`SweepBaseConfig`](#baseconfig--sweepbaseconfig) | — | configuración de backtest compartida por todos los ensayos |
| `walkForward` | [`WalkForwardRequest`](#walk-forward-validation) | — | activa la validación fuera de muestra en lugar de un barrido plano |
| `equityCurve` | [`EquityCurveRequest`](equity_curves#sweeps-select-retain-and-fetch-curves) | `{mode: "auto"}`, que no retiene ninguna curva | selecciona las curvas de ensayo retenidas y su transformación de respuesta por defecto. Lo que conserva curvas es `topN` o `topPct`: con `auto`, igual que con `none`, ninguna fila tiene una |
| `storeSignals` | boolean | `false` | hoy no tiene efecto: un barrido no conserva señales de sus ejecuciones. Para leer las señales de una, envía sus `params` a [`execute`](backtest_execute#executing-a-backtest) con `storeSignals: true` |
| `shards` | entero ≥ 0 | `0` | número de shards horizontales solicitado; `0` lo elige automáticamente |
| `minTradeFloor` | entero ≥ 0 | `30` | los ensayos por debajo de este número de operaciones se marcan (`belowTradeFloor`) pero permanecen en los resultados |
| `offset` | string | — | adjunta todos los ensayos tarde: una duración después del primer punto de datos o una fecha y hora ISO-8601, tal como la admite un [backtest](backtest_execute#attaching-late-as-live-does) |
| `offsets` | array de string, 2–16 | — | ejecuta la cuadrícula en varios adjuntados tardíos en un solo barrido, cada valor tal como lo admite `offset`, y clasifica cada vector de parámetros por el peor de ellos. No con `offset` ni con `walkForward`; consulta [Varios desfases de adjuntado en un barrido](#several-attach-offsets-in-one-sweep) |
| `attachDelay` | string | `0s` | una duración desde el aviso hasta el primer punto de datos; se suma a `offset`, o a cada uno de `offsets` |
| `attachContext` | object | — | datos que la estrategia de cada ejecución lee en `onAttach`, como lee en vivo el `data` de un aviso: hasta 32 entradas, claves como `risk.score` o `delaySec` (de hasta 64 caracteres, con las mayúsculas tal como se envían), valores que son un texto, un número o un booleano. Un solo mapa para todo el barrido, con todos sus desfases y pliegues. `{}` o `null` equivale a omitirlo. Consulta [Datos del aviso en un barrido](#notice-data-in-a-sweep) |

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
| `initialFunding` | número > 0, o un objeto | `100` | [por moneda](#funds-by-currency) |
| `feeRate` | número ≥ 0 | `0.001` | |
| `buyFeeRate` / `sellFeeRate` | número ≥ 0 | — | sobrescribe `feeRate` por lado |
| `feeLeg` | `RECEIVED` \| `QUOTE` \| `BASE` | `RECEIVED` | |
| `entryPct` | número, 0 &lt; n ≤ 100 | — | parte de los fondos de la cuenta que bloquea cada entrada, en porcentaje. Omitido, una entrada bloquea todo lo que está libre. Un `lockPcnt` en los ejes del barrido, o en los `params` de un backtest individual, gana a este campo. `percentAmountToLock` es su nombre anterior, que se sigue aceptando; enviar los dos es un `400`. El [bloque `paper`](live_paper#starting-a-run-with-paper-trading) de una ejecución en vivo tiene un valor por defecto propio |
| `emulator` | objeto `{kind, params}` | — | cómo se ejecutan las órdenes, consulta [Emulador de ejecución](#execution-emulator) |

#### Importes por moneda

El mismo número es un capital muy distinto en instrumentos que cotizan en monedas distintas, así que `initialFunding`
también puede dar un importe para cada moneda de cotización, en la `baseConfig` de un backtest, de un barrido o de un
grupo:

```json
"baseConfig": {"initialFunding": {"USDT": 1000, "BTC": 0.02}}
```

Cada ejecución toma el importe de la moneda de cotización de su instrumento: 1000 USDT en `BTC/USDT`, 0.02 BTC en `ETH/BTC`.
No se convierte nada. Las monedas se comparan sin distinguir mayúsculas de minúsculas. Una petición que lee un instrumento
para cuya moneda el objeto no da importe es un `400` que nombra la moneda; un objeto vacío, una moneda dada dos veces o un
importe que no sea mayor que cero también son `400`. Un importe que ningún instrumento de la petición usa no cambia nada: es
la misma petición sin él.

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

Con `amm`, o `auto` en un DEX, deja fuera `feeRate`, `buyFeeRate`, `sellFeeRate` y `feeLeg`: las comisiones las fija la pool. `feeRate` en su valor por defecto y
`feeLeg` como `RECEIVED` o `QUOTE` se aceptan y no tienen efecto; cualquier `buyFeeRate` o `sellFeeRate`, cualquier otro `feeRate` y `feeLeg: BASE` son `400`.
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
| `landing` | `nextClose`, en un barrido, en `/execute` y en una ejecución paper | dónde se ejecuta una orden: el cierre de la barra siguiente; `worstOfNext`, el máximo de la barra siguiente para una compra y el mínimo para una venta, el peor precio que ofreció la barra siguiente; `nextOpen`; o `immediate`, al precio de la señal. Nómbralo para elegir otro; el emulador devuelto con el resultado lleva el valor con el que se ejecutó |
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
nuevo, que se calcula de nuevo. Un envío que llevaba un [`attachContext`](#notice-data-in-a-sweep) lo devuelve, con cada valor como texto, en el
primer nivel de esta respuesta.

Errores: `400` especificación inválida (incluida una lista `offsets` o un `attachContext` que no se pueden admitir), un `type` que aún no se puede barrer
(`funding`), o la cuadrícula expandida, multiplicada por sus desfases, excede el límite del servidor ·
`404` `requestId` no encontrado o expirado · `402` la estrategia usa los indicadores pro y tu plan no los incluye,
consulta [los indicadores pro y tu plan](/docs/strategies/qtscript#the-pro-indicators-and-your-plan) · `409` la estrategia, tal como se
compiló, ya no funciona con la versión actual de la plataforma (una versión quitó algo a lo que llama): no se encola
nada; registra la estrategia de nuevo y envíala otra vez · `429` capacidad de barridos o límite de concurrencia por
usuario alcanzado.

### Comprobar un barrido antes de ejecutarlo

`POST .../executeSweep/{requestId}/validate` toma el mismo cuerpo que el barrido y lo comprueba de la misma
manera, sin poner nada en marcha: no se encola nada y nada cuenta contra tu plan. Un cuerpo que el barrido
rechazaría se rechaza aquí con el mismo código de estado y el mismo mensaje. En caso contrario responde lo que el
barrido ejecutaría:

```json
{
  "totalRuns": 6,
  "gridSize": 3,
  "shards": 1,
  "offsets": ["10m", "20d"],
  "outOfRange": [
    {"offset": "20d", "reason": "The strategy would attach at 2026-11-21T00:00:00Z, after the data ends at 2026-11-11T00:00:00Z."}
  ]
}
```

| Campo | Notas |
|---|---|
| `totalRuns` | las ejecuciones que haría el barrido: la cuadrícula por sus desfases |
| `gridSize` | los vectores de parámetros de la cuadrícula |
| `shards` | las partes en que se dividiría para ejecutarse en paralelo (los pliegues, en un barrido walk-forward), tal como las informa `progress.shardCount` |
| `offsets` | los [desfases](#several-attach-offsets-in-one-sweep) del barrido, del menor al mayor; solo aparece cuando el cuerpo envía `offsets` |
| `outOfRange` | cada desfase que no deja nada que ejecutar, con el motivo que daría el barrido; vacío cuando no hay ninguno |

El barrido se detiene en el primer desfase fuera de los datos; esto los lista todos, para poder ajustarlos
de una vez. Un `200` no promete que el barrido vaya a ser aceptado: la capacidad y las ejecuciones que ya
tienes en marcha se cuentan solo cuando se envía.

## Sondear el progreso y la clasificación

`GET .../executeSweep/{requestId}/{sweepId}`

| Parámetro de consulta | Tipo | Por defecto | Notas |
|---|---|---|---|
| `objective` | `sharpe` \| `sortino` \| `pnl` \| `maxdd` | el objetivo propio del barrido | reordena la clasificación por un objetivo distinto al que se usó al enviarlo |
| `order` | `ranked` \| `natural` | `ranked` | `natural` devuelve todas las filas, sin truncar, en orden estable por `runIx` — úsalo para materializar filas de ensayo duraderas |
| `ranking` | `plateau` \| `raw` | `plateau` | cómo se ordena la vista `ranked`; se ignora cuando `order=natural` |
| `offset` | string | — | solo para un barrido enviado con [`offsets`](#several-attach-offsets-in-one-sweep): lee el barrido en este único desfase. Un valor que no es ninguno de los desfases del barrido es `400`. Sin efecto en un barrido enviado sin `offsets` |
| `rank` | métricas, separadas por comas | — | solo para un barrido enviado con `offsets`: ordena los vectores por [lo que hicieron a lo largo de sus desfases](#ranking-across-the-offsets) en lugar de por el peor de ellos |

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
| `attachContext` | los [datos del aviso](#notice-data-in-a-sweep) que cada ejecución del barrido dio a su estrategia, con cada valor como texto. Ausente cuando no llevaba ninguno |
| `runInfo` | qué produjo los resultados: las versiones del motor, de la API y del contrato, el emulador, el capital y las comisiones y una huella de la configuración, consulta [Información de la ejecución](#run-info). En todas las vistas del resultado |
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
| `completed`, `failed`, `cancelled` | cómo terminó el barrido, ejecución por ejecución: las ejecuciones con resultado (lo mismo que `done`), las que fallaron (abortaron, o estaban en un shard que falló; en un barrido `PARTIAL`, toda ejecución sin resultado) y las que no se ejecutaron porque el barrido se canceló (`0` hasta que un barrido cancelado se haya drenado). En un barrido terminado suman `total`. Ausentes en un barrido walk-forward |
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
      "sortino": 2.10, "pnl": 8.12, "pnlPct": 8.12, "cagr": 0.31,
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

##### Clasificar a lo largo de los desfases

El peor desfase pregunta cuán mal le puede ir a un vector. `?rank=` pregunta en cambio cómo le fue en todos ellos, con las métricas y
las reglas que [aplica un grupo a lo largo de los conjuntos de datos](#ranking):

`GET .../executeSweep/{requestId}/{sweepId}?rank=winRate,totalPnlPct,profitRatio`

- `rank` nombra una métrica o varias, la más importante primero. `winRate` es la proporción, entre los desfases en los que operó, de
  aquellos en los que ganó, `profitRatio` la suma de sus ganancias dividida por la suma de sus pérdidas, y `totalPnlPct` (o `total`) la suma de su
  `pnlPct`. Todas son descendentes, y las que quedan fuera resuelven los empates en ese orden. Cualquier otro nombre, o una métrica
  nombrada dos veces, es `400`.
- Los tres grupos de entradas se mantienen: un vector al que aún le falta un desfase, o abortado en alguno, no encabeza la
  clasificación por los desfases que sí tiene. Dentro de cada grupo, un vector que no operó en ningún desfase va el último.
- Cada entrada lleva las cifras en `acrossOffsets`: `{entries, wins, winRate, profitRatio, totalPnlPct}`. `winRate` se omite cuando no
  hay ninguna entrada, y `profitRatio` también cuando ninguna entrada perdió. Los campos propios de la entrada siguen siendo la fila de
  su peor desfase, así que su `winRate` de nivel superior sigue refiriéndose a las operaciones de esa ejecución.
- La respuesta devuelve `rank`, y `ranking` es `raw`: no se aplica ninguna puntuación de meseta sobre el orden que pediste.
- Se calcula al leer, así que no necesita nada en el envío. No tiene efecto con `?offset=`, con `order=natural` ni en un barrido
  enviado sin `offsets`, y en esos casos `rank` no está en la respuesta.
- Los desfases leen los mismos datos desde momentos distintos. `totalPnlPct` a lo largo de ellos compara vectores; no es la
  rentabilidad de una cartera.

##### Otras vistas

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
      "sortino": 1.18, "pnl": 3.01, "pnlPct": 3.01, "cagr": 0.11,
      "maxDdPct": 9.8, "trades": 64, "winRate": 0.531,
      "belowTradeFloor": false, "aborted": false, "runtimeMs": 790,
      "byOffset": [
        {"offset": "6m",  "attachedAt": 1765966562000, "runIx": 12,  "sharpe": 1.84, "sortino": 2.10, "pnl": 8.12,
         "pnlPct": 8.12, "cagr": 0.31, "maxDdPct": 6.4, "trades": 118, "winRate": 0.576,
         "belowTradeFloor": false, "aborted": false},
        {"offset": "10m", "attachedAt": 1765966802000, "runIx": 56,  "sharpe": 1.31, "sortino": 1.62, "pnl": 5.45,
         "pnlPct": 5.45, "cagr": 0.19, "maxDdPct": 7.9, "trades": 91, "winRate": 0.549,
         "belowTradeFloor": false, "aborted": false},
        {"offset": "14m", "attachedAt": 1765967042000, "runIx": 100, "sharpe": 0.92, "sortino": 1.18, "pnl": 3.01,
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

### Datos del aviso en un barrido

En vivo, un aviso puede llevar `data`, que la estrategia lee en `onAttach`
([Qué lee la estrategia de un aviso](signals#what-the-strategy-reads-from-a-notice)). Un barrido no tiene aviso, así que, como un
[backtest](backtest_execute#notice-data-in-a-backtest), toma los mismos datos de su petición:
`attachContext`, un mapa plano de una clave a un texto, un número o un booleano que la estrategia de cada ejecución lee en `onAttach` con `getData`, `hasData`,
`getDataCount` y `getDataKey` ([Java](/docs/strategies/java/strategy_coding#notice-data-in-a-backtest-or-a-sweep),
[QTScript](/docs/strategies/qtscript#notice-data-in-a-backtest-or-a-sweep)). Una estrategia que decide según `risk.score` se barre sobre su
cuadrícula con la puntuación que habría enviado un proveedor.

```bash
curl -X POST "https://api.qtsurfer.net/v1/backtest/user/ticker/executeSweep/$PREPARE_JOB_ID" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "strategyId": "2ul144qe9tlwzu5anhwvc6",
    "sweep": {"sampler": "grid", "objective": "sharpe",
              "params": {"riesgoMax": {"from": 40, "to": 90, "step": 10}}},
    "attachContext": {"risk.score": 72}
  }'
```

```json
{
  "sweepId": "swp_8a4d1f6c20b97e35",
  "requestId": "5ikYAMIO...",
  "totalRuns": 6,
  "gridSize": 6,
  "shards": 1,
  "seed": 487221,
  "queued": true,
  "attachContext": {"risk.score": "72"}
}
```

- **Los límites son los del `data` de un aviso.** Hasta 32 entradas; cada clave empieza por una letra y se compone
  de letras en mayúscula o minúscula, dígitos y `_`, con las partes separadas por `.` (`risk.score`, `delaySec`), de hasta 64 caracteres, y se conserva
  tal como se envió (dos claves que solo se distinguen por las mayúsculas, como `delaySec` y `delaysec`, son `400`); cada valor, un texto, un número o
  un booleano, de 1 a 256 caracteres una vez escrito como texto. Un mapa que se salga de cualquier límite es `400`: el mensaje dice
  qué falla y no se crea nada.
- **La estrategia lee texto, y la respuesta devuelve texto.** `72` y `72.0` son `"72"`, `true` es `"true"`: consulta
  [Los valores de `data`](signals#the-values-of-data). Así que `72` y `"72"` son el mismo barrido.
- **Un solo mapa para todo el barrido.** Todos los vectores de parámetros leen los mismos datos. Con
  [`offsets`](#several-attach-offsets-in-one-sweep) todos los desfases leen el mismo mapa, y la disposición de `runIx` no cambia.
  Con [`walkForward`](#walk-forward-validation) lo leen todos los pliegues, las ejecuciones dentro de muestra y la de fuera de muestra
  por igual. Los datos de una ejecución no son un parámetro y no pueden ser un eje: para comparar dos puntuaciones, envía dos barridos.
- **`{}` y `null` equivalen a omitirlo.** La estrategia no lee ningún dato, el `sweepId` es el que tendría el barrido sin el campo, y
  no se devuelve nada.
- **Es parte del barrido.** La misma cuadrícula con otro `attachContext` es otro barrido, y las mismas entradas en otro orden son el
  mismo. Un barrido sin `attachContext` conserva el `sweepId` que tenía antes de que existiera el campo.
- **Solo cambia lo que envías.** Los demás campos del contexto que recibe la estrategia (`getId()`, `getExchange()`,
  `getSegment()`, su instrumento) son los que un barrido le da hoy. Una ejecución del barrido lee lo que lee un
  [backtest](backtest_execute#notice-data-in-a-backtest) del mismo vector con el mismo `attachContext`, y los dos coinciden.
- **Se devuelve.** El `202` del envío y el [resultado](#polling-progress-and-the-leaderboard) llevan `attachContext` en el primer nivel,
  con cada valor como texto, y no llevan ninguno cuando el envío no llevaba ninguno.
- **Un grupo aún no lo admite.** [`executeSweepGroup`](#what-a-group-does-not-combine-yet) responde `400`.

### Información de la ejecución

Todo resultado dice qué lo produjo, en `runInfo`. Es el mismo bloque en el resultado de un [backtest](backtest_execute#run-info), en
todas las vistas del resultado de un barrido (la lista clasificada, `?offset=`, walk-forward) y en el resultado de un
[grupo](#reading-a-group). Un campo que no aplica se omite; ninguno es nunca `null`.

| Campo | Notas |
|---|---|
| `engineVersions` | las versiones del motor que calculó el resultado, siempre una lista, cada versión una sola vez, en orden ascendente de versión (una versión preliminar antes de su versión final, cada parte comparada como número). Más de una cuando las ejecuciones de un barrido, o los barridos de un grupo, se calcularon con más de una versión. Una lista vacía para un barrido que aún no ha producido ninguna ejecución. Una versión que el motor no puede determinar es `unknown`, y va la última |
| `apiVersion` | la versión de la API que aceptó la petición |
| `contractVersion` | la versión de este contrato que implementaba la API cuando aceptó la petición |
| `emulator` | el [emulador de ejecución](#execution-emulator) con el que operó la ejecución. Siempre presente: `{"kind": "classic"}` cuando la petición no nombró ninguno, que es la ejecución por defecto. En un barrido puede ser el emulador tal como lo nombró la petición hasta que ha terminado la primera ejecución, y desde entonces es el que resolvió el motor, con todos los valores por defecto rellenados |
| `economy` | el capital y las comisiones que usó la ejecución, con todos los valores por defecto rellenados: `funding` (en la moneda de cotización del instrumento, igual que `initialFunding`; un grupo cuyos conjuntos de datos empezaron con importes distintos no lo lleva aquí), `buyFee`, `sellFee`, `feeLeg` y `entryPct` (`100` cuando la petición no fijó ninguno, lo que bloquea todo lo que está libre). Las comisiones son las que se cobraron. Con el emulador `classic` (que es lo que representa `auto` con `venue: cex`) y su `feeModel` por defecto, `fixed`, son sus propios `buyFeeRate` y `sellFeeRate` cuando sus `params` los dan, y si no, la tasa que la ejecución tiene para ese lado. Con un `feeModel` que no tiene tasa por lado (`makerTaker`) no hay `buyFee` ni `sellFee`: los `params` del `emulator` llevan las comisiones. Un emulador que valora una pool trae sus propias comisiones, así que no tiene `buyFee` ni `sellFee` y su `feeLeg` es `QUOTE`. En un barrido, un campo que fija para cada ejecución un parámetro del plan del barrido (`lockPcnt`, `amnt`, `backtestFunding`, `backtestFeeRate`, `backtestBuyFeeRate`, `backtestSellFeeRate`, `backtestFeeLeg`) se omite: las ejecuciones difieren en él |
| `firstDataAt` | el instante del primer punto de datos que recibió la estrategia, en milisegundos epoch como `attachedAt`. Solo en el resultado de un [backtest](backtest_execute#run-info); un barrido y un grupo no lo llevan |
| `configHash` | una huella de la configuración: `sha256:` y 64 dígitos hexadecimales en minúsculas |

```json
"runInfo": {
  "engineVersions": ["x.y.z"],
  "apiVersion": "x.y.z",
  "contractVersion": "x.y.z",
  "emulator": {"kind": "classic"},
  "economy": {"funding": 100.0, "buyFee": 0.001, "sellFee": 0.001, "feeLeg": "RECEIVED", "entryPct": 100.0},
  "configHash": "sha256:0f2b8c6e4a1d93b7c5e0a8f4d2b6c1e97a3f5d8b0c2e4a6f8b1d3c5e7a9f0b24"
}
```

- **`configHash` dice si a dos resultados se les hizo la misma pregunta.** Se compone de la estrategia, los datos y su rango, el
  emulador, el capital, las comisiones y el tamaño de posición, el plan del barrido, la semilla y el mínimo de operaciones, el
  [`attachContext`](#notice-data-in-a-sweep), el desfase o los `offsets`, y los ajustes de walk-forward. Para un grupo, los conjuntos de
  datos que congeló (el conjunto de datos, su versión y su rango) ocupan el lugar de los datos únicos. Se compone de los valores que
  usó la ejecución y no del texto de la petición: omitir un ajuste que tiene un valor por defecto y enviar ese valor por defecto dan el
  mismo valor, y también dos peticiones que difieren en el orden de las claves. Las versiones del motor, de la API y del contrato no
  entran en él, así que una actualización no lo cambia por sí sola: un valor distinto tras una actualización significa que cambió un
  valor que usó la ejecución, como un valor por defecto que rellena la plataforma. `engineVersions` dice qué motor respondió. No
  depende de quién preguntó. No es una firma, y no dice nada del resultado en sí.
- **Un resultado anterior al bloque no lo tiene.** Un resultado que se vuelve a leer no cambia, salvo los `engineVersions` y el
  `emulator` de un barrido o un grupo mientras terminan sus ejecuciones.
- **El bloque de un grupo es el del grupo.** `engineVersions` lista todas las versiones que calcularon una ejecución de cualquiera de
  sus conjuntos de datos. El barrido propio de cada conjunto de datos, leído con su `sweepId`, tiene su propio `runInfo`.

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

El coste es la razón de que sea opcional: `folds × (tamaño de la cuadrícula + 1)` backtests, porque cada pliegue
ejecuta toda la cuadrícula sobre su propia ventana y luego una ejecución más, su ganador sobre la ventana siguiente. Así, 4 pliegues sobre
una cuadrícula de 500 puntos son 4 × 501 = 2004 ejecuciones donde el barrido plano son 500. Una petición en la que `folds × tamaño de la cuadrícula`
supera el techo de la plataforma para las ejecuciones de un barrido es un `400`.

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

Solo se cancela un barrido en curso. Un barrido que ya terminó se deja como terminó, y la respuesta lleva
cómo terminó, así que enviar la petición dos veces, o después de que el barrido acabara, no cambia nada:

```json
{"status": "COMPLETED", "sweepId": "swp_95e47a7f0966ce11"}
```

Errores: `404` barrido no encontrado o expirado, o enviado por otra cuenta.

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

## Barrer una colección de conjuntos de datos

Un vector de parámetros ajustado sobre un conjunto de datos encuentra lo que le va bien a ese conjunto de datos. Para saber si le va bien a
un tipo de mercado, ejecuta la misma cuadrícula sobre varios de tus [conjuntos de datos](datasets) y lee cada vector sobre todos ellos a la
vez: en cuántos operó, en cuántos ganó, y cómo se suman esas ganancias y pérdidas. `executeSweepGroup` lo hace en un solo envío. Ejecuta un
barrido corriente sobre cada conjunto de datos, con la misma cuadrícula, la misma semilla y la misma `baseConfig`, y responde con una sola
clasificación que puntúa cada vector de parámetros a lo largo de los conjuntos de datos.

| Método | Ruta | Propósito |
|---|---|---|
| `POST` | `/backtest/user/{type}/executeSweepGroup` | Enviar un grupo |
| `GET` | `/backtest/user/{type}/executeSweepGroup/{groupId}` | Sondear el progreso y la clasificación |
| `DELETE` | `/backtest/user/{type}/executeSweepGroup/{groupId}` | Cancelar el grupo |

`{type}` es `ticker` o `kline`, como en un backtest de un conjunto de datos: un grupo `kline` necesita que todos los conjuntos de datos
contengan `klines`, y un grupo `ticker` admite cualquiera de los dos ([qué conjuntos de datos se ejecutan con cada
`{type}`](datasets#which-datasets-run-under-which-type)). No se prepara nada de antemano y la ruta no lleva `requestId`: el envío prepara
él mismo cada conjunto de datos, con su propia cadencia, sobre todo el periodo de su versión actual. Los alcances son los de un barrido,
consulta [Autenticación y alcances](auth#the-scope-each-operation-requires).

### Enviar un grupo

`POST /backtest/user/{type}/executeSweepGroup`

#### Cuerpo de la petición — `ExecuteSweepGroupRequest`

| Campo | Tipo | Por defecto | Notas |
|---|---|---|---|
| `strategyId` | string | — | obligatorio |
| `sweep` | [`SweepSpecRequest`](#sweep--sweepspecrequest) | — | obligatorio — la cuadrícula, la misma para todos los conjuntos de datos, con una sola semilla para todos ellos |
| `baseConfig` | [`SweepBaseConfig`](#baseconfig--sweepbaseconfig) | — | configuración de backtest compartida por todos los ensayos de todos los conjuntos de datos |
| `equityCurve` | [`EquityCurveRequest`](equity_curves#sweeps-select-retain-and-fetch-curves) | `{mode: "auto"}`, que no retiene ninguna curva | qué ensayos conservan una curva, en el barrido de cada conjunto de datos. `topN` y `topPct` eligen los ensayos según la clasificación propia de cada conjunto de datos con `sweep.objective`, no según el [`rank`](#ranking) del grupo; con `auto`, igual que con `none`, ningún ensayo conserva una |
| `minTradeFloor` | entero ≥ 0 | `30` | como en un barrido, en el barrido de cada conjunto de datos |
| `shards` | entero ≥ 0 | `0` | número de shards solicitado para el barrido de cada conjunto de datos; `0` lo elige automáticamente |
| `collectionId` | string | — | ejecuta los conjuntos de datos de esta [colección](datasets#collections) que no hayas eliminado |
| `excludeDatasetIds` | array de string | — | conjuntos de datos de la colección que se dejan fuera. Solo con `collectionId` |
| `datasetIds` | array de string, al menos 2 | — | los conjuntos de datos que se ejecutan, nombrados uno a uno |
| `offset` | string | — | adjunta tarde todos los ensayos de todos los conjuntos de datos, tal como lo admite un [barrido](#a-sweep-that-attaches-late) |
| `offsets` | array de string, de 2 a 16 | — | ejecuta la cuadrícula en [varios adjuntados](#several-attaches-over-every-dataset) sobre cada conjunto de datos. No junto con `offset` |
| `attachDelay` | string | `0s` | una duración desde el aviso hasta el primer punto de datos; se suma a `offset` o a cada uno de los `offsets` |

Nombra los conjuntos de datos de **una sola** de estas dos maneras: `collectionId`, con `excludeDatasetIds` si quieres dejar algunos
fuera, o `datasetIds`. Enviar las dos, o ninguna, es `400`.

```bash
curl -X POST "https://api.qtsurfer.net/v1/backtest/user/ticker/executeSweepGroup" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "strategyId": "2ul144qe9tlwzu5anhwvc6",
    "sweep": {"sampler": "grid", "objective": "sharpe", "seed": 487221,
              "params": {"rsiPeriod": {"from": 7, "to": 28, "step": 1},
                         "useTrendFilter": {"values": [true, false]}}},
    "collectionId": "dc_3f9a1c2e7b0d4a5f",
    "excludeDatasetIds": ["ds_c41d07ab9e5f2638"],
    "offset": "7m"
  }'
```

```json
{
  "groupId": "grp_5d1e0b7c93a24f68",
  "queued": true,
  "datasets": [
    {"datasetId": "ds_3f9a1c2e7b0d4a5f", "versionId": "dsv_8e2b4f19c6a03d7e", "name": "BTC 1m",
     "instrument": "BTC/USDT", "from": "2026-03-01T00:00:00Z", "to": "2026-03-07T00:00:00Z",
     "requestId": "5ikYAMIO...", "sweepId": "swp_95e47a7f0966ce11"},
    {"datasetId": "ds_8e2b4f19c6a03d7e", "versionId": "dsv_1c7a90d2e48b3f56", "name": "ETH 1m",
     "instrument": "ETH/USDT", "from": "2026-03-01T00:00:00Z", "to": "2026-03-07T00:00:00Z",
     "requestId": "9fQb2LrD...", "sweepId": "swp_3c1b7e90a4d25f68"}
  ],
  "gridSize": 44,
  "totalRuns": 88,
  "seed": 487221,
  "offset": "7m",
  "attachDelay": "0s"
}
```

| Campo | Notas |
|---|---|
| `groupId` | da nombre al grupo en las rutas que lo leen y lo cancelan |
| `queued` | `false` cuando ya existía un grupo idéntico y esta llamada no creó nada |
| `datasets` | la [lista congelada](#the-frozen-list-of-datasets) |
| `gridSize` | los vectores de parámetros de la cuadrícula, los mismos en todos los conjuntos de datos |
| `totalRuns` | las ejecuciones de todo el grupo: `gridSize` por el número de conjuntos de datos, por los desfases si los hay |
| `seed` | la semilla efectiva, la misma para todos los conjuntos de datos |
| `offset`, `attachDelay` | el adjuntado que toma cada conjunto de datos, escrito de una única forma cada uno. Presentes solo cuando el envío los llevaba |
| `offsets` | los desfases en los que se ejecuta cada conjunto de datos, de menor a mayor. Presentes solo cuando el envío los llevaba, con `attachDelay` |

El `groupId` se deduce de lo que ejecuta el grupo: los conjuntos de datos y sus versiones, la estrategia, la cuadrícula y su semilla,
`baseConfig`, `minTradeFloor`, el adjuntado y el motor. El mismo envío otra vez responde con el mismo `groupId` y `queued: false` y no crea
nada. Nombrar los mismos conjuntos de datos con un `collectionId` o con `datasetIds`, o listar las exclusiones en otro orden, es el mismo
grupo; un conjunto de datos más o menos es otro grupo. A un envío sin `seed` se le da una nueva, así que es un grupo nuevo cada vez: reenvía
la `seed` que traía la respuesta para repetirlo. Tras una actualización del motor el mismo envío es un grupo nuevo, que se calcula de nuevo.

#### Elegir los conjuntos de datos

- `collectionId` selecciona todos los conjuntos de datos de la colección que no hayas eliminado. Un conjunto de datos de la colección que
  no se puede ejecutar no se omite: el envío es `400` y lo nombra, y lo dejas fuera con `excludeDatasetIds`.
- Un id de `excludeDatasetIds` que no está en la colección es `400`, para que un error de escritura no se tome por una exclusión.
- Una colección que no existe, o que no es tuya, es `404`, como en toda ruta que recibe una.
- Un grupo necesita al menos dos conjuntos de datos una vez quitadas las exclusiones. Para un solo conjunto de datos, envía un
  [barrido](#submitting-a-sweep).
- Cada conjunto de datos se ejecuta sobre todo el periodo de su versión actual: un grupo no tiene `from` ni `to`.

Se rechaza un conjunto de datos, con un `400` que nombra **todos** los que se rechazan y por qué, cuando:

- no existe, o no es tuyo;
- está eliminado;
- no tiene una versión actual lista;
- contiene el tipo de datos equivocado para `{type}`: un grupo `kline` sobre un conjunto de datos que no es `klines`;
- su periodo es más largo que el rango que tu plan permite sobre un conjunto de datos, `maxRangeDays` en
  [`GET /account`](account). Déjalo fuera, o ejecútalo por separado sobre un rango más corto.

No se crea nada cuando se rechaza cualquier conjunto de datos.

#### La lista congelada de conjuntos de datos

El envío resuelve la selección una sola vez y la congela: cada conjunto de datos como `{datasetId, versionId, name, instrument, from, to}`,
donde `versionId` es la versión actual del conjunto de datos en ese momento y `from` y `to` son el periodo completo de esa versión. La
lista va en orden ascendente de `datasetId`, sea cual sea el orden en que nombraste los conjuntos de datos y el orden en que los lista la
colección, y toda lectura del grupo responde con la misma lista en el mismo orden.

Se devuelve para que sepas qué cubren las cifras. Una colección sigue cambiando después de un envío: se añaden conjuntos de datos, se
sacan, se vuelven a subir. El grupo no. Ejecuta las versiones que congeló, un conjunto de datos añadido después a la colección no está en
él, y la misma colección enviada de nuevo es un grupo nuevo si sus conjuntos de datos no son los mismos.

Cada conjunto de datos dice además la `currency` en la que se cuenta, la moneda de cotización de su instrumento, y el
`funding` con el que empezó cada una de sus ejecuciones, cuando la moneda de cotización puede saberse por el instrumento.
`funding` se omite cuando el plan varía `backtestFunding`, ya que las ejecuciones no compartieron uno.

Cada conjunto de datos de la lista lleva `requestId` y `sweepId`: la preparación sobre la que corre el barrido propio del conjunto de datos
y el barrido mismo, uno corriente sobre toda la cuadrícula. Consulta [Ir al detalle de un conjunto de
datos](#drilling-down-into-one-dataset).

#### Adjuntarse tarde

`offset` y `attachDelay` se aplican a todos los conjuntos de datos, cada uno tal como los toma un [barrido](#a-sweep-that-attaches-late)
sobre ese conjunto de datos solo: una duración cuenta desde el primer punto de datos de los datos propios de cada conjunto de datos, y una
fecha y hora es el mismo instante para todos. Un adjuntado que cae fuera de los datos de cualquier conjunto de datos, una fecha y hora
anterior al comienzo de los datos de un conjunto de datos, por ejemplo, es `400` y nombra ese conjunto de datos; no se crea nada.

#### Varios adjuntados sobre todos los conjuntos de datos

`offsets` admite de 2 a 16 adjuntados, como [en un barrido](#several-attach-offsets-in-one-sweep): la cuadrícula entera se ejecuta en
cada uno de ellos sobre cada conjunto de datos, y el grupo pregunta qué parámetros se mantienen a lo largo de los conjuntos de datos **y**
de los momentos de adjuntado a la vez. Cuatro conjuntos de datos, cuatro vectores y cuatro desfases son 64 ejecuciones.

```json
{"datasetIds": ["ds_3f9a1c2e7b0d4a5f", "ds_8e2b4f19c6a03d7e"], "offsets": ["0s", "1m", "7m"], "attachDelay": "2s", "...": "..."}
```

Cada ejecución de un vector, una por conjunto de datos y desfase, cuenta en sus [cifras](#a-vector-across-the-datasets) como cuenta un
conjunto de datos en un grupo sin `offsets`: un vector que gana en los dos conjuntos de datos en `0s`, no cierra ninguna operación en `1m` y pierde en los dos en `7m` tiene
4 entradas y 2 ganancias sobre 6 ejecuciones. El vector lleva entonces `runs`, sobre cuántas se puntúa (esas 6), y `byDataset` tiene un elemento por conjunto de datos
y desfase, cada uno con su `offset`. `?offset=7m` en la lectura hace la clasificación solo de ese desfase. `progress` es siempre el del
grupo entero.

#### Comprobar un grupo antes de ejecutarlo

`POST /backtest/user/{type}/executeSweepGroup/validate` admite el mismo cuerpo y no arranca nada. Un cuerpo que el grupo rechazaría se
rechaza aquí con el mismo estado y el mismo mensaje, salvo en el caso de los adjuntados fuera de los datos de un conjunto de datos: el
grupo se rechaza por ellos, y esta ruta los lista todos.

```json
{
  "totalRuns": 12,
  "gridSize": 2,
  "datasets": [
    {"datasetId": "ds_3f9a1c2e7b0d4a5f", "versionId": "dsv_8e2b4f19c6a03d7e", "name": "BTC 1m",
     "instrument": "BTC/USDT", "from": "2026-03-01T00:00:00Z", "to": "2026-03-07T00:00:00Z"},
    {"datasetId": "ds_8e2b4f19c6a03d7e", "versionId": "dsv_1c7a90d2e48b3f56", "name": "ETH 1m",
     "instrument": "ETH/USDT", "from": "2026-03-01T00:00:00Z", "to": "2026-03-12T00:00:00Z"}
  ],
  "offsets": ["0s", "1m", "9d"],
  "outOfRange": [
    {"datasetId": "ds_3f9a1c2e7b0d4a5f", "offset": "9d",
     "reason": "The strategy would attach at 2026-03-10T00:00:00Z (offset 9d + attachDelay 0s), after the data ends; the data runs from 2026-03-01T00:00:00Z to 2026-03-07T00:00:00Z."}
  ]
}
```

`totalRuns` es lo que costaría el grupo, y `datasets`, los que congelaría ahora. Un `200` no promete que el grupo vaya a ser aceptado:
la capacidad y las ejecuciones que ya tienes en curso solo se cuentan cuando se envía.

Errores del envío: `400` una selección que no es exactamente una de las dos formas, un `excludeDatasetIds` sin `collectionId` o con un id que no está
en la colección, menos de dos conjuntos de datos, un conjunto de datos rechazado (arriba), `walkForward` o `attachContext`, una especificación de
barrido o un adjuntado inválidos (uno que cae fuera de los datos de alguno de los conjuntos de datos incluidos), un `type` que no se puede
barrer (`funding`), una cuadrícula por encima de los límites de un barrido, o un grupo por encima de los [límites de un
grupo](#limits-of-a-group) · `404` la colección no existe o no es tuya · `402` y `409` como en un [barrido](#submitting-a-sweep), para la
estrategia · `429` capacidad de barridos o tu límite de concurrencia alcanzado.

### Leer un grupo

`GET /backtest/user/{type}/executeSweepGroup/{groupId}`

| Parámetro de consulta | Tipo | Por defecto | Notas |
|---|---|---|---|
| `rank` | métricas, separadas por comas: `winRate`, `profitRatio`, `totalPnlPct` (o `total`) | `winRate` | el [orden](#ranking) de la clasificación, con la métrica más importante primero. Cualquier otro nombre, o una métrica nombrada dos veces, es `400` |
| `offset` | string | — | en un grupo con [`offsets`](#several-attaches-over-every-dataset), aquel del que se hace la clasificación. Uno que el grupo no tiene es `400`; se ignora en un grupo sin ellos |

La clasificación se ordena por las cifras propias del grupo, no por `sweep.objective`, que sigue
ordenando el barrido propio de cada conjunto de datos.

#### Respuesta — `ExecuteSweepGroupResult`

| Campo | Notas |
|---|---|
| `groupId` | |
| `status` | `RUNNING` \| `COMPLETED` \| `PARTIAL` \| `CANCELLED`, consulta [Estado de un grupo](#status-of-a-group) |
| `rank` | el orden en que está la clasificación: el `rank` pedido, o `winRate` |
| `datasets` | la [lista congelada](#the-frozen-list-of-datasets), y en cada conjunto de datos el `status` de su propio barrido (`RUNNING`, `COMPLETED`, `PARTIAL` o `CANCELLED`) y, cuando ese barrido no se completó, su `failReason` |
| `progress` | `{datasetsDone, datasets, runsDone, runsCompleted, runsFailed, runsCancelled, runs}`: los conjuntos de datos cuyo barrido ha terminado, de cualquier manera, sobre el total de ellos, y las ejecuciones terminadas sobre las de todo el grupo. `runsCompleted`, `runsFailed` y `runsCancelled` dicen cómo acabaron las ejecuciones de los conjuntos de datos cuyo barrido ha terminado: con resultado, fallidas, o no ejecutadas porque el barrido de ese conjunto de datos se canceló (todas sus ejecuciones). Cuando el barrido de todos los conjuntos de datos ha terminado, suman `runs` |
| `offsets`, `attachDelay` | los desfases del grupo y la demora que se suma a cada uno. Presentes solo cuando se envió con `offsets` |
| `offset` | el único desfase del que se hace la clasificación, cuando la consulta lo nombró |
| `leaderboardSize` | los vectores de parámetros que tienen resultado en al menos un conjunto de datos, antes de limitar la clasificación |
| `truncated` | `true` cuando la clasificación muestra menos vectores que `leaderboardSize`. Se limita como la vista clasificada de un barrido, y a menos vectores cuando cada uno tiene muchas ejecuciones; todas las filas de un conjunto de datos están en el barrido propio de ese conjunto de datos, con `order=natural` |
| `leaderboard` | array de [vectores](#a-vector-across-the-datasets), en el orden de `rank` |
| `runInfo` | qué produjo los resultados del grupo, consulta [Información de la ejecución](#run-info) |
| `failed` | solo cuando `status` es `PARTIAL`: un `{datasetId, reason}` por cada conjunto de datos cuyo barrido no se completó |

Un grupo desconocido, expirado o de otro usuario es `404`.

#### Un vector a lo largo de los conjuntos de datos

Cada entrada de la clasificación es un vector de parámetros, puntuado sobre los conjuntos de datos que tienen resultado para él:

| Campo | Notas |
|---|---|
| `rank` | la posición del vector en el orden de la respuesta, desde 1 |
| `gridIx` | la posición del vector en la cuadrícula, desde cero. La misma en todos los conjuntos de datos: es el `runIx` de la ejecución del vector en el barrido de cada uno, o su `vectorIx` en él con `offsets` |
| `params` | los valores de parámetros del vector |
| `datasets` | cuántos conjuntos de datos tienen resultado para el vector. Menos que los del grupo mientras se ejecuta, o cuando el barrido de un conjunto de datos terminó sin llegar al vector |
| `runs` | solo con [`offsets`](#several-attaches-over-every-dataset): sobre cuántas ejecuciones se puntúa el vector, una por conjunto de datos y desfase. Las cifras de abajo cuentan entonces ejecuciones donde dicen conjuntos de datos |
| `entries` | en cuántos de ellos **entró**: el vector cerró al menos una operación y su ejecución no abortó |
| `wins` | cuántas entradas ganaron: `pnlPct` por encima de cero. Una entrada exactamente en cero no cuenta como ganancia ni como pérdida |
| `winRate` | `wins` sobre `entries`. Ausente cuando el vector no tiene entradas (`entries: 0`) |
| `profitRatio` | la suma del `pnlPct` de las entradas que ganaron sobre el valor absoluto de la suma del `pnlPct` de las entradas que perdieron. Ausente cuando ninguna entrada perdió, y cuando el vector no tiene entradas (`entries: 0`) |
| `totalPnlPct` | la suma de `pnlPct` sobre las entradas, en porcentaje |
| `aborted` | `true` cuando la ejecución del vector abortó en cualquier conjunto de datos |
| `byDataset` | el resultado del vector en cada conjunto de datos que tiene uno, en el orden de `datasets`: `{datasetId, trades, entered, pnlPct, pnl, aborted}`, más `offset` con `offsets` |

- **Entrada.** Un conjunto de datos cuenta para un vector solo si el vector operó en él. Una posición que sigue abierta cuando terminan los
  datos, sin llegar a cerrarse, no es una operación a estos efectos, y la fila de una ejecución no indica que estuviera: una ejecución
  cuya única posición sigue abierta al final de los datos no tiene entrada en ese conjunto de datos. Una ejecución que abortó tampoco es
  una entrada, por mucho que operara antes.
- **`entered`** es esa regla, de un conjunto de datos en uno: `true` cuando la ejecución no abortó y cerró al menos una operación, de modo
  que las celdas de un vector con `entered: true` son sus `entries`. Con `entered: false`, el `pnlPct` y el `pnl` de la celda no son una
  ganancia ni una pérdida del vector: no operó en ese conjunto de datos, o su ejecución abortó.
- **El `winRate` de aquí no es el `winRate` de una fila.** En una [fila de un barrido](#leaderboard-rows--sweeprunrow) es la proporción de
  las operaciones de una ejecución que ganaron. En un grupo es la proporción de conjuntos de datos en los que el vector ganó.
- **`profitRatio`** es la suma de las ganancias sobre la suma de las pérdidas, en puntos porcentuales, a lo largo de las entradas. Está ausente
  cuando ninguna entrada perdió, porque no hay nada por lo que dividir: un vector que nunca perdió en ningún conjunto de datos en el que
  entró no tiene ratio, y se clasifica como el mejor. Un vector sin ninguna entrada tampoco tiene ratio, y no se clasifica como el mejor:
  [los vectores con una entrada van primero](#ranking). `entries` distingue un caso del otro.
- **Ningún campo de una entrada es nunca `null`.** El que no tiene valor se omite: `winRate` cuando `entries` es `0`, y `profitRatio`
  cuando `entries` es `0` o ninguna entrada perdió.
- **`totalPnlPct`** suma `pnlPct` solo sobre las entradas, en puntos porcentuales: no se compone.
- **Por qué `pnlPct` y no `pnl`.** Una colección mezcla instrumentos, y `pnl` está en la moneda de cotización de cada uno, así que no se
  puede sumar entre conjuntos de datos. `pnlPct` es un porcentaje de los fondos con los que empezó la ejecución,
  cada conjunto de datos respecto a los suyos, así que sí se puede. Toda suma de un grupo es de `pnlPct`. `pnl` está en `byDataset`, para
  leerlo conjunto por conjunto.

#### Orden de la clasificación

`rank` elige el orden de la clasificación. Nombra una métrica o varias separadas por comas, la más importante primero, todas
descendentes. Las métricas que deja fuera resuelven los empates, en el orden `winRate`, `profitRatio`, `totalPnlPct`:

| `rank` | Orden |
|---|---|
| `winRate` (por defecto) | `winRate`, luego `profitRatio`, luego `totalPnlPct` |
| `profitRatio` | `profitRatio`, luego `winRate`, luego `totalPnlPct` |
| `total` o `totalPnlPct` | `totalPnlPct`, luego `winRate`, luego `profitRatio` |
| `winRate,totalPnlPct` | `winRate`, luego `totalPnlPct`, luego `profitRatio` |

En todos los órdenes:

- Un vector con **al menos una entrada va antes que uno sin ninguna**.
- Un `profitRatio` ausente porque ninguna entrada perdió cuenta como el valor más alto: el vector que nunca perdió se clasifica por encima de
  todo vector con un ratio finito.
- Un vector que **abortó en cualquier conjunto de datos va el último**, después de todos los demás y sean cuales sean sus cifras. Los del
  final conservan entre sí el orden de las claves.
- `gridIx` ascendente resuelve el empate en todas las claves.

#### Estado de un grupo

| `status` | Cuándo |
|---|---|
| `RUNNING` | el barrido de algún conjunto de datos no ha terminado |
| `COMPLETED` | el barrido de todos los conjuntos de datos se completó |
| `PARTIAL` | el barrido de todos los conjuntos de datos ha terminado y al menos uno no se completó. `failed` nombra cada uno, con su motivo |
| `CANCELLED` | el grupo se canceló |

**Un grupo en ejecución agrega solo los conjuntos de datos que han terminado.** La clasificación cuenta un conjunto de datos cuando su
barrido ha terminado, y no antes: mientras el grupo está `RUNNING`, los `datasets` de cada entrada y `progress.datasetsDone` crecen a medida
que terminan los conjuntos de datos, y el orden puede cambiar cuando llegan los demás. Sondea hasta que `status` deje de ser `RUNNING` para
leer la clasificación de todo el grupo. Un conjunto de datos cuyo barrido terminó `PARTIAL` cuenta con las ejecuciones que terminó, así que
un vector al que no llegó tiene un conjunto de datos menos.

```json
{
  "groupId": "grp_5d1e0b7c93a24f68",
  "status": "COMPLETED",
  "rank": "winRate",
  "datasets": [
    {"datasetId": "ds_3f9a1c2e7b0d4a5f", "versionId": "dsv_8e2b4f19c6a03d7e", "name": "BTC 1m",
     "instrument": "BTC/USDT", "from": "2026-03-01T00:00:00Z", "to": "2026-03-07T00:00:00Z",
     "requestId": "5ikYAMIO...", "sweepId": "swp_95e47a7f0966ce11", "status": "COMPLETED"},
    {"datasetId": "ds_8e2b4f19c6a03d7e", "versionId": "dsv_1c7a90d2e48b3f56", "name": "ETH 1m",
     "instrument": "ETH/USDT", "from": "2026-03-01T00:00:00Z", "to": "2026-03-07T00:00:00Z",
     "requestId": "9fQb2LrD...", "sweepId": "swp_3c1b7e90a4d25f68", "status": "COMPLETED"},
    {"datasetId": "ds_c41d07ab9e5f2638", "versionId": "dsv_5b2e8c71a0d94f36", "name": "SOL 1m",
     "instrument": "SOL/USDC", "from": "2026-03-01T00:00:00Z", "to": "2026-03-07T00:00:00Z",
     "requestId": "c3VnT8xE...", "sweepId": "swp_a7d40e1b6c92f385", "status": "COMPLETED"}
  ],
  "progress": {"datasetsDone": 3, "datasets": 3, "runsDone": 132, "runsCompleted": 132, "runsFailed": 0, "runsCancelled": 0, "runs": 132},
  "runInfo": {
    "engineVersions": ["x.y.z"], "apiVersion": "x.y.z", "contractVersion": "x.y.z",
    "emulator": {"kind": "classic"},
    "economy": {"funding": 100.0, "buyFee": 0.001, "sellFee": 0.001, "feeLeg": "RECEIVED", "entryPct": 100.0},
    "configHash": "sha256:0f2b8c6e4a1d93b7c5e0a8f4d2b6c1e97a3f5d8b0c2e4a6f8b1d3c5e7a9f0b24"
  },
  "leaderboardSize": 44,
  "truncated": false,
  "leaderboard": [
    {
      "rank": 1, "gridIx": 30, "params": {"rsiPeriod": 22, "useTrendFilter": true},
      "datasets": 3, "entries": 3, "wins": 3, "winRate": 1,
      "totalPnlPct": 5.5, "aborted": false,
      "byDataset": [
        {"datasetId": "ds_3f9a1c2e7b0d4a5f", "trades": 58, "entered": true, "pnlPct": 1.9, "pnl": 1.9, "aborted": false},
        {"datasetId": "ds_8e2b4f19c6a03d7e", "trades": 41, "entered": true, "pnlPct": 1.2, "pnl": 1.2, "aborted": false},
        {"datasetId": "ds_c41d07ab9e5f2638", "trades": 73, "entered": true, "pnlPct": 2.4, "pnl": 2.4, "aborted": false}
      ]
    },
    {
      "rank": 2, "gridIx": 12, "params": {"rsiPeriod": 13, "useTrendFilter": true},
      "datasets": 3, "entries": 3, "wins": 2, "winRate": 0.667, "profitRatio": 3.75,
      "totalPnlPct": 3.3, "aborted": false,
      "byDataset": [
        {"datasetId": "ds_3f9a1c2e7b0d4a5f", "trades": 64, "entered": true, "pnlPct": 3.0, "pnl": 3.0, "aborted": false},
        {"datasetId": "ds_8e2b4f19c6a03d7e", "trades": 37, "entered": true, "pnlPct": -1.2, "pnl": -1.2, "aborted": false},
        {"datasetId": "ds_c41d07ab9e5f2638", "trades": 52, "entered": true, "pnlPct": 1.5, "pnl": 1.5, "aborted": false}
      ]
    },
    {
      "rank": 3, "gridIx": 7, "params": {"rsiPeriod": 10, "useTrendFilter": false},
      "datasets": 3, "entries": 2, "wins": 1, "winRate": 0.5, "profitRatio": 2.25,
      "totalPnlPct": 0.5, "aborted": false,
      "byDataset": [
        {"datasetId": "ds_3f9a1c2e7b0d4a5f", "trades": 0, "entered": false, "pnlPct": 0.0, "pnl": 0.0, "aborted": false},
        {"datasetId": "ds_8e2b4f19c6a03d7e", "trades": 33, "entered": true, "pnlPct": 0.9, "pnl": 0.9, "aborted": false},
        {"datasetId": "ds_c41d07ab9e5f2638", "trades": 29, "entered": true, "pnlPct": -0.4, "pnl": -0.4, "aborted": false}
      ]
    }
  ]
}
```

El ejemplo muestra tres de las 44 entradas de la clasificación. En la última el vector nunca operó en el primer conjunto de datos, así que
ese conjunto de datos no es una entrada: cuenta en `datasets` y `byDataset`, pero no en `entries`.

### Ir al detalle de un conjunto de datos

La clasificación del grupo dice qué vectores se mantienen en todos los conjuntos de datos, y nada sobre la curva de una ejecución concreta.
Para eso, cada conjunto de datos tiene su propio barrido corriente, y `requestId` y `sweepId` en su entrada de `datasets` lo abren con las
rutas de un [barrido](#polling-progress-and-the-leaderboard):

```bash
curl "https://api.qtsurfer.net/v1/backtest/user/ticker/executeSweep/$REQUEST_ID/$SWEEP_ID" \
  -H "Authorization: Bearer $TOKEN"
```

Es la clasificación completa del conjunto de datos, con sus puntuaciones de meseta, `pbo`, `deflatedSharpe` y todos los demás campos del
[resultado de un barrido](#response--executesweepresult), `order=natural` para todas las filas, su [sensibilidad](#parameter-sensitivity)
y, para los ensayos que conservaron una, su [curva de equity](equity_curves#sweeps-select-retain-and-fetch-curves).

La cuadrícula y la semilla son las mismas en todos los conjuntos de datos, así que un vector conserva su sitio: el `gridIx` de una entrada
del grupo es el `runIx` de la fila de ese vector en el barrido de cada conjunto de datos, y
`.../executeSweep/{requestId}/{sweepId}/runs/{gridIx}/equityCurve` es su curva en ese conjunto de datos, cuando se conservó una.

En un grupo con [`offsets`](#several-attaches-over-every-dataset) el vector tiene una fila por desfase en cada uno de esos barridos, y
`gridIx` es su `vectorIx`. El `runIx` que va en esa ruta es `offsetIx × gridSize + gridIx`: `offsetIx` es la posición del
desfase en `offsets` de la respuesta, desde cero, y `gridSize` está en la respuesta al envío. Con una cuadrícula de 4 y `offsets`
`["0s", "1m", "7m"]`, el vector con `gridIx` 2 es la ejecución 2 a `0s`, la 6 a `1m` y la 10 a `7m`. Con `gridIx` a secas solo se llega al
primer desfase.

### Cancelar un grupo

`DELETE /backtest/user/{type}/executeSweepGroup/{groupId}`

Cancela el grupo y el barrido de cada conjunto de datos que contiene. El grupo informa `status: CANCELLED` al instante.

```json
{"status": "cancelling", "groupId": "grp_5d1e0b7c93a24f68"}
```

Como en un [barrido individual](#cancelled-comes-before-the-sweep-has-drained), cancelar es una solicitud, no una parada: las ejecuciones
que ya estaban en curso siguen hasta terminar. Los conjuntos de datos cuyo barrido ya había terminado siguen en la clasificación, y los que
se cortaron no le aportan nada. Errores: `404` grupo no encontrado, expirado o que no es tuyo.

### Límites de un grupo

- **La cuadrícula de cada conjunto de datos** está sujeta a los límites de un barrido: el límite de cuadrícula de tu plan
  ([Qué tamaño puede tener una cuadrícula](#how-large-a-grid-may-be)) y el techo de la plataforma sobre las ejecuciones de un barrido.
  La cuadrícula es la misma para todos los conjuntos de datos, así que se comprueba una sola vez.
- **Los conjuntos de datos de un grupo**, y **las ejecuciones de todo el grupo**, los conjuntos de datos por la cuadrícula por los
  desfases, tienen cada uno un techo de la plataforma. Un grupo por encima de cualquiera de los dos es `400`, y el mensaje dice cuántos
  hay de cada uno y qué producto pidió. [Compruébalo antes](#checking-a-group-before-running-it) para saber lo que cuesta un grupo.
- **El periodo de un conjunto de datos** está sujeto al `maxRangeDays` de tu plan, ya que un grupo ejecuta cada conjunto de datos entero.
- **Concurrencia.** Un grupo cuenta como una de tus ejecuciones en curso (`maxExecute` en [`GET /account`](account)), por muchos conjuntos
  de datos que contenga; los barridos de sus conjuntos de datos no se cuentan uno a uno. Deja de contar cuando una lectura del grupo muestra
  que ha terminado, o cuando lo cancelas, así que lee un grupo hasta el final.

### Lo que un grupo aún no combina

`walkForward` y `attachContext` son `400` en un grupo: un grupo ejecuta cada conjunto de datos entero, y un
[`attachContext`](#notice-data-in-a-sweep) sería el mismo texto para todos ellos. Para validar un conjunto de datos fuera de muestra, o
ejecutarlo con el texto que llevó su aviso, envía un [barrido](#submitting-a-sweep) de ese conjunto de datos solo.

El grupo calcula las cifras de arriba y nada más. Las puntuaciones de meseta, `pbo` y `deflatedSharpe` se quedan en el barrido propio de
cada conjunto de datos.

## Visualizar a un ganador: curva de equity

La [guía compartida de curvas de equity](equity_curves) cubre los modos de retención de un
barrido, los punteros de la clasificación, los parámetros de consulta en el momento de la
lectura, las transformaciones de respuesta, los metadatos, el trazado, y la vía de reproducción
manual cuando no se retuvo la curva de un ensayo.