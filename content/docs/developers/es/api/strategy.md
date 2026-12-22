---
title: API de estrategias
description: Compila, valida, inspecciona, recupera y elimina estrategias Java o QTScript (beta) a través de la API REST.
order: 5.2
upstreamRepository: QTSurfer/qtsurfer-api
upstreamCommit: 08680666d5bdd02690068e0be8bd6394702fc4cf
upstreamPath: docs/strategy.md
lastUpdated: '2026-12-22T10:48:40Z'
---

Compila una estrategia (Java, o QTScript en beta), comprueba que realmente funciona,
lista/inspecciona/elimina lo que has registrado, y recupera su código fuente.

Esta página documenta los recursos REST de estrategias. Para el código fuente Java en sí — clases
base, señales de ejecución e información, parámetros de orden avanzados y metadatos de gráfico —
consulta [Programar estrategias en Java](/docs/strategies/java/strategy_coding).

| Método | Ruta | Propósito |
|---|---|---|
| `POST` | `/strategy` | Compilar y registrar |
| `GET` | `/strategies` | Listar tus estrategias registradas |
| `GET` | `/strategy/{strategyId}` | Obtener una, incluido su estado de validación |
| `POST` | `/strategy/{strategyId}/validate` | Comprobar que realmente funciona |
| `GET` | `/strategy/{strategyId}/code` | Recuperar el código fuente registrado |
| `DELETE` | `/strategy/{strategyId}` | Liberarla |

## Compilar una estrategia

