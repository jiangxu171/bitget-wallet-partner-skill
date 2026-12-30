# Order Mode API (Swap Order)

## Overview

Order Mode handles same-chain swaps and cross-chain transfers. Bitget Wallet manages the order lifecycle; you sign locally and submit.

```
getSwapPrice → makeSwapOrder → sign → submitSwapOrder → getSwapOrder
```

- `fromChain == toChain` → same-chain swap
- `fromChain != toChain` → cross-chain swap

**API Host**: `https://bopenapi.bgwapi.io`. All endpoints are `POST` with the HMAC headers from [authentication.md](authentication.md).

| Endpoint | Purpose |
|----------|---------|
| `/bgw-pro/swapx/order/getSwapPrice` | Quote |
| `/bgw-pro/swapx/order/makeSwapOrder` | Create order, get data to sign |
| `/bgw-pro/swapx/order/submitSwapOrder` | Submit signatures |
| `/bgw-pro/swapx/order/getSwapOrder` | Query status |
| `/bgw-pro/swapx/order/checkOrdersFee` | Reconciled fees |
| `/bgw-pro/swapx/order/chains` | Supported chains and markets |

Responses use `{ status, error_code, data, msg, title, timestamp, trace }`. `status: 0` is success; see [error-codes.md](error-codes.md).

---

## 1. Get Swap Price

