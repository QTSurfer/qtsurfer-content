---
title: Backtests
description: Prepara datos históricos, ejecuta una estrategia, sondea su resultado e inspecciona su curva de equity.
order: 5.3
upstreamRepository: QTSurfer/qtsurfer-api
upstreamCommit: a621fd7e89098259fae199b1071fc33163f5156f
upstreamPath: docs/backtest_execute.md
lastUpdated: '2026-12-31T16:16:57Z'
---

Prepara datos históricos, ejecuta una estrategia compilada contra ellos una vez, sondea el
resultado y traza la curva de equity. Para ejecutar la *misma* estrategia sobre una cuadrícula de
parámetros en su lugar, consulta [`docs/backtest_sweep.md`](backtest_sweep).

| Método | Ruta | Propósito |
|---|---|---|
| `POST` | `/backtest/{exchangeId}/{type}/prepare` | Preparar un conjunto de datos |
| `GET` | `/backtest/{exchangeId}/{type}/prepare/{jobId}` | Sondear el estado de la preparación |
| `POST` | `/backtest/{exchangeId}/{type}/execute` | Ejecutar una estrategia contra un conjunto preparado |
| `GET` | `/backtest/{exchangeId}/{type}/execute/{jobId}` | Sondear el resultado de la ejecución |
| `DELETE` | `/backtest/{exchangeId}/{type}/execute/{jobId}` | Cancelar una ejecución en curso |
| `GET` | `/backtests` | [Listar](#listing-your-backtests-and-sweeps) tus backtests, barridos y grupos de barridos |

`{type}` es el [`DataSourceType`](/docs/api): `ticker`, `kline` o `funding`.

## Dónde vive el estado de un job

Los tres endpoints de sondeo de jobs responden "¿ha terminado?, ¿ha fallado?" en sitios distintos,
porque cada uno devuelve su propio tipo de resultado. El estado en sí es el mismo vocabulario de
[`JobState`](#response--preparejobstate) (`New`, `Started`, `Completed`, `Aborted`, `Failed`) en
los tres:

| Sondeo | Lee el estado en | Notas |
|---|---|---|
| `GET .../prepare/{jobId}` | `status` | plano: la respuesta es un `PrepareJobState`, un `JobState` con el resumen de cobertura al lado |
| `GET .../execute/{jobId}` | `state.status` | anidado: la respuesta es un `BacktestJobResult`, `{state, results}`; un `202` con cuerpo vacío significa que todavía no se puede leer |
| `GET .../executeSweep/{requestId}/{sweepId}` | `state.status` | el barrido lleva además su propio `status` de primer nivel, pero en otro vocabulario (`RUNNING`, `COMPLETED`, `PARTIAL`, `CANCELLED`); lee `state` para los términos de los otros dos |

Un sondeador que sirva a los tres lee el estado anidado cuando hay un `state` y el plano cuando no lo hay (en Python):

```python
status = resp["state"]["status"] if "state" in resp else resp["status"]
```

Todo `200` de `execute` y de `executeSweep` lleva `state`, así que el `status` de primer nivel de un barrido nunca es el que se
lee, sea cual sea su vocabulario. Un `202` tiene el cuerpo vacío y ninguno de los dos: significa que vuelvas a preguntar, así que
compruébalo antes que esto.

## Fuentes de datos

| `{type}` | Preparar | Ejecutar | Barrido |
|---|---|---|---|
| `ticker` | sí | sí | sí |
| `kline` | sí | sí | sí |
| `funding` | sí | no | no |

Una petición `funding` a `execute` o `executeSweep` se rechaza con `400` antes de encolar nada, y
el mensaje nombra qué se puede ejecutar: `funding data can be prepared but not executed yet.
Sources that can be executed: ticker, kline`.

### Kline: tú eliges el ancho de la barra

Una ejecución kline lee barras exactamente de la `cadence` con la que preparaste — desde la más fina que incluye tu plan
(la de por defecto) hasta `1q`, las mismas etiquetas que para los tickers (entre ellas `5s`, `3m`, `8h` y
`1w`) — sea lo que sea que sugiera la propia estrategia. Por eso la misma estrategia se puede
ejecutar a varias cadencias preparando el rango una vez por cadencia. Una etiqueta que no sea un
número entero de segundos es `400` al preparar.

Las barras `1w` y `1q` se abren un lunes a las 00:00 UTC, dondequiera que la plataforma las construya: en una
ejecución sobre un exchange o sobre tus propios datos, y en una importación de velas. Una barra `1w` cubre la
semana que cubre la vela semanal de un exchange; `1q` son 13 de esas semanas (91 días), no un trimestre natural.

```bash
curl -X POST https://api.qtsurfer.net/v1/backtest/binance/kline/prepare \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"instrument":"BTC/USDT","from":"2026-03-14T10:00:00Z","to":"2026-03-14T16:00:00Z","cadence":"5m"}'
# → 202 {"jobId": "5ikYAMIO...", "cadence": "5m"}

curl -X POST https://api.qtsurfer.net/v1/backtest/binance/kline/execute \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"prepareJobId":"5ikYAMIO...","strategyId":"2ul144qe9tlwzu5anhwvc6"}'
```

### Kline sobre tus propios datos

Con `exchangeId: user`, una ejecución `kline` lee las barras de un conjunto de datos cuyo `type` es `klines`:
sus filas son las barras, con la cadencia propia del conjunto de datos salvo que prepares a un múltiplo
exacto más grueso de ella. Eso incluye un fichero que subiste, si contiene velas (`open`, `high`, `low` y
`close` en todas las filas y sin libro de órdenes): su `type` se lee de los datos cuando se ha ingerido, consulta
[Qué es el `type`](datasets#what-type-is). Un conjunto de datos de `type` `ticker` no tiene barras que dar, así
que su preparación `kline` es `400`, y nombra el tipo del conjunto de datos; ese mismo conjunto de datos
preparado como `ticker` se ejecuta como siempre. Consulta
[qué conjuntos de datos se ejecutan con cada `{type}`](datasets#which-datasets-run-under-which-type).

## Preparar datos

`POST .../prepare`

Encola una tarea de preparación sobre un rango de fechas y devuelve un `jobId` de inmediato;
sondea el `GET` de abajo hasta que termine. Los mismos parámetros → el mismo `jobId` (idempotente)
— las llamadas repetidas reutilizan el job existente en lugar de encolar trabajo duplicado.

### Cuerpo de la petición — `PrepareRequest`

Dos formas, según el segmento de ruta `exchangeId`:

| Campo | Tipo | Notas |
|---|---|---|
| `from`, `to` | string | obligatorio. ISO-8601, fecha ISO, o fecha ISO básica (`2024-12-14T23:59:59Z`, `2024-12-14`, `20241214`) |
| `instrument` | string | obligatorio **salvo** que `exchangeId` sea el valor reservado `user` |
| `datasetId` | string | **solo** para `exchangeId: user` — un conjunto de datos de `POST /datasets`, en lugar de `instrument` |
| `datasetVersionId` | string | **solo** para `exchangeId: user`, opcional — fija una versión pasada en lugar de la actual del conjunto de datos |
| `cadence` | cadena | opcional. Exchange gestionado, `ticker` o `funding`: uno de `1s`, `5s`, `1m`, `3m`, `5m`, `15m`, `30m`, `1h`, `2h`, `4h`, `8h`, `12h`, `1d`, `1w`, `1q` — por defecto la más fina que incluye tu plan ([Cadencias por plan](#cadences-by-plan)). Exchange gestionado, `kline`: las mismas etiquetas — el mismo defecto; cualquier otra etiqueta es `400`, y una que tu plan no incluye es `402`. `exchangeId: user`: por defecto es la propia cadencia descubierta de la versión del conjunto de datos, servida tal cual; se acepta cualquier cadencia igual o más gruesa que ella y múltiplo exacto suyo, incluso fuera de esa lista (por ejemplo `15s`), y un conjunto de datos `rt` se remuestrea a cualquier cadencia fija. Más fina que el origen, o que no sea múltiplo exacto, es `400` |

`exchangeId: user` está reservado para tus propios datos subidos — consulta
[`docs/datasets.md`](datasets).

### Cadencias por plan

Los datos que la plataforma guarda de un exchange se preparan, y se importan (consulta
[`docs/datasets.md`](datasets)), a las cadencias que incluye tu plan. **Esta tabla es el único
sitio que las lista;** el resto del contrato remite a ella.

| Plan | Cadencias | Por defecto |
|---|---|---|
| free | `3m`, `5m`, `15m`, `30m`, `1h`, `2h`, `4h` | `3m` |
| basic | esas, y `8h`, `12h`, `1d` | `3m` |
| pro | esas, y `1m`, `1w` | `1m` |
| elite | esas, y `1s`, `5s`, `1q`, y la tasa nativa de una fuente | `1s` |

Un plan incluye un conjunto, no «todo lo que es más grueso que la más fina»: `1d` no está en un plan free. Una petición
que no indica `cadence` recibe la de por defecto del plan, su cadencia más fina, y el `202` dice cuál
(`{"jobId": "…", "cadence": "3m"}`). Indicar una que tu plan no incluye es `402`, y el mensaje
la nombra y dice qué incluye el plan. La tasa nativa de una fuente (los swaps por operación de un pool, la
cadencia más fina que contiene un rango de un exchange) es solo para los planes cuya fila lo dice: una
importación de ella que no indica cadencia recibe esa, no la de por defecto ([`docs/datasets.md`](datasets)).

Tus propios datos no están sujetos a esta tabla: un conjunto de datos que subiste se prepara (`exchangeId: user`) a su
propia cadencia, o a cualquier otra más gruesa que sea múltiplo exacto de ella, sea cual sea el plan.

### Ejemplo

```bash
curl -X POST https://api.qtsurfer.net/v1/backtest/binance/ticker/prepare \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"instrument":"BTC/USDT","from":"2026-03-14","to":"2026-03-15"}'
# → 202 {"jobId": "5ikYAMIO...", "cadence": "3m"}   (un plan free: sin cadencia indicada, así que la más fina)
```

Errores: `400` petición inválida, `from` anterior a la ventana de retención, `to` en el futuro, una
`cadence` de `kline` que no es una cadencia de kline, o
(para `exchangeId: user`) la subida del conjunto de datos no ha terminado de ingerirse /
`cadence` más fina que la cadencia descubierta del conjunto de datos / una preparación `kline` sobre un
conjunto de datos que no es `klines` / el rango excede el límite de tu plan · `402` `cadence` no es una de las de tu plan ([Cadencias por plan](#cadences-by-plan)) —
no aplica a `exchangeId: user` · `404` exchange/tipo no encontrado, o (para `exchangeId: user`) `datasetId`/
`datasetVersionId` no existe o no es tuyo · `429` plataforma al límite de capacidad o demasiados backtests
activos — no aplica a `exchangeId: user`, que lee un fichero ya ingerido en lugar de usar
capacidad de la plataforma.

## Sondear el estado de la preparación

`GET .../prepare/{jobId}`

Una preparación de un solo instrumento siempre es terminal (`status: Completed`) — decide a
partir de `coverageRatio` (por ejemplo, ejecuta en cuanto supere un umbral elegido; contra un
conjunto de datos `rt`, que no tiene ratio, a partir de `dataFrom`/`dataTo`) en lugar de
sondear a la espera de horas ausentes que quizá nunca lleguen. Una hora ausente normalmente
significa baja actividad, no datos perdidos.

### Respuesta — `PrepareJobState`

La forma `JobState` (`contextId`, `status`, `statusDetail`, `size`, `completed`, `startTime`,
`endTime`) más un resumen de cobertura. **Dos formas de cobertura**, según sea exchange o
conjunto de datos:

| Campo | Notas |
|---|---|
| `dataFrom`, `dataTo` | rango de datos disponible. Presente en ambos casos |
| `coverageRatio` | `0`–`1`. Exchange gestionado: `hoursWithData / totalHours`. Conjunto de datos (`exchangeId: user`): `rows / expectedStepsAtCadence` sobre el rango propio de la versión del conjunto de datos, repitiendo lo que calculó la ingesta una vez. **Ausente para un conjunto de datos `rt`** — sin paso fijo, no hay número de filas esperado |
| `totalHours`, `hoursWithData` | solo exchange gestionado — ausente en una preparación respaldada por un conjunto de datos |
| `hoursWithoutData` | solo exchange gestionado — una entrada por cada hora vacía: `{hour, expected, rationale}`. `rationale` es `pending_conversion` (un nuevo sondeo puede rellenarla), `low_activity`, o `unknown` |
| `cadence`, `gaps`, `largestGapSteps` | solo respaldado por conjunto de datos — la cadencia propia descubierta de la versión del conjunto de datos (una cuadrícula fija o `rt`, consulta [`docs/datasets.md`](datasets)), y su número/tamaño de huecos a esa cadencia. `gaps`/`largestGapSteps` son `0` para `rt` |

### Ejemplo

```bash
curl https://api.qtsurfer.net/v1/backtest/binance/ticker/prepare/$PREPARE_JOB_ID \
  -H "Authorization: Bearer $TOKEN"
```

```json
{
  "contextId": "ctx_0bjmoxd4vahkgc0hnvdldh",
  "status": "Completed",
  "size": 0,
  "completed": 24,
  "startTime": "2026-04-14T15:00:00Z",
  "endTime": "2026-04-14T15:00:01Z",
  "dataFrom": "2026-04-14T13:00:00Z",
  "dataTo": "2026-04-14T15:30:05Z",
  "coverageRatio": 0.994,
  "totalHours": 168,
  "hoursWithData": 167,
  "hoursWithoutData": [
    {"hour": "2026-04-14T02:00:00Z", "expected": 0, "rationale": "low_activity"}
  ]
}
```

## Ejecutar un backtest

`POST .../execute`

Ejecuta la estrategia identificada por `strategyId` sobre los datos de `prepareJobId`; el
instrumento y el rango de fechas se recuperan del job de preparación, no se vuelven a enviar.
Funciona igual para una preparación respaldada por un conjunto de datos. El mismo
`(prepareJobId, strategyId, storeSignals, equityCurve, baseConfig, params, offset, attachDelay, attachContext)` → el mismo `jobId`
(idempotente) mientras la plataforma lo calcula con el mismo motor; tras una actualización del motor
es un job nuevo, que se calcula de nuevo. Dos vectores de `params` distintos sobre la misma
preparación son dos jobs distintos, y `9` y `9.0` son el mismo. Un [`attachContext`](#notice-data-in-a-backtest), cuando lo
envías, también es parte del job, y una petición sin él tiene el `jobId` de siempre.

**Un backtest corre sobre un instrumento**: el que nombró la preparación, o el propio del conjunto de datos. La
estrategia recibe los ticks de ese instrumento y de ningún otro: `getInstruments()` solo lo lista, así que otro
instrumento que la estrategia acepte nunca recibe ticks ni tiene indicadores. Una estrategia que opera solo otro
instrumento termina igualmente `Completed`, no como error, sin operaciones ni métricas. Una estrategia cuya lógica abarca
varios instrumentos, leyendo los indicadores de los demás o con un arbitraje triangular con una pata en cada par, no puede
probarse en backtest tal como corre en vivo. Una ejecución en vivo es distinta: su fuente admite varios instrumentos.

Acepta opcionalmente `params`: propiedades de estrategia para esta única ejecución, aplicadas sin
recompilar. Úsalo para volver a ejecutar una fila de un barrido como un resultado de backtest
normal con el vector de parámetros que elijas — por ejemplo, cuando necesitas el resultado del
backtest simple junto a la curva del barrido (consulta
[`docs/backtest_sweep.md`](backtest_sweep)). Compila la estrategia una vez, llama a este endpoint N
veces con distintos `params`, y cada respuesta incluye la curva en las mismas condiciones que
cualquier otro backtest simple. Es una ejecución independiente, no una repetición del ensayo del
barrido, pero las dos vías están fijadas para coincidir en todas las métricas de la clasificación
para un mismo vector. Trata una diferencia como un fallo que merece reportarse, no como
comportamiento esperado. Lo mismo vale para un barrido enviado con un [`emulator`](backtest_sweep#execution-emulator):
envía el mismo `baseConfig.emulator` y la fila se reproduce.

Acepta opcionalmente `baseConfig`: ajustes de capital, comisión y tamaño de posición, con la misma
forma [`SweepBaseConfig`](backtest_sweep#baseconfig--sweepbaseconfig) que acepta `executeSweep` —
envía el mismo objeto a cualquiera de los dos endpoints. Este endpoint tiene una única tasa de
comisión efectiva, no las dos patas independientes de compra/venta de un barrido: un `baseConfig`
que resuelva en tasas de compra/venta distintas, o que fije un `feeLeg` distinto del predeterminado,
se rechaza con `400` en vez de colapsarse silenciosamente a un lado. Omítelo para ejecutar con los
valores por defecto de la plataforma (`initialFunding: 100`, `feeRate: 0.001`). Un
[`emulator`](backtest_sweep#execution-emulator) en `baseConfig` elige cómo se ejecutan las órdenes de la
ejecución, el mismo objeto que acepta un barrido, y el resultado lo devuelve con todos los valores por defecto
rellenados. Con `amm`, o `auto` en un DEX, las comisiones las fija la pool: deja fuera `feeRate`, `buyFeeRate`, `sellFeeRate` y `feeLeg`.
`feeRate` en su valor por defecto y `feeLeg` como `RECEIVED` o `QUOTE` se aceptan y no tienen efecto, que es lo que permite que el mismo
`baseConfig` vaya a `execute` y a `executeSweep`; cualquier `buyFeeRate` o `sellFeeRate`, cualquier otro `feeRate` y `feeLeg: BASE`
son `400`.

```json
"baseConfig": {"initialFunding": 1, "emulator": {"kind": "amm", "params": {"pool": "pumpCurve"}}}
```

`initialFunding` también puede ser [un importe por moneda de cotización](backtest_sweep#funds-by-currency), y la ejecución
toma el de su instrumento.

La cuenta empieza con `initialFunding` y durante la ejecución no entra ni sale nada más: no hay ingresos ni retiradas, así que no
se puede representar un plan que añade dinero cada mes. Aportar todo el plan desde el principio mide otra cosa, una cuenta
financiada una sola vez.

Las órdenes que quedan en reposo en el mercado (una orden límite, un stop, una orden a mercado que un emulador
hace aterrizar en un dato posterior) se ejecutan contra los datos que siguen, como en un barrido.

### Una estrategia puede terminar su backtest antes

Una estrategia que pide dejar su fuente con `detach` ([QTScript](/docs/strategies/qtscript#a-strategy-that-leaves-a-source), [Java](/docs/strategies/java/strategy_coding#attaching-and-detaching-a-source))
detiene ahí el backtest: no se lee el dato posterior a ese punto, a `onDetach` se le dice `STRATEGY` y el job termina `Completed` con los resultados de
lo que la estrategia leyó. Su `state.completed` es el número de puntos de datos que recibió la estrategia, por debajo de `state.size`: una ejecución que
acaba así no es parcial ni fallida. Un backtest lee un solo instrumento, así que quitarlo termina la ejecución. Una estrategia que nunca hace `detach`
lee todo el rango, como antes. Una estrategia para un pump y su dump puede tomar su beneficio, hacer `detach` y costarle a un backtest solo lo que leyó.

Un `detach` no retira una orden que la estrategia dejó en el mercado: una venta colocada en el mismo
dato que el `detach`, o una orden que un emulador hace aterrizar en un punto posterior, se sigue ejecutando, y la
ejecución sigue leyendo, solo para el mercado, hasta que no quede nada pendiente. A la estrategia no se le dan esos
puntos y no cuentan en `state.completed`. Lo que una ejecución deja abierto al final de sus datos (una posición, una
orden aún en reposo) se notifica con el aviso `strategy.left-open-at-end`; no se ejecuta nada que los datos no
ejecutaran.

Las órdenes que rechazó el mercado simulado (una compra `amm` a un precio que la pool no admite, por ejemplo) se notifican con el aviso
`strategy.orders-refused`, con cuántas y por qué. Una ejecución cuya única entrada se rechazó parecería, si no, una que decidió no
operar.

### Adjuntarse tarde, como en vivo

En vivo, una estrategia se adjunta cuando llega un aviso (un listado, un token nuevo que avala un proveedor de señales), y el aviso
llega después de que el instrumento naciera. Reproducida desde su primera fila, una captura que empieza en el nacimiento enseña a la
estrategia un comienzo que en vivo nunca ve. `offset` y `attachDelay` mueven el adjuntado a donde lo sitúa una ejecución en vivo:

- `offset` es cuándo llega el aviso: una duración después del primer punto de datos del rango preparado (`10m`, `1h30m`), o una
  fecha y hora ISO-8601 (`2026-12-17T10:42:30Z`, UTC cuando no se da zona) cuando conoces el instante.
- `attachDelay` es el tiempo desde el aviso hasta el primer punto de datos que ve la estrategia, `0s` por defecto.

Se suman. La estrategia no ve nada antes del primer punto de datos que esté en
`first data point + offset + attachDelay` o después (`offset + attachDelay` para una fecha y hora): `onAttach` se ejecuta en
ese punto, con su hora como reloj, y los datos anteriores ni se le dan a la estrategia ni se muestran al mercado simulado. Una barra
se entrega entera: la primera barra es la primera que abre en ese instante o después, nunca una que ya esté abierta. La curva de
equity también empieza ahí.

Una duración son números seguidos cada uno de una unidad (`d`, `h`, `m`, `s`, `ms`), con las unidades de mayor a menor, cada una
como mucho una vez y sin espacios: `500ms`, `1000s`, `90m`, `1h30m`, `2d`, como máximo `30d`. `90m` y `1h30m` son la misma petición.
Una fecha sin hora no se admite.

Una fecha y hora anterior al comienzo de los datos (el rango preparado, acotado al periodo propio de un conjunto de datos) es `400`,
y también lo es un adjuntado tardío más allá del final del rango. Uno que el rango no descarta pero los datos sí (una captura que
termina antes que su rango) hace fallar el job, y dice dónde cayó el adjuntado y dónde acabaron los datos: nunca una ejecución sin
operaciones que parezca una estrategia que decidió no operar.

El resultado dice dónde se adjuntó la ejecución: `offset` y `attachDelay`, escritos de una única forma, y `attachedAt`, el instante
al que se resolvió el adjuntado, en milisegundos epoch.

Una captura de un token desde su primer segundo, con un proveedor que avala los tokens entre 6 y 14 minutos después de su
nacimiento, se ejecuta una vez en cada extremo de esa ventana: la estrategia tiene que sobrevivir al adjuntado tardío.

```bash
curl -X POST https://api.qtsurfer.net/v1/backtest/user/ticker/execute \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"prepareJobId":"5ikYAMIO...","strategyId":"2ul144qe9tlwzu5anhwvc6","offset":"14m","attachDelay":"2s"}'
# → 202 {"jobId": "3hTq0Lm2..."}
# results: {..., "offset": "14m", "attachDelay": "2s", "attachedAt": 1765967042000}
```

### Datos del aviso en un backtest

En vivo, un aviso puede llevar `data`: lo que su proveedor envía con la alerta, como una puntuación, y que la estrategia lee en
`onAttach` ([Qué lee la estrategia de un aviso](signals#what-the-strategy-reads-from-a-notice)). Un backtest no tiene aviso, así que
toma los mismos datos de su petición. `attachContext` es un mapa plano de una clave a un texto, un número o un booleano, y la
estrategia lo lee en `onAttach` con los
accesores con los que lee el `data` de un aviso: `getData`, `hasData`, `getDataCount` y `getDataKey` en Java
([Datos del aviso en un backtest o un barrido](/docs/strategies/java/strategy_coding#notice-data-in-a-backtest-or-a-sweep)),
`$context.getData(...)` y sus otros tres accesores en QTScript ([lo mismo, en QTScript](/docs/strategies/qtscript#notice-data-in-a-backtest-or-a-sweep)).
Así se prueba sobre una captura una estrategia que decide según lo que dice un proveedor, como `risk.score`: una vez con la
puntuación que habría enviado el proveedor, otra con otra, otra sin ella.

- **Los límites son los del `data` de un aviso.** Hasta 32 entradas; cada clave empieza por una letra y se compone
  de letras en mayúscula o minúscula, dígitos y `_`, con las partes separadas por `.` (`risk.score`, `delaySec`), de hasta 64 caracteres, y se conserva
  tal como se envió (dos claves que solo se distinguen por las mayúsculas, como `delaySec` y `delaysec`, son `400`); cada valor, un texto, un número o
  un booleano, de 1 a 256 caracteres una vez escrito como texto. Un mapa que se salga de cualquier límite es `400`: el mensaje dice
  qué falla y no se crea nada.
- **La estrategia lee texto, y la respuesta devuelve texto.** `72` y `72.0` son `"72"`, `true` es `"true"`: consulta
  [Los valores de `data`](signals#the-values-of-data). Así que `72` y `"72"` son el mismo job.
- **`{}` y `null` equivalen a omitirlo.** La estrategia no lee ningún dato, el `jobId` es el que tendría la petición sin el campo, y
  el resultado no lleva `attachContext`.
- **Solo cambia lo que envías.** Los demás campos del contexto que recibe la estrategia (`getId()`, `getExchange()`,
  `getSegment()`, su instrumento) son los que un backtest le da hoy, con `attachContext` o sin él.
- **Es parte del job.** La misma petición con otro `attachContext` es otro job, y las mismas entradas en otro orden son el mismo. Una
  petición sin `attachContext` conserva el `jobId` que tenía antes de que existiera el campo.
- **Funciona con un adjuntado tardío.** `onAttach` se ejecuta, con los datos, en el punto de datos en el que se adjunta la estrategia.
- **El resultado dice qué recibió la estrategia.** `attachContext` vuelve en el resultado, con cada valor como texto, y está ausente cuando la
  petición no llevaba ninguno.

```bash
curl -X POST https://api.qtsurfer.net/v1/backtest/user/ticker/execute \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"prepareJobId":"5ikYAMIO...","strategyId":"2ul144qe9tlwzu5anhwvc6","attachContext":{"risk.score":72}}'
# → 202 {"jobId": "6dRw2Zk8..."}
# results: {..., "attachContext": {"risk.score": "72"}}
```

Un [barrido](backtest_sweep#notice-data-in-a-sweep) acepta el mismo campo.

### Cuerpo de la petición

| Campo | Tipo | Notas |
|---|---|---|
| `prepareJobId` | string | obligatorio — debe ser un job de preparación `Completed` |
| `strategyId` | string | obligatorio |
| `storeSignals` | boolean | por defecto `false`. Cuando es `true`, las señales emitidas se almacenan y el resultado gana `signalsUrl`/`signalsId` |
| `equityCurve` | [`EquityCurveOptions`](equity_curves#plain-backtests-choose-the-transform-on-submit) | opcional — remodela la curva incrustada en `results.equityCurve` |
| `baseConfig` | [`SweepBaseConfig`](backtest_sweep#baseconfig--sweepbaseconfig) | opcional — ajustes de capital, comisión y tamaño de posición, misma forma que acepta `executeSweep`. Una única tasa de comisión efectiva: un valor que implique comisiones de compra/venta distintas, o un `feeLeg` distinto del predeterminado, es `400` |
| `params` | object | opcional, como máximo 64 entradas. Mapa plano de nombre de propiedad de estrategia → escalar (número, cadena o booleano). Las claves son el `name` declarado en `@StrategyProperty` (no necesariamente el campo Java que anota) — `GET`/`POST /strategy` devuelve `declaredProperties` con los nombres válidos. Una clave desconocida hace fallar el job en lugar de ejecutarse silenciosamente con los valores por defecto. Omite una clave para dejarla en su valor por defecto; `null` no es un valor. Los arrays se rechazan — una lista es un eje de barrido, este endpoint ejecuta exactamente un vector. `strategyId`, `storeSignals`, `equityCurve`, `backtestEnabled`, `backtestFakeExecution` están reservados (configuran el job, no la estrategia) |
| `offset` | string | opcional — adjuntarse tarde: una duración después del primer punto de datos (`10m`, `1h30m`) o una fecha y hora ISO-8601. Consulta [adjuntarse tarde](#attaching-late-as-live-does) |
| `attachDelay` | string | opcional, por defecto `0s` — una duración desde el aviso hasta el primer punto de datos; se suma a `offset` |
| `attachContext` | object | opcional — datos que la estrategia lee en `onAttach`, como lee en vivo el `data` de un aviso: hasta 32 entradas, claves como `risk.score` o `delaySec` (de hasta 64 caracteres, con las mayúsculas tal como se envían), valores que son un texto, un número o un booleano. `{}` o `null` equivale a omitirlo. Consulta [datos del aviso en un backtest](#notice-data-in-a-backtest) |

### Ejemplo

```bash
curl -X POST https://api.qtsurfer.net/v1/backtest/binance/ticker/execute \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"prepareJobId":"5ikYAMIO...","strategyId":"2ul144qe9tlwzu5anhwvc6"}'
# → 202 {"jobId": "4GmNN0i9..."}
```

Reejecutar una fila de la clasificación de un barrido para obtener su curva, con `params`:

```bash
curl -X POST https://api.qtsurfer.net/v1/backtest/binance/ticker/execute \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"prepareJobId":"5ikYAMIO...","strategyId":"2ul144qe9tlwzu5anhwvc6","params":{"ema.fast.period":9,"ema.slow.period":21}}'
# → 202 {"jobId": "9k2LpQi7..."}
```

Con un `baseConfig` personalizado (capital y tamaño de posición, en vez de los valores por defecto
de la plataforma):

```bash
curl -X POST https://api.qtsurfer.net/v1/backtest/binance/ticker/execute \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"prepareJobId":"5ikYAMIO...","strategyId":"2ul144qe9tlwzu5anhwvc6","baseConfig":{"initialFunding":1000,"entryPct":10}}'
# → 202 {"jobId": "7pQx91Ab..."}
```

Errores: `400` petición inválida, un `attachContext` fuera de sus límites, o un `type` que aún no se puede ejecutar (`funding`) · `404`
job de preparación no encontrado o expirado · `402` la estrategia usa los indicadores pro y tu plan no los incluye,
consulta [los indicadores pro y tu plan](/docs/strategies/qtscript#the-pro-indicators-and-your-plan) · `409` la estrategia, tal como se
compiló, ya no funciona con la versión actual de la plataforma (una versión quitó algo a lo que llama): no se encola
nada; registra la estrategia de nuevo y envíala otra vez · `429` limitado por tasa.

## Sondear el resultado

`GET .../execute/{jobId}`

Un `202` (cuerpo vacío, `{}`) significa que el resultado aún no es legible — sigue sondeando dentro
de tu timeout habitual, y nunca lo trates como terminal. Se devuelve tanto mientras el job sigue en
marcha *como* cuando el resultado almacenado de un job terminal no se pudo leer de vuelta, así que
un bucle de sondeo debe fijarse en `200` más `state.status`, no en "ya no es 202".

### Respuesta — `BacktestJobResult`

`state` ([`JobState`](#response--preparejobstate)) más `results` (`ResultMap`):

| Campo | Notas |
|---|---|
| `hostName`, `iops`, `strategyId`, `instrument` | siempre presentes. `strategyId` aquí es el **id de contexto de ejecución** (`strategy:<user>:<strategyId>`) — toma el segmento tras los últimos dos puntos para recuperar el id con el que compilaste |
| `pnlTotal`, `pnlTotalPercent`, `totalTrades`, `winRate`, `sharpeRatio`, `sortinoRatio`, `cagr`, `maxDrawdown`, `maxDrawdownPercent` | métricas de rendimiento — presentes en cuanto la estrategia emite al menos una operación |
| `grossProfit`, `grossLoss`, `averageWin`, `averageLoss`, `payoffRatio`, `profitFactor`, `expectancy`, `recoveryFactor` | resultado de las operaciones — presentes bajo la misma condición. Una operación por encima de cero es ganadora; cualquier otra, una operación de cero incluida, es perdedora. `grossLoss` es un importe positivo. `profitFactor` = `grossProfit` / `grossLoss`, `payoffRatio` = `averageWin` / `averageLoss`, `expectancy` = PnL medio por operación, `recoveryFactor` = `pnlTotal` / `maxDrawdown`. Un ratio que no puede definirse (sin ninguna operación ganadora, sin ninguna perdedora, sin nada perdido, una equity que nunca bajó) está ausente, nunca es 0 |
| `equityCurve` | [`EquityCurveResult`](equity_curves) — presente bajo la misma condición que las métricas de rendimiento |
| `emulator` | el [emulador de ejecución](backtest_sweep#execution-emulator) con el que operó la ejecución, con todos los valores por defecto rellenados. Ausente cuando la petición no nombró ninguno |
| `params` | las propiedades de estrategia con las que se ejecutó esta ejecución, devueltas tal como se enviaron. Ausente cuando la petición no llevaba ninguna — su presencia es lo que distingue una ejecución parametrizada de una con los valores por defecto declarados |
| `attachContext` | los [datos del aviso](#notice-data-in-a-backtest) que recibió la estrategia en `onAttach`, con cada valor como texto. Ausente cuando la petición no llevaba ninguno |
| `runInfo` | qué produjo el resultado: las versiones, el emulador, el capital y las comisiones, el instante del primer punto de datos y una huella de la configuración, consulta [Información de la ejecución](#run-info) |
| `notices` | diagnósticos que emitió el motor, cada uno `{level, code, message, provenance: execute}`. **Su ausencia significa que no se emitió nada** — la única superficie donde el silencio es una respuesta real. También se emiten en ejecuciones fallidas o abortadas, y esas son las que más merece la pena leer: una ejecución sin operaciones a menudo explica aquí por qué |
| `noticesTruncated` | cuántos avisos se descartaron por encima del límite de 50; ausente cuando no hubo ninguno |
| `signalCount`, `signalsId`, `signalsUrl`, `signalsUpload`, `signalsUploadedAt`, `signalsUploadReason` | solo cuando la petición fijó `storeSignals: true`. `signalsUpload` es `Done` \| `Failed` \| `Skipped`; `signalsUrl` es un fichero Parquet con **todas** las señales emitidas (valores de indicadores, marcadores) — el detalle completo detrás del `equityCurve` agregado |

### Ejemplo

```bash
curl https://api.qtsurfer.net/v1/backtest/binance/ticker/execute/$EXECUTE_JOB_ID \
  -H "Authorization: Bearer $TOKEN"
```

```json
{
  "state": {"status": "Completed", "completed": 85058},
  "results": {
    "pnlTotal": 42.75, "pnlTotalPercent": 42.75, "totalTrades": 156, "winRate": 0.5833,
    "sharpeRatio": 1.245, "sortinoRatio": 1.872, "cagr": 0.1534,
    "maxDrawdown": 12.50, "maxDrawdownPercent": 8.75,
    "grossProfit": 118.25, "grossLoss": 75.50, "averageWin": 1.2995, "averageLoss": 1.1615,
    "payoffRatio": 1.1188, "profitFactor": 1.5662, "expectancy": 0.2740, "recoveryFactor": 3.42,
    "iops": 123956.53,
    "equityCurve": {
      "points": [
        {"timestamp": 1700000000000, "equity": 100.0},
        {"timestamp": 1700000060000, "equity": 142.86},
        {"timestamp": 1700000120000, "equity": 130.36},
        {"timestamp": 1700000180000, "equity": 142.75}
      ],
      "meta": {
        "inputPointCount": 4, "outputPointCount": 4,
        "resampled": false, "differential": false, "outMode": "ARRAY"
      }
    }
  }
}
```

Errores: `400` petición inválida · `404` job de ejecución no encontrado.

### Información de la ejecución

`runInfo` dice qué produjo el resultado, de modo que se pueda distinguir un resultado de otro, o saber que son el mismo, sin guardar la
petición junto a ellos. Un campo que no aplica se omite; ninguno es nunca `null`.

| Campo | Notas |
|---|---|
| `engineVersions` | las versiones del motor que ejecutó la estrategia, siempre una lista con cada versión una sola vez. Una entrada para un backtest |
| `apiVersion` | la versión de la API que aceptó la petición |
| `contractVersion` | la versión de este contrato que implementaba la API cuando aceptó la petición |
| `emulator` | el [emulador de ejecución](backtest_sweep#execution-emulator) con el que operó la ejecución. Siempre presente: `{"kind": "classic"}` cuando la petición no nombró ninguno, que es la ejecución por defecto. El `emulator` de primer nivel es el mismo objeto y está ausente cuando la petición no nombró ninguno |
| `economy` | el capital y las comisiones que usó la ejecución, con todos los valores por defecto rellenados: `funding` (en la moneda de cotización del instrumento, igual que `initialFunding`), `buyFee`, `sellFee`, `feeLeg` y `entryPct` (`100` cuando la petición no fijó ninguno, lo que bloquea todo lo que está libre). Las comisiones son las que se cobraron. Con el emulador `classic` (que es lo que representa `auto` con `venue: cex`) y su `feeModel` por defecto, `fixed`, son sus propios `buyFeeRate` y `sellFeeRate` cuando sus `params` los dan, y si no, la tasa que la ejecución tiene para ese lado. Con un `feeModel` que no tiene tasa por lado (`makerTaker`) no hay `buyFee` ni `sellFee`: los `params` del `emulator` llevan las comisiones. Un emulador que valora una pool (`amm`, o `auto` con `venue: dex`) trae sus propias comisiones, así que no tiene `buyFee` ni `sellFee` y su `feeLeg` es `QUOTE` |
| `firstDataAt` | el instante del primer punto de datos que recibió la estrategia, en milisegundos epoch como `attachedAt`. Con un [adjuntado tardío](#attaching-late-as-live-does) es el primer punto en el corte o después. Ausente mientras la ejecución no ha leído datos |
| `configHash` | una huella de la configuración: `sha256:` y 64 dígitos hexadecimales en minúsculas |

```json
"runInfo": {
  "engineVersions": ["x.y.z"],
  "apiVersion": "x.y.z",
  "contractVersion": "x.y.z",
  "emulator": {"kind": "classic"},
  "economy": {"funding": 100.0, "buyFee": 0.001, "sellFee": 0.001, "feeLeg": "RECEIVED", "entryPct": 100.0},
  "firstDataAt": 1765967042000,
  "configHash": "sha256:0f2b8c6e4a1d93b7c5e0a8f4d2b6c1e97a3f5d8b0c2e4a6f8b1d3c5e7a9f0b24"
}
```

- **`configHash` dice si a dos resultados se les hizo la misma pregunta.** Se compone de la estrategia, los datos y su rango, el
  emulador, el capital, las comisiones y el tamaño de posición, los `params` de la estrategia, el [`attachContext`](#notice-data-in-a-backtest)
  y el adjuntado tardío. Se compone de los valores que usó la ejecución y no del texto de la petición: omitir un ajuste que tiene un
  valor por defecto y enviar ese valor por defecto dan el mismo valor, y también dos peticiones que difieren en el orden de las
  claves. Las versiones del motor, de la API y del contrato no entran en él, así que una actualización no lo cambia por sí sola: un
  valor distinto tras una actualización significa que cambió un valor que usó la ejecución, como un valor por defecto que rellena la
  plataforma. `engineVersions` dice qué motor respondió. No depende de quién preguntó. No es una firma, y no dice nada del
  resultado en sí.
- **En una ejecución fallida o abortada** el bloque está, con lo que la ejecución sabía hasta entonces: `firstDataAt` solo si había
  leído datos.
- **Un resultado anterior al bloque no lo tiene.** El mismo bloque está en el resultado de un
  [barrido](backtest_sweep#run-info) y de un grupo de barridos.

## Cancelar

`DELETE .../execute/{jobId}`

Solicita la cancelación; el estado pasa a `Aborted` una vez procesado — asíncrono, así que sondea
con `GET` para confirmarlo. `200` `{"status": "cancelling", "jobId": "..."}` · `404` no encontrado.

## Listar tus backtests y barridos

`GET /backtests`

Tus propios backtests, [barridos](backtest_sweep) y [grupos de barridos](backtest_sweep#reading-a-group) cuyo resultado todavía se
puede leer, el último enviado primero. No hace falta que guardes los ids para volver a encontrarlos.

| Parámetro de consulta | Tipo | Por defecto | Notas |
|---|---|---|---|
| `kind` | `backtest` \| `sweep` \| `group` | — | solo los jobs de este tipo |
| `strategyId` | string | — | solo los jobs de esta estrategia |
| `limit` | integer, hasta 200 | 50 | cuántos por página |
| `cursor` | string | — | dónde empieza la página; viene en `_links.next.href` |

```bash
curl -s "https://api.qtsurfer.net/v1/backtests?kind=sweep&limit=20" -H "Authorization: Bearer $TOKEN"
```

```json
{
  "backtests": [
    {
      "id": "swp_9f2b7c10", "kind": "sweep", "strategyId": "5f0c2f6e",
      "createdAt": "2026-12-22T10:15:04.512Z", "status": "Completed",
      "exchangeId": "binance", "type": "ticker", "instrument": "BTC/USDT",
      "from": "2026-12-01T00:00:00Z", "to": "2026-12-08T00:00:00Z",
      "_links": {"result": {"href": "/v1/backtest/binance/ticker/executeSweep/5ikYAMIO/swp_9f2b7c10"}}
    }
  ],
  "_links": {"next": {"href": "/v1/backtests?limit=20&kind=sweep&cursor=1797934504512-swp_9f2b7c10"}}
}
```

- **Una entrada por envío.** Los barridos que crea un grupo, uno por conjunto de datos, se leen a través del grupo y no se listan. Las
  peticiones `prepare` no se listan.
- **Un job sale de la lista cuando su resultado caduca**, así que lo que aparece en la lista se puede abrir. Los jobs enviados antes de
  que existiera la lista no están en ella.
- **Volver a enviar la misma petición** mientras su job sigue ahí devuelve el mismo id y no cambia nada en la lista. Si el job había
  fallado o caducado, se ejecuta de nuevo y pasa a su nuevo `createdAt`.
- **`status`** usa el vocabulario de [`state.status`](#where-a-jobs-status-lives) en los tres tipos. Un barrido o un grupo que
  terminó en `PARTIAL` o `CANCELLED` es `Aborted` aquí; su propio resultado dice cuál de los dos.
- Un `group` tiene `datasets`, sobre cuántos se ejecuta, en lugar de `instrument`, `from` y `to`.
- Sigue `_links.next.href` para la página siguiente. La última página no tiene `_links`.

## Visualizar la curva de equity

La [guía compartida de curvas de equity](equity_curves) cubre el trazado, la normalización
porcentual, las formas `ARRAY` y `SHORT`, el remuestreo, la codificación diferencial, los
metadatos, las salvaguardas de tamaño y la distinta semántica de envío/lectura para backtests
simples y ensayos retenidos de un barrido.