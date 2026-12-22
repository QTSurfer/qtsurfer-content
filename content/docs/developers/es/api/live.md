---
title: Ejecución en vivo
description: Ejecuta una estrategia de forma continua contra un flujo de mercado en vivo — recibe sus señales y actualiza parámetros por WebSocket.
order: 5.45
upstreamRepository: QTSurfer/qtsurfer-api
upstreamCommit: 08680666d5bdd02690068e0be8bd6394702fc4cf
upstreamPath: docs/live.md
lastUpdated: '2026-12-22T10:48:40Z'
---

Ejecuta una estrategia de forma continua contra un flujo de mercado en vivo, observa sus señales a
medida que ocurren, y cambia sus parámetros sin reiniciarla.

| Método | Ruta | Propósito |
|---|---|---|
| `POST` | `/strategy/{strategyId}/live` | Arrancar una estrategia en vivo |
| `GET` | `/strategy/{strategyId}/live` | Leer la ejecución actual (o la última) de esta estrategia |
| `DELETE` | `/strategy/{strategyId}/live` | Detenerla |
| `GET` | `/live` | Listar tus propias ejecuciones |
| `GET` | `/live/{runId}` | Leer una de tus ejecuciones por su id |
| `GET` | `/live/public` | Explorar ejecuciones que otros usuarios han hecho públicas |
| `GET` | `/live/paper/summary` | Los totales de tus ejecuciones con paper trading, consulta [Paper trading](live_paper) |
| `GET` | `/live/paper/accounts` | Las cuentas de tus ejecuciones con paper trading |
| `GET` | `/live/paper/equity` | Las curvas de equity de tus ejecuciones con paper trading |
| `PATCH` | `/live/{runId}` | Cambiar visibilidad, nombre o descripción, consulta [Cambiar la visibilidad, el nombre o la descripción de una ejecución](#changing-a-runs-visibility-name-or-description) |
| `PUT` | `/live/{runId}/params` | Cambiar parámetros mientras sigue en vivo |
| `POST` | `/live/{runId}/commands` | Indicarle un comando mientras sigue en vivo |
| `POST` | `/live/{runId}/attachments` | Adjuntarle una fuente de datos de mercado |
| `DELETE` | `/live/{runId}/attachments/{attachmentId}` | Quitarle una fuente |
| `GET` | `/live/{runId}/attachments/{attachmentId}/signals` | Leer la grabación de las señales de un adjuntado, consulta [Grabar las señales de un adjuntado](#recording-the-signals-of-an-attachment) |
| `DELETE` | `/live/{runId}/attachments/{attachmentId}/signals` | Borrar esa grabación |
| `POST` | `/live/{runId}/stream` | Rotar la [URL de flujo](#a-plain-websocket-stream-of-a-run) de la ejecución |
| `DELETE` | `/live/{runId}/stream` | Revocar la URL de flujo de la ejecución |
| `GET` | `/live/{runId}/signals` | Leer las señales que ya ha producido |
| `GET` | `/live/{runId}/deliveries` | Lo que recibió de los canales de señales que la alimentan |
| `GET` | `/live/{runId}/trades` | Las operaciones que cerró su paper trading |
| `GET` | `/live/{runId}/instruments` | Cada instrumento que lee o ha leído, con lo que se sabe de cada uno |
| `GET` | `/live/{runId}/paper` | Leer su paper trading — consulta [Paper trading](live_paper) |
| `GET` | `/live/{runId}/paper/equity` | Leer la curva de equity de una cuenta de paper trading, con la forma de cualquier [curva de equity](equity_curves) — consulta [Paper trading](live_paper) |
| `GET` | `/live/{runId}/paper/summary` | Los totales de una ejecución con paper trading, por moneda |
| `GET` | `/live/{runId}/paper/instruments` | Los instrumentos de una ejecución con paper trading, uno por uno |
| `GET` | `/live/{runId}/paper/pnl` | El PnL de una ejecución con paper trading por intervalos |
| `POST` | `/live/token` | Generar un token de conexión WebSocket |

## La petición de arranque

`POST /strategy/{strategyId}/live` toma un cuerpo JSON, y todos sus campos son opcionales: `{}` arranca una ejecución privada que espera
una fuente y no tiene paper trading, en el sandbox salvo que la estrategia ya haya pasado por él (consulta [Volver a arrancar no repite la prueba](#starting-again-does-not-repeat-the-trial)). Responde `201` con el estado de la ejecución, el objeto
que da `GET /strategy/{strategyId}/live`, y `streamUrl` cuando pediste un flujo.

| Campo | Tipo | Por defecto | Efecto |
|---|---|---|---|
| `sources` | array, como máximo una fuente | ninguna | La fuente con la que arranca la ejecución: `venueType`, `exchange`, `segment`, `type` (`ticker` o `kline`) e `instruments`, consulta [Fuentes](#sources). Omitida, o `[]`, la ejecución espera con `state: WAITING` hasta que [adjuntes](#attaching-and-detaching-a-source) una. Más de una fuente es `400` |
| `params` | object | los valores por defecto que declara la estrategia | Los valores de los parámetros con los que arranca la ejecución. Después solo cambian con [`PUT /live/{runId}/params`](#runtime-parameters) |
| `visibility` | `private` \| `public` | `private` | `public` incluye la ejecución en `GET /live/public` y abre su canal a cualquiera, desde la etapa `live`, consulta [Visibilidad](#visibility) |
| `relay` | boolean | `false` | Empuja las señales de la ejecución por su canal WebSocket desde la primera, también en el sandbox, donde solo tú puedes suscribirte. Nunca decide quién puede leerlas |
| `stream` | boolean | `false` | Pide una [URL de flujo](#a-plain-websocket-stream-of-a-run), que se devuelve como `streamUrl`. Solo al arrancar, y activa `relay`. Un plan que no puede difundir recibe `402` |
| `sandbox` | boolean | `false` | `true` arranca en la etapa `sandbox` una estrategia que ya ha pasado por ella, consulta [Volver a arrancar no repite la prueba](#starting-again-does-not-repeat-the-trial). Con cualquier otra estrategia no cambia nada |
| `storeSignals` | boolean | `false` | Graba las señales de cada fuente que adjuntes, consulta [Grabar las señales de un adjuntado](#recording-the-signals-of-an-attachment). Solo en una ejecución arrancada sin fuente: con una entrada en `sources` es `400`. Solo al arrancar |
| `warmFrom` | entero, de `0` a `3600` | la elección de la plataforma | Segundos del flujo que se reproducen antes del arranque, consulta [Calentar la ejecución](#warming-up-warmfrom). Solo al arrancar |
| `sandboxMinutes` | entero, de `5` a `1440` | la prueba más corta de tu plan | El tiempo mínimo que dura la prueba, consulta [Cuánto dura el sandbox](#how-long-the-sandbox-lasts-sandboxminutes); menos de lo que da tu plan es `429`. Solo al arrancar |
| `name`, `description` | string | ninguno | Etiquetas de la ejecución, que se devuelven con ella y se muestran en `GET /live`. `PATCH /live/{runId}` las cambia después |
| `paper` | object | ninguno | Ejecuta los hints de la ejecución en simulación, consulta [Paper trading](live_paper#starting-a-run-with-paper-trading). Sin él la ejecución no tiene paper trading |

Un campo de tipo incorrecto, o un valor fuera de su rango, es `400`. Otras respuestas: `402` el plan no incluye lo que pide la
petición, `404` no existe esa estrategia tuya, `409` ya hay una ejecución activa de esta estrategia, y `429` un límite de tu plan o la
plataforma en su capacidad máxima.

## Ciclo de vida: sandbox, luego en vivo

Arrancar una ejecución (`POST /strategy/{strategyId}/live`) nunca la pone delante de nadie más que
de ti. Empieza en la etapa `sandbox`, una prueba cuya duración depende de tu plan: cada plan tiene una más corta, y la más larga que tiene
una ejecución es de **24 horas** ([Cuánto dura el sandbox](#how-long-the-sandbox-lasts-sandboxminutes)). Durante ella la plataforma ejecuta
una segunda ejecución independiente de tu estrategia junto a la primera y comprueba cuatro cosas: que
la ejecución procesa datos de mercado, que su consumo de memoria y su tiempo por tick se mantienen
dentro de lo que la plataforma permite, que no se cuelga ni falla repetidamente, y que las dos
ejecuciones producen las mismas señales. Solo tú puedes leer una ejecución en sandbox: por el canal
WebSocket desde su primera señal si pediste `relay`, y por las rutas de lectura en cualquier caso
(consulta [Visibilidad](#visibility)) — y por una [URL de flujo](#a-plain-websocket-stream-of-a-run) si
creas una para ella, que permite a quien se la des leer las señales de la ejecución desde el sandbox.

Una ejecución que la supera se promueve a `live` automáticamente cuando termina su prueba. No hay
una llamada aparte de "promover" ni nada que hacer mientras esperas. Una ejecución que no la supera
no se promueve, y sigue corriendo en el sandbox.

Arrancar una ejecución necesita un plan que incluya ejecuciones en vivo. Un plan que no, el Free, se rechaza con `402`:
`Live runs are not included in tier free. Upgrade your plan to run strategies live.` Una estrategia que usa los
indicadores pro en un plan que no los incluye también se rechaza con `402`, consulta [los indicadores pro y tu plan](/docs/strategies/qtscript#the-pro-indicators-and-your-plan).

### Volver a arrancar no repite la prueba

Una estrategia que ya ha pasado por la prueba no vuelve a pasar por ella. Si detienes una ejecución que
fue promovida y arrancas la estrategia de nuevo, la ejecución nueva empieza en `live` de inmediato, sin
espera. Vale cuando una ejecución tuya anterior de **la misma estrategia compilada** fue
promovida y ninguna ejecución de esa compilación se detuvo por usar más recursos de los permitidos.
Los parámetros, las fuentes y los instrumentos de la ejecución nueva pueden ser distintos de los de la
anterior. Si vuelves a enviar la estrategia (`POST /strategy`), se compila de nuevo y la compilación
nueva pasa por el sandbox como una primera ejecución.

Qué cambia en una ejecución así:

- `stage` es `LIVE` en la respuesta al arranque, y `gate` está presente desde el principio: el
  veredicto de la ejecución anterior en la que se apoya, con `inheritedFrom` indicando cuál es.
- Nada compara una segunda ejecución con ella, porque no hay prueba. La plataforma detiene una
  ejecución `live` que usa más recursos de los permitidos, igual que a cualquier otra (consulta
  [Estado de una ejecución](#state-of-a-run)).
- Si es `public`, está en el catálogo y abierta a cualquiera desde su primera señal.
- No tiene historial en la conexión: este se guarda solo para la etapa `sandbox` (consulta
  [Leer señales anteriores por la conexión](#reading-earlier-signals-over-the-connection)). Sus señales
  siguen siendo legibles con `GET /live/{runId}/signals`.

Para obtener el sandbox de todos modos — para depurar una estrategia, o para volver a leer sus señales
por la conexión — arráncala con `"sandbox": true`. En una estrategia que no ha pasado por la prueba el
campo no cambia nada: siempre arranca en el sandbox.

Lo que puedes observar mientras espera, en `GET`/`PATCH` `.../live`:

- `stage` es `SANDBOX` hasta la promoción y `LIVE` después (`LIVE` desde el principio en una
  estrategia que ya ha pasado por la prueba, consulta más arriba). El `stage` de una ejecución va en mayúsculas; el `stage`
  de una [señal](#signal-shape) nombra las mismas dos etapas en minúsculas, `sandbox` y `live`.
- `state` es la salud de la ejecución ahora mismo (consulta [Estado de una ejecución](#state-of-a-run)).
- `gate` está **ausente durante toda la prueba** y aparece cuando termina, con el veredicto. Un
  `gate` ausente significa por tanto "la prueba no ha terminado", nunca "nadie está evaluando la
  ejecución". Su campo `passed` es el veredicto; el resto es detalle de diagnóstico cuya forma puede
  cambiar. Una ejecución que arrancó en `live` lo tiene desde el principio (consulta más arriba).

## Estado de una ejecución

`state` dice qué está haciendo la ejecución. Es una cadena que puede ganar valores, así que lee uno
desconocido como "en marcha, con algo que mirar".

| `state` | Qué significa |
|---|---|
| `STARTING` | Aceptada; la plataforma no ha informado todavía sobre ella. |
| `WAITING` | En marcha sin ninguna fuente de datos de mercado adjuntada: no ocupa plaza en la plataforma y no lee datos hasta que [le adjuntes una](#attaching-and-detaching-a-source). |
| `RUNNING` | En marcha con normalidad. |
| `LAGGING` | En marcha, pero por detrás de los datos de mercado: habitual mientras se pone al día tras arrancar o tras un reinicio de la plataforma. Se despeja sola. |
| `HUNG` | Tu estrategia está atascada dentro de una llamada durante más tiempo del que la plataforma permite. Se despeja cuando esa llamada devuelve. |
| `DEGRADED` | Las ejecuciones independientes de la ejecución produjeron señales distintas a partir de los mismos datos de mercado. La ejecución sigue publicando. En el sandbox esto cuenta en contra de la prueba: la ejecución no se promueve. |
| `FAILED` | La plataforma rechazó la ejecución, no pudo arrancarla, o la ejecución falló mientras corría. `reason` dice por qué (consulta [Por qué una ejecución falló o se detuvo](#why-a-run-failed-or-stopped)). |
| `STOPPED` | Detenida, por ti o por la plataforma (`reason` lo dice cuando fue por superar su margen de recursos). |

`LAGGING`, `HUNG` y `DEGRADED` son indicadores de una ejecución que por lo demás está corriendo:
aparecen y desaparecen, y las señales de la ejecución siguen fluyendo todo el tiempo. `desired` es
lo que pediste por última vez (`RUNNING` o `STOPPED`), y `state` puede ir por detrás durante un
momento.

Solo una ejecución por estrategia a la vez. Volver a arrancar mientras una está en `RUNNING` es
`409` — detenla primero con `DELETE`.

Arrancar también es `409` cuando la estrategia, tal como se compiló, ya no funciona con la versión actual de la
plataforma: una versión quitó algo a lo que llama. La respuesta es una frase fija (`The strategy was compiled for an earlier version of the platform and no longer works with the current one. Register it again to start a new run.`), no se crea ninguna ejecución y no se ocupa ninguna plaza. Registra la estrategia de nuevo (`POST /strategy` con el mismo código) y arráncala; si el propio código usa lo que se quitó, al registrarla te lo dice.

Un `DELETE` es una petición, no una parada instantánea: `desired` pasa a `STOPPED` de inmediato,
pero `state` puede seguir en `RUNNING` durante una ventana corta mientras la ejecución concluye.
Volver a llamar a `DELETE` sobre una ejecución ya detenida no es un error.

### Una ejecución fallida es definitiva, y sigue ocupando su plaza

`FAILED` es definitivo para esa ejecución: no está procesando datos y nada la reinicia. Para volver a
intentarlo, corrige lo que nombra `reason` y arranca una ejecución nueva. Lo habitual es que `desired`
siga en `RUNNING` hasta que detengas tú la ejecución, y una ejecución cuenta como activa por su
`desired`, no por su `state`: una ejecución `FAILED` sigue respondiendo `409` a un nuevo arranque de la
misma estrategia y sigue contando para el límite de ejecuciones en vivo de tu plan. Llama a `DELETE`
sobre ella y arranca de nuevo.

La excepción es una ejecución que no puede correr, y no podrá por mucho que esperes: cuando su estrategia
no puede consumir su tipo de fuente, cuando su estrategia ya no funciona con la versión actual de la plataforma, o
cuando la pool de una ejecución `dex` no es una pool, no tiene sitio para seguirla o no tiene datos, la plataforma la detiene ella misma (`desired` pasa a `STOPPED`, `state` se queda en `FAILED`,
`reason` dice por qué), así que no ocupa plaza. Una pool `dex` que la plataforma no seguirá normalmente no hace fallar la
ejecución en absoluto: la ejecución espera (consulta [Pools DEX](#dex-pools)).

### Por qué una ejecución falló o se detuvo

`GET /strategy/{strategyId}/live`, y cada entrada de `GET /live`, llevan un `reason` cuando hay algo
que decir. Está ausente en caso contrario, y nunca es una traza de pila ni un mensaje interno: es una
frase de un conjunto fijo, así que un cliente puede compararla.

| `reason` | Cuándo |
|---|---|
| `resource: ...` | La plataforma detuvo la ejecución por superar su margen de recursos; el texto dice qué límite. |
| `The run could not start: its strategy cannot consume the source type it was started with.` | Una estrategia ticker arrancada con una fuente `kline`, o al revés. El arranque lo rechaza con un `400` (consulta [Fuentes](#sources)); solo puede aparecer en una ejecución creada antes de que existiera esa comprobación. |
| `The run could not start: its definition was refused.` | La definición de la ejecución no es una que la plataforma pueda ejecutar. |
| `The run could not start after several attempts.` | Un arranque que siguió fallando por un motivo que no era tuyo. Arranca de nuevo. |
| `The run stopped because its strategy failed while processing data.` | El propio código de tu estrategia tumbó la ejecución. |
| `The run stopped for good: its strategy does not work with the current version of the platform. Register it again to start a new run.` | La estrategia se compiló para una versión anterior de la plataforma y una versión quitó algo a lo que llama. Un arranque lo rechaza de entrada con un `409`; una ejecución que ya estaba en marcha cuando cambió la versión termina con este motivo y no se vuelve a arrancar. |
| `The run stopped because it lost its data feed.` | El flujo de datos de mercado de la ejecución se cortó y la ejecución se quedó parada. |
| `The run could not start: its pool address is not a pool of that protocol on that chain.` | Una ejecución `dex` (consulta [Pools DEX](#dex-pools)) nombra una dirección que no es una pool de su protocolo en su cadena, o cuyos tokens la plataforma no puede leer. |
| `The run could not start: the platform is following as many pools as it can right now. Try again later.` | Una ejecución `dex` nombra una pool para la que la plataforma no tiene sitio. |
| `The run could not start: the platform has no data of its pool or token. Try again later.` | Una ejecución `dex` nombra una pool o un token de los que la plataforma no tiene datos: su proveedor de datos no entrega, o el token no se negocia. |
| `The run failed.` | Cualquier otra cosa. |

Las tres frases sobre una pool o un token `dex` son raras: uno que la plataforma no seguirá normalmente no hace fallar la
ejecución, que espera en su lugar (consulta [Pools DEX](#dex-pools)).

El conjunto puede crecer. Lee una frase que no reconozcas como «la ejecución falló», y no la analices
en busca de detalle: el texto es para personas.

## Qué está haciendo una ejecución: `stats`

Mientras una ejecución se está ejecutando, la plataforma guarda sus últimos contadores y los refresca
periódicamente (`asOfMs` dice cuándo se escribieron por última vez). `GET /strategy/{strategyId}/live` y
`GET /live/{runId}` los devuelven como `stats`:

```json
"stats": {
  "processed": 18233,
  "opsPerSecond": 4.2,
  "instrumentsSeen": 12,
  "asOfMs": 1758330060000,
  "progressedAtMs": 1758330060000,
  "stale": false
}
```

| Campo | Qué significa |
|---|---|
| `processed` | Actualizaciones de instrumentos que la ejecución ha aceptado desde que empezó a ejecutarse. Puede volver a empezar desde cero si la ejecución se reinicia. |
| `opsPerSecond` | Actualizaciones aceptadas por segundo durante el último intervalo de refresco. Es un promedio, así que no salta de una actualización a la siguiente. `0` cuando no llegó ninguna. |
| `instrumentsSeen` | Instrumentos distintos de los que la ejecución ha recibido una actualización. |
| `asOfMs` | Cuándo se escribieron por última vez estos contadores. |
| `progressedAtMs` | El último refresco en el que `processed` había crecido. Ausente hasta que la ejecución ha procesado algo. |
| `stale` | `true` cuando se supone que la ejecución está corriendo y sus contadores no se han refrescado durante mucho más tiempo del habitual. |

Tres cosas que conviene saber:

- **`stats` está ausente, no a cero, cuando todavía no hay nada**: una ejecución recién arrancada no tiene
  ninguna instantánea. Arrancar (`POST`) y detener (`DELETE`) una ejecución no lo devuelven; léelo con uno de
  los dos `GET` de arriba.
- **`stale` solo dice que la plataforma dejó de actualizar los contadores.** Compáralo con `state`. Una
  ejecución cuyo `processed` se queda plano *no* está obsoleta ni rota: una alimentada por una fuente que se
  actualiza pocas veces (una tasa de financiación, por ejemplo) puede quedarse plana durante horas.
  `progressedAtMs` es la forma de distinguir una ejecución así de una que se ha parado.
- **Un refresco de `stats` no es un cambio de la ejecución.** No mueve `updatedAtMs`.

## Fuentes

`sources` acepta una entrada, o ninguna: un arranque sin `sources` (omitido, o `[]`) crea una ejecución que espera, y [adjuntas una fuente](#attaching-and-detaching-a-source) cuando quieras. Más fuentes, del mismo mercado, se adjuntan después. Una entrada:

```json
{
  "sources": [
    {"venueType": "cex", "exchange": "binance", "segment": "spot", "type": "ticker", "instruments": ["BTC/USDT"]}
  ]
}
```

`exchange` y `segment` son los ids que lista `GET /exchanges`, en minúsculas, y `venueType` es el que ese
endpoint da al exchange: `cex` para un exchange centralizado y `dex` para uno descentralizado (`cx`, la
grafía que se usaba antes, se sigue leyendo como `cex`). El segmento tiene que ser uno de los `liveSegments`
del exchange: los segmentos para los que se publican datos en vivo.

Los tres tienen que ir juntos en esa lista, y un arranque cuya fuente no lo cumple se rechaza con `400`
indicando lo que la lista tiene, antes de que ocupe plaza: `sources[0].exchange 'coinbase' is not a cex exchange
(binance, bybit); GET /exchanges lists them`, `sources[0].segment 'perp' is not one of [spot, futures] for
the exchange 'binance'`, `sources[0].exchange 'robinhood' is a dex exchange, not a cex one`. Las mayúsculas y
los espacios alrededor de un valor no importan, y la ejecución devuelve `venueType`, `exchange`, `segment` y
`type` en minúsculas.

Un segmento que el exchange ofrece pero sin datos en vivo se rechaza igual, diciendo cuáles lee una
ejecución en vivo: `futures` de un exchange centralizado es el segmento de su catálogo de instrumentos, así que
`sources[0].segment 'futures' has no live data on the exchange 'binance': a live run reads one of [spot]`.
Una ejecución sobre un segmento que nadie publica arrancaría, parecería viva y nunca recibiría una barra.

`type` tiene que coincidir con el tipo de estrategia: una estrategia ticker corre sobre una fuente
`ticker` y una estrategia kline sobre una `kline`, y un arranque con la otra se rechaza con `400`,
nombrando ambas. Una estrategia QTScript es una estrategia ticker salvo que su cabecera diga otra cosa
(`strategy "Name" kline`); una Java es la de la clase base que extienda (`AbstractTickerStrategy` o
`AbstractKlineStrategy`).

`type` es `ticker` o `kline`. Ambos se conectan a la cadencia más ligera (más rápida) disponible
para el exchange; elegir entre varias cadencias no está disponible.

`instruments` se puede omitir. Una estrategia QTScript puede declarar qué instrumentos acepta con una línea
`instruments` en su código. Cuando la compilación de la estrategia registra esa selección como una lista
de pares, un arranque que omite `instruments`, o que envía `["*"]`, toma esa lista; en caso contrario la
ejecución lee todos los instrumentos que ofrezca el exchange/segmento, sujeto al límite de número de
instrumentos de tu plan:

```json
{
  "sources": [
    {"venueType": "cex", "exchange": "binance", "segment": "spot", "type": "ticker"}
  ]
}
```

Una lista de instrumentos se toma tal como se envía, y `[]` y `null` se rechazan con `400`.

Escribe los instrumentos como `BASE/QUOTE`. No distinguen mayúsculas de minúsculas y se ignoran los
espacios a su alrededor, así que `btc/usdt`, `BTC/USDT` y `" btc / usdt "` son el mismo instrumento.
Cualquiera de los dos lados puede ser `*` para significar «cualquiera»: `*/USDT` es todo par cotizado en
USDT y `BTC/*` es BTC contra cualquier moneda de cotización. Una entrada que no tenga esa forma (sin `/`, con un lado
vacío, con un `.` o un espacio dentro de un lado, o con un `*` mezclado con otros caracteres de un lado)
hace que la ejecución falle al arrancar. Frente al límite de tu plan, una lista con una entrada que lleve
un `*` en un lado cuenta como `["*"]`, y solo la admiten los planes que incluyen el comodín; las demás
entradas se cuentan una a una.

Los instrumentos que la ejecución lee de verdad vuelven en sus `sources`: una ejecución arrancada sin
`instruments` muestra la lista que obtuvo, que puede tener entradas como `*/USDT`.

### Pools DEX

Una ejecución puede leer una pool de un exchange descentralizado en lugar del mercado de un exchange
centralizado. Fija `venueType` a `dex`:

```json
{
  "sources": [
    {"venueType": "dex", "exchange": "robinhood", "segment": "uniswap-v3", "type": "kline", "instruments": ["0x52e65b17fb6e5ba00ed806f37afcd2daa50271ca"]}
  ]
}
```

| Campo | En una fuente `dex` |
|---|---|
| `exchange` | La cadena en la que está la pool o el token: un exchange que `GET /exchanges` lista con `venueType: dex` y un protocolo en sus `liveSegments`, por ejemplo `robinhood` (Robinhood Chain) o `solana`. |
| `segment` | El protocolo de la pool, uno de los `liveSegments` de ese exchange, por ejemplo `uniswap-v3`; en `solana`, `pumpfun` (consulta [Solana: un token por su mint](#solana-a-token-by-its-mint)). |
| `type` | Solo `kline`. Una fuente `ticker` no está disponible para una pool, y una estrategia ticker no puede correr sobre una. |
| `instruments` | Exactamente una entrada: la dirección de la pool, `0x` y 40 cifras hexadecimales, sin distinguir mayúsculas; en `solana`, el mint del token, que sí distingue mayúsculas. No se puede omitir y no se acepta `*`. |

Para encontrar pools que ejecutar, lista los instrumentos del exchange: `GET /exchange/robinhood/uniswap-v3/instruments`
devuelve las pools con más volumen en las últimas 24 horas entre las que tienen liquidez suficiente,
actualizadas periódicamente. Cada una trae su `id` (la dirección que va en `instruments`), su par
nombrado como lo nombran las señales, su nivel de comisión, su liquidez y su volumen (consulta
[Pools de un exchange descentralizado](market_data#pools-of-a-decentralized-exchange)). La lista es un
punto de partida, no todo el mercado: una ejecución puede leer cualquier pool de Uniswap V3 de la cadena,
esté listada o no.

Lo que recibe la estrategia:

- Una vela por segundo de las operaciones de la pool, con los habituales `open`, `high`, `low`, `close` y
  `volume`. Un segundo en el que no se operó también recibe vela: repite el cierre anterior, con volumen cero
  y cero operaciones, de modo que una estrategia que cuenta barras está contando tiempo incluso en una pool
  que opera poco.
- Una vela se publica cuando su segundo ha terminado y las operaciones tardías han tenido un momento para
  llegar. Las señales llevan por tanto un retraso
  sobre el mercado de esa espera más el trabajo propio de la estrategia.
- Una pool que no ha operado desde que la plataforma empezó a seguirla no produce velas hasta su primera
  operación: aún no hay precio que repetir.
- Las señales de la ejecución nombran el par como los tokens de la pool escritos `BASE/QUOTE`, como
  `WETH/USDG`, en su `instrument` (`exchange` es la cadena y `segment` el protocolo). La plataforma fija la
  orientación de una pool, así que la misma pool se cotiza siempre igual.

El arranque y el calentamiento funcionan como en cualquier ejecución (consulta
[Calentar la ejecución](#warming-up-warmfrom)). La plataforma sigue una pool cuando una
ejecución lo pide y reproduce la historia que pide el `warmFrom` de la ejecución antes de la primera vela en
vivo, así que una ejecución sobre una pool que nadie más lee tarda un rato en ponerse al día: cuanto más
largo es el calentamiento, más tarda. Mientras se pone al día la ejecución puede mostrar `LAGGING`. Una ejecución que arranca sobre una pool
que la plataforma ya sigue recibe la historia que existe para ella, que es más corta que su `warmFrom` cuando
la pool se empezó a seguir hace un momento.

#### Solana: un token por su mint

En `solana` una ejecución lee un **token**, no una pool. Pon `segment` a `pumpfun` e `instruments` al mint del token:

```json
{
  "sources": [
    {"venueType": "dex", "exchange": "solana", "segment": "pumpfun", "type": "kline", "instruments": ["2TngN4B7XaoGSKsYvttq5bFAdM4Z4xCSnuyRwGiFpump"]}
  ]
}
```

El segmento se puede leer en vivo cuando `GET /exchanges` lo lista en los `liveSegments` de `solana`. Todo lo anterior
sigue valiendo, con estas diferencias:

- **El mint nombra el token.** Es una clave base58 de 32 bytes (de 32 a 44 letras y cifras) y **distingue mayúsculas de
  minúsculas**: escríbelo exactamente como lo tiene el token. Dos mints que solo se diferencian en mayúsculas son dos
  tokens distintos, y lo que envías se guarda tal cual.
- **Una sola serie, de la curva a la pool.** Un token empieza en la curva de enlace (bonding curve) de pump.fun, donde no hay pool;
  cuando se gradúa opera en la pool de PumpSwap que pump.fun crea para él. Las velas continúan sin corte y con el mismo
  mint, así que una ejecución no necesita cambios cuando el token se gradúa. Otra pool del mismo token es un mercado
  distinto y no forma parte de la serie.
- **Sin lista donde elegir.** Nacen tokens todo el tiempo: `GET /exchange/solana/pumpfun/instruments` responde
  `404`. Toma el mint de donde se haya encontrado el token.
- **El par.** El `instrument` de las señales es `BASE/QUOTE`: `BASE` son los 8 primeros caracteres del mint y
  `QUOTE` es en lo que cotiza el token: `SOL`, `USDC` o `USDT`. Un token que cotiza en cualquier otra cosa no se puede
  seguir.
- **No hay historia.** La plataforma no tiene operaciones de un token anteriores a que empezara a seguirlo, así que
  `warmFrom` no trae velas más antiguas: una ejecución lee el token desde el momento en que la plataforma empieza a
  seguirlo, que es cuando la primera ejecución lo pide.
- **Un hueco es un hueco.** Mientras la plataforma no puede seguir un token, no se publican velas para él: un segundo sin
  vela no se observó, mientras que una vela con volumen cero y cero operaciones es un mercado que no operó.
- **Un token que no opera no se sigue.** Un mint que no es un token de pump.fun ni de PumpSwap, o un token que no opera
  durante un tiempo después de que la ejecución lo pida, acaba como cualquier pool que la plataforma no seguirá: su
  adjuntado acaba `DETACHED` y la ejecución espera (más abajo). Tarda más que con una pool, porque la plataforma espera a
  que el token opere antes de darse por vencida.

Una pool `dex` que la plataforma no seguirá no hace fallar la ejecución, tanto si la ejecución arrancó con ella como si se
adjuntó después. Su adjuntado acaba `DETACHED` con un `reason` que dice por qué, y una ejecución que se queda sin fuentes
espera (`state: WAITING`, `desired` sigue en `RUNNING`) hasta que [adjuntes](#attaching-and-detaching-a-source) otra fuente o
la detengas:

- `REFUSED`: la dirección no es una pool de ese protocolo en esa cadena, o la plataforma no puede leer sus tokens. Tarda
  unos segundos. Si pides la misma dirección de nuevo enseguida, puede tardar un poco más.
- `CAPACITY`: la plataforma sigue ya tantas pools como puede. Tarda unos segundos. Adjuntar de nuevo funciona cuando hay
  sitio: una pool se libera unos minutos después de que se detenga la última ejecución que la lee.
- `NO_DATA`: la plataforma no tiene datos de la pool o del token. La dirección puede estar bien: vuelve a adjuntarla más tarde.

`GET /live/{runId}/instruments` muestra el último adjuntado de cada instrumento, con su `reason`.

Una cadena o un protocolo que `GET /exchanges` no lista para un exchange `dex` se rechaza con `400` al arrancar la
ejecución, y también un instrumento que no es una dirección (`["*"]` incluido, en cualquier plan), más de un instrumento, un
arranque que no nombra ninguna pool y un tipo `ticker`. Se exige una estrategia kline, como en cualquier fuente `kline`:
arrancar una estrategia ticker sobre una fuente `dex` se rechaza con `400`.

#### Varias pools en una ejecución

Una ejecución puede leer varias pools a la vez: adjunta cada una como su propia fuente (consulta [Adjuntar y quitar una
fuente](#attaching-and-detaching-a-source)). Tienen que estar en la misma cadena y el mismo protocolo, y tu plan limita
cuántas pools puedes seguir a la vez entre tus ejecuciones (`429`, con el número). Dos cosas son distintas de un arranque:

- **Una pool adjuntada a una ejecución que ya lee otra se lee desde el momento en que surte efecto.** No tiene historia:
  envía `warmFrom: 0` o déjalo sin enviar, porque cualquier otro valor es un `400`. Su primera señal llega unos segundos
  después de la petición: el adjuntado surte efecto con algo de adelanto, y luego vienen la
  espera de las operaciones tardías y el segundo de la propia vela. Solo la primera fuente de una
  ejecución en espera, que es la que la arranca, toma `warmFrom` como lo hace un arranque.
- **Una pool por par.** La estrategia ve el par (`WETH/USDG`), nunca la pool, así que no podría distinguir dos pools del mismo
  par, y un par suele tener varias (una por nivel de comisión). La primera pool que da una vela del par se la queda. Una pool
  del mismo par adjuntada después se retira: pasa a `DETACHED` con el `reason` `SAME_PAIR`, normalmente en menos de media
  hora desde que surte efecto, y ninguna de sus velas llega a la estrategia. Adjúntala a otra ejecución, o quita la primera
  pool.

#### El instrumento de una pool

Una pool se nombra por su dirección, pero la estrategia ve el par que llevan sus velas (`Rocco/WETH`), que solo se conoce
cuando la pool ha entregado una vela. Así que por defecto, con `resolveInstrument` a `true` al
[adjuntarla](#attaching-and-detaching-a-source), a la estrategia se le avisa en `onAttach` cuando la pool entrega su primera vela,
justo antes de esa vela, con el par como instrumento del adjuntado. De una pool que la plataforma rechaza antes de eso nunca se
avisó, y de su final tampoco.

Con `resolveInstrument` a `false`, `onAttach` corre enseguida, cuando la fuente surte efecto, con un instrumento provisional
construido con lo que dice el adjuntado: la dirección de la pool como base y `<exchange>:<segmento>` como cotizada, como
`0x52e65b17fb6e5ba00ed806f37afcd2daa50271ca/robinhood:uniswap-v3`. El provisional no es el par de las velas, así que una estrategia
que guarda su estado por el par de sus velas empareja `onAttach` y `onDetach` por el id del adjuntado, el mismo en los dos;
`onDetach` lleva el par si la pool entregó uno. Una fuente dada al arrancar una ejecución no tiene elección: se le avisa como con
`true`. Para elegir, arranca la ejecución sin fuente y adjúntala.

Un símbolo no identifica un token: se puede emitir otro con el mismo. Identifícalo por su dirección, que lleva cada señal de
una ejecución `dex` como `instrument.id`. Una primera vela necesita que la plataforma esté siguiendo la pool, así que con `true`
la estrategia se entera de una pool unos segundos después de que el adjuntado surta efecto, y de un token de pump.fun cuando
vuelve a operar.

## Adjuntar y quitar una fuente

Una ejecución no tiene por qué arrancar sobre un mercado. Arráncala sin `sources` y **espera** (`state: WAITING`): existe,
conserva su [URL de flujo](#a-plain-websocket-stream-of-a-run), su canal y sus cuentas de paper trading, no lee
datos de mercado y no ocupa ninguna plaza en la plataforma. Cuando una alerta te dice qué instrumento importa, **adjúntalo**;
cuando termines, **quítalo** y adjunta otro. Una ejecución arrancada con una entrada en `sources` es lo mismo con su primera
fuente ya adjuntada por ti.

`POST /live/{runId}/attachments` toma una fuente y responde `202`:

```json
{
  "source": {"venueType": "dex", "exchange": "robinhood", "segment": "uniswap-v3", "type": "kline",
             "instruments": ["0x3f4e0b2c8e1a4b6d9c0f1a2b3c4d5e6f708192a3"]},
  "warmFrom": 120,
  "ref": "alert-8841"
}
```

```json
{"attachmentId": "3p5YyWkq0vH2nJb7LrT9Zc", "state": "ATTACHING", "effectiveAtMs": 1758330015000}
```

| Campo | Qué significa |
|---|---|
| `source` | Obligatorio. La misma entrada que toma `sources` al arrancar, comprobada igual: exchange, segmento y tipo, y sus instrumentos (una fuente `dex` es exactamente una pool). Consulta [Fuentes](#sources). |
| `warmFrom` | Opcional. Cuántos segundos del flujo anteriores al adjuntado ve primero la estrategia, de `0` a `3600`, [como al arrancar](#warming-up-warmfrom) pero solo para esta fuente. Si se omite, el mismo valor por defecto que al arrancar. Una pool `dex` adjuntada a una ejecución que ya lee otra se lee desde ahora: `0`, u omitirlo, son los únicos valores que admite (consulta [Varias pools en una ejecución](#several-pools-in-one-run)). |
| `resolveInstrument` | Opcional, `true` por defecto; solo lo lee una pool `dex`. `true`: a la estrategia se le avisa de la fuente, con el par que llevan las velas de la pool, cuando la pool entrega su primera vela, y antes de esa vela. `false`: se le avisa enseguida, con un instrumento provisional hecho con la dirección de la pool y `<exchange>:<segmento>`. Consulta [El instrumento de una pool](#the-instrument-of-a-pool). Una fuente `cex` acepta el campo y lo ignora. |
| `emulator` | Opcional. Cómo ejecuta sus órdenes la cuenta paper de los instrumentos de esta fuente: `{kind, params}`, el mismo objeto que [`paper.emulator`](live_paper#execution-emulator). Solo para una ejecución arrancada con `paper.accounts: instrument` (una cuenta tiene un solo emulador, así que con las cuentas compartidas por moneda de cotización es el de `paper`); si no, `400`. Prevalece sobre el de la ejecución para estos instrumentos; omitido, la cuenta toma el de la ejecución. Se devuelve con la `source`. |
| `ref` | Opcional. Una cadena tuya, de hasta 64 caracteres. Enviar el mismo `ref` a la misma ejecución devuelve el adjuntado que ya hizo en lugar de hacer otro, así que una petición reintentada, o una alerta que llega dos veces, es segura. Enviar una fuente que la ejecución ya tiene adjuntada, o está adjuntando, devuelve también ese adjuntado, sea cual sea su `ref`. |

**Toda fuente adjuntada a la vez a una ejecución está en el mismo mercado**: el mismo exchange para un `cex`, la misma
cadena y el mismo protocolo para un `dex`. Una fuente de otro mercado se rechaza con `409` hasta que se quiten las demás.
Una ejecución en espera acepta cualquiera.

**Cuándo ocurre.** La primera fuente de una ejecución en espera la arranca, como lo hace un arranque. Cualquier otro
adjuntado, y todo quitado, surte efecto en `effectiveAtMs`, un momento unos segundos por delante que todas las ejecuciones
detrás de la ejecución aplican en la misma posición del mercado, de modo que siguen idénticas entre sí, como con un
[comando](#commands). El `202` es la aceptación; `state` dice cuándo ha ocurrido.

### Leer los adjuntados

`attachments` es una lista en la ejecución, en `GET /strategy/{strategyId}/live` y `GET /live/{runId}`: de cada uno, su
`attachmentId`, la `source` tal como la tiene la plataforma, `warmFrom`, `resolveInstrument`, tu `ref`, `state`, `reason` y `message` cuando hay
algo que decir, `data` cuando el adjuntado lo hizo un [aviso de un canal de señales](signals#what-the-strategy-reads-from-a-notice)
que lo llevaba (el mismo texto que la estrategia lee en `onAttach`), `createdAtMs` y `effectiveAtMs`. Las `sources` de la ejecución son las fuentes de sus adjuntados que están
`ATTACHING` o `ATTACHED`, y están vacías mientras espera.

Cada adjuntado lleva además `transitions`: cada cambio por el que pasó, del más antiguo al más reciente, con su `state`, cuándo
(`atMs`), y su `reason` y `message` cuando hubo algo que decir. Así se sabe desde cuándo se leía una fuente que la ejecución
soltó, o qué dijo un rechazo anterior.

`GET /live/{runId}` lleva un `ETag`: envíalo de vuelta en `If-None-Match` y, mientras nada de la ejecución haya cambiado, la
respuesta es `304` sin cuerpo. Una página que sigue una ejecución la lee tan a menudo como quiera casi sin coste. En `GET /live`,
cada ejecución lleva `names`: cómo llamaron a sus instrumentos los avisos que los adjuntaron, por instrumento, de modo que una
lista pueda mostrar el nombre de una pool en vez de su dirección.

Una ejecución en papel lleva además `paper`: su modo de cuenta y los primeros de sus totales (`totalPnl`, `totalPnlPct`,
`realisedPnlPct`, `asOfMs`, o `partial: true` mientras una posición no tiene valor), de modo que una lista muestra una cifra de
cada ejecución en papel sin leer cada una. Consulta [Paper trading](live_paper#totals-get-liverunidpapersummary).

`GET /live/{runId}/instruments` lo junta por instrumento: una entrada por cada instrumento que la ejecución lee o ha leído, los
que lee ahora primero, con su `symbol`, su `name`, su `source`, su último `attachment`, cuándo se produjeron la más antigua y la
más reciente de sus señales retenidas, y lo que cerró en él una ejecución en papel. Una página de una ejecución lo lee en una sola
petición.

| `state` | Qué significa |
|---|---|
| `ATTACHING` | Aceptado; surte efecto en `effectiveAtMs`. |
| `ATTACHED` | La ejecución lo está leyendo. |
| `DETACHING` | Un quitado está aceptado; surte efecto en su `effectiveAtMs`. |
| `DETACHED` | La ejecución ya no lo lee. `reason` dice por qué cuando no fuiste tú. |
| `REFUSED` | La plataforma no pudo seguirlo. `reason` y `message` dicen por qué. La ejecución queda como estaba. |

`reason` es una cadena que puede ganar valores: `OWNER` (lo quitaste tú), `REFUSED` (la plataforma lo rechazó), `POOL_GONE`
(una pool `dex` dejó de seguirse), `CAPACITY` (la plataforma no tiene sitio para seguirla), `SAME_PAIR` (una pool `dex` de un
par que la ejecución ya lee a través de otra pool), `STRATEGY` (la estrategia lo pidió) y `NO_DATA` (la plataforma lleva un
tiempo sin datos de la fuente: un instrumento de un exchange centralizado que no captura, o una pool o un token `dex` cuyos datos no
llegan). Una pool `dex` que la plataforma no seguirá no hace fallar la ejecución, tanto si la ejecución arrancó con ella como si
se adjuntó mientras la ejecución leía o esperaba. El adjuntado acaba `DETACHED` con el `reason`
`REFUSED` (no es una pool de ese protocolo en esa cadena) o `CAPACITY` (la plataforma no tiene sitio para seguirla),
normalmente en menos de medio minuto desde que surte efecto; la ejecución sigue con las fuentes que lee, o espera
al siguiente adjuntado si no tenía ninguna, y el `onDetach` de la estrategia recibe `CAPACITY` cuando la plataforma no tiene
sitio y `REFUSED` en cualquier otro caso, `SAME_PAIR` incluido.

Una pool o un token que deja de entregar se retira del mismo modo. Mientras sigue una pool, la plataforma publica una vela cada
segundo, una plana cuando no se negoció nada, así que un mercado que solo está tranquilo nunca se ve así; cuando la plataforma
lleva un tiempo sin ninguna vela de la fuente (su proveedor de datos no entrega, o un token no se ha negociado desde que lo
adjuntaste), el adjuntado acaba `DETACHED` con el `reason` `NO_DATA`, su plaza en tu plan vuelve a quedar libre y el `onDetach`
de la estrategia recibe `REFUSED`. Se aplica sin esperar a una vela, que una fuente callada nunca envía, así que una ejecución
cuyas fuentes están todas calladas las suelta y después espera al siguiente adjuntado. Un quitado no cierra nada: una posición
que la estrategia tenga en la fuente sigue como está (consulta [Una estrategia que deja una
fuente](#a-strategy-that-leaves-a-source)). Un aviso posterior sobre el mismo instrumento lo vuelve a adjuntar.

### Quitar

`DELETE /live/{runId}/attachments/{attachmentId}` responde `202` con el adjuntado en `DETACHING`; repetirlo no es un error.
En una ejecución que se ha detenido no hay nada que avisar, y el adjuntado pasa directamente a `DETACHED`. Las posiciones
que una [cuenta de paper trading](live_paper#gaps) tenía abiertas en los instrumentos de esa fuente se informan como
huecos. Cuando se quita la última fuente la ejecución vuelve a esperar: la memoria de la estrategia se libera, así que el
siguiente adjuntado la arranca limpia, y las cuentas de paper trading se conservan.

### Una estrategia que deja una fuente

Una estrategia puede terminar una fuente por sí sola, cuando ha acabado con el token o la pool: lo pide y la plataforma la quita. En
[QTScript](/docs/strategies/qtscript#a-strategy-that-leaves-a-source) un cuerpo de ventana, `onAttach { }` u `onDetach { }` llama a `detach()`; una
estrategia Java llama a `detach(instrument)`, `detach(context)` o, en una ventana, `detach()` ([Programar estrategias en
Java](/docs/strategies/java/strategy_coding#a-strategy-that-leaves-a-source)).

- **Es una petición, que se aplica antes del siguiente evento.** La fuente se lee hasta el evento que la estrategia estaba procesando
  cuando la pidió, y la plataforma la termina antes del primer evento posterior a ese, igual en cada ejecución del run, como con un
  [comando](#commands). Una ejecución que lee varias fuentes puede entregar a la estrategia un evento más de esa fuente que aquel en que la pidió.
- **Una fuente se quita entera.** Una fuente `cex` que lee varios instrumentos se va con todos: `detach` termina la fuente que
  lee el instrumento.
- **Desde `onDetach` no hace nada.** Una estrategia puede llamar a `detach` ahí, por ejemplo desde un código de cierre que comparte con
  los demás ganchos, y la plataforma ignora la petición: la fuente ya se está yendo.
- **No cierra nada ni cancela nada.** Una posición que tiene la estrategia es suya para cerrarla: emite la venta y después hace `detach`, en ese
  orden, como en [Una estrategia que deja una fuente](/docs/strategies/qtscript#a-strategy-that-leaves-a-source).
- **Un backtest se detiene ahí también.** En un [backtest](backtest_execute#a-strategy-can-end-its-backtest-early) o en una ejecución de barrido la estrategia deja de
  leer donde lo pide, y el job termina `Completed`; un backtest lee un solo instrumento, así que quitarlo termina la ejecución.
- **Termina como cualquier quitado.** El adjuntado pasa a `DETACHED` con el `reason` `STRATEGY`, a `onDetach` de la estrategia se le
  dice `STRATEGY`, y cuando era la última fuente la ejecución vuelve a esperar, de modo que el siguiente adjuntado, un aviso nuevo por ejemplo, la arranca.
- **Es una señal del tipo `system`**, `kind` `DETACH`, con el adjuntado en su `data`. Está en el histórico de la ejecución,
  `GET /live/{runId}/signals?type=system`: sin `type` el histórico no la lleva, así que un cliente que no conoce el tipo
  nunca la ve. Nunca se empuja por el canal.

### Qué puede rechazar un adjuntado

| Estado | Cuándo |
|---|---|
| `400` | El cuerpo: sin `source`, un `warmFrom` fuera de `0` a `3600`, un `ref` de más de 64 caracteres, un `resolveInstrument` que no es `true` ni `false`, un `emulator` que la ejecución no puede aceptar (sin `paper`, cuentas compartidas por moneda de cotización, un tipo o parámetro desconocido); o una fuente que un arranque rechazaría, con los mismos mensajes (una mal formada, una pool que no es una sola dirección, un tipo que la estrategia no puede consumir, un segmento sin datos en vivo); o un `warmFrom` por encima de `0` para una pool `dex` adjuntada a una ejecución que ya lee otra. o un instrumento comodín (`*`, o un par con `*` en un lado) en una ejecución arrancada con `paper.accounts: instrument`, en todos los planes (esa ejecución abre una cuenta por cada instrumento que lee, así que hay que nombrarlos: adjunta uno a uno, o una lista). |
| `402` | Un instrumento comodín en un plan que no lo incluye. |
| `404` | No existe esa ejecución, o no es tuya; en un quitado, no existe ese adjuntado. |
| `409` | La ejecución no está corriendo, o la fuente está en otro mercado distinto de los ya adjuntados. |
| `422` | Un instrumento que la selección registrada de la estrategia deja fuera (una línea `instruments` de QTScript). |
| `429` | Un límite de tu plan, que el mensaje nombra con su número: los instrumentos que una ejecución puede leer (el mismo límite que al arrancar, contado sobre todos sus adjuntados), las pools `dex` que puedes seguir a la vez entre tus ejecuciones (también contadas cuando una ejecución se arranca con una pool); o la plataforma no tiene sitio. |

Una ejecución cuenta para tu límite de ejecuciones en vivo solo mientras tiene una fuente adjuntada. Las ejecuciones que
mantienes en espera, sin ninguna, también están limitadas, por tu plan; el límite se aplica cuando arrancas una así, y un
arranque que lo supera se rechaza con `429` y `reason: WAITING_RUNS_LIMIT`, sin `Retry-After`: detén una de ellas o dale una
fuente a una.

El sandbox también acepta adjuntados. Su prueba cuenta solo el tiempo con una fuente adjuntada: una ejecución en espera no
la hace avanzar (consulta [Cuánto dura el sandbox](#how-long-the-sandbox-lasts-sandboxminutes)). Un [comando](#commands)
enviado a una ejecución sin fuente adjuntada se rechaza con `409`: no hay nada a lo que entregarlo.

La estrategia recibe aviso de cada adjuntado y quitado, consulta [QTScript](/docs/strategies/qtscript#attaching-and-detaching-a-source) y
[Programar estrategias en Java](/docs/strategies/java/strategy_coding#attaching-and-detaching-a-source).

### Grabar las señales de un adjuntado

Las señales de una ejecución se guardan durante un margen limitado (consulta [La ventana se mueve](#the-window-moves-and-cursors-expire)).
Una ejecución que espera puede además grabarlas en ficheros, para que mires después qué hizo con cada fuente. Arráncala sin
`sources` y con `storeSignals: true`:

```json
{"sources": [], "storeSignals": true}
```

`storeSignals` se fija al arrancar y vale para todos los adjuntados de la ejecución. Con una fuente en `sources` es `400`.

- **Qué se graba.** Cada adjuntado graba las señales que la ejecución publica sobre los instrumentos de la fuente desde que la
  fuente surte efecto hasta que la ejecución la suelta, por hora de mercado (`eventTsMs`), en la etapa `sandbox` y en la `live`:
  `hint`, `info`, `marker`, `command` y `system`. Lo que pertenece al tiempo que se reproduce para calentar (`warmFrom`) no
  forma parte de ella.
- **Paper trading.** En una ejecución con `paper.output: mix`, se graban también los elementos `paper` que nombran uno de los
  instrumentos de la fuente; los de una cuenta entera, sin instrumento, no. Con `separate`, el valor por defecto, el paper trading
  queda fuera de las señales de la ejecución, y de la grabación: léelo con las [rutas de paper](live_paper).
- **Una grabación por adjuntado.** Adjuntar de nuevo el mismo instrumento hace un adjuntado nuevo, con su propia grabación.
- **Solo el dueño**, también en una ejecución `public`.
- **Se guarda hasta que la borres.** Detener la ejecución no la elimina.
- **Usa tu almacenamiento.** Los ficheros cuentan contra tu `maxTotalStorageBytes` (consulta [Cuenta](account)). Cuando tu
  almacenamiento está lleno la grabación se corta y lo dice; la ejecución sigue.

**Cómo termina.** El adjuntado, en los `attachments` de la ejecución y en `GET /live/{runId}/instruments`, recibe
`signalsUpload` cuando su grabación ha terminado: después de que se suelte la fuente o de que la ejecución se detenga o falle,
o antes si se corta. Hasta entonces está ausente. Con `Done` o `Skipped`, `signalCount` dice cuántas señales contienen los
ficheros. La ejecución se lee distinta cuando eso ocurre, así que un cliente que la sigue por su `ETag` o por el
[canal `run:<runId>`](#knowing-when-a-run-changes-the-runrunid-channel) se entera.

| `signalsUpload` | Qué significa |
|---|---|
| `Done` | Los ficheros contienen la grabación. |
| `Skipped` | No había nada que grabar, o tu almacenamiento estaba lleno: los ficheros, si los hay, contienen lo que se había grabado. `signalsUploadReason` dice cuál. |
| `Failed` | No se pudo guardar; `signalsUploadReason` dice más. |
| `Deleted` | Borraste los ficheros. |

**Descargar.** `GET /live/{runId}/attachments/{attachmentId}/signals`:

```json
{
  "attachmentId": "3p5YyWkq0vH2nJb7LrT9Zc",
  "signalsUpload": "Done",
  "signalCount": 214,
  "signalsEventsUrl": "https://storage.qtsurfer.com/…/events.lastra",
  "signalsSeriesUrl": "https://storage.qtsurfer.com/…/series.lastra"
}
```

Las direcciones no duran: vuelve a leer la ruta para obtener otras nuevas. `DELETE` sobre la misma ruta elimina los ficheros de
una grabación terminada y libera su espacio.

**Los ficheros.** Dos ficheros [Lastra](https://github.com/QTSurfer/lastra-java), que se leen por ejemplo con
[lastra-java](https://github.com/QTSurfer/lastra-java) o [lastra-ts](https://github.com/QTSurfer/lastra-ts). El
**fichero de eventos** contiene, en su sección de eventos, una fila por cada señal `hint`, `marker`, `command`, `system` y
`paper`. El **fichero de series** contiene, en su sección de series, una fila por cada señal `info`. Las filas van en orden de
hora de mercado. Un fichero que no tendría filas no existe, y tampoco su dirección.

| Columna | Fichero | Tipo | Qué contiene |
|---|---|---|---|
| `eventTsMs` | los dos | long | Hora de mercado de la señal, en milisegundos desde la época. |
| `stage` | los dos | texto | `sandbox` o `live`. |
| `symbol` | los dos | texto | `instrument.symbol` de la señal. |
| `instrumentId` | los dos | texto | `instrument.id`, para una fuente `dex`; vacío en otro caso. |
| `paramsVersion` | los dos | long | El conjunto de parámetros en vigor. |
| `type` | eventos | texto | `hint`, `marker`, `command`, `system` o `paper`. |
| `kind` | eventos | texto | Como en la [señal](#signal-shape); vacío cuando no tiene. |
| `signalId` | eventos | texto | El id de la señal. |
| `order` | eventos | texto (JSON) | El `order` de un `hint`; vacío en otro caso. |
| `data` | eventos | texto (JSON) | El `data` de la señal. |
| `data.<key>` | series | double | Una columna por cada clave de `data` que contiene números; `NaN` en una fila sin número bajo esa clave. |
| `data` | series | texto (JSON) | Lo del `data` de una fila que no está en una columna `data.<key>`: otros tipos de valores, una clave demasiado larga para nombrar una columna, claves más allá de las que un fichero admite como columnas. |

Lee tanto las columnas `data.<key>` como `data`: un valor de una fila está en una o en otra. Cada fichero dice de qué es
grabación en los metadatos de su columna `eventTsMs`: `runId`, `attachmentId`, `venueType`, `exchange`, `segment` y `type`.

La serie contiene las señales `info` que publica la ejecución. En la etapa `live` no hay más que las que emite la estrategia:
emite lo que quieras mirar después, por ejemplo con `emitInfo`.

## Calentar la ejecución: `warmFrom`

Una estrategia que lee una media, una ventana o cualquier otro indicador necesita algo de historia antes
de que sus valores signifiquen algo: la media de los últimos 50 precios no tiene nada que promediar en su
primer tick. Por eso una ejecución arranca **en caliente**. Antes de su primer tick en vivo reproduce el
feed de mercado desde un momento poco anterior al arranque, y la estrategia ve ese tramo primero, como si
llevara tiempo en marcha. Mientras se pone al día, la ejecución puede mostrar `LAGGING`, y su primera señal
llega al canal y al flujo solo cuando se ha puesto al día. Las señales sobre el tiempo reproducido
describen hechos anteriores al arranque, así que no se emiten.

`warmFrom` es como eliges cuánto reproducir: el número de **segundos antes del arranque** desde los que
reproducir. Se fija en el cuerpo de `POST /strategy/{strategyId}/live`, junto a `sources`:

```json
{
  "sources": [
    {"venueType": "cex", "exchange": "binance", "segment": "spot", "type": "ticker", "instruments": ["BTC/USDT"]}
  ],
  "warmFrom": 300
}
```

| `warmFrom` | Qué ocurre |
|---|---|
| omitido | La plataforma elige cuánto reproducir hacia atrás, de modo que la primera barra de las ventanas habituales salga completa. El valor que eligió se devuelve como `warmFrom`. |
| `0` | Sin reproducción. La ejecución empieza en su arranque: entrega su primera señal en cuanto está en marcha, con indicadores que empiezan vacíos y una primera barra de ventana que puede ser parcial. |
| `1` a `3600` | La estrategia ve esa cantidad de segundos del feed anteriores al arranque y después continúa en vivo. |

- Es un entero de segundos de `0` a `3600` (una hora). Cualquier otro valor (un número negativo, uno
  superior a `3600`, una fracción, texto) se rechaza con `400`.
- Elígelo según lo que necesite la estrategia. Una estrategia con periodos de indicador largos debería
  pedir al menos el tiempo que tarda en llenarse su indicador más lento: con `0`, sus primeros valores se
  calculan sobre lo que haya llegado desde el arranque; si se omite, la reproducción la elige la plataforma y
  depende de cuándo arranque la ejecución.
- Solo se puede fijar **al arrancar la ejecución**. No es uno de los parámetros que acepta
  `PUT /live/{runId}/params` y no se puede añadir después: para cambiarlo, detén la ejecución y vuelve a
  arrancarla.
- La ejecución devuelve el valor en vigor como `warmFrom` cuando la lees (la respuesta de arranque,
  `GET /strategy/{strategyId}/live` y `GET /live/{runId}`; la respuesta al detener una ejecución no lo
  incluye): el que pediste o, si lo omitiste, el que eligió la plataforma. Envía ese número para obtener la
  misma cantidad de calentamiento en otra ejecución. Una ejecución arrancada antes de que existiera este
  campo no lleva `warmFrom` en absoluto; nunca es `null`.

## Cuánto dura el sandbox: `sandboxMinutes`

Toda ejecución empieza con una prueba en la etapa `sandbox` (consulta [Ciclo de vida](#lifecycle-sandbox-then-live)). Cuánto dura
depende de tu plan: cada plan tiene una **prueba más corta**, desde una hora hasta un día entero, y la más larga que tiene una
ejecución es de **24 horas**. Una ejecución que no pide nada recibe la prueba más corta que da su plan. La prueba cuenta solo el tiempo en que la ejecución tiene una fuente adjuntada (consulta [Adjuntar y quitar una fuente](#attaching-and-detaching-a-source)): una ejecución que espera no la hace avanzar.

`sandboxMinutes` es como pides una más larga. Se fija en el cuerpo de `POST /strategy/{strategyId}/live`, junto a `sources`:

```json
{
  "sources": [
    {"venueType": "cex", "exchange": "binance", "segment": "spot", "type": "ticker", "instruments": ["BTC/USDT"]}
  ],
  "sandboxMinutes": 480
}
```

| `sandboxMinutes` | Qué ocurre |
|---|---|
| omitido | La prueba más corta que da tu plan. |
| desde la más corta de tu plan hasta `1440` | La ejecución se prueba al menos esos minutos. |
| menos que la más corta de tu plan | `429`: el mensaje nombra tu plan y el número. Reintentar con el mismo valor no ayudará. |

- Es un entero de minutos de `5` a `1440`. Cualquier otro valor (texto, una fracción, `null`, un número fuera del rango) se
  rechaza con `400`.
- Es un **mínimo**, no el momento de la promoción. Una prueba tampoco ha terminado hasta que la plataforma ha alimentado a la
  ejecución con suficiente feed de mercado para juzgarla, aproximadamente una actualización por cada segundo de la prueba. Una
  ejecución sobre un instrumento tranquilo, con pocas actualizaciones, puede quedarse en el sandbox más allá de
  `sandboxMinutes`, hasta las 24 horas, y entonces se juzga con lo que ha recibido.
- Solo se puede fijar **al arrancar la ejecución**. No es uno de los parámetros que acepta `PUT /live/{runId}/params`: para
  cambiarlo, detén la ejecución y vuelve a arrancarla.
- La ejecución devuelve el valor en vigor como `sandboxMinutes` cuando la lees (la respuesta de arranque,
  `GET /strategy/{strategyId}/live` y `GET /live/{runId}`; la respuesta al detener una ejecución no lo incluye). Una ejecución
  que no tiene prueba no lleva `sandboxMinutes` en absoluto (nunca `null`): una arrancada antes de que existiera este campo, y una
  que [empieza directamente en `live`](#starting-again-does-not-repeat-the-trial) porque la estrategia ya ha pasado por la prueba.
  `"sandbox": true` pide la prueba, y entonces se aplica el mismo tiempo.

## Listar tus ejecuciones

`GET /live` (necesita un token Bearer) devuelve todas las ejecuciones que has arrancado — cualquier
`stage`, cualquier estado `desired`, cualquier `visibility` — de más nueva a más antigua, paginado
igual que `GET /live/public` (`cursor`/`limit`, `_links.next.href`). No filtra por `state`: una
prueba `sandbox` o una ejecución que ya has detenido sigue apareciendo, a diferencia de
`GET /live/public`, que no necesita cabecera `Authorization` pero solo lista ejecuciones ajenas —
de cualquiera, la tuya incluida — que sean `public` y estén corriendo (`RUNNING`).

## Leer una ejecución

`GET /live/{runId}` (necesita un token Bearer) devuelve una de tus ejecuciones por su propio id, sea cual
sea su `stage`, su estado `desired` o su `visibility` y por mucho tiempo que haga que la detuviste: el mismo
estado que da `GET /strategy/{strategyId}/live`, más `updatedAtMs`, cuándo cambió la ejecución por última vez.
Ese valor solo avanza, así que si mantienes tu propia copia de una ejecución, aplica una lectura solo si su
`updatedAtMs` es mayor que el que ya tienes. Una ejecución que no es tuya, o que no existe, responde `404`; una
ejecución que otra persona ha hecho pública se encuentra con `GET /live/public`, no aquí. Para saber cuándo volver a leerla,
sin leerla cada cierto tiempo, consulta [Saber cuándo cambia una ejecución](#knowing-when-a-run-changes-the-runrunid-channel).

### Qué alimenta una ejecución: `feed`

`GET /live/{runId}` y `GET /strategy/{strategyId}/live` llevan `feed`, que dice si la ejecución tiene algo que leer
y cuáles de tus suscripciones a [canales de señales](signals) le entregan fuentes:

```json
"feed": {
  "fed": true,
  "subscriptions": [
    {"subscriptionId": "7Qw2eRt5yUi8oPa1sDf4Gh", "channelId": "1Zx9cVb3nMq6wEr8tYu2Io", "channelName": "alpha", "maxRuns": 3, "runsFed": 1, "slotsLeft": 2}
  ]
}
```

`fed` es `true` cuando una suscripción alimenta la ejecución o esta tiene una fuente propia. `subscriptions` lista
tus suscripciones activas que la alimentan, la más antigua primero, cada una con las ejecuciones que puede alimentar
a la vez (`maxRuns`), las que alimenta ahora, esta incluida (`runsFed`), y las que aún puede admitir (`slotsLeft`).
Una ejecución que espera una fuente (`state: WAITING`) y a la que nada alimenta lleva además un `warning`: seguirá
esperando hasta que una suscripción le entregue algo o se le adjunte una fuente. `feed` está ausente cuando no se
puede leer en ese momento, lo cual no altera la ejecución.

## Visibilidad

Una ejecución es `private` por defecto — solo tú puedes leer su estado o recibir sus señales. Fijar
`visibility: public` (mediante `PATCH /live/{runId}`) hace dos cosas:

- aparece en el catálogo de `GET /live/public`, listada sin revelar quién es su dueño ni qué
  estrategia la ejecuta;
- su canal de señales (ver abajo) acepta una suscripción WebSocket de cualquiera, no solo de ti.

`public` es lo que pides, y surte efecto cuando la ejecución está en la etapa `live`: cuando se promueve, o de inmediato en una ejecución que arranca ahí. Hasta entonces —
mientras es una prueba `sandbox` — solo tú puedes leerla, por el canal y por las rutas de lectura, y
no aparece en el catálogo; nada de lo que hiciste hay que repetirlo en la promoción.

Quién puede leer qué, según la ejecución:

| La ejecución | Suscribirse a su canal y leer `.../signals`, `.../paper` | Listada en `GET /live/public` |
|---|---|---|
| Cualquier ejecución tuya | Tú, siempre | — |
| `private` | Solo tú | No |
| `public`, todavía en el `sandbox` | Solo tú (`public` surte efecto en la promoción) | No |
| `public`, promovida a `live` | Cualquiera | Sí, mientras está corriendo |

Una [URL de flujo](#a-plain-websocket-stream-of-a-run) es aparte de todo esto: es un secreto que creas
para una ejecución, y quien la tenga puede leer las señales de esa ejecución en cualquiera de las dos etapas,
diga lo que diga su `visibility`. Tú decides quién la tiene.

`relay` es aparte: solo decide si las señales de una ejecución se *empujan* por el canal WebSocket
(opt-in, en cualquiera de las dos etapas) y nunca quién puede leerlas. `GET /live/{runId}/signals`
sirve las señales de una ejecución hayas pedido `relay` o no.

Volver a `private` también desconecta a cualquiera que esté suscrito en ese momento a ese canal —
en el mejor esfuerzo, y no deshace el cambio de visibilidad si la desconexión en sí falla.

### Cambiar la visibilidad, el nombre o la descripción de una ejecución

`PATCH /live/{runId}` cambia cualquiera de los tres en una ejecución tuya, en cualquier etapa. Envía solo lo que cambia:

| Campo | Tipo | Efecto |
|---|---|---|
| `visibility` | `private` \| `public` | como arriba. Omitido, se queda como estaba; cualquier otro valor es `400` |
| `name`, `description` | string | las etiquetas de la ejecución. Omitida, cada una se queda como estaba; no hay forma de borrar una |

```
PATCH /v1/live/6TzAPiPpsOWwBLdLBZCxwH
{"visibility": "public", "name": "EMA cross, BTC"}

200
{"runId": "6TzAPiPpsOWwBLdLBZCxwH", "name": "EMA cross, BTC", "visibility": "public", "stage": "SANDBOX", "state": "RUNNING",
 "sources": [{"venueType": "cex", "exchange": "binance", "segment": "spot", "type": "ticker", "instruments": ["BTC/USDT"]}]}
```

Una ejecución que no es tuya, o que no existe, responde `404`.

## Parámetros en tiempo de ejecución

`params` en `POST /strategy/{strategyId}/live` solo fija los valores con los que **arranca** una
ejecución. Para cambiar uno mientras la ejecución sigue corriendo, llama a `PUT
/live/{runId}/params` (o la llamada WebSocket equivalente `live.params` de más abajo — ambas pasan
por la misma validación y aterrizan en el mismo valor en el mismo instante). Cada clave debe ser
una que tu estrategia declare; una clave no declarada es `400`.

Un `409` significa que la estrategia compilada de esta ejecución no tiene registro de los parámetros
que declara, así que no se pueden cambiar mientras corre. Una ejecución conserva la versión compilada
con la que arrancó: registra de nuevo la estrategia (`POST /strategy` con el mismo fuente, que la
compila otra vez) y arranca una ejecución nueva.

El `effectiveAtMs` de la respuesta no es "ahora" — son unos segundos más adelante, el primer
momento en que el nuevo valor está garantizado que se aplique. Este margen existe para que todas
las ejecuciones del run adopten el cambio en el mismo punto en
lugar de que una lo aplique unos eventos antes que otra.

```
PUT /live/6TzAPiPpsOWwBLdLBZCxwH/params
{"params": {"emaFastPeriod": "12"}}

200
{"runId": "6TzAPiPpsOWwBLdLBZCxwH", "paramsVersion": 2, "effectiveAtMs": 1758330015000}
```

Una ejecución que no lee ninguna fuente (`state: WAITING`) no está corriendo en ningún sitio, así que no hay un momento en el
que aplicar el cambio. Los valores nuevos se guardan para la ejecución y esta arranca con ellos cuando se le adjunta la primera
fuente; la respuesta no lleva `effectiveAtMs`:

```
PUT /live/6TzAPiPpsOWwBLdLBZCxwH/params
{"params": {"emaFastPeriod": "12"}}

200
{"runId": "6TzAPiPpsOWwBLdLBZCxwH", "paramsVersion": 2}
```

## Comandos

`POST /live/{runId}/commands` le dice algo a una estrategia en marcha sin reiniciarla, para una estrategia que
implementa `CommandRequestHandler` del motor — una estrategia Java directamente (consulta
[Programar estrategias en Java](/docs/strategies/java/strategy_coding#receiving-commands)), o una estrategia QTScript mediante
`onCommand { }` (consulta [QTScript](/docs/strategies/qtscript#handling-a-command)). Acepta `{"command": "<texto>"}` — una
cadena simple — y un
objeto `properties` opcional, de tu elección, que viaja sin cambios hasta el propio manejador de la estrategia;
`command` y `properties` son las únicas claves que puede llevar el cuerpo. Responde `202` con `commandId` y
`effectiveAtMs`, la posición de mercado en la que lo aplica cada ejecución detrás del run.

**Un comando es transitorio**, a diferencia de un parámetro: es un evento, no un valor guardado, y nada de él se
escribe en la ejecución. No se reproduce cuando una ejecución se reinicia, así que un
comando de antes de un reinicio simplemente no llega a la ejecución reiniciada — una que ya estaba corriendo cuando llegó lo aplica, una
que arranca después no. Todo lo que la estrategia necesite recordar entre reinicios va en un parámetro
(`PUT /live/{runId}/params`), que sí tiene un valor guardado.

Un `409` significa una de cuatro cosas, cada una con su propio mensaje: la ejecución no está corriendo; la ejecución no tiene ninguna fuente de datos de mercado adjuntada, así que no hay nada a lo que entregar el comando (consulta [Adjuntar y quitar una fuente](#attaching-and-detaching-a-source)); la estrategia
compilada de esta ejecución no tiene registro de si maneja comandos (regístrala de nuevo y arranca una ejecución
nueva, igual que el `409` de `params`); o la estrategia no implementa `CommandRequestHandler` en absoluto. Un `503`
significa que el comando no se pudo entregar ahora mismo y **no** se envió — no hay una vía alternativa para un
evento como sí la hay para una fila de parámetro, así que reintenta la petición misma.

```
POST /live/6TzAPiPpsOWwBLdLBZCxwH/commands
{"command": "flatten", "properties": {"instrument": "BTC/USDT"}}

202
{"runId": "6TzAPiPpsOWwBLdLBZCxwH", "commandId": "0e3f2f1a-9c4b-4d3e-8a2f-6b7c5d4e3f21", "effectiveAtMs": 1758330015000}
```

## Recibir señales y actualizar parámetros en vivo: la conexión WebSocket

Sondear `GET .../live` te dice el *estado* de la ejecución; no transmite su salida. Para recibir
las señales de una ejecución a medida que ocurren, o para enviar una actualización de parámetros
por la misma conexión en lugar de una llamada REST aparte, abre una conexión WebSocket.

La conexión habla el protocolo cliente de [Centrifugo](https://centrifugal.dev) v6 (JSON). Su
contrato legible por máquina es [`asyncapi.yaml`](https://github.com/QTSurfer/qtsurfer-api/blob/main/asyncapi.yaml), junto al spec OpenAPI: la URL,
cada trama, los nombres de canal, la llamada `live.params` y los códigos de error, con el payload
de la señal compartido con el esquema REST `LiveSignal`.

Los SDKs de Java y TypeScript ya envuelven esta conexión (`connectLive`) — consulta
[Clientes y SDKs](/docs/developers/clients-and-sdks) — así que con uno de ellos puede que no necesites hablar el
protocolo directamente. El SDK de Python no: cubre la parte REST de una ejecución en vivo, señales retenidas incluidas, y
un programa en Python recibe las señales según ocurren mediante una
[URL de flujo](#a-plain-websocket-stream-of-a-run). Yendo directo, el cliente más sencillo es una librería oficial de
Centrifugo — [`centrifuge`](https://github.com/centrifugal/centrifuge-js) (JavaScript/TypeScript),
[`centrifuge-java`](https://github.com/centrifugal/centrifuge-java),
[`centrifuge-python`](https://github.com/centrifugal/centrifuge-python) y
[otras](https://centrifugal.dev/docs/transports/client_sdk) — porque ya se encarga de los pings, la
renovación del token y la reconexión que se describen abajo. Con una, solo aportas la URL, una
función que genera un token, el nombre del canal y el método RPC.

Las señales solo llegan a este canal para una ejecución arrancada con `relay: true` (campo propio
de `POST .../live`, `false` por defecto). Llegan desde la primera señal de la ejecución, también en la
etapa `sandbox`, donde solo tú puedes suscribirte; el mismo canal continúa sin cambios cuando la
ejecución se promueve a `live`, sobre la misma suscripción: `stage` pasa de `sandbox` a `live` y no
hay que rehacer nada. La ejecución tarda un rato en arrancar en la etapa `live`, así que el canal puede
quedarse en silencio varios minutos en torno a la promoción; lo que la ejecución produjo entretanto
llega después en orden, y cada señal llega una sola vez. `GET`/`PATCH .../live` devuelven en `relay`
lo que se pidió.

1. **Genera un token.** `POST /live/token` (JWT bearer, igual que cualquier otro endpoint) devuelve
   un `token` de corta duración y su `expiresAtMs`.
2. **Conecta.** Abre un WebSocket a `wss://rt.qtsurfer.net/connection/websocket` y envía, como
   primer mensaje:
   ```json
   {"id": 1, "connect": {"token": "<el token del paso 1>"}}
   ```
   Una conexión exitosa responde con tu propio id de `client`, y cuánto le queda al token:
   ```json
   {"id": 1, "connect": {"client": "<id-de-cliente>", "expires": true, "ttl": 600, "ping": 25, "pong": true}}
   ```
   `ttl` y `ping` están en segundos. Un token que no se acepta cierra el socket con el código de
   cierre `3500` (`invalid token`). Desde un cliente que no es un navegador ni Node, una biblioteca WebSocket de
   Python por ejemplo, esta dirección puede rechazarse en el borde de la red con un `403`, y un `User-Agent` o un
   `Origin` propios no lo cambian. No es el `403 error code: 1010` de las rutas REST, que un `User-Agent` propio sí arregla
   ([Autenticación](auth#getting-a-token)): aquel afecta a las peticiones REST, este a la conexión. Ese cliente lee la ejecución con una
   [URL de flujo](#a-plain-websocket-stream-of-a-run) en su lugar.
3. **Suscríbete al canal de señales de la ejecución**, llamado `sig:<runId>` — por ejemplo
   `sig:6TzAPiPpsOWwBLdLBZCxwH`:
   ```json
   {"id": 2, "subscribe": {"channel": "sig:6TzAPiPpsOWwBLdLBZCxwH"}}
   ```
   Puedes suscribirte al canal de cualquier ejecución de esta forma, pero la conexión solo se
   admite realmente en él si eres el dueño de esa ejecución, o es `public` **y** ha alcanzado la
   etapa `live` — el canal de una ejecución privada ajena, y el de una ejecución pública que todavía
   está en el `sandbox`, rechazan la suscripción con
   `{"id": 2, "error": {"code": 103, "message": "permission denied"}}`. Cada señal llega entonces
   como una trama `push`, sin `id`; la señal en sí es su `pub.data`, en la forma de abajo:
   ```json
   {"push": {"channel": "sig:6TzAPiPpsOWwBLdLBZCxwH", "pub": {"data": {"v": 1, "signalId": "…", …}, "offset": 42}}}
   ```
   Si la ejecución se pone en privado mientras estás suscrito y no es tuya, el servidor te retira
   con `{"push": {"channel": "sig:…", "unsubscribe": {"code": 2000, "reason": "server unsubscribe"}}}`,
   y no te vuelve a suscribir.
4. **Llama a `live.params`** (la forma WebSocket de `PUT /live/{runId}/params`, solo para el
   dueño):
   ```json
   {"id": 3, "rpc": {"method": "live.params", "data": {"runId": "6TzAPiPpsOWwBLdLBZCxwH", "params": {"emaFastPeriod": "12"}}}}
   ```
   Éxito:
   ```json
   {"id": 3, "rpc": {"data": {"runId": "6TzAPiPpsOWwBLdLBZCxwH", "paramsVersion": 2, "effectiveAtMs": 1758330015000}}}
   ```
   Fallo (refleja el mismo 400/404/409 del endpoint REST):
   ```json
   {"id": 3, "error": {"code": 404, "message": "no such run"}}
   ```
5. **Mantén la conexión viva.** El servidor envía una trama vacía `{}` como ping; responde a cada
   una con `{}` (eso es lo que pide `"pong": true` en la respuesta de conexión). Si no llega nada
   durante bastante más de `ping` segundos, trata la conexión como muerta y reconecta.
6. **Renueva el token antes de que se acabe el `ttl`**, sobre la misma conexión — genera uno nuevo
   con `POST /live/token` y envíalo:
   ```json
   {"id": 4, "refresh": {"token": "<un token nuevo>"}}
   ```
   que responde `{"id": 4, "refresh": {"expires": true, "ttl": 600}}`. Tus suscripciones no se ven
   afectadas. Una conexión cuyo token no se renueva a tiempo se cierra con el código de cierre
   `3005` (`connection expired`); reconecta con un token nuevo.

Algunos detalles del protocolo a conocer si escribes tu propio cliente: cada respuesta lleva el
`id` del comando que contesta, las tramas que el servidor envía por su cuenta (pushes, pings) no
llevan ninguno, y una trama WebSocket puede contener varias respuestas, un objeto JSON por línea.
Una página de navegador servida desde el origen de otro sitio se rechaza en el *upgrade* del
WebSocket (`403`); un cliente que no envía cabecera `Origin`, como un programa del lado del
servidor o un SDK, no se ve afectado.

Tras una desconexión, el canal no reproduce por sí solo lo que te perdiste: léelo de vuelta con `history`
mientras la ejecución está en la etapa `sandbox` ([siguiente sección](#reading-earlier-signals-over-the-connection)),
o con `GET /live/{runId}/signals` (más abajo) en cualquiera de las dos etapas, deduplicando por `signalId`.

### Leer señales anteriores por la conexión

Un cliente que se conecta tarde, o que estuvo desconectado un momento, puede leer por la misma conexión las
señales que una ejecución en la etapa `sandbox` acaba de producir, sin una llamada REST. Envía `history` en un
canal al que estés suscrito:
```json
{"id": 5, "history": {"channel": "sig:6TzAPiPpsOWwBLdLBZCxwH", "limit": 300}}
```
Responde con las señales, de la más antigua a la más reciente, cada una con el `offset` con el que se empujó,
y con el `epoch` y el `offset` más reciente que guarda el canal:
```json
{"id": 5, "history": {"publications": [{"data": {"v": 1, "signalId": "…", …}, "offset": 41}, {"data": {"v": 1, "signalId": "…", …}, "offset": 42}], "epoch": "SQRGfEAq", "offset": 42}}
```

- **Qué contiene.** Solo las señales más recientes de la etapa `sandbox`, durante un tiempo limitado después
  de la última señal de `sandbox` de la ejecución, cuando se vacía. No se guarda nada
  de la etapa `live`: una vez promovida la ejecución, el historial deja de crecer y se vacía poco después
  de la última señal de `sandbox`. Para leer más atrás, o cualquier señal de `live`, usa
  `GET /live/{runId}/signals` (más abajo).
  Una ejecución que arranca en `live` (consulta [Volver a arrancar no repite la prueba](#starting-again-does-not-repeat-the-trial))
  nunca tiene historial aquí; arráncala con `"sandbox": true` si lo necesitas.
- **Nada se reproduce por sí solo.** Suscribirte, y volver a suscribirte tras una desconexión, nunca entrega
  señales pasadas; `history` es la única forma de leerlas.
- **Quién puede leerlo.** Una conexión suscrita al canal; mientras una ejecución está en la etapa `sandbox`,
  ese es su propietario. Una conexión que no está suscrita recibe el error `103`.
- **Cómo usarlo.** Suscríbete primero, para no perder nada, y luego llama a `history` con `limit` `300`. Las
  señales empujadas entretanto y las de la respuesta se solapan: conserva una sola copia por `signalId`.
- **Tras una desconexión.** Vuelve a suscribirte y llama a `history` con `since`: el `offset` de la última
  señal que tienes y el `epoch` de una respuesta anterior de `history`:
  ```json
  {"id": 6, "history": {"channel": "sig:6TzAPiPpsOWwBLdLBZCxwH", "limit": 300, "since": {"offset": 42, "epoch": "SQRGfEAq"}}}
  ```
  La respuesta contiene solo las señales posteriores a esa posición. Un cliente que aún no ha llamado a
  `history` no tiene `epoch`: llámalo una vez sin `since`.
- **Cuando se pierde el historial.** Si la plataforma pierde el historial del canal (por ejemplo cuando se
  reinicia el servicio en tiempo real), su `epoch` cambia, y un `since` con el antiguo responde
  `{"id": 6, "error": {"code": 112, "message": "unrecoverable position"}}`. Vuelve a llamar a `history` sin
  `since`; lo que se produjo antes de la pérdida solo está disponible en `GET /live/{runId}/signals`.
- `limit` `0` no devuelve señales, solo la posición (`epoch` y `offset`).

### Forma de la señal

Cada señal empujada en un canal `sig:<runId>` (el `pub.data` de la trama `push`):

```json
{
  "v": 1,
  "signalId": "…",
  "runId": "6TzAPiPpsOWwBLdLBZCxwH",
  "stage": "live",
  "paramsVersion": 2,
  "type": "hint",
  "kind": "BUY",
  "eventTsMs": 1758330012000,
  "emittedAtMs": 1758330012040,
  "instrument": {"exchange": "binance", "segment": "spot", "symbol": "BTC/USDT"},
  "order": {"orderKind": "MARKET", "price": null, "amount": null, "stopPrice": null, "trailPct": null},
  "data": {},
  "regenerated": false,
  "digest": "…"
}
```

| campo | significado |
|---|---|
| `signalId` | Id estable de esta señal exacta — deduplica con él si tu conexión se reconecta a mitad de flujo. |
| `stage` | `sandbox` o `live`, en minúsculas (el `stage` de la propia ejecución es `SANDBOX` o `LIVE`: las mismas dos etapas): la etapa en la que estaba la ejecución cuando produjo la señal. Solo tú recibes una señal `sandbox` por este canal; todos los admitidos en el canal reciben las `live`. |
| `paramsVersion` | El conjunto de parámetros vigente cuando se produjo esta señal. |
| `type` | `hint`, `info`, `marker`, o `command` — más `paper` al leer el histórico de una ejecución `mix`, y `system` cuando una estrategia pide a la plataforma que quite una fuente (nunca se empuja por este canal, consulta [Una estrategia que deja una fuente](#a-strategy-that-leaves-a-source)); el histórico lleva `system` solo cuando `type` lo pide (consulta [Paper trading](live_paper#output-separate-or-mix); los elementos paper nunca se empujan por este canal). |
| `kind` | `BUY`/`SELL` para un `hint`; el nombre del comando para un `command`; `DETACH` para un `system`; ausente en otro caso. |
| `eventTsMs` | Hora de mercado en que se produjo la señal: el instante de los datos de mercado que leía la estrategia. Es el reloj de todo lo que la ejecución registra sobre el mercado, así que una operación de [paper](live_paper) se abre y se cierra en el `eventTsMs` de los hints `BUY` y `SELL` que la hicieron: su `openedAtMs` y su `closedAtMs` en `GET /live/{runId}/trades` son esos valores, al milisegundo. Para emparejar un hint con una operación, compara `eventTsMs`. |
| `emittedAtMs` | El momento en que se publicó la señal, según el reloj de la plataforma, siempre ≥ `eventTsMs`. Sigue de cerca a `eventTsMs` mientras la ejecución lee el mercado según ocurre. Es posterior cuando la ejecución se estaba poniendo al día, por ejemplo tras una promoción o un reinicio, cuando vuelve a leer datos que no había procesado: las señales del tramo que recupera se publican juntas, mucho después de la hora de mercado a la que se refieren. Nunca emparejes un hint con una operación por `emittedAtMs`. |
| `instrument` | El instrumento sobre el que trata la señal: `exchange`, `segment` y `symbol` (`BTC/USDT`). Para una ejecución `dex` también `id`, el contrato: la dirección de la pool, o el mint del token. El `symbol` es el par tal como lo nombran las velas y no identifica un token, así que actúa sobre `id`. |
| `order` | Presente solo para un `hint`. |
| `data` | El payload de forma libre propio de la señal: lo que la estrategia puso ahí con `signal.set(...)`. Quien pueda leer la ejecución puede leerlo, así que en una ejecución `public` es público. Una señal cuyo `data` pese más de 8 KiB (8.192 bytes de su JSON) no se empuja por este canal; [la ruta de historial](#reading-signals-a-run-already-produced) la devuelve entera. |
| `regenerated` | `true` solo para una señal republicada para rellenar un hueco en el histórico registrado — siempre `false` para una señal que ves por primera vez. |
| `digest` | Hash del contenido, para verificar que dos entregas independientes de la misma señal concuerdan. |

Quién es el dueño de la ejecución, qué estrategia o compilación produjo una señal, y la posición
exacta de datos de mercado detrás de ella nunca se incluyen en este canal, sea la ejecución
pública o privada.

## Saber cuándo cambia una ejecución: el canal `run:<runId>`

Una página o un programa que sigue una ejecución no tiene que leerla cada cierto tiempo para enterarse de que arrancó, se
promovió, falló, o tomó o soltó una fuente. En la misma [conexión WebSocket](#receiving-signals-and-updating-parameters-live-the-websocket-connection),
suscríbete a `run:<runId>`:
```json
{"id": 7, "subscribe": {"channel": "run:6TzAPiPpsOWwBLdLBZCxwH"}}
```
Solo puede el dueño de la ejecución, sea cual sea su `visibility`; cualquier otro recibe `{"id": 7, "error": {"code": 103,
"message": "permission denied"}}`. No depende de `relay`, y funciona en todas las etapas, también para una ejecución que
espera una fuente.

Cuando algo de la ejecución cambia, llega un aviso:
```json
{"push": {"channel": "run:6TzAPiPpsOWwBLdLBZCxwH", "pub": {"data": {"v": 1, "runId": "6TzAPiPpsOWwBLdLBZCxwH", "changed": ["attachments"], "atMs": 1790000000000}}}}
```
Un aviso dice que algo cambió, no cómo está ahora. Vuelve a leerlo:

| En `changed` | Vuelve a leer |
|---|---|
| `run` | `GET /live/{runId}`: su estado, `stage`, `desired`, `reason`, parámetros, nombre y visibilidad |
| `attachments` | `GET /live/{runId}`: los `attachments`, con su `state`, `reason` y `transitions` |
| `deliveries` | `GET /live/{runId}/deliveries` |

- `changed` puede ganar valores: ignora los que no conozcas.
- Varios cambios pueden llegar en un solo aviso, y el mismo cambio puede anunciarse dos veces. Volver a leer siempre es
  seguro; con el `ETag` de tu último `GET /live/{runId}` en `If-None-Match` cuesta un `304` cuando lo que leerías es lo
  que ya tienes.
- La entrega es la mejor posible y el canal no guarda nada. Lee la ejecución una vez después de suscribirte y después de
  cada reconexión, y si no puedes permitirte perder un cambio, mantén también una lectura lenta de la ejecución.
- Las señales no se anuncian aquí: llegan por [`sig:<runId>`](#receiving-signals-and-updating-parameters-live-the-websocket-connection).
  Tampoco las cifras de `stats` ni los resultados de una ejecución en papel, que cambian todo el rato mientras una
  ejecución lee un mercado.

## Un flujo WebSocket plano de una ejecución

La conexión de arriba es un protocolo: un token, una suscripción, tramas propias. Una **URL de flujo** es la
alternativa sencilla. Es una sola dirección que abres como un WebSocket corriente — desde un script, desde una
herramienta de línea de comandos como [`websocat`](https://github.com/vi/websocat), o desde un servicio tuyo que
reenvía tus señales a otros — y cada señal de la ejecución llega como **una trama de texto JSON**. No hay token
que generar, nada a lo que suscribirse y nada que enviar.

También es la vía de entrada para un cliente que no es un navegador ni Node. La conexión con token, de arriba,
puede rechazarse a un cliente así, una biblioteca WebSocket de Python por ejemplo, en el borde de la red; una URL
de flujo no lleva clave ni token y se acepta desde cualquier cliente.

Está pensada para tus propias pruebas, para clientes sencillos y para servicios que reenvían tus señales a muchas
conexiones por su cuenta: esta dirección está limitada en cuántas conexiones acepta (consulta abajo), así que un
servicio que atiende a muchos lectores mantiene una sola conexión y reparte las señales él mismo.

Está disponible desde la etapa `sandbox`, de modo que puedes probarla antes de que la ejecución se promueva, en los
planes que pueden difundir (los planes Pro y Elite: tu plan es el `tier` que devuelve [`GET /account`](account)).
Cualquier otro plan se rechaza con `402`, nombrando el plan.

### Conseguir una

Pídela **al arrancar la ejecución**, con `stream: true` en `POST /strategy/{strategyId}/live`. Activa `relay`, y
no se puede añadir a una ejecución más tarde. La respuesta lleva la dirección como `streamUrl`:

```json
{
  "runId": "5t5oAmQ4PD0lQRoCU58uE0",
  "stage": "SANDBOX",
  "relay": true,
  "streamUrl": "wss://…"
}
```

`GET /strategy/{strategyId}/live` devuelve la misma `streamUrl` mientras la ejecución esté corriendo y tu plan lo
permita. No está en ninguna otra respuesta: ni cuando la ejecución está detenida, ni en `GET /live/{runId}`, ni
en el catálogo público. Usa la dirección exactamente como se devuelve; es opaca.

**Trátala como una contraseña.** Cualquiera que la tenga puede leer las señales de la ejecución, también las del
sandbox. No la pongas en un repositorio, un log, una captura de pantalla ni un chat compartido. Si puede haberse
filtrado, [rótala](#rotating-and-revoking-it). Eres responsable de a quién se la das y de lo que se haga con las
señales que reenvías.

### Qué llega

Cada trama de texto es exactamente una señal, el mismo objeto que el `pub.data` de un envío del canal
`sig:<runId>` (consulta [Forma de la señal](#signal-shape)), `stage` incluido, de modo que quien recibe
puede distinguir una prueba de sandbox de la real. No hay mensaje de conexión ni envoltorio alguno, y nada que
responder: tu biblioteca de WebSocket responde a los pings que envía el servicio. Una señal cuyo `data` pese más
de 8 KiB no se envía, igual que en el canal.

```bash
websocat "$STREAM_URL"
```

Todo lo que envíes se ignora, y una trama tuya de más de 1 KiB cierra la conexión.

### Reconectar

Las conexiones terminan (un reinicio del servicio, un fallo de red), así que un cliente reconecta. Para reanudar
sin huecos, añade el `signalId` de la última señal que recibiste como parámetro de consulta,
`?after=<signalId>`: el servicio envía las señales posteriores a esa, y sigue en vivo, cada señal una vez.

Solo conserva las señales más recientes de una ejecución, **unos pocos minutos** y menos para una ejecución cuyas
señales son grandes. Si la señal que nombras ya no se conserva, la conexión se cierra con `4001` antes de enviar
ninguna trama: lee lo que te perdiste con [`GET /live/{runId}/signals`](#reading-signals-a-run-already-produced)
y vuelve a conectar sin `after`. Hagas lo que hagas, deduplica por `signalId`.

### Límites, y por qué se cierra una conexión

- Cuenta con **2** conexiones abiertas a la vez en una URL (la segunda cubre el solape mientras reconectas), y
  **10** desde una misma dirección de cliente. Son los números para los que diseñar, no muros exactos: el servicio
  cuenta las conexiones en más de un sitio, así que a veces se acepta una de más. Una conexión que se rechaza se
  cierra con `1013` una vez abierta, o se deja fuera antes de abrirse, cuando falla el propio handshake (con
  `429`, o con un error de pasarela como `502`).
- Un lector que no sigue el ritmo se desconecta; nunca ralentiza a nadie más.
- Una dirección de cliente que insiste en presentar URL que no funcionan se rechaza durante un tiempo (`429`).

Una dirección que no es una URL de flujo válida, o una que ha dejado de funcionar, responde `404` al intento de
conexión, sin decir nunca cuál de las dos; `503` significa que lo intentes de nuevo en un momento. Una vez abierta,
una conexión puede cerrarse con:

| Código | Significado | Qué hacer |
|---|---|---|
| `1008` | La URL ya no funciona: se rotó o se revocó, la ejecución se detuvo, o tu plan ya no te permite difundir. | No reintentes la misma URL. Lee `GET /strategy/{strategyId}/live` para la actual. |
| `1013` | Demasiadas conexiones en esta URL o desde esta dirección, la conexión no pudo seguir el ritmo, o el servicio no pudo confirmar la URL por un momento. | Espera y reconecta, con `after`. |
| `4001` | La señal de `after` ya no se conserva. | Lee el historial y conecta sin `after`. |
| `1001` | El servicio se está reiniciando. | Reconecta enseguida, con `after`. |
| `1009` | Enviaste una trama de más de 1 KiB. | No envíes tramas. |

Si tu plan deja de permitirte difundir, la URL deja de mostrarse y las conexiones abiertas se cierran con `1008`,
normalmente en menos de un minuto; si el plan vuelve a permitirte difundir, la misma URL vuelve a funcionar.

### Rotar y revocar la URL

- `POST /live/{runId}/stream` da a la ejecución una dirección **nueva** y retira la antigua: las conexiones en la
  dirección antigua se cierran con `1008` poco después. Solo para una ejecución en marcha que se arrancó con
  un flujo.
- `DELETE /live/{runId}/stream` la revoca **para siempre**: las conexiones se cierran y la dirección responde
  `404`. La ejecución sigue corriendo, y no se le puede volver a añadir un flujo: arranca la ejecución de nuevo con
  `stream: true` para conseguir uno nuevo. Siempre está permitido, sea cual sea tu plan, y repetirlo no es un error.

## Leer las señales que una ejecución ya produjo

El canal de arriba es solo en vivo: lleva lo que ocurre mientras estás conectado, y solo para una
ejecución que pidió `relay`. `GET /live/{runId}/signals` sirve el registro en su lugar — las
señales de una ejecución se guardan de todas formas, así que esto funciona tanto si `relay` estuvo
activo como si no, y en ambas etapas. Úsalo para ponerte al día tras una desconexión, para leer una
ejecución a la que nunca hiciste relay, o simplemente para paginar hacia atrás sobre lo que ya ha
pasado.

```
GET /v1/live/6TzAPiPpsOWwBLdLBZCxwH/signals?sinceMs=1758330000000&limit=20

200
{
  "signals": [ { "signalId": "…", "eventTsMs": 1758330012000, … } ],
  "availableSinceMs": 1757725212000,
  "_links": {"next": {"href": "/v1/live/6TzAPiPpsOWwBLdLBZCxwH/signals?cursor=eyJzZXEiOjQyfQ&limit=20"}}
}
```

Cada entrada tiene la misma forma que empuja el canal — la tabla de arriba aplica sin cambios,
salvo que aquí `stage` es la etapa en la que estaba la ejecución cuando se produjo la señal, así
que las señales de una ejecución sandbox se leen como `sandbox`. Pagina con `_links.next` mientras
esté presente; `limit` es 20 por defecto y su tope es 500. Legible por el dueño de la ejecución, y
por cualquiera si la ejecución es `public` — la misma regla que aplica el canal a una suscripción.

### Primero las más nuevas

`order=desc` da primero las señales más nuevas, y su `_links.next` va hacia atrás en el tiempo: la página siguiente contiene las
señales anteriores a la más antigua de esta. Es la forma de mostrar «las últimas N» en una sola petición:

```
GET /v1/live/6TzAPiPpsOWwBLdLBZCxwH/signals?order=desc&limit=30
```

Una lectura de más nuevas a más antiguas responde con lo que hay, sin retener, y `sinceMs` es entonces hasta dónde retroceder.
Un cursor continúa en el orden en que se dio: pasarlo con el otro `order` es un `400`.

### Filtrar por instrumento

`instrument` es opcional y reduce la página sin cambiar nada más:

| `instrument` | devuelve |
|---|---|
| omitido, o `*` | todos los instrumentos que cubre la ejecución |
| `BTC/USDT` | solo ese par |
| `*/USDT` | cualquier base contra esa cotizada |
| `BTC/*` | esa base contra cualquier cotizada |
| `BTC/USDT,ETH/EUR` | cada par de la lista |

Los símbolos coinciden exactamente, mayúsculas incluidas — pásalos tal como los reporta esta API
(como aparecen en `sources` de la propia ejecución, o en `instrument.symbol` de una señal).

### Filtrar por id de instrumento y por clase

`instrumentId` conserva las señales de uno o más instrumentos por el `instrument.id` que llevan, separados por comas y con
coincidencia exacta. Para una pool, cuyo símbolo es una forma corta de su dirección, es la manera de pedir un instrumento: pasa la
dirección. No se puede combinar con `instrument`. `kind` conserva una o más clases (`?type=hint&kind=BUY,SELL`).

Estos dos se comprueban en cada señal y no en el registro entero, así que cuando coinciden pocas de las señales leídas, una página
puede volver corta, o incluso vacía, y aun así llevar `_links.next`. Síguelo: continúa desde donde se detuvo la lectura.

### Filtrar por tipo

`type` reduce a uno o más tipos de señal, separados por comas: `hint`, `info`, `marker`, `command`,
`paper`, `system`. Sin `type` se devuelven los cinco primeros y `system` no. Se combina con `instrument` — `?type=hint&instrument=*/USDT` son todos los hints de un par
USDT. Ambos filtros se arrastran en `_links.next`, así que seguirlo mantiene la misma selección.

### La ventana se mueve, y los cursores caducan

Las señales se guardan durante un margen limitado, y las más antiguas se descartan continuamente a
medida que llegan otras nuevas. (Una ejecución que espera puede [grabarlas en ficheros](#recording-the-signals-of-an-attachment).) Cuánto puedes leer hacia atrás no es por tanto un número fijo de
horas: una ejecución que produce muchas señales consume ese margen más rápido, y también lo hacen
otras ejecuciones que lo comparten. Dos consecuencias a tener en cuenta:

- **`availableSinceMs`** en una respuesta es el momento más antiguo todavía respondible (está ausente mientras
  no se retiene nada). Pedir un
  `sinceMs` anterior a eso no es un error: te sirven desde `availableSinceMs` en adelante, y el
  campo te dice que eso es lo que pasó.
- **Un cursor puede caducar**, y en una ejecución con mucho tráfico puede caducar en minutos.
  Cuando la posición a la que apunta ya se descartó, la siguiente página responde `410` en vez de
  servir en silencio una página recortada que parece completa:

  ```json
  {"code": 410, "message": "the cursor's position is no longer retained by the signal stream (it now starts at availableSinceMs=1757725212000)"}
  ```

  Trátalo como un resultado normal de paginar un sistema en vivo, no como un fallo: lee el
  `availableSinceMs` que indica y vuelve a empezar desde ahí. Si estás paginando para mostrar un
  historial largo, trae las páginas que necesites en una sola pasada en vez de mantener un cursor
  durante el tiempo de reflexión de un usuario.

### Qué espera una lectura, y cómo seguir una ejecución

Una lectura responde con las señales que hay. No espera a que existan `limit` de ellas, así que una página puede ser corta, y
`_links.next` está presente siempre que pueda haber más. Cuando la ejecución está corriendo y aún no tiene nada que mostrar, la
respuesta puede retenerse un momento para no perder una señal que llega justo entonces: vuelve en cuanto llega una, o vacía si no
llegó ninguna. La espera es del servidor, y una petición no puede alargarla ni pedir que sea más corta. Una ejecución que no está
corriendo (parada, fallada, esperando una fuente, aún arrancando) se responde al instante, porque no va a llegar nada.

Una respuesta vacía no es por tanto motivo para volver a preguntar de inmediato. Para seguir una ejecución, deja una pausa propia
entre lecturas y empieza cada una donde terminó la anterior (`sinceMs`, o el `cursor` de `_links.next`).

## Paper trading

Arranca una ejecución con un bloque `paper` y sus hints se ejecutan en simulación desde el primer
tick, como los ejecutaría un backtest — fills, operaciones cerradas, equity y los mismos KPIs que
reporta un backtest:

```json
"paper": {"initialFunding": 1000, "feeRate": 0.001, "percentAmountToLock": 20}
```

Léelo con `GET /live/{runId}/paper` y `GET /live/{runId}/paper/equity`, y las operaciones que cerró, de la más nueva a la más
antigua y por instrumento, con `GET /live/{runId}/trades`: esas se guardan con la ejecución, a diferencia de sus señales. Todo sobre él — la
configuración, una cuenta por moneda de cotización, la curva de equity, la salida `mix` y los
huecos — está en **[Paper trading en ejecuciones en vivo](live_paper)**.
