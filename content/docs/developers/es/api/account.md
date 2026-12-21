---
title: Cuenta
description: Consulta los límites de tu plan y tu uso de almacenamiento en vivo frente a ellos.
order: 5.8
upstreamRepository: QTSurfer/qtsurfer-api
upstreamCommit: 08680666d5bdd02690068e0be8bd6394702fc4cf
upstreamPath: docs/account.md
lastUpdated: '2026-12-12T12:57:10Z'
---

Todas las rutas de cuenta requieren un JWT tipo bearer obtenido mediante
[autenticación](auth).
Dividido en dos endpoints a propósito: tu plan y sus límites no cambian a mitad de sesión y no
cuesta nada consultarlos, mientras que el uso es una cifra en vivo que cambia con cada subida de
conjunto de datos o ejecución de estrategia.

| Método | Ruta | Propósito |
|---|---|---|
| `GET` | `/account` | Tu identidad y los límites de tu plan |
| `GET` | `/account/usage` | Tu uso de almacenamiento en vivo frente a esos límites |

## Obtener tu plan y sus límites

`GET /account` — sin ninguna consulta a base de datos detrás, seguro de llamar en cada carga de
página.

```bash
curl https://api.qtsurfer.net/v1/account \
  -H "Authorization: Bearer $TOKEN"
```

```json
{
  "userId": "00000000-0000-0000-0000-000000000000",
  "tier": "free",
  "scopes": { "backtests": ["read", "write", "execute"], "exchanges": ["read"] },
  "apiKeyExpiresAt": "2026-12-05T10:05:00Z",
  "maxExecute": 10,
  "maxRangeDays": 7,
  "maxSweepCartesian": 100,
  "maxImportRangeHours": 6,
  "maxCexImportRangeHours": 24,
  "maxConcurrentImports": 1,
  "maxDatasets": 3,
  "maxCollections": 2,
  "listingDelaySeconds": 3600,
  "maxDatasetBytes": 52428800,
  "maxTotalStorageBytes": 104857600,
  "maxLiveRuns": 0,
  "maxDetachedRuns": 0,
  "sandboxMinMinutes": 240,
  "maxDexPools": 0,
  "liveInstrumentWildcard": false,
  "maxLiveInstrumentsPerRun": 0,
  "_links": {
    "self": { "href": "/v1/account" },
    "usage": { "href": "/v1/account/usage" }
  }
}
```