`POST /bgw-pro/swapx/order/getSwapPrice`

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| fromChain | string | ✅ | Source chain (e.g. `base`, `bnb`, `eth`), see [chains.md](chains.md) |
| fromContract | string | ✅ | Source token contract; `""` for native (see [native token address](chains.md#native-token-address)) |
| fromAmount | string | ✅ | Input amount in token units (`"2.0"` = 2 tokens) |
| toChain | string | ✅ | Destination chain |
| toContract | string | ✅ | Destination token contract; `""` for native |
| fromAddress | string | ✅ | Address initiating the swap |
| toAddress | string | ❌ | Recipient; defaults to `fromAddress` |
| feeRate | string | ❌ | Partner fee: `0` or `0.0001`–`0.02` (0.01%–2%). Channel default if omitted |
| feeRecipientEnabled | bool | ❌ | Enable real-time fee sharing |
| feeRecipientAddress | string | ❌ | Fee-sharing address (must be configured in the API Portal) |
| solTxVersion | string | ❌ | `v0` (default), `v1`, or `preferV1`. Only used when `fromChain` is `sol` |

```json
{
  "fromChain": "base",
  "fromContract": "0x833589fcd6edb6e08f4c7c32d4f71b54bda02913",
  "fromAmount": "2.0",
  "toChain": "bnb",
  "toContract": "0x55d398326f99059ff775485246999027b3197955",
  "fromAddress": "0xYourAddress",
  "feeRate": "0.01"
}
```

**Response** (`data`)

| Field | Type | Description |
|-------|------|-------------|
| toAmount | string | Estimated output |
| market | string | Recommended market/bridge; pass it to `makeSwapOrder` |
| slippage | string | Recommended slippage, decimal (`"0.03"` = 3%) |
| priceImpact | string | Price impact, decimal |
| fee | object | Estimated fee: `totalAmountInUsd`, `appFee`, `platformFee`, `gasFee`, `lpFee`, `swapFee` |
| features | string[] | `["no_gas"]` means gas can be paid with the input token |
| eip7702Bound | bool | Whether an EIP-7702 contract is bound to `fromAddress` |
| eip7702Contract | string | Bound contract address |
| eip7702IsBgw | bool | Whether the bound contract is a BGW EIP-7702 contract |
| tokenInfo | array | Optional: symbol, address, decimals, price, icon |

```json
{
  "status": 0,
  "error_code": 0,
  "data": {
    "toAmount": "1.885815",
    "market": "bkbridgev3.liqbridge",
    "slippage": "0",
    "priceImpact": "0.0571",
    "fee": {
      "totalAmountInUsd": "0.114185",
      "appFee": { "amountInUsd": "0.1" },
      "platformFee": { "amountInUsd": "0.002" }
    },
    "features": []
  },
  "msg": "success"
}
```

---

## 2. Create Swap Order

`POST /bgw-pro/swapx/order/makeSwapOrder`

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| fromChain / fromContract / fromAmount | string | ✅ | As in the quote |
| toChain / toContract | string | ✅ | As in the quote |
| fromAddress | string | ✅ | Sender |
| toAddress | string | ✅ | Recipient on the destination chain |
| market | string | ✅ | `market` from `getSwapPrice` |
| slippage | string | ❌ | Decimal (`"0.03"` = 3%). Market recommendation if omitted or invalid |
| feeRate | string | ❌ | Same range as in the quote |
| feeRecipientEnabled | bool | ❌ | Enable real-time fee sharing |
| feeRecipientAddress | string | ❌ | Fee-sharing address (must be configured in the API Portal) |
| feature | string | ❌ | `"no_gas"` to pay gas with the input token (only if the quote returned it) |
| toMinAmount | string | ❌ | Minimum amount to receive |
| overrideEip7702 | bool | ❌ | Allow replacing a bound non-BGW EIP-7702 contract (no_gas only). Requires user confirmation after checking `eip7702Bound` / `eip7702IsBgw` |
| solTxVersion | string | ❌ | Use the same value as in the quote |
| disableMev | bool | ❌ | Default `false`. `true` disables MEV protection: no tip, no MEV fee |

The client is responsible for checking native-coin balance. If it cannot cover gas, use `feature: "no_gas"`.

```json
{
  "fromChain": "base",
  "fromContract": "0x833589fcd6edb6e08f4c7c32d4f71b54bda02913",
  "fromAmount": "2",
  "toChain": "bnb",
  "toContract": "0x55d398326f99059ff775485246999027b3197955",
  "fromAddress": "0xYourAddress",
  "toAddress": "0xYourAddress",
  "market": "bkbridgev3.liqbridge",
  "slippage": "0.03",
  "feeRate": "0.01"
}
```

**Response** (`data`)

| Field | Type | Description |
|-------|------|-------------|
| orderId | string | Used to submit and query |
| toAmount | string | Estimated output |
| toMinAmount | string | Minimum amount the user will receive |
| deadline | int64 | Expiry of `txs` / `signatures`, **Unix seconds**. After it, quote and create again (`80004`) |
| txs / signatures | array | Data to sign. Only one of the two is present |
| market / slippage / priceImpact | string | Values applied to this order |
| features / fee / tokenInfo | | Same structure as the quote |
| eip7702Bound / eip7702Contract / eip7702IsBgw | | EIP-7702 binding state |

`makeSwapOrder` responses carry `security-*` headers. Verify them before signing: [response-signature.md](response-signature.md).

### `txs` and `signatures` items

| Field | Type | Description |
|-------|------|-------------|
| kind | string | `transaction` or `signature` |
| chainName | string | e.g. `base`, `solana` |
| chainId | string | e.g. `8453`; `sol` for Solana |
| data | object | Payload, varies by kind and chain |

### EVM transaction (`txs[].data`)

```json
{
  "kind": "transaction",
  "chainName": "base",
  "chainId": "8453",
  "data": {
    "to": "0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913",
    "calldata": "0xa9059cbb...",
    "gasLimit": "54526",
    "gasPrice": "9000000",
    "nonce": 308,
    "value": "0",
    "baseFee": "5820569",
    "maxFeePerGas": "11139700",
    "maxPriorityFeePerGas": "2408846",
    "supportEIP1559": true
  }
}
```

> ⚠️ Gas prices are in wei, but `value` is in **native token units** (`"0.001"` means 0.001 ETH). Convert it (`parseEther`) before signing.

An ERC-20 input may produce two items: `approve` first, then the swap.

### Solana transaction (`txs[].data`)

`chainName` is `solana` and `chainId` is `sol`. Except for `serializedTx`, the fields are for fee display; they are already written into the transaction and must not be changed.

| Field | Type | Description |
|-------|------|-------------|
| serializedTx | string | Unsigned serialized transaction, encoded as `encoding` |
| version | string | `v0` / `v1` |
| encoding | string | `base58` / `base64`; always `base64` for v1 |
| signatureCnt | number | Required signatures |
| lamportsPerSignature | string | Base fee per signature |
| computeUnit | string | Compute unit limit |
| priorityPriceMicroLamports | string | v0 only: priority price per CU |
| priorityFeeLamports | number | v1 only: total priority fee |
| loadedAccountsDataSizeLimit | number | v1 only |
| heapSize | number | v1 only; omitted when the default 32 KiB is used |

v1 transactions can be up to 4096 bytes, which is why they are returned and submitted in base64. Stay on the default `v0` unless your Solana library can deserialize **and sign** v1 — the signing sample below handles `v0` / legacy only (`@solana/web3.js` 1.99.0 can parse v1 messages but cannot serialize them).

### Gasless signature (`signatures[]`, EVM)

```json
{
  "kind": "signature",
  "chainName": "bnb",
  "chainId": "56",
  "hash": "0xdbcc895a...",
  "data": {
    "signType": "eip712",
    "types": { "Aggregator": [], "Call": [], "EIP712Domain": [] },
    "primaryType": "Aggregator",
    "domain": { "chainId": "56", "name": "BW7702Admin", "verifyingContract": "0x...", "version": "1" },
    "message": { "msgSender": "0x...", "deadline": "...", "nonce": "...", "adminContract": "0x...", "calls": [] }
  }
}
```

---

## 3. Submit Swap Order

`POST /bgw-pro/swapx/order/submitSwapOrder`

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| orderId | string | ✅ | From `makeSwapOrder` |
| signedTxs | string[] | ✅ | One entry per `txs` / `signatures` item, **in the same order** |

| Mode | `signedTxs` entry format |
|------|--------------------------|
| EVM transaction | Signed raw transaction, `0x` hex |
| EVM gasless | 65-byte signature, `0x` hex, `v` = 27/28 |
| Solana (incl. gasless) | Signed serialized transaction in the same encoding as `txs[].data.encoding`, **no `0x`**. Do not modify the message version or `transactionConfig` |

```json
{ "orderId": "8d07e1afe0b44485a225f9c0c1afb7a4", "signedTxs": ["0x02f8b2..."] }
```

Response `data.orderId` confirms acceptance, not on-chain success. Poll `getSwapOrder`.

---

## 4. Get Swap Order

`POST /bgw-pro/swapx/order/getSwapOrder` with `{ "orderId": "..." }`

| Field | Type | Description |
|-------|------|-------------|
| orderId | string | Order ID |
| status | string | See below |
| fromChain / toChain | string | Source / destination chain |
| fromContract / toContract | string | Token contracts |
| fromAmount | string | Sent amount |
| toAmount | string | Expected amount |
| receiveAmount | string | Actual amount received (after success) |
| gasFee | object | `fee` (native amount), EVM: `gasPrice`, `gasLimit`, `gasUsed`; TRON: `energyUsed`, `netUsed` |
| txs | array | On-chain transactions |
| fee | object | **Estimated** fee snapshot from order creation; may be omitted |
| message | string | Reason when `failed` or `refunded` |
| createTime / updateTime | int64 | Unix seconds |
| tokenInfo / chainInfo | array | Display metadata |

**`fee`**: `totalAmountInUsd` plus the buckets `appFee` (partner), `platformFee`, `gasFee`, `lpFee`, `swapFee`. Each bucket has `amountInUsd` and optional `items[]`: `type`, `token` (may be an empty object), `amount` (raw token amount, optional), `amountInUsd`. Item types: `app_fee`, `platform_fee`, `no_gas_fee`, `bridge_gas_fee`, `destination_gas_fee`, `swap_gas_fee`, `target_swap_gas_fee`, `ata_rent_fee`, `swap_mev_fee`, `source_mev_fee`, `target_mev_fee`, `source_swap_fee`, `target_swap_fee`.

**`txs[]`**: `chain`, `txId`, `stage`, `tokens[]`. `stage` is one of `approve`, `swap` (same-chain), `source`, `bridge` (intermediate), `target`, `refund`.

**Order status**

| Status | Description | Final? |
|--------|-------------|:------:|
| init | Created, signatures not yet submitted | |
| processing | In progress | |
| success | Completed | ✅ |
| failed | Failed | ✅ |
| refunding | Refund in progress | |
| refunded | Refund completed | ✅ |

---

## 5. Batch Check Reconciled Order Fees

`POST /bgw-pro/swapx/order/checkOrdersFee`

`getSwapOrder` returns the estimate made at order creation; this endpoint returns **actual reconciled** fees, for settlement. Order Mode only (not PayFi).

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| orderIds | string[] | ✅ | 1–50 non-empty IDs; duplicates are removed, first occurrence order kept |

Response `data.items[]` has `orderId` and `fee`. `fee` uses the same structure as in `getSwapOrder` but contains only reconciled buckets (a missing bucket does not mean zero), and is `null` when reconciliation is not ready, there is no fee, or fees cannot be aggregated.

- Empty list, more than 50 IDs, or an empty string → `80006`
- Any ID unknown, not yours, or still a draft → the whole request fails with `80014`

---

## 6. Get Supported Chains

`POST /bgw-pro/swapx/order/chains` with `{}`

Live per-chain capability for your account. Prefer it over the static tables in [chains.md](chains.md).

```json
{
  "status": 0,
  "data": {
    "chains": [
      {
        "chainId": "eth",
        "swap": {
          "enabled": true,
          "noGasMin": "5",
          "markets": { "bgwevmaggregator": { "enabled": true, "noGas": true } }
        },
        "bridge": {
          "enabled": true,
          "noGasMin": "5",
          "markets": {
            "bkbridgev3.liqbridge": { "enabled": true, "noGas": true, "min": "1", "max": "200000" }
          }
        }
      }
    ]
  }
}
```

| Field | Description |
|-------|-------------|
| chains[].chainId | Chain identifier used as `fromChain` / `toChain` |
| chains[].swap / bridge | Same-chain / cross-chain capability |
| enabled | At least one enabled market |
| noGasMin | Minimum USD for `no_gas`; omitted if unsupported |
| markets.`<id>` | `enabled` (may be temporarily `false`), `noGas`, `min` / `max` (USD, bridge only, omitted if unlimited) |

---

## Signing Guide

Uses [ethers v6](https://docs.ethers.org/v6/) for EVM and `@solana/web3.js` for Solana. `order` is `makeSwapOrder`'s `data`, after [response verification](response-signature.md).

### EVM transactions (`txs`)

```javascript
import { Wallet, parseEther } from "ethers";

const wallet = new Wallet(process.env.EVM_PRIVATE_KEY);

async function signEvmTxs(order) {
    const signedTxs = [];
    for (const item of order.txs) {
        const d = item.data;
        const tx = {
            chainId: BigInt(item.chainId),
            to: d.to,
            data: d.calldata,
            nonce: Number(d.nonce),
            gasLimit: BigInt(d.gasLimit),
            value: parseEther(d.value), // API value is in native units, not wei
        };
        if (d.supportEIP1559) {
            tx.type = 2;
            tx.maxFeePerGas = BigInt(d.maxFeePerGas);
            tx.maxPriorityFeePerGas = BigInt(d.maxPriorityFeePerGas);
        } else {
            tx.type = 0;
            tx.gasPrice = BigInt(d.gasPrice);
        }
        signedTxs.push(await wallet.signTransaction(tx));
    }
    return signedTxs;
}
```

### EVM gasless (`signatures`)

Sign the API-provided `hash` (raw hash signing, not `personal_sign`). Before signing, recompute it from `data` with ethers v6 and stop on any mismatch, so that you never sign a hash that does not correspond to the data you inspected.

```javascript
import { TypedDataEncoder, Wallet } from "ethers";

const wallet = new Wallet(process.env.EVM_PRIVATE_KEY);

function signGasless(order, { delegationApproved = false } = {}) {
    return order.signatures.map((item) => {
        const { signType, domain, types, message } = item.data;
        if (signType === "eip712") {
            const { EIP712Domain, ...structTypes } = types;
            const computed = TypedDataEncoder.hash(domain, structTypes, message);
            if (computed.toLowerCase() !== item.hash.toLowerCase()) {
                throw new Error("hash does not match the typed data");
            }
        } else if (!delegationApproved) {
            // e.g. an EIP-7702 authorization: it delegates the account to a contract
            throw new Error(`explicit user approval required to sign: ${signType}`);
        }
        return wallet.signingKey.sign(item.hash).serialized;
    });
}
```

Some libraries encode the nested `Call[]` / `bytes` differently and produce a different hash. The API hash is what the contract verifies, so never submit a signature over a self-computed hash.

### Solana (`txs`)

```javascript
import { Keypair, VersionedTransaction } from "@solana/web3.js";
import bs58 from "bs58";

const keypair = Keypair.fromSecretKey(bs58.decode(process.env.SOL_PRIVATE_KEY));

function signSolanaTxs(order) {
    return order.txs.map(({ data }) => {
        const bytes = data.encoding === "base64"
            ? Buffer.from(data.serializedTx, "base64")
            : bs58.decode(data.serializedTx);
        const tx = VersionedTransaction.deserialize(bytes);
        tx.sign([keypair]); // partial sign: keeps the fee payer slot for gasless orders
        const signed = tx.serialize();
        return data.encoding === "base64" ? Buffer.from(signed).toString("base64") : bs58.encode(signed);
    });
}
```

---

## Gasless (NoGas)

A user without native coin pays gas with part of the input token. Order Mode only.

- **EVM**: uses EIP-7702. The user signs EIP-712 data; Bitget Wallet sends the transaction and pays gas. The response has `signatures` instead of `txs`.
- **Solana**: Bitget Wallet is the `feePayer`. The response has `txs` as usual; sign normally.

Flow:

1. `getSwapPrice` → check `features` contains `"no_gas"`
2. `makeSwapOrder` with `feature: "no_gas"`
3. Sign `signatures` (EVM) or `txs` (Solana), then `submitSwapOrder`

Per-chain minimum order values are in [chains.md](chains.md#trading-capabilities); `features` in the quote is authoritative.

> When `fromChain` is `hyperliquid` (HyperCore), the response uses `signatures`; sign them the same way as gasless.

---

## MEV Protection

Order Mode submits swaps through MEV protection providers instead of the public mempool. It is on by default on major networks with MEV (including Solana, Ethereum, BNB Chain, Base, Arbitrum, Polygon, Optimism). Set `disableMev: true` to turn it off.

---

## Fees

| Type | Description |
|------|-------------|
| Platform fee | Percentage of the amount, deducted during swap/bridge |
| Partner fee (app fee) | `feeRate` (`0` or `0.0001`–`0.02`) or a fixed amount; held by the platform and settled periodically, or shared in real time |
| LP fee | Charged by the underlying protocol, varies by market |
| Gas fee | Actual network gas |
| Swap fee | Fee of the swap phase |

**Real-time fee sharing** (`feeRecipientEnabled`, `feeRecipientAddress`) is read only when `feeRate > 0`. The two must be consistent: enabled → address required; disabled → address empty.

**Fee meaning by endpoint**

| Endpoint | `fee` meaning |
|----------|---------------|
| getSwapPrice | Quote-time estimate |
| getSwapOrder | Estimate snapshot at order creation |
| checkOrdersFee | Reconciled actual |

Each bucket has `amountInUsd` and optional `items[]` (`type`, `token` possibly empty, `amount`, `amountInStableCoin`, `amountInUsd`). Item types: `app_fee`, `platform_fee`, `lp_fee`, `no_gas_fee`, `bridge_gas_fee`, `destination_gas_fee`, `swap_gas_fee`, `target_swap_gas_fee`, `ata_rent_fee`, `swap_mev_fee`, `source_mev_fee`, `target_mev_fee`, `source_swap_fee`, `target_swap_fee`.

---

## Refunds

A failed cross-chain order moves to `refunding` → `refunded`. Look for `stage: "refund"` in `txs[]`. The refund may arrive on either chain and in a different token, net of costs already incurred.

---

## FAQ

### Q: Raw amounts or token units?

Token units. `fromAmount: "2.0"` is 2 tokens; `"2000000"` would be two million.

### Q: Why is `features` empty?

1. Order value is below the chain's no_gas minimum
2. The chain or route does not support no_gas (see `order/chains`)

### Q: Why does signature verification fail?

- Gasless: signed a self-computed hash, used `personal_sign`, or `v` is 0/1 instead of 27/28
- Transactions: `value` not converted to wei, or wrong `chainId` / `nonce`
- Solana: wrong encoding, `0x` prefix added, or message modified

### Q: What goes in `toAddress` for cross-chain?

An address valid on the **destination** chain: EVM → EVM can reuse the same address; Solana needs a Base58 address; TRON a `T...` address. A wrong address can lose funds.

### Q: The order expired?

Check `deadline`. Run `getSwapPrice` → `makeSwapOrder` again and get fresh confirmation if the quote changed materially.

### Q: Charged twice?

Usually a duplicate order. Before retrying, check the previous order with `getSwapOrder`. Submitted orders cannot be reversed.
