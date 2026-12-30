# Authentication Guide

## API Host

**Production URL**: `https://bopenapi.bgwapi.io`

---

## Getting Your API Credentials

Apply for an **API Key** and **API Secret** at https://portal-web3.bitget.com.

- Keep the API Secret on your server. Never ship it to a browser or mobile client, and never commit it.
- Rate limits apply per key; ask your Bitget Wallet representative if you need more.

---

## Request Authentication

All HTTP endpoints (Order Mode, Instruction Mode, Market, Token, Chain Query, RWA) use the same HMAC headers. The [WebSocket service](market-data.md#websocket-real-time-data) uses a different signature algorithm.

### Required Headers

| Header | Description |
|--------|-------------|
| `Content-Type` | `application/json` |
| `x-api-key` | Your API Key |
| `x-api-timestamp` | Request timestamp in milliseconds (must be within ±10 minutes of server time) |
| `x-api-signature` | HMAC-SHA256 signature (see below) |

No partner code header is needed; the partner is identified by the API Key.

---

## Signature Algorithm

### Step 1: Build the Signature Content

Construct a JSON object with these fields, **keys sorted lexicographically**:

| Field | Value |
|-------|-------|
| `apiPath` | Request path without query parameters (e.g. `/bgw-pro/swapx/order/getSwapPrice`) |
| `body` | The raw request body string, **exactly as sent** (do not re-serialize or sort its keys) |
| `x-api-key` | Your API Key |
| `x-api-timestamp` | Timestamp string (milliseconds) |
| Any query params | Key-value pairs from the URL query string |

**Example**: a request to `/swap/api/test?param1=test1&param2=test2` with body `{"data":"test"}`:

```json
{"apiPath":"/swap/api/test","body":"{\"data\":\"test\"}","param1":"test1","param2":"test2","x-api-key":"your_api_key","x-api-timestamp":"17200001"}
```

### Step 2: Serialize and Sign

1. Serialize the content object as compact JSON (no spaces), following Go `json.Marshal` escaping:
   - `<`, `>`, `&` are written as `\u003c`, `\u003e`, `\u0026`
   - `=`, `'` and non-ASCII characters are written as-is
2. Compute HMAC-SHA256 with your **API Secret** as the key
3. Base64-encode the result

> A serializer with different escaping produces intermittent 403s that depend on the body content, for example `=` in a base64 Solana transaction.

---

## Code Examples

### Node.js (18+)

A signing helper plus a request function. The other guides in this skill reuse `bgwPost`.

```javascript
// bgw.mjs
import crypto from "node:crypto";

const HOST = "https://bopenapi.bgwapi.io";

const goStyleJson = (value) =>
  JSON.stringify(value).replace(/[<>&]/g, (c) => "\\u00" + c.charCodeAt(0).toString(16));

export function getSignature(apiPath, body, apiKey, apiSecret, timestamp, queryParams = {}) {
  const content = {
    apiPath,
    body,
    "x-api-key": apiKey,
    "x-api-timestamp": timestamp,
  };
  for (const [key, value] of Object.entries(queryParams)) content[key] = String(value);

  const sorted = Object.fromEntries(Object.keys(content).sort().map((k) => [k, content[k]]));
  return crypto.createHmac("sha256", apiSecret).update(goStyleJson(sorted)).digest("base64");
}

export async function bgwPost(apiPath, payload) {
  const apiKey = process.env.TOB_API_KEY;
  const apiSecret = process.env.TOB_API_SECRET;
  if (!apiKey || !apiSecret) throw new Error("TOB_API_KEY / TOB_API_SECRET is not set");

  const reqBody = JSON.stringify(payload); // sign and send this exact string
  const timestamp = Date.now().toString();

  const res = await fetch(HOST + apiPath, {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      "x-api-key": apiKey,
      "x-api-timestamp": timestamp,
      "x-api-signature": getSignature(apiPath, reqBody, apiKey, apiSecret, timestamp),
    },
    body: reqBody,
  });

  const raw = await res.text(); // keep the raw text for response verification
  if (!res.ok) throw new Error(`HTTP ${res.status}: ${raw}`);
  return { json: JSON.parse(raw), raw, reqBody, headers: res.headers };
}
```

```javascript
import { bgwPost } from "./bgw.mjs";

const { json } = await bgwPost("/bgw-pro/swapx/order/getSwapPrice", {
  fromChain: "base",
  fromContract: "0x833589fcd6edb6e08f4c7c32d4f71b54bda02913",
  fromAmount: "2",
  toChain: "base",
  toContract: "",
  fromAddress: "0xYourAddress",
});
console.log(json);
```

### Python

```python
import base64
import hashlib
import hmac
import json
import time

import requests

HOST = "https://bopenapi.bgwapi.io"


def signature(path, api_key, api_secret, timestamp, query=None, body=""):
    content = {
        "apiPath": path,
        "body": body,
        "x-api-key": api_key,
        "x-api-timestamp": str(timestamp),
    }
    if query:
        content.update(query)

    serialized = json.dumps(dict(sorted(content.items())), separators=(",", ":"), ensure_ascii=False)
    for char in "<>&":
        serialized = serialized.replace(char, "\\u%04x" % ord(char))

    mac = hmac.new(api_secret.encode(), serialized.encode(), hashlib.sha256)
    return base64.b64encode(mac.digest()).decode()


def bgw_post(path, payload, api_key, api_secret):
    body = json.dumps(payload, separators=(",", ":"), ensure_ascii=False)
    timestamp = str(int(time.time() * 1000))
    headers = {
        "Content-Type": "application/json",
        "x-api-key": api_key,
        "x-api-timestamp": timestamp,
        "x-api-signature": signature(path, api_key, api_secret, timestamp, body=body),
    }
    # data= sends the signed bytes unchanged; json= would re-serialize them
    return requests.post(HOST + path, data=body.encode(), headers=headers, timeout=30)
```

### Go

```go
func signature(path, apiKey, apiSecret, timestamp string, query map[string]string, body string) string {
    contentMap := make(map[string]string)
    contentMap["x-api-key"] = apiKey
    contentMap["x-api-timestamp"] = timestamp
    contentMap["apiPath"] = path
    for key, value := range query {
        contentMap[key] = value
    }
    contentMap["body"] = body
    content, _ := json.Marshal(contentMap) // sorts keys and applies the expected escaping
    mac := hmac.New(sha256.New, []byte(apiSecret))
    mac.Write(content)
    return base64.StdEncoding.EncodeToString(mac.Sum(nil))
}
```

### Java

```java
public static String signature(String path, String apiKey, String apiSecret,
                               String timestamp, Map<String, String> query, String body) throws Exception {
    TreeMap<String, String> mapping = new TreeMap<>();
    mapping.put("x-api-key", apiKey);
    mapping.put("x-api-timestamp", timestamp);
    mapping.put("apiPath", path);
    mapping.put("body", body);
    if (query != null) {
        mapping.putAll(query);
    }

    // Gson escapes '=' and '\'' by default, which the server does not expect
    String content = new GsonBuilder().disableHtmlEscaping().create().toJson(mapping)
            .replace("<", "\\u003c")
            .replace(">", "\\u003e")
            .replace("&", "\\u0026");

    Mac mac = Mac.getInstance("HmacSHA256");
    mac.init(new SecretKeySpec(apiSecret.getBytes(StandardCharsets.UTF_8), "HmacSHA256"));
    return Base64.getEncoder().encodeToString(mac.doFinal(content.getBytes(StandardCharsets.UTF_8)));
}
```

---

## Official SDKs

| Language | Repository | Install |
|----------|------------|---------|
| Go | https://github.com/bitgetwallet/tob-api-sdk | `go get github.com/bitgetwallet/tob-api-sdk` |
| TypeScript | https://github.com/bitgetwallet/tob-api-sdk-ts | `npm install @bitget-wallet/api` |

```typescript
import { BitgetWalletApiClient } from "@bitget-wallet/api";
import { createSigningFetch } from "@bitget-wallet/api/auth";

const client = new BitgetWalletApiClient({
  fetch: createSigningFetch({
    apiKey: process.env.TOB_API_KEY!,
    apiSecret: process.env.TOB_API_SECRET!,
  }),
});

const quote = await client.instructionMode.instructionQuote({
  fromChain: "bnb",
  fromContract: "0x55d398326f99059ff775485246999027b3197955",
  fromAmount: "1",
  toChain: "bnb",
  toContract: "0x8ac76a51cc950d9822d68b83fe1ad97b32cd580d",
});
```

---

## HTTP Status Codes

| Code | Description |
|------|-------------|
| 200 | Success (still check `status` in the body) |
| 400 | Bad request (a missing auth header is reported as plain text, e.g. `missing header x-api-key`) |
| 403 | Forbidden (not whitelisted or signature error) |
| 429 | Rate limited |

---

## FAQ

### Q: Getting 403 Forbidden?

Check in this order:
1. **API Key** — is `x-api-key` correct and active in the portal?
2. **Timestamp** — milliseconds, within ±10 minutes of server time (use NTP).
3. **Signature** — common errors:
   - Outer keys not sorted lexicographically
   - Body signed and body sent are not byte-identical (the HTTP client re-serialized it)
   - Escaping differs from Go `json.Marshal` (see Step 2)
   - `apiPath` includes the query string (it must not)
4. **Allowlist** — if an IP allowlist is configured for your key, is the server IP on it?

### Q: Getting `missing header x-api-key` on a trading endpoint?

Trading endpoints require the same HMAC headers as every other endpoint. Older integrations that send only a partner code header must switch to HMAC.

### Q: Getting 429 Too Many Requests?

1. Reduce request frequency and back off before retrying
2. Use batch endpoints (`batchGetBaseInfo`, `batchGetTxInfo`, `batchGetFullInfo`)
3. Ask your representative for a higher limit

### Q: Signature works locally but fails on the server?

Usually clock drift. Sync the server clock with NTP.