| Campo | Notas |
|---|---|
| `userId` | tu id de cuenta — la claim `sub` del JWT |
| `tier` | tu plan de suscripción actual |
| `scopes` | lo que puede hacer tu clave de API: un mapa de un recurso a sus acciones, en minúsculas; `{}` para una clave sin ninguno. Es el mismo mapa que el `scopes` de la respuesta del token, sin pedir un token nuevo. Consulta [Autenticación y alcances](auth#scopes) |
| `apiKeyExpiresAt` | cuándo deja de funcionar tu clave de API, ISO-8601 en UTC; siempre está en la respuesta, y es `null` cuando no se aplica ninguna caducidad de clave (una clave que nunca caduca, un token emitido antes de que existiera el campo, o una credencial que no es una clave de API). Es el mismo instante que el `key_exp` de la respuesta del token. Crea una clave nueva en la aplicación web antes de él. Consulta [Cuándo caduca tu clave](auth#when-your-key-expires) |
| `maxExecute` | número máximo de ejecuciones de estrategia (y barridos) que puedes tener corriendo a la vez a través de la API. Arrancar una por encima de este número se responde con `429`, cuyo mensaje lleva el mismo número. El valor ya incluye el margen de API que tenga tu plan |
| `maxRangeDays` | longitud máxima, en días, del rango de tiempo de un backtest sobre uno de tus propios [conjuntos de datos](datasets) |
| `maxSweepCartesian` | cuadrícula completa más grande, en combinaciones de parámetros, que un [barrido](backtest_sweep#how-large-a-grid-may-be) puede ejecutar con el muestreador `grid`. Una cuadrícula mayor se rechaza con `400`; los muestreadores `random` y `lhs` no están sujetos a él |
| `maxImportRangeHours` | longitud máxima, en horas, del rango de tiempo de una importación de un conjunto de datos de la pool de un exchange descentralizado (`type: dex`). Consulta [Importar un conjunto de datos en lugar de subirlo](datasets#importing-a-dataset-instead-of-uploading-one) |
| `maxCexImportRangeHours` | longitud máxima, en horas, del rango de tiempo de una importación de un conjunto de datos del histórico de un exchange centralizado (`type: cex`), que se cuenta aparte de `maxImportRangeHours`. Consulta [Importar el histórico de un exchange](datasets#importing-an-exchanges-history) |
| `maxConcurrentImports` | número máximo de [importaciones de conjuntos de datos](datasets#importing-a-dataset-instead-of-uploading-one) que tu cuenta puede tener en curso a la vez, en cola o en ejecución, sean del histórico de un exchange o de una pool. Una importación nueva por encima de ese número se rechaza con `429` hasta que termine una |
| `maxDatasets` | número máximo de [conjuntos de datos](datasets) activos que permite tu plan |
| `maxCollections` | número máximo de [colecciones de conjuntos de datos](datasets#collections) que tu plan te deja conservar. Una nueva por encima de él se rechaza con `429`, `reason: PLAN_LIMIT`. Consulta [Colecciones por plan](datasets#collections-by-plan) |
| `listingDelaySeconds` | antigüedad, en segundos, que debe tener un [evento de listados de un exchange](exchange_listings) para que tu plan lo muestre; `0` lo muestra al momento. Consulta [El retraso de tu plan](exchange_listings#the-delay-of-your-plan) |
| `maxDatasetBytes` | tamaño máximo, en bytes, de una sola versión de un conjunto de datos **tal como se almacena** (los `bytes` de su versión lista: para una subida CSV, el fichero convertido, no el que subes). Consulta [Límites de tamaño](datasets#size-limits) |
| `maxLiveInstrumentsPerRun` | número máximo de instrumentos que una ejecución en vivo puede leer a la vez en tu plan. Arrancar o adjuntar por encima se rechaza, con un mensaje que dice el número. Ausente cuando tu plan no fija tope |
| `maxTotalStorageBytes` | almacenamiento combinado máximo, en bytes, entre todos los conjuntos de datos, señales de ejecución de estrategia y estrategias registradas de tu cuenta — ver abajo |
| `maxLiveRuns` | número máximo de [ejecuciones en vivo](live) que tu plan te deja tener corriendo a la vez, las pruebas del sandbox incluidas. Arrancar una por encima de él se rechaza con `429`, `reason: PLAN_LIMIT`. `0` cuando tu plan no incluye ejecuciones en vivo |
| `maxDetachedRuns` | número máximo de ejecuciones en vivo que tu plan te deja tener arrancadas sin fuente, esperando una. `0` cuando tu plan no las incluye |
| `sandboxMinMinutes` | la prueba de sandbox más corta de tu plan, en minutos: la que recibe una ejecución cuando su arranque no pide ninguna, y lo mínimo que puede pedir `sandboxMinutes`. Consulta [Cuánto dura el sandbox](live#how-long-the-sandbox-lasts-sandboxminutes) |
| `maxDexPools` | número máximo de pools de exchanges descentralizados que tus ejecuciones en vivo pueden leer a la vez, entre todas ellas. `0` cuando tu plan no incluye ninguna. Consulta [Pools DEX](live#dex-pools) |
| `liveInstrumentWildcard` | si una ejecución en vivo de tu plan puede listar los instrumentos `["*"]`; cuando es `true` no hay `maxLiveInstrumentsPerRun` |

## Comparar planes

`GET /plans` lista todos los planes de la plataforma con sus límites, del más pequeño al más grande, para
que veas qué te daría un cambio de plan antes de hacerlo. No necesita ninguna credencial. Cada plan tiene
su `id` (lo que nombra `tier`) y los límites de arriba, con el mismo significado:

```bash
curl https://api.qtsurfer.net/v1/plans
```

```json
{
  "plans": [
    {"id": "free", "maxExecute": 10, "maxRangeDays": 7, "maxSweepCartesian": 100, "maxDatasets": 3, "maxLiveRuns": 0, "liveInstrumentWildcard": false, "...": "..."},
    {"id": "basic", "...": "..."}
  ]
}
```

Un límite igual al mayor número entero significa que el plan no fija tope. La respuesta puede guardarse en caché
un minuto y lleva un `ETag`: envíalo de vuelta en `If-None-Match` y la respuesta es `304` mientras nada haya cambiado.

## Obtener tu uso en vivo

`GET /account/usage` — cuánto de `maxTotalStorageBytes` estás usando ahora mismo. **Una sola bolsa
compartida, no un tope por tipo de recurso**: los conjuntos de datos, las señales de ejecución de
estrategia y las [estrategias](strategy) registradas cuentan todos contra el mismo total, ya que
compiten por el mismo almacenamiento subyacente. No garantizado en tiempo real — una subida o
ejecución de estrategia recién terminada puede tardar un instante en reflejarse aquí.

```bash
curl https://api.qtsurfer.net/v1/account/usage \
  -H "Authorization: Bearer $TOKEN"
```

```json
{
  "datasetsUsed": 2,
  "datasetBytesUsed": 15728640,
  "signalsUsed": 1,
  "signalBytesUsed": 524288,
  "strategiesUsed": 4,
  "strategyBytesUsed": 40960,
  "storageBytesUsed": 16293888,
  "_links": {
    "self": { "href": "/v1/account/usage" },
    "account": { "href": "/v1/account" }
  }
}
```

| Campo | Notas |
|---|---|
| `datasetsUsed` / `datasetBytesUsed` | conjuntos de datos activos y sus bytes combinados de la versión actual — el mismo conjunto que limita `maxDatasets` |
| `signalsUsed` / `signalBytesUsed` | subidas de señales grabadas, de ejecuciones de estrategia y de [adjuntados de ejecuciones en vivo](live#recording-the-signals-of-an-attachment), y sus bytes combinados |
| `strategiesUsed` / `strategyBytesUsed` | estrategias registradas y los bytes combinados de la fuente de cada una más su bytecode compilado más reciente (las compilaciones sustituidas no cuentan) |
| `storageBytesUsed` | `datasetBytesUsed + signalBytesUsed + strategyBytesUsed` — el número que se compara con `maxTotalStorageBytes` de `GET /account` |

## Dónde se aplica el límite

`maxTotalStorageBytes` se comprueba cuando añades nuevos bytes de conjunto de datos —
`POST /datasets/{datasetId}/uploads/{uploadId}/finalize` y `POST /datasets/imports` devuelven
ambos `429` si tu cuenta ya está en el límite o por encima (consulta [Conjuntos de datos](datasets)
para el texto exacto). Las señales de ejecución de estrategia y las estrategias registradas se
reflejan en `storageBytesUsed` pero no disparan un `429` por sí mismas — elimina un conjunto de
datos para liberar espacio si estás en tu límite.

A una ejecución en vivo que [graba señales](live#recording-the-signals-of-an-attachment) tampoco se la rechaza por ello: cuando tu
cuenta está en el límite la grabación se corta y la ejecución sigue. Borrar una grabación libera su espacio.

## Guías relacionadas

- [Conjuntos de datos](datasets) — el recurso que cuenta hacia, y puede quedar bloqueado por,
  `maxTotalStorageBytes`.
- [Estrategias](strategy) — las estrategias registradas cuentan hacia `strategyBytesUsed`.
