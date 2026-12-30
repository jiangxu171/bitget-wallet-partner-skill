# Chain Query & Broadcast

Balance, gas, broadcast and transaction lookup. All are `POST` with the HMAC headers from [authentication.md](authentication.md).

> ⚠️ These endpoints return `{ code, message, data }` (`code: 0` is success), **not** the `{ status, error_code, data }` shape of the trading endpoints. `getDetail` has no wrapper at all.

---

## Address Balance

`POST /bgw-pro/wallet/v1/account/balancesV3`

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| chain | string | ✅ | e.g. `eth`, `bnb`, `matic` |
| address | string | ✅ | Wallet address |
| contract | string[] | ❌ | Token contracts; up to 1000 entries returned if omitted |

```json
{ "chain": "eth", "address": "0xYourAddress", "contract": ["0x2b591e99afE9f32eAA6214f7B7629768c40Eeb39"] }
```

```json
{
  "code": 0,
  "data": {
    "0x2b591e99afE9f32eAA6214f7B7629768c40Eeb39": {
      "chain": "eth",
      "address": "0x...",
      "contract": "0x2b591e99afE9f32eAA6214f7B7629768c40Eeb39",
      "balance": "1.000000000000000000",
      "update_time": 1775358120
    }
  },
  "message": "success"
}
```

`data` is keyed by contract address, whose letter case may differ from what you sent. `balance` is in token units.

---

## Gas Price

`POST /bgw-pro/chain/public/getGasPriceV1` with `{ "chain": "eth" }`

| Field | Description |
|-------|-------------|
| gasPrice / mediumGasPrice / fastGasPrice | Gwei |
| eip1559.baseFeePerGas | Base fee |
| eip1559.maxPriorityFeePerGas | Default priority fee |
| eip1559.maxPriorityFeePerGasTiered.normal / medium / fast | Tiered priority fees |
| chainType | e.g. `evm` |

`eip1559` may be absent on some chains.

---

## Broadcast Transaction

`POST /bgw-pro/chain/public/send`

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| chain | string | ✅ | e.g. `eth`, `bnb`, `sol`, `trx` |
| sig | string | ✅ | Signed raw transaction (hex or base64, by chain) |
| useMevProtect | bool | ❌ | Enable MEV protection |

Response: `data.txid`.

---

## Transaction Detail

`POST /bgw-pro/chain/public/getDetail` with `{ "chain": "arbitrum", "txid": "0x..." }`

Returns a flat object (no wrapper):

| Field | Description |
|-------|-------------|
| txid | Hash |
| status | `1` success, `2` failed, `0` pending (some chains). A failed query may return `{ status, errorMsg, txId }` |
| height / time | Block and timestamp (seconds) |
| from / to / value | Sender, recipient, native amount |
| fee / feeData | Fee and breakdown (varies by chain) |
| transfers | Transfer and approval records |
| nonce / data / symbol | EVM chains |