`POST /strategy` — el cuerpo es el código fuente en crudo, `Content-Type: text/plain`. Java es la
vía establecida; QTScript es un lenguaje nuevo y compacto en beta (consulta [QTScript](#qtscript-beta)
más abajo, y la [guía de QTScript](/docs/strategies/qtscript)).

```bash
curl -X POST https://api.qtsurfer.net/v1/strategy \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: text/plain" \
  --data-binary @MyStrategy.java
```

```json
{
  "strategyId": "2ul144qe9tlwzu5anhwvc6",
  "name": "RsiCross",
  "language": "java",
  "declaredProperties": [
    {"name": "rsi.period", "description": "RSI period", "defaultValue": "14",
     "reflected": true, "builtIn": false, "type": "int", "min": 2, "max": 50, "step": 1},
    {"name": "enabled", "description": "Enabled", "reflected": true, "builtIn": true, "type": "boolean"}
  ],
  "requires": []
}
```

`name` es como se llama la estrategia a sí misma, leído de su código: el nombre de la cabecera `strategy "Nombre"` de una estrategia QTScript,
la clase pública de una Java. Falta cuando el código no da ninguno. `language` es `qtscript` o `java`. Los dos vuelven en
`GET /strategy/{strategyId}` y en cada entrada de `GET /strategies`, así que un cliente que lista estrategias no necesita leer cada
código para ponerle nombre ni para distinguir los dos lenguajes.

`requires` lista lo que la estrategia necesita de tu plan: `["indicators.pro"]` cuando usa los
[indicadores pro](/docs/strategies/qtscript#the-pro-indicators-uses) y `[]` cuando no necesita nada más. Registrar se acepta en
cualquier plan; lo que un plan sin los indicadores pro no puede hacer es ejecutar la estrategia, consulta
[los indicadores pro y tu plan](/docs/strategies/qtscript#the-pro-indicators-and-your-plan).

**Esto responde a una única pregunta: si el fuente es válido.** Compila, registra y devuelve
el id — nada más. Un `200` significa que el fuente se analizó y compiló, no que vaya a funcionar: lo
que solo aparece cuando la estrategia monta sus indicadores (en QTScript, una ventana sobre un
indicador que no está registrado) lo halla `validate`. Si la clase realmente funciona se comprueba con
[`validate`](#checking-it-actually-runs); todo lo que se sabe de una estrategia, incluida su
validación, se lee de [`GET /strategy/{strategyId}`](#getting-a-strategy).

**Para Java, el `strategyId` se deriva de lo que el código *significa*, no de cómo está escrito.**
Un comentario, una línea en blanco, reindentar, reordenar imports o mover un método de sitio
devuelven todos el **mismo** id — no has creado una segunda estrategia. Renombrar una variable,
cambiar la capitalización de un identificador o reordenar campos/sentencias devuelve uno
**distinto**. (Para QTScript las reglas son distintas — consulta [más abajo](#qtscript-beta)). Dos
consecuencias:

- reenviar una estrategia Java que solo has reformateado es gratis — recuperas el id que ya
  tenías, junto con cualquier validación ya registrada contra él;
- el id no dice nada sobre el *comportamiento*. Dos fuentes que calculan lo mismo por medios
  distintos son dos estrategias, ya que decidir lo contrario significaría decidir la equivalencia
  de programas.

### QTScript (beta)

La [guía de QTScript](/docs/strategies/qtscript) cubre el lenguaje en una sola página, con ejemplos. En resumen:
QTScript elimina la ceremonia alrededor de una estrategia — paquete, imports, clase, clase base,
anotaciones de propiedades — y mantiene cada cuerpo `{ }` como Java tal cual. Se distingue de Java
por su primer token: un fichero QTScript empieza por `strategy`. Los espacios en blanco y
comentarios (`//` o `/* */`) antes de esa palabra se ignoran, así que puede haber una descripción
encima del fichero. El mismo endpoint lo acepta, y una estrategia QTScript registrada se usa igual
que cualquier otra.

```
strategy MiniKline kline

param umbralCompra = 30
param umbralVenta = 70

setup:
  rsi(14) window m1 {
    if (actual < umbralCompra) emitBuy(price);
    if (actual > umbralVenta) emitSell(price);
  }
```

- `strategy Nombre [kline|funding]` elige la fuente de datos (ticker por defecto) — consulta
  [Fuentes de datos](backtest_execute#data-sources) para qué puede correr cada una.
- Un `400` lleva entradas `Line N, Column M:` contra tu propio fuente.
- **El `strategyId` sale del texto**, porque la indentación forma parte de la gramática. Una marca
  de orden de bytes (BOM), el estilo de saltos de línea, los espacios en blanco al final de línea y
  las líneas en blanco antes de la primera y después de la última se ignoran; cualquier otra cosa —
  un comentario, la indentación, una línea en blanco intermedia — da un id distinto.
- Un fallo mientras corre una estrategia QTScript se reporta contra tu fuente, como
  `QTScript line 6: Index 2 out of bounds for length 1`.

### `declaredProperties` — `DeclaredProperty`

El vocabulario de claves de parámetro que un barrido o una ejecución pueden usar y que se sabe que
esta estrategia acepta — establecido sin construir la estrategia, de modo que quien la llama puede
detectar una clave mal escrita antes de enviar un barrido en lugar de descubrirlo solo por un
rechazo. **Best-effort, no exhaustivo**: una propiedad registrada de forma imperativa (por ejemplo,
a través de un `RiskConfig` adjunto) necesita una instancia viva para descubrirse y no aparecerá
aquí — un nombre ausente de esta lista puede seguir siendo válido.

| Campo | Notas |
|---|---|
| `name` | la clave que usa un mapa de parámetros de barrido o ejecución para esta propiedad |
| `description` | etiqueta legible, tal como se declaró |
| `defaultValue` | el valor por defecto declarado, como cadena. **Ausente, no `null`, cuando no se declaró ninguno** |
| `reflected` | `true` — un valor se inyecta en el campo de la estrategia; `false` — solo disponible a través del mapa de propiedades |
| `builtIn` | `true` — una de las propiedades base que el motor da a toda estrategia (`amnt`, `name`, `enabled`, `multiEntry`, `lockPcnt`, `minPcnt`, `minGain`, `whitelist`, `blacklist`, `warmUpMs`); `false` — una que declara la estrategia. Las base son claves válidas de un barrido, así que la lista no se filtra: así es como un cliente muestra solo lo que declaró la estrategia. Una estrategia que declara una propiedad con un nombre base la sustituye (`false`). `backtestEnabled` y `backtestFakeExecution` no están entre ellas, ni en esta lista en absoluto: son ajustes del job de backtest, no propiedades de una estrategia, y `execute` las rechaza en `params`. Ausente en una estrategia registrada antes de que existiera este campo: no dice nada del origen, y registrar el mismo código otra vez lo rellena |
| `type` | `int`, `long`, `double` (cualquier número con decimales), `boolean` o `string`: lo que necesita un cliente para normalizar un valor, para el eje de un barrido. Ausente para una propiedad de cualquier otro tipo y para una estrategia registrada antes de que existiera este campo |
| `min`, `max`, `step` | límites de rango/barrido sugeridos, si se declararon. **Solo orientativos, nunca validados** |

La misma lista vuelve en `GET /strategy/{strategyId}` (consulta [Obtener una estrategia](#getting-a-strategy)), así que a una estrategia registrada
por API, o por otro cliente, se le pueden pedir sus propiedades más tarde sin registrarla otra vez.

Errores: `400` no es válido — el mensaje lleva los diagnósticos, no se
registra nada · `429` demasiadas compilaciones en curso, reintenta más tarde.

Para una fuente Java, los diagnósticos son los del propio compilador, y cada uno empieza por `Line N, Column M:` del
fichero que enviaste. El error de tipo va primero. Un `cannot find symbol` que sigue a un `incompatible types` sobre
la misma variable se queda en la respuesta, después de él, con una nota debajo, `this follows from the type error on
line N, not from a missing member`, que señala la declaración que hay que corregir: corrige el primer error y el
segundo desaparece.

## Límites de tamaño de la petición

Todo endpoint que lee un cuerpo de petición lo limita, y el fuente de una estrategia es el cuerpo más
grande que acepta la API. La tabla los enumera todos; una ruta que no toma cuerpo (`POST /live/token`, `POST` y `DELETE`
`/live/{runId}/stream`, `POST /strategy/{strategyId}/validate`, las rutas de subida de conjuntos de datos) no tiene límite. Un cuerpo por encima del límite se rechaza con `413` y el error JSON habitual
de la API, antes de leerlo o compilarlo, y el mensaje nombra el límite:

```json
{"code": 413, "message": "The request body is larger than this endpoint accepts (32768 bytes at most)."}
```

| Petición | Límite del cuerpo |
|---|---|
| `POST /strategy` — el fuente | 32 KiB |
| `POST /backtest/user/{type}/executeSweepGroup` | 16 KiB |
| `POST /backtest/{exchangeId}/{type}/execute`, `POST /backtest/{exchangeId}/{type}/executeSweep/{requestId}`, `POST /backtest/{exchangeId}/{type}/executeSweep/{requestId}/validate`, `POST /strategy/{strategyId}/live`, `POST /datasets/imports`, `POST /signals/channels/{channelId}/notices`, `POST /signals/hook/{hookKey}` | 8 KiB |
| `POST /backtest/{exchangeId}/{type}/prepare`, `PATCH /live/{runId}`, `PUT /live/{runId}/params`, `POST /live/{runId}/attachments`, `POST /collections`, `PATCH /collections/{collectionId}` | 4 KiB |
| `POST /live/{runId}/commands`, `POST /signals/channels`, `PATCH /signals/channels/{channelId}` | 2 KiB |
| `POST /datasets`, `PATCH /datasets/{datasetId}`, `POST /signals/channels/{channelId}/offers`, `POST /signals/subscriptions/{subscriptionId}/runs` | 1 KiB |
| `POST /signals/offers/{offerId}/codes`, `POST /signals/subscriptions`, `POST /signals/subscriptions/{subscriptionId}/renew` | 512 bytes |

Los datos de un conjunto de datos no viajan en un cuerpo de petición: van a una URL prefirmada,
consulta [Conjuntos de datos](datasets). Los límites son los mismos para todos (no son un límite del
plan), así que un fuente de estrategia de más de 32 KiB no se puede registrar: acórtalo.

## Comprobar que realmente funciona

`POST /strategy/{strategyId}/validate`

Instancia la clase compilada y la hace pasar por una serie sintética acotada, de modo que un fallo
de cableado aparece aquí en lugar de en tu primer backtest real. El veredicto — superado o fallido,
más cualquier aviso del motor — se registra y se sirve desde `GET /strategy/{strategyId}`.

**Idempotente.** Si ya existe un veredicto para la compilación actual, vuelve directamente con
`200` y no se encola nada; en caso contrario, la comprobación se encola y esto devuelve `202`.
**El código de estado, no el cuerpo, es lo que distingue ambos casos** — un `200` también puede
llevar `validation: pending`, dejado por una comprobación que encoló una llamada anterior. `202`
significa *esta llamada inició una comprobación*; `pending` solo significa *hay una comprobación
pendiente*. Sondea `GET /strategy/{strategyId}` hasta que `validation` deje de ser `pending`.

Recompilar reemplaza un veredicto — la respuesta antigua describía un bytecode que ya no se
ejecutaría — que es lo que hace que esto se pueda volver a llamar tras una edición.

```bash
curl -X POST https://api.qtsurfer.net/v1/strategy/2ul144qe9tlwzu5anhwvc6/validate \
  -H "Authorization: Bearer $TOKEN"
# → 202 {"strategyId": "2ul144qe9tlwzu5anhwvc6", "validation": "pending"}
```

Errores: `404` no existe esa estrategia registrada para este usuario · `402` la estrategia usa los indicadores pro y tu
plan no los incluye, consulta [los indicadores pro y tu plan](/docs/strategies/qtscript#the-pro-indicators-and-your-plan).

## Obtener una estrategia

`GET /strategy/{strategyId}` — la respuesta es `StrategyState`, la misma forma que devuelve el
`200` ya validado de `validate`.

**`validation: passed` no significa que la estrategia sea correcta.** Significa que la clase cargó
y sobrevivió al primer evento de una ejecución sintética corta — un suelo, no una garantía. Cuando
`dryRunIncomplete` es `true`, ese suelo es aún más bajo, porque la ejecución no llegó a terminar.

| Campo | Notas |
|---|---|
| `validation` | `not_validated` \| `pending` \| `passed` \| `failed` |
| `name` | como se llama la estrategia a sí misma: el nombre de la cabecera `strategy "Nombre"` de una estrategia QTScript, la clase pública de una Java. Falta cuando el código no da ninguno |
| `language` | `qtscript` o `java` |
| `compiledAt` | cuándo se produjo la compilación en vivo |
| `requiredSources` | datos de mercado que necesita la estrategia (`Ticker`, `KLine`, `FundingRate`), leídos de la clase compilada. **Ausente no significa "no necesita nada"** — ausente significa que la plataforma no pudo determinar la respuesta sin construir la estrategia (una `MultiSourceStrategy`, una clase que sobrescribe `getMarketDataSource()`, o cualquier cosa registrada antes de que existiera este campo). Volver a registrar la fuente lo rellena |
| `declaredProperties` | la [lista con la que respondió `POST /strategy`](#declaredproperties--declaredproperty), leída de la última compilación. **Ausente no significa "no declara nada"**: toda estrategia lleva las propiedades base del motor, así que la lista nunca está vacía, y ausente significa que no se guardó nada de esa compilación (una hecha antes de que se guardara la lista). Registrar el mismo código otra vez da el mismo `strategyId` y una compilación que la tiene |
| `validatedAt` | cuándo se registró el veredicto; ausente hasta que hay uno |
| `detail` | por qué falló la validación, o por qué una comprobación encolada no ha respondido. Presente en `failed`, y junto a `validationStalled` |
| `notices` | lo que reveló la ejecución. Una lista vacía o ausente **no** es un certificado de salud limpio cuando `dryRunIncomplete` es `true` |
| `noticesTruncated` | avisos descartados por encima del límite; ausente cuando no hubo ninguno |
| `dryRunIncomplete` | la comprobación no terminó su presupuesto — se acabó el tiempo, fue rechazada (demasiadas ejecuciones inacabables ya en curso), o encontró un fallo atribuible al instrumento sintético en lugar de a la estrategia. El veredicto vale hasta donde llegó |
| `validationStalled` | una comprobación encolada lleva mucho más tiempo del habitual sin reportar. No se ha refutado nada — la comprobación simplemente no se ha ejecutado. Deja de esperar y vuelve a pedirla más tarde |
| `_links.code` | presente en un cuerpo completo (`200` aquí, y el `200` ya validado de `validate`), ausente en el stub `202` de `validate`. Apunta a [`GET .../code`](#reading-back-the-source) — seguirlo puede seguir dando `404` para una estrategia sin fuente propio (ver más abajo) |

```json
{
  "strategyId": "6bsh31ikwkuivhtgcoa6s4",
  "name": "RsiCross",
  "language": "java",
  "validation": "passed",
  "compiledAt": "2026-08-04T16:23:04Z",
  "requiredSources": ["Ticker"],
  "declaredProperties": [
    {"name": "rsi.period", "description": "RSI period", "defaultValue": "14",
     "reflected": true, "builtIn": false, "type": "int", "min": 2, "max": 50, "step": 1},
    {"name": "enabled", "description": "Enabled", "reflected": true, "builtIn": true, "type": "boolean"}
  ],
  "validatedAt": "2026-08-04T16:24:11Z",
  "notices": [
    {"level": "WARN", "code": "indicator.bar-data-on-ticker-path",
     "message": "Indicator requires bar data but is on the ticker path",
     "provenance": "compile-dry-run"}
  ],
  "_links": {"code": {"href": "/v1/strategy/6bsh31ikwkuivhtgcoa6s4/code"}}
}
```

Errores: `404` no existe esa estrategia registrada para este usuario — nunca desfasado/expirado,
el registro y el veredicto se almacenan de forma duradera, no en caché.

## Listar tus estrategias

`GET /strategies` — todas las estrategias que has registrado y no has eliminado, las compiladas
más recientemente primero. **Nunca un `404`** — un array vacío si no tienes ninguna.

Cada entrada (`StrategySummary`) lleva la misma procedencia `compiledAt`/`requiredSources` que
`StrategyState`, pero **no** el estado de validación ni `declaredProperties`, de modo que listar sigue siendo barato sin
importar cuántas estrategias tengas. Comprueba la validación de una en concreto con
`GET /strategy/{strategyId}`.

`GET /strategies?includeDeleted=true` lista también las estrategias que has eliminado, cada una con
el `deletedAt` en que se eliminó — útil para mantener tu propia copia de la lista sincronizada, de
modo que una estrategia eliminada aparezca como eliminada en lugar de limitarse a desaparecer.

```bash
curl https://api.qtsurfer.net/v1/strategies -H "Authorization: Bearer $TOKEN"
```

```json
{
  "strategies": [
    {"strategyId": "6bsh31ikwkuivhtgcoa6s4", "name": "RsiCross", "language": "java", "compiledAt": "2026-08-19T10:15:00Z", "requiredSources": ["Ticker"]},
    {"strategyId": "2ul144qe9tlwzu5anhwvc6", "name": "Detach one of two", "language": "qtscript", "compiledAt": "2026-08-12T09:02:11Z"}
  ]
}
```

## Recuperar el código fuente

`GET /strategy/{strategyId}/code` — el fuente exacto enviado por última vez para este id, con
espacios en blanco y comentarios incluidos: el mismo texto del que se derivó `strategyId`.

**"Si está disponible", no "siempre".** Una estrategia resuelta solo por referencia a través de un
listado compartido/del marketplace que copiaste no lleva fuente propio, y aquí devuelve `404` — lo
mismo que un `strategyId` que nunca registraste. Esa es la respuesta honesta en ambos casos: no hay
nada que devolver.

```bash
curl https://api.qtsurfer.net/v1/strategy/2ul144qe9tlwzu5anhwvc6/code \
  -H "Authorization: Bearer $TOKEN"
# → {"strategyId": "2ul144qe9tlwzu5anhwvc6", "code": "package strategy;\npublic class..."}
```

Errores: `404` no existe esa estrategia registrada para este usuario, o no hay nada que leer para
este id.

## Eliminar una estrategia

`DELETE /strategy/{strategyId}` — libera el hueco en un plan con un tope de número de estrategias.

La elimina de `GET /strategy/{strategyId}` y `GET /strategies`. **No** se deshace reenviando el
mismo fuente — eso registra una estrategia nueva, con un id nuevo. **Los backtests ya ejecutados
contra ella no se ven afectados**: eliminarla hace que deje de contar contra tu cuenta y evita que
la valides o vuelvas a ejecutar bajo este id, pero no borra lo que ya ocurrió. Solo elimina una
estrategia que hayas registrado tú mismo — eliminar tu copia de un listado compartido/del
marketplace nunca afecta al original.

```bash
curl -X DELETE https://api.qtsurfer.net/v1/strategy/2ul144qe9tlwzu5anhwvc6 \
  -H "Authorization: Bearer $TOKEN"
# → {"strategyId": "2ul144qe9tlwzu5anhwvc6", "deleted": true}
```

Errores: `404` no existe esa estrategia registrada para este usuario.