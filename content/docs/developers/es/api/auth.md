---
title: Autenticación y alcances
description: Cambia tu clave de API por un token y consulta qué permiten los alcances de tu clave.
order: 5.05
upstreamRepository: QTSurfer/qtsurfer-api
upstreamCommit: 1e879c18ebc1385f758fe90bc6e326c497090cfa
upstreamPath: docs/auth.md
lastUpdated: '2026-12-22T11:25:28Z'
---

Todas las rutas, salvo `POST /auth/token`, los catálogos públicos `GET /live/public` y `GET /signals/channels/public`, y
el webhook `POST /signals/hook/{hookKey}`, que toma como credencial la dirección secreta del canal, esperan un JWT
bearer (`Authorization: Bearer <token>`). El JWT es de corta duración y se obtiene cambiando tu clave
de API, emitida en la aplicación web, en `POST /auth/token`. La clave en sí solo se acepta en esa
ruta.

## Obtener un token

```bash
curl -X POST https://api.qtsurfer.net/v1/auth/token \
  -H "X-API-Key: <your-api-key>"
```

```json
{
  "access_token": "eyJhbGciOiJIUzI1NiJ9...",
  "token_type": "Bearer",
  "expires_in": 3600,
  "scopes": { "backtests": ["read", "write", "execute"], "exchanges": ["read"] },
  "tier": "free",
  "key_exp": 1796465100
}
```

| Campo | Notas |
|---|---|
| `access_token` | envíalo como `Authorization: Bearer <token>` en cada otra llamada. Los ejemplos de estas guías lo escriben como `$TOKEN`: `export TOKEN=<access_token>` |
| `token_type` | siempre `Bearer` |
| `expires_in` | segundos hasta que el token caduca. Pide uno nuevo antes, o ante un `401` |
| `scopes` | lo que puede hacer tu clave, [más abajo](#scopes) |
| `tier` | el plan de suscripción para el que se emitió el token; fija tus límites, consulta [Cuenta](account) |
| `key_exp` | cuándo deja de funcionar tu clave de API, en segundos desde la época. Ausente en una clave que nunca caduca. Es la caducidad de la clave, no la del token, consulta [Cuándo caduca tu clave](#when-your-key-expires) |

Envía un `User-Agent` propio. Una petición que lleva el valor por defecto de algunas bibliotecas HTTP, entre ellas
`urllib` de Python, se rechaza en el borde de la red antes de llegar a la API, con un `403` cuyo cuerpo es el texto
plano `error code: 1010` y no el JSON con el que responde la API. No es un problema de tu clave: pon una cabecera
`User-Agent`, basta con el nombre de tu herramienta, y vuelve a enviar la petición. `curl` y los navegadores ya
envían una. El rechazo que puede encontrar en el borde de la red la
[conexión WebSocket de una ejecución en vivo](live#receiving-signals-and-updating-parameters-live-the-websocket-connection)
es otro distinto: un `User-Agent` propio no lo cambia.

Una clave ausente, desconocida, revocada o caducada se responde con `401` y `{"error": "invalid_credentials"}`
(`AuthTokenRejected` en la referencia de la API). La respuesta es la misma para las cuatro: no dice cuál es, así
que lee la caducidad de tu clave con antelación, [más abajo](#when-your-key-expires), y no a partir de esta respuesta.
Una clave que no lleva ningún alcance se responde con `403` con el código
`apikey_without_scopes` y sin token (`AuthTokenError`): crea en la aplicación web una clave con al menos un alcance.

## Con qué frecuencia puedes llamar

Las peticiones se cuentan sobre una ventana corta de unos segundos, por la dirección de la que vienen. Cada respuesta dice dónde
estás:

| Cabecera | Significado |
|---|---|
| `X-RateLimit-Limit` | las peticiones que admite la ventana |
| `X-RateLimit-Remaining` | las que quedan en la ventana actual |
| `X-RateLimit-Reset` | los segundos hasta que la ventana vuelve a empezar |

Pasado el límite, la respuesta es `429` con `Retry-After`, en segundos. Lee los límites de las cabeceras, no de un número escrito
en tu código: pueden cambiar. El cuerpo de este `429` no es el `ResponseError` habitual, así que decide por el estado y la cabecera.

Un `429` de una operación trata de la capacidad o de tu plan, y `Retry-After` distingue los dos:

- **Con `Retry-After`**, espera esos segundos y envía de nuevo la misma petición.
- **Sin él**, esperar no sirve: has llegado a un límite de tu plan o de tu cuenta (`reason: PLAN_LIMIT`, por ejemplo), y antes
  tiene que terminar o cambiar algo.

Volver a enviar es seguro en las peticiones que calculan algo. Un `prepare`, un `execute`, un barrido o un grupo de barridos con
el mismo cuerpo responde con el job que ya hizo, con el mismo id, así que un reintento tras una respuesta perdida no lo ejecuta
dos veces y no hace falta ninguna clave de idempotencia. Para un aviso, envía un [`ref`](signals#publishing-a-notice).

## Cuándo caduca tu clave

Una clave de API puede tener una caducidad propia. Se puede leer en tres sitios, y en los tres es el mismo instante,
de modo que un cliente puede rotar la clave con antelación en lugar de enterarse por un `401`:

| Dónde | Campo | Forma |
|---|---|---|
| la respuesta de `POST /auth/token` | `key_exp` | segundos desde la época, como el `exp` del token |
| el propio token | la claim `key_exp` | el mismo número |
| [`GET /account`](account#getting-your-tier-and-limits) | `apiKeyExpiresAt` | ISO-8601 en UTC, o `null` |

- `key_exp` está **ausente** de la respuesta en una clave que nunca caduca, y `apiKeyExpiresAt` es entonces `null`.
  `null` también se devuelve para un token emitido antes de que existiera el campo (pide uno nuevo) y para una
  credencial que no es una clave de API: significa que no se aplica ninguna caducidad de clave, no que sea desconocida.
- Es la caducidad de la **clave**, no la del token. `expires_in` y `exp` son la hora propia del token. Un token
  emitido justo antes de que la clave caduque sigue funcionando hasta su propio `exp`; después de la caducidad de la
  clave, pedir un token nuevo con ella se responde con `401`.
- Rotación: crea la clave nueva en la aplicación web antes de `key_exp`, cambia tu cliente a ella y la clave vieja
  puede caducar. Un cliente que guarda la clave puede leer `key_exp` de cualquier respuesta de token y avisar, por
  ejemplo, una semana antes.

## Alcances

Una clave lleva alcances: un mapa de un recurso a las acciones que puede realizar sobre él, en
minúsculas.

```json
{ "backtests": ["read", "write", "execute"], "exchanges": ["read"] }
```

- Un alcance es un recurso y una acción: un recurso solo se lista con al menos una acción. Una clave
  puede hacer algo o no puede; una clave sin alcances es `{}`.
- Los ves en dos sitios, como el mismo mapa: el `scopes` de la respuesta del token de arriba, y el
  `scopes` de [`GET /account`](account#getting-your-tier-and-limits), que no necesita un token nuevo.
- El token lleva los alcances que tenía tu clave cuando se emitió. Cambia los alcances de la clave y
  el cambio se ve desde el siguiente token, como mucho `expires_in` segundos después.
- **Una operación que necesita un alcance que tu clave no lleva se rechaza** con `403` y el código
  `insufficient_scope` ([más abajo](#when-a-scope-is-missing)). Las tablas de abajo dicen qué alcance
  exige cada operación.

### Recursos y acciones

| Recurso | Acciones | Cubre |
|---|---|---|
| `exchanges` | `read` | la lista de exchanges, sus instrumentos y pools, y sus [eventos de listado](exchange_listings) |
| `market_data` | `read` | las descargas horarias de tickers y klines |
| `strategies` | `read`, `write` | listar, inspeccionar y leer el código fuente de una estrategia; compilar, validar y borrar una |
| `backtests` | `read`, `write`, `execute` | preparar, ejecutar, barrer y cancelar backtests; leer su estado y resultados |
| `datasets` | `read`, `write` | listar y leer tus conjuntos de datos y colecciones; crear, subir, importar, mover y borrar conjuntos de datos; crear, renombrar y borrar colecciones |
| `live` | `read`, `write`, `execute` | leer ejecuciones en vivo, sus señales, las grabaciones de sus adjuntados y sus cuentas de paper, y acuñar un token de conexión; cambiar una ejecución y borrar una grabación; arrancar, parar y mandar comandos a una, adjuntar y quitar sus fuentes, y gestionar su flujo |
| `signals` | `read`, `write` | leer tus canales de señales, sus avisos, ofertas y códigos, tus suscripciones y lo que recibieron; crear, cambiar y borrar un canal, publicar un aviso, crear ofertas, acuñar y revocar códigos, canjear un código, renovar o cancelar una suscripción y alimentar ejecuciones desde ella |

`read` lista y obtiene. `write` crea, cambia, cancela o borra sin ejecutar nada. `execute` arranca
una ejecución: un backtest, un barrido, una ejecución en vivo.

### El alcance que exige cada operación

**Exchanges y datos de mercado** — [Datos de mercado](market_data)

| Operación | Alcance |
|---|---|
| `GET /exchanges`, `GET /exchange/{exchangeId}/instruments`, `GET /exchange/{exchangeId}/{segment}/instruments`, `GET /listings/{exchangeId}` | `exchanges` : `read` |
| `GET /exchange/{exchangeId}/tickers/{base}/{quote}`, `GET /exchange/{exchangeId}/klines/{base}/{quote}` | `market_data` : `read` |

**Estrategias** — [Estrategias](strategy)

| Operación | Alcance |
|---|---|
| `GET /strategies`, `GET /strategy/{strategyId}`, `GET /strategy/{strategyId}/code` | `strategies` : `read` |
| `POST /strategy`, `POST /strategy/{strategyId}/validate`, `DELETE /strategy/{strategyId}` | `strategies` : `write` |

**Backtests y barridos** — [Backtests](backtest_execute), [Barridos de parámetros](backtest_sweep)

| Operación | Alcance |
|---|---|
| `POST …/prepare`, `DELETE …/execute/{jobId}`, `DELETE …/executeSweep/{requestId}/{sweepId}`, `DELETE …/executeSweepGroup/{groupId}` | `backtests` : `write` |
| `POST …/execute`, `POST …/executeSweep/{requestId}`, `POST …/executeSweepGroup`, y el `/validate` de cualquiera de los dos barridos | `backtests` : `execute` |
| `GET /backtests`, `GET …/prepare/{jobId}`, `GET …/execute/{jobId}`, `GET …/executeSweep/…` (resultado, sensibilidad, curva de equity), `GET …/executeSweepGroup/{groupId}` | `backtests` : `read` |

**Conjuntos de datos** — [Conjuntos de datos](datasets)

| Operación | Alcance |
|---|---|
| `GET /datasets`, `GET /datasets/{datasetId}`, `GET /datasets/{datasetId}/uploads/{uploadId}`, `GET /datasets/{datasetId}/imports/{importId}`, `GET /collections`, `GET /collections/{collectionId}` | `datasets` : `read` |
| `POST /datasets`, `PATCH /datasets/{datasetId}`, `DELETE /datasets/{datasetId}`, `POST /datasets/{datasetId}/uploads`, `POST /datasets/{datasetId}/uploads/{uploadId}/finalize`, `POST /datasets/imports`, `POST /collections`, `PATCH /collections/{collectionId}`, `DELETE /collections/{collectionId}` | `datasets` : `write` |

**Ejecuciones en vivo** — [Ejecución en vivo](live), [Paper trading](live_paper)

| Operación | Alcance |
|---|---|
| `GET /live`, `GET /live/{runId}`, `GET /strategy/{strategyId}/live`, `GET /live/{runId}/signals`, `GET /live/{runId}/deliveries`, `GET /live/{runId}/trades`, `GET /live/{runId}/instruments`, `GET /live/{runId}/attachments/{attachmentId}/signals`, `POST /live/token` | `live` : `read` |
| Paper trading: `GET /live/paper/summary`, `GET /live/paper/accounts`, `GET /live/paper/equity`, `GET /live/{runId}/paper`, `GET /live/{runId}/paper/equity`, `GET /live/{runId}/paper/summary`, `GET /live/{runId}/paper/instruments`, `GET /live/{runId}/paper/pnl` | `live` : `read` |
| `PATCH /live/{runId}`, `PUT /live/{runId}/params`, `DELETE /live/{runId}/attachments/{attachmentId}/signals` | `live` : `write` |
| `POST /strategy/{strategyId}/live`, `DELETE /strategy/{strategyId}/live`, `POST /live/{runId}/commands`, `POST /live/{runId}/attachments`, `DELETE /live/{runId}/attachments/{attachmentId}`, `POST /live/{runId}/stream`, `DELETE /live/{runId}/stream` | `live` : `execute` |

**Canales de señales** — [Canales de señales](signals)

| Operación | Alcance |
|---|---|
| `GET /signals/channels`, `GET /signals/channels/{channelId}`, `GET /signals/channels/{channelId}/notices`, `GET /signals/channels/{channelId}/offers`, `GET /signals/offers/{offerId}/codes`, `GET /signals/subscriptions`, `GET /signals/subscriptions/{subscriptionId}`, `GET /signals/subscriptions/{subscriptionId}/deliveries` | `signals` : `read` |
| `POST /signals/channels`, `PATCH /signals/channels/{channelId}`, `DELETE /signals/channels/{channelId}`, `POST /signals/channels/{channelId}/notices`, `POST /signals/channels/{channelId}/offers`, `POST /signals/offers/{offerId}/codes`, `DELETE /signals/codes/{codeId}`, `POST /signals/subscriptions`, `DELETE /signals/subscriptions/{subscriptionId}`, `POST /signals/subscriptions/{subscriptionId}/renew`, `POST /signals/subscriptions/{subscriptionId}/runs`, `DELETE /signals/subscriptions/{subscriptionId}/runs/{runId}` | `signals` : `write` |

**Sin alcance:** `GET /account` y `GET /account/usage` necesitan un token válido y nada más;
`GET /live/public` y `GET /signals/channels/public` no necesitan ningún token, y
`POST /signals/hook/{hookKey}` toma como credencial la dirección secreta del canal.

### Cuando falta un alcance

```json
{
  "code": "insufficient_scope",
  "message": "This API key does not have the scope datasets:write.",
  "required": "datasets:write"
}
```

La respuesta es `403` y `required` nombra el alcance que necesita la operación, como
`resource:action`. Da ese alcance a la clave en la aplicación web y luego pide un token nuevo: los
alcances de un token son los que tenía la clave cuando se emitió, así que un token que ya tienes
conserva los antiguos hasta que caduca.
