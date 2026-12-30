# Market Data API Integration Guide

## Overview

The Market Data API provides K-line data, transaction statistics, and batch queries over HTTP, and real-time push over [WebSocket](#websocket-real-time-data).

**API Host**: `https://bopenapi.bgwapi.io`. HTTP requests use the HMAC headers from [authentication.md](authentication.md).

---

## Supported Chains

See the **Market & Price** column in [chains.md](chains.md#chain--api-support-matrix).

---

## HTTP Status Codes

| Code | Description |
|------|-------------|
| 200 | Success |
| 400 | Bad request |
| 403 | Forbidden (not whitelisted or signature error) |
| 429 | Rate limited |

---

## API Reference

### 1. Get K-line Data

`POST /bgw-pro/market/v3/coin/getKline`

**Request Parameters**

| Parameter | Type | Description |
|-----------|------|-------------|
| chain | string | Chain identifier (e.g., "sol", "eth") |
| contract | string | Contract address (empty string for native tokens) |
| period | string | K-line period: `1s`, `1m`, `5m`, `15m`, `30m`, `1h`, `4h`, `1d`, `1w` |
| size | number | Number of entries to return (max 1440) |

**Request Example**

```json
{
  "chain": "sol",
  "contract": "CFbEmC3JJ5HqXwfFNrKMzhAnFaMp64QkbBegcTw3Hpzh",
  "period": "1m",
  "size": 100
}
```

**Response Fields**

| Field | Description |
|-------|-------------|
| ts | Unix timestamp (seconds) |
| high / low / open / close | High / low / open / close price |
| turnover | Total trading volume (USD) |
| buyTurnover / sellTurnover | Buy / sell volume (USD) |
| amount | Total trading quantity |
| buyAmount / sellAmount | Buy / sell quantity |

---

### 2. Get Token Transaction Info

`POST /bgw-pro/market/v3/coin/getTxInfo`

**Request Example**

```json
{
  "chain": "sol",
  "contract": "7wti9XBn5L3gV815sovZUx7UDFxQydcSgCeBTXfHpump"
}
```

**Response**

Returns trading statistics for 4 time windows: `5m`, `1h`, `4h`, `24h` (only these 4 are supported).

Each window contains:

| Field | Description |
|-------|-------------|
| high / low / open | High / low / open price |
| turnover | Trading volume (USD) |
| buy_turnover / sell_turnover | Buy / sell volume |
| makers | Total trader count |
| buyers / sellers | Buy / sell trader count |
| txns | Total transaction count |
| buys / sells | Buy / sell transaction count |

---

### 3. Batch Get Transaction Info

`POST /bgw-pro/market/v3/coin/batchGetTxInfo`

**Request Example**

```json
{
  "list": [
    { "chain": "sol", "contract": "7wti9XBn5L3gV815sovZUx7UDFxQydcSgCeBTXfHpump" },
    { "chain": "eth", "contract": "" }
  ]
}
```

Same response structure as getTxInfo, wrapped in `data.list` array.

---

### 4. Batch Get Full Token Info

`POST /bgw-pro/market/v3/coin/batchGetFullInfo`

Base info, market data and security audit in one call. Maximum **50** items in `list`.

```json
{ "list": [{ "chain": "sol", "contract": "EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v" }] }
```

Each `data.list[]` item contains:

| Group | Fields |
|-------|--------|
| Basics | `chain`, `contract`, `symbol`, `name`, `decimals`, `total_supply`, `max_supply`, `circulating_supply`, `issue_date`, `price` |
| Links | `icon`, `twitter`, `website`, `telegram`, `discord`, `whitepaper`, `facebook`, `about` |
| Holders | `holders`, `top10_holder_percent`, `insider_holder_percent`, `sniper_holder_percent`, `dev_holder_percent`, `dev_holder_balance` |
| Dev history / LP | `dev_issue_coin_count`, `dev_rug_coin_count`, `dev_rug_percent`, `lock_lp_percent`, `liquidity` |
| `market` | `price`, `market_cap`, `fdv`, `liquidity`, `turnover`, `age`, `change_5m/1h/4h/24h`, `volume_usd_5m/1h/4h/24h`, `pairs[]` |
| `security` | Same fields as the [security audit](token.md#6-batch-security-audit) |

Percent fields are decimals (`0.45` = 45%).

---

## WebSocket (Real-time Data)

**URL**: `wss://bopenapi-ws.bgwapi.io/ws` (optional `?partnerCode=` is for logging only, not authentication)

Real-time push only: nothing is cached or replayed. Load history over HTTP first, apply updates, and after a reconnect re-authenticate, re-subscribe and backfill the gap over HTTP.

**Limits**: send `auth` within 5 seconds of connecting; at most 5 concurrent connections; at most 500 expanded subscription items per connection.

### Authentication

Same API Key and Secret as HTTP, but a **different signature algorithm** and a ±5 minute window.

```javascript
const timestamp = Date.now();
const nonce = crypto.randomBytes(16).toString("hex"); // 16-64 chars, not reusable within 5 minutes
const signature = crypto.createHmac("sha256", apiSecret)
  .update(JSON.stringify({ apiKey, nonce, timestamp: String(timestamp) })) // keys sorted, timestamp as string
  .digest("base64");

ws.send(JSON.stringify({ op: "auth", id: "a1", params: { apiKey, timestamp, nonce, signature } }));
```

Success: `{"type":"auth_ack","id":"a1","code":0,"msg":"ok","ts":...}`. `40101` = invalid signature; `40801` = no `auth` in time (connection closed without ack); `40108` = subscribing before auth.

### Subscribe

```json
{"op":"subscribe","id":"s1","topic":"market.v1.ticker","params":{"chain":"bnb","contracts":["0x55d398326f99059ff775485246999027b3197955"]}}
```

The ack returns a `subId`; events arrive as `{"type":"event","topic":...,"subId":...,"seq":1,"ts":...,"data":{...}}`. Unsubscribe with `{"op":"unsubscribe","id":"u1","params":{"subId":"..."}}`. `ping` / `pong` are used as heartbeats in both directions.

| Topic | Data | Params |
|-------|------|--------|
| `market.v1.ticker` | On-chain trades | `chain`, `contracts[]` |
| `market.v1.kline` | K-lines | `chain`, `contracts[]`, `periods[]` |
| `market.v1.token` | Token metadata | `chain`, `contracts[]`, `types[]` (optional, default `new,update`) |
| `rwa.v1.ticker` / `rwa.v1.tx` | RWA prices / transactions | `tickers[]`, e.g. `ONDO:USDY` |
| `rwa.v1.kline` | RWA K-lines (`1m`–`1M`) | `tickers[]`, `periods[]` |
| `rtoken.v1.ticker` / `rtoken.v1.tx` | rToken prices / transactions | `tickers[]`, e.g. `AAPL` (no provider prefix) |
| `rtoken.v1.kline` | rToken K-lines | `tickers[]`, `periods[]` |

Payload fields: [official WebSocket docs](https://web3.bitget.com/en/docs/market/websocket).

---

## FAQ

### Q: K-line returns empty data?

Possible causes:
1. Invalid `period` — must be exactly one of: `1s`, `1m`, `5m`, `15m`, `30m`, `1h`, `4h`, `1d`, `1w`
2. Wrong `contract` case — Solana contract addresses are case-sensitive
3. Token just launched and has insufficient trading data

### Q: getTxInfo only supports 4 time windows?

Yes, only `5m`, `1h`, `4h`, `24h`. Custom time windows are not supported.

### Q: Getting 403 Forbidden?

Check:
1. Whether your IP is whitelisted
2. Whether the request signature is correct (see authentication docs)

### Q: Getting 429 Too Many Requests?

Rate limit triggered. Suggestions:
1. Reduce request frequency
2. Use batch endpoints instead of multiple single calls (e.g., `batchGetTxInfo`)
3. For real-time data, use the WebSocket service instead of polling

### Q: What do buyTurnover and sellTurnover mean?

`buyTurnover` is buy-side trading volume in USD, `sellTurnover` is sell-side. Comparing the two reveals buying vs selling pressure — buy volume significantly exceeding sell volume indicates strong buy pressure.
