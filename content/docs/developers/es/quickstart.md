---
title: Inicio rápido
description: De una clave de API a la curva de equity de tu primer backtest, en seis peticiones.
order: 0.1
lastUpdated: '2026-11-28T22:29:09Z'
---

Una estrategia, un tramo de datos históricos y un resultado: seis peticiones, en este orden. Elige un paso en el diagrama para ver
qué envía, qué devuelve y qué paso usa eso.

<div data-doc-diagram="api-flow"></div>

Todas las peticiones van a `https://api.qtsurfer.net/v1`. Los ejemplos leen tu clave de API del entorno, así que defínela una vez:

```bash
export QTSURFER_APIKEY=<tu-clave-de-api>
```

La clave necesita estos scopes: `strategies` : `write`, y `backtests` : `read`, `write` y `execute`. [Scopes](/docs/developers/api/auth#scopes)
indica qué exige cada operación.

## Obtén un token

Cambia la clave de API por un token de corta duración. Todas las demás peticiones lo envían como `Authorization: Bearer <token>`.

```bash
curl -X POST https://api.qtsurfer.net/v1/auth/token \
  -H "X-API-Key: $QTSURFER_APIKEY"
```

```json
{
  "access_token": "eyJhbGciOiJIUzI1NiJ9...",
  "token_type": "Bearer",
  "expires_in": 3600,
  "scopes": { "backtests": ["read", "write", "execute"], "strategies": ["read", "write"] },
  "tier": "free"
}
```

Guarda `access_token` en `TOKEN`; los pasos siguientes lo usan.

```bash
export TOKEN=<access_token>
```

## Compila una estrategia

Guarda esta estrategia como `rsi-reversion.qts`: compra cuando el RSI de 14 periodos de una ventana de un minuto cae por debajo de
`rsiBajo` y vende cuando sube por encima de `rsiAlto`.

```qtscript
strategy "RSI reversion"

param rsiBajo = 30  "Sobrevendido"
param rsiAlto = 70  "Sobrecomprado"

instruments */usdt

setup:
  rsi(14) window m1 {
    if (actual < rsiBajo) emitBuy(price);
    if (actual > rsiAlto) emitSell(price);
  }
```

Envía el código tal cual, con `Content-Type: text/plain`. La plataforma lo compila y te devuelve un id.

```bash
curl -X POST https://api.qtsurfer.net/v1/strategy \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: text/plain" \
  --data-binary @rsi-reversion.qts
```

```json
{
  "strategyId": "2tlusl6zjgr1no3folhvqi",
  "name": "RSI reversion",
  "language": "qtscript",
  "declaredProperties": [ ... ],
  "requires": []
}
```

Una clase Java va del mismo modo, desde un fichero `.java`: consulta [Estrategias](/docs/developers/api/strategy) y
[Estrategias en Java](/docs/strategies/java/strategy_coding).

```bash
export STRATEGY_ID=<strategyId>
```

## Prepara los datos

Un backtest se ejecuta sobre datos que la plataforma ha preparado para él: un instrumento, un rango de tiempo y, opcionalmente, una
cadencia. La petición devuelve un `jobId` al instante. Si vuelves a pedirlo con los mismos parámetros, devuelve el mismo job.

```bash
curl -X POST https://api.qtsurfer.net/v1/backtest/binance/ticker/prepare \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"instrument":"BTC/USDT","from":"2026-11-25T10:00:00Z","to":"2026-11-25T16:00:00Z"}'
# → 202 {"jobId": "13sHzYeSKxkkBpV6Ttn0VO", "cadence": "1s"}
```

`ticker` es el tipo de datos (`ticker`, `kline` o `funding`) y `binance` el exchange. Sin `cadence`, los datos se preparan a la más
fina que incluye tu plan, consulta [Cadencias por plan](/docs/developers/api/backtest_execute#cadences-by-plan).

```bash
export PREPARE_JOB_ID=<jobId>
```

Comprueba que los datos están listos antes de ejecutar nada sobre ellos: pregunta hasta que `status` sea `Completed`, que es como
siempre termina la preparación de un instrumento. `coverageRatio` indica qué parte del rango tiene datos.

```bash
curl https://api.qtsurfer.net/v1/backtest/binance/ticker/prepare/$PREPARE_JOB_ID \
  -H "Authorization: Bearer $TOKEN"
```

```json
{
  "status": "Completed",
  "dataFrom": "2026-11-25T10:00:00Z",
  "dataTo": "2026-11-25T16:00:00Z",
  "coverageRatio": 1.0,
  "totalHours": 6,
  "hoursWithData": 6
}
```

## Ejecuta el backtest

Ejecuta la estrategia sobre los datos preparados. La petición nombra las dos cosas y devuelve el `jobId` de la ejecución.

```bash
curl -X POST https://api.qtsurfer.net/v1/backtest/binance/ticker/execute \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d "{\"prepareJobId\":\"$PREPARE_JOB_ID\",\"strategyId\":\"$STRATEGY_ID\"}"
# → 202 {"jobId": "22SNBvRoRb2XyZu9LSaBFn"}
```

```bash
export EXECUTE_JOB_ID=<jobId>
```

## Sondea el resultado

Pregunta por la ejecución hasta que termine. Mientras corre, `state.status` es `Started`; un `202` con el cuerpo vacío también
significa que el resultado aún no se puede leer. Detente cuando `state.status` sea `Completed` (`Failed` y `Aborted` también la terminan).

```bash
curl https://api.qtsurfer.net/v1/backtest/binance/ticker/execute/$EXECUTE_JOB_ID \
  -H "Authorization: Bearer $TOKEN"
```

## Lee el resultado

La ejecución terminada trae los resultados de la estrategia y su curva de equity en la misma respuesta.

```json
{
  "state": { "status": "Completed" },
  "results": {
    "pnlTotal": -9.91,
    "pnlTotalPercent": -9.91,
    "totalTrades": 54,
    "winRate": 0.0926,
    "sharpeRatio": -0.65,
    "maxDrawdownPercent": 10.31,
    "equityCurve": {
      "points": [
        { "timestamp": 1795600800000, "equity": 100.0 },
        { "timestamp": 1795600920017, "equity": 99.87 }
      ],
      "meta": { "inputPointCount": 55, "outputPointCount": 55, "outMode": "ARRAY" }
    }
  }
}
```

Los números son los de esta estrategia sobre este rango: cambia la estrategia o el rango y cambian. La forma de los puntos, cómo
remuestrearlos o enviarlos en formato compacto está en [Curvas de equity](/docs/developers/api/equity_curves).

## Lo mismo en una sola llamada

Los SDK envuelven estas peticiones. Los de TypeScript y Java hacen todo el flujo, compilar, preparar, ejecutar y sondear, en una sola
llamada; el de Python te da cada etapa y te deja el sondeo a ti. Los tres leen la clave de API de `QTSURFER_APIKEY`, y la estrategia es
el fichero `rsi-reversion.qts` de arriba.

<div data-code-tabs>

```python
# pip install qtsurfer-sdk
import time

from qtsurfer_sdk import auth

sesion = auth()  # lee QTSURFER_APIKEY del entorno

with open("rsi-reversion.qts", encoding="utf-8") as f:
    compilada = sesion.compile_strategy(f.read())

preparada = sesion.prepare(
    exchange_id="binance", type_="ticker", instrument="BTC/USDT",
    from_="2026-11-25T10:00:00Z", to="2026-11-25T16:00:00Z",
)
while sesion.get_prepare_status(
    exchange_id="binance", type_="ticker", job_id=preparada.job_id
).status != "Completed":
    time.sleep(2)

ejecucion = sesion.execute(
    exchange_id="binance", type_="ticker",
    prepare_job_id=preparada.job_id, strategy_id=compilada.strategy_id,
)
while True:
    respuesta = sesion.get_backtest_result(
        exchange_id="binance", type_="ticker", job_id=ejecucion.job_id
    )
    if respuesta.status_code == 200 and respuesta.json()["state"]["status"] == "Completed":
        break
    time.sleep(2)

resultados = respuesta.json()["results"]
print("PnL:", resultados["pnlTotal"])
print("Operaciones:", resultados["totalTrades"])
print("Puntos de equity:", len(resultados["equityCurve"]["points"]))
```

```typescript
// npm install @qtsurfer/sdk
import { authenticate } from '@qtsurfer/sdk';
import { readFileSync } from 'node:fs';

const qts = await authenticate(); // lee QTSURFER_APIKEY del entorno

const resultado = await qts.executeBacktest({
  strategy: readFileSync('rsi-reversion.qts', 'utf8'),
  exchangeId: 'binance',
  instrument: 'BTC/USDT',
  from: '2026-11-25T10:00:00Z',
  to: '2026-11-25T16:00:00Z',
});

console.log('PnL:', resultado.pnlTotal);
console.log('Operaciones:', resultado.totalTrades);
console.log('Puntos de equity:', resultado.equityCurve?.points?.length);
```

```java
// com.qtsurfer:sdk-java, la dependencia está en Clientes y SDKs
import com.qtsurfer.api.client.model.ResultMap;
import com.qtsurfer.api.sdk.BacktestRequest;
import com.qtsurfer.api.sdk.QTSurfer;
import com.qtsurfer.api.sdk.auth.AuthenticatedClient;

import java.nio.file.Files;
import java.nio.file.Path;

public class InicioRapido {
    public static void main(String[] args) throws Exception {
        AuthenticatedClient qts = QTSurfer.authenticate(); // lee QTSURFER_APIKEY del entorno

        ResultMap resultado = qts.executeBacktest(BacktestRequest.builder()
                .strategy(Files.readString(Path.of("rsi-reversion.qts")))
                .exchangeId("binance")
                .instrument("BTC/USDT")
                .from("2026-11-25T10:00:00Z")
                .to("2026-11-25T16:00:00Z")
                .build()).join();

        System.out.println("PnL: " + resultado.getPnlTotal());
        System.out.println("Operaciones: " + resultado.getTotalTrades());
        System.out.println("Puntos de equity: " + resultado.getEquityCurve().getPoints().size());
    }
}
```

</div>

[Clientes y SDKs](/docs/developers/clients-and-sdks) explica cómo instalar cada uno y dónde está su referencia.

## Dónde seguir

- [Backtests](/docs/developers/api/backtest_execute): cada campo de las peticiones de arriba, los otros tipos de datos y cómo se cancela una ejecución.
- [Barridos de parámetros](/docs/developers/api/backtest_sweep): ejecuta la misma estrategia sobre una cuadrícula de valores de parámetros, en lugar de una sola vez.
- [Curvas de equity](/docs/developers/api/equity_curves): las formas de la curva y cómo pedir cada una.
- [Estrategias en QTScript](/docs/strategies/qtscript) y [en Java](/docs/strategies/java/strategy_coding): escribe las tuyas.
- [Ejecución en vivo](/docs/developers/api/live) y [paper trading](/docs/developers/api/live_paper): ejecuta una estrategia sobre un feed en vivo.
- [Servidor MCP](/docs/developers/mcp-server): maneja el mismo flujo desde un asistente.
