---
title: Listados de exchanges
description: Sigue lo que les pasa a los instrumentos de un exchange — nuevos listados, apertura, paradas, retiradas — con el retraso de tu plan.
order: 5.75
upstreamRepository: QTSurfer/qtsurfer-api
upstreamCommit: 105c1934fea3f93960c6d5cadd727621501d2f39
upstreamPath: docs/exchange_listings.md
lastUpdated: '2026-12-18T12:07:30Z'
---
Sigue los instrumentos de un exchange a medida que aparecen y cambian: un par nuevo listado, abierto a la negociación,
parado, que vuelve a negociarse, retirado. Los eventos llegan en una sola línea, del más nuevo al más antiguo, y tu plan
decide qué antigüedad debe tener un evento antes de que lo veas.

| Método | Ruta | Qué devuelve |
|---|---|---|
| `GET` | `/listings/{exchangeId}` | Los eventos de un exchange, del más nuevo al más antiguo, retenidos por el retraso de tu plan |

La ruta es para cuentas con clave de API, con el ámbito `exchanges:read`, y la respuesta es la misma para todos los
clientes de un plan: nada en ella depende de quién pregunta salvo el plan.

## Los eventos

Cada evento es una cosa que la plataforma vio pasarle a un instrumento.

| `kind` | Qué dice |
|---|---|
| `listed` | El instrumento apareció por primera vez en la lista del exchange. Puede que aún no se negocie |
| `trading` | El instrumento se vio abierto a la negociación por primera vez. `precisionMs` dice a cuánta distancia de `atMs` puede haberse abierto (consulta los campos) |
| `halted` | Dejó de negociarse |
| `resumed` | Vuelve a negociarse |
| `removed` | Ya no está en la lista del exchange |

Un instrumento que ya está abierto la primera vez que se ve tiene un evento `listed` y uno `trading` en el mismo momento.

| Campo | Notas |
|---|---|
| `exchange`, `segment`, `symbol` | dónde está. `symbol` es el que el exchange da al instrumento, tal como lo informa (`ANTBUSDT`); `segment` es `spot` o `futures` |
| `base`, `quote` | los dos activos del par |
| `kind` | uno de los tipos de arriba |
| `atMs` | cuándo lo vio la plataforma, en milisegundos epoch. Nunca es la hora propia del exchange. Un evento `historical` no tiene avistamiento: su `atMs` es la hora de apertura de la primera vela del instrumento |
| `precisionMs` | a cuánta distancia de `atMs` puede haber pasado de verdad. Un evento `detected` puede haber pasado hasta esto **antes**. Uno `historical` puede haber pasado hasta esto **después**: la primera operación puede caer en cualquier punto de la primera vela. Ausente cuando no se sabe |
| `newBase` | en `listed` y `trading`: si no se había listado antes ningún otro instrumento del activo base. Ausente cuando no se sabe |
| `origin` | `detected` cuando la plataforma lo vio pasar, `historical` cuando se tomó del pasado del exchange y no tiene una observación propia |

## El retraso de tu plan

Un evento está en la respuesta cuando su hora queda al menos el retraso de tu plan por detrás del reloj. Hasta entonces
no está en ninguna página ni en ningún recuento: la respuesta no tiene total, y nada en ella deja entrever un evento que
no muestra.

El retraso depende de tu plan y puede cambiar, así que léelo en lugar de suponerlo: es `listingDelaySeconds` en
[`GET /account`](account), y cada respuesta lo repite como `delaySeconds` junto a `visibleUntilMs`, el último momento que
puede tener un evento para estar en esa respuesta. Un plan sin retraso (`0`) ve un evento al momento.

## Leer la línea

```
GET /v1/listings/binance?kind=trading&limit=20
```

| Parámetro | Notas |
|---|---|
| `segment` | `spot` o `futures`. Si se omite, todos los segmentos |
| `kind` | uno o varios tipos, separados por comas. Si se omite, todos los tipos |
| `symbol` | un instrumento, con coincidencia exacta |
| `sinceMs` | solo los eventos en este momento o después (ms epoch), inclusive |
| `limit` | tamaño de página, de 1 a 200, 50 por defecto |
| `cursor` | el cursor del `_links.next` de la página anterior |

```json
{
  "events": [
    {
      "exchange": "binance",
      "segment": "spot",
      "symbol": "ANTBUSDT",
      "base": "ANTB",
      "quote": "USDT",
      "kind": "trading",
      "atMs": 1795111200000,
      "precisionMs": 1000,
      "newBase": true,
      "origin": "detected"
    }
  ],
  "delaySeconds": 3600,
  "visibleUntilMs": 1795111300000,
  "_links": {
    "next": { "href": "/v1/listings/binance?limit=20&cursor=MTc5NTEwNzYwMDAwMHxzcG90fEFOVEJVU0RUfGxpc3RlZA&kind=trading" }
  }
}
```

`_links.next` solo está cuando hay otra página, y lleva el cursor y todos los filtros de la petición, así que basta con
seguirlo. Un cursor que no haya dado esta ruta se rechaza con `400`, y lo mismo un exchange que la plataforma no ofrece.

### Seguir un exchange

Un evento se registra un poco después de que pase, y la plataforma puede añadir eventos del pasado de un exchange, así
que un evento nuevo puede llevar una hora más antigua que el más nuevo que tienes. Vuelve a preguntar de vez en cuando
con `sinceMs` unos minutos antes del `atMs` de tu evento más nuevo, y descarta lo que ya tienes: un evento es el mismo
`exchange`, `segment`, `symbol`, `kind` y `atMs`.

Deja una pausa propia entre lecturas: una respuesta vacía no es motivo para volver a preguntar al momento.
