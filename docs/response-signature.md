# Response Signature Verification

Trade responses decide what gets signed (`calldata`, amounts, recipients). The endpoints below return `security-*` headers so you can detect a response or request that was altered in transit, on top of HTTPS. Verify **before** signing, broadcasting or calling `submitSwapOrder`, and stop on any failure.

## Supported Endpoints

| Use case | Path (`POST`) |
|----------|---------------|
| Instruction Mode calldata | `/bgw-pro/swapx/pro/swap` |
| Instruction Mode reverse quote | `/bgw-pro/swapx/pro/swapr` |
| Order Mode create order | `/bgw-pro/swapx/order/makeSwapOrder` |
| PayFi create order | `/bgw-pro/swapx/payfi/order/makeSwapOrder` |

## Headers

Each value is a hex RSA-SHA256 (PKCS#1 v1.5) signature, with or without `0x`. Header names are case-insensitive.

| Header | Signs |
|--------|-------|
| `security-check` | The raw response body bytes |
| `security-request-check` | The raw request body bytes you sent |
| `security-double-check` | `security-check` header string + `security-request-check` header string (no separator) |

> ⚠️ Verify **all three**: the first two bind the signatures to the response and request bodies you hold, the third binds them to each other.

Use the body strings exactly as sent and received; never parse and re-serialize before verifying. All three headers must be present.

## Public Key

```
-----BEGIN PUBLIC KEY-----
MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAk18NCL9CoiE8OQ588ehJ
hVoCenARvVymahlH3Sw8URZATuZw4k8ZKC8Sf7Zu9i9l3L3K5X4m2I20UENkOBzP
YGCRHk3Dy8SQk/e7ucj/hXJH07yNDJuv1t1nWXRhvwpG8rdW03KpDhJy4pgcAMXl
JYnJYqhfj7HW/urMD0KXw7dLNKyWKBoaGzKkoRvvxTSDHk35cjETcYg6H+bEm+Px
a+GnIJkuN5U2/LfZ4WxgNiIdE2zacHLcFoFsM14jTQdcvPid+6ilY8SQCA3GWc72
n1RudWoTj1ThEUVNWXgcwxLFIdiLCNH1YF7qINdRrjOOCCBBBpr6jdANdI2e4Dcy
DQIDAQAB
-----END PUBLIC KEY-----
```

If the key is rotated, follow the latest Bitget notice. Questions: bgw_devsupport@bitget.com.

## Node.js

Works with the `bgwPost` helper in [authentication.md](authentication.md#nodejs-18).

```javascript
// verify.mjs
import crypto from "node:crypto";

const PUBLIC_KEY = `-----BEGIN PUBLIC KEY-----
MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAk18NCL9CoiE8OQ588ehJ
hVoCenARvVymahlH3Sw8URZATuZw4k8ZKC8Sf7Zu9i9l3L3K5X4m2I20UENkOBzP
YGCRHk3Dy8SQk/e7ucj/hXJH07yNDJuv1t1nWXRhvwpG8rdW03KpDhJy4pgcAMXl
JYnJYqhfj7HW/urMD0KXw7dLNKyWKBoaGzKkoRvvxTSDHk35cjETcYg6H+bEm+Px
a+GnIJkuN5U2/LfZ4WxgNiIdE2zacHLcFoFsM14jTQdcvPid+6ilY8SQCA3GWc72
n1RudWoTj1ThEUVNWXgcwxLFIdiLCNH1YF7qINdRrjOOCCBBBpr6jdANdI2e4Dcy
DQIDAQAB
-----END PUBLIC KEY-----`;

export function verifyResponse({ raw, reqBody, headers }) {
  const check = headers.get("security-check");
  const requestCheck = headers.get("security-request-check");
  const doubleCheck = headers.get("security-double-check");
  if (!check || !requestCheck || !doubleCheck) throw new Error("missing security-* headers");

  const verify = (data, signature) =>
    crypto.verify("RSA-SHA256", Buffer.from(data, "utf8"), PUBLIC_KEY,
      Buffer.from(signature.replace(/^0x/, ""), "hex"));

  if (!verify(raw, check)) throw new Error("response body signature mismatch");
  if (!verify(reqBody, requestCheck)) throw new Error("request body signature mismatch");
  if (!verify(check + requestCheck, doubleCheck)) throw new Error("security-double-check mismatch");
}
```

```javascript
import { bgwPost } from "./bgw.mjs";
import { verifyResponse } from "./verify.mjs";

const res = await bgwPost("/bgw-pro/swapx/order/makeSwapOrder", payload);
if (res.json.status !== 0) throw new Error(`${res.json.error_code}: ${res.json.msg}`);
verifyResponse(res); // throws if anything was altered
const order = res.json.data;
```

## Go

```go
func verifyHex(pub *rsa.PublicKey, data []byte, signature string) error {
    sig, err := hex.DecodeString(strings.TrimPrefix(strings.TrimSpace(signature), "0x"))
    if err != nil {
        return err
    }
    digest := sha256.Sum256(data)
    return rsa.VerifyPKCS1v15(pub, crypto.SHA256, digest[:], sig)
}

// VerifyResponse takes the raw bodies and the response headers.
func VerifyResponse(pemBytes, reqBody, respBody []byte, h http.Header) error {
    block, _ := pem.Decode(pemBytes)
    if block == nil {
        return errors.New("invalid PEM")
    }
    parsed, err := x509.ParsePKIXPublicKey(block.Bytes)
    if err != nil {
        return err
    }
    pub, ok := parsed.(*rsa.PublicKey)
    if !ok {
        return errors.New("not an RSA public key")
    }

    check := h.Get("security-check")
    requestCheck := h.Get("security-request-check")
    doubleCheck := h.Get("security-double-check")
    if check == "" || requestCheck == "" || doubleCheck == "" {
        return errors.New("missing security-* headers")
    }
    if err := verifyHex(pub, respBody, check); err != nil {
        return fmt.Errorf("response body: %w", err)
    }
    if err := verifyHex(pub, reqBody, requestCheck); err != nil {
        return fmt.Errorf("request body: %w", err)
    }
    if err := verifyHex(pub, []byte(check+requestCheck), doubleCheck); err != nil {
        return fmt.Errorf("double check: %w", err)
    }
    return nil
}
```

## Relationship to Request Signing

Request signing ([authentication.md](authentication.md)) is required and proves the call is yours. Response verification proves the returned trade data was not changed. It is optional for integrators in general, but this skill requires it before an agent signs a trade.
