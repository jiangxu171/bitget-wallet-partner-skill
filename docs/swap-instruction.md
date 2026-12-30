# Instruction Mode API Integration Guide

## Overview

Instruction Mode (same-chain only) returns calldata or Solana instructions. You build, sign and broadcast the transaction.

| Feature | Order Mode | Instruction Mode |
|---------|------------|------------------|
| Transaction building | API | You |
| Scope | Same-chain, cross-chain, gasless | Same-chain only, plus reverse quote |
| Submission | `submitSwapOrder` | Your RPC or `/pro/send` |
| Reverse quote (`minAmountOut`) | ❌ | ✅ |
| Solana instruction-level control | ❌ | ✅ |

**API Host**: `https://bopenapi.bgwapi.io`. All endpoints are `POST` with the HMAC headers from [authentication.md](authentication.md).

**Supported chains**: `eth`, `bnb`, `matic`, `base`, `arbitrum`, `sol`, `morph`, `avax_c`, `hyperliquid`, `hyper_evm`, `robinhood`, `ink`, `arc` (see [chains.md](chains.md)).

| Endpoint | Purpose |
|----------|---------|
| `/bgw-pro/swapx/pro/quote` | Price |
| `/bgw-pro/swapx/pro/swap` | Calldata |
| `/bgw-pro/swapx/pro/swapr` | Quote + build in one call, reverse quote |
| `/bgw-pro/swapx/pro/send` | MEV-protected batch send |
| `/bgw-pro/swapx/pro/signBgwSolTx` | Cosign fee-exempt Solana transactions |

> ⚠️ **Slippage units differ from Order Mode.** Here slippage is a **percentage** (`1` = 1%). In Order Mode it is a decimal (`"0.01"` = 1%).

---

## 1. Quote

`POST /bgw-pro/swapx/pro/quote`

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| fromChain | string | ✅ | Source chain |
| fromContract | string | ✅ | Source token; `""` for native ([rules](chains.md#native-token-address)) |
| fromAmount | string | ✅ | Token units, or smallest-unit integer when `amountUnit=wei` |
| toChain | string | ✅ | Must equal `fromChain` |
| toContract | string | ✅ | Destination token |
| fromSymbol / toSymbol | string | ❌ | Token symbols |
| fromAddress | string | ❌ | Used for gas estimation |
| toAddress | string | ❌ | Recipient |
| txOrigin | string | ❌ | Initiator address passed to RFQ market makers to classify flow; may improve pricing. Falls back to `fromAddress` |
| estimateGas | bool | ❌ | Default `false`; use with `fromAddress` |
| market | string | ❌ | Restrict to a channel, e.g. `uniswap.v3`. All markets by default |
| feeRate | number | ❌ | `0` or `0.0001`–`0.02`. Channel default if omitted; `0` for no fee |
| feeRecipientEnabled | bool | ❌ | Real-time fee sharing (only when `feeRate > 0`) |
| feeRecipientAddress | string | ❌ | Required when enabled, empty when disabled; configured in the API Portal |
| solMaxAccounts | string | ❌ | SOL only: cap on accounts; may affect price |
| solTxVersion | string | ❌ | SOL only: `v0` (default), `v1`, `preferV1` |
| amountUnit | string | ❌ | `token` (default) or `wei`, see below |

**`amountUnit`** applies to `/quote` and `/swap`. Values are case-sensitive (`WEI` is a parameter error). With `wei`, `fromAmount` and `toMinAmount` must be integers greater than 0 (no decimals or scientific notation), and the response echoes `amountUnit: "wei"` with amounts in the same unit.

**Response** (`data`): `toAmount`, `market` (pass to `/swap`), `slippage` (percentage), `estimateRevert`, `gasLimit` (EVM), `computeUnits` (SOL), `amountUnit`.

```json
{
  "fromChain": "bnb",
  "toChain": "bnb",
  "fromContract": "0x55d398326f99059ff775485246999027b3197955",
  "toContract": "0x8ac76a51cc950d9822d68b83fe1ad97b32cd580d",
  "fromAmount": "1",
  "fromAddress": "0xYourAddress",
  "estimateGas": true
}
```

---

## 2. Swap (Get Calldata)

`POST /bgw-pro/swapx/pro/swap`

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| fromSymbol | string | ❌ | Source token symbol |
| fromContract | string | ✅ | Source token; `""` for native ([rules](chains.md#native-token-address)) |
| fromAmount | string | ✅ | Token units, or smallest-unit integer when `amountUnit=wei` |
| fromChain | string | ✅ | Source chain |
| toSymbol | string | ❌ | Destination token symbol |
| toContract | string | ✅ | Destination token; `""` for native |
| toChain | string | ✅ | Must equal `fromChain` |
| toMinAmount | string | ❌ | Minimum output, same unit as `amountUnit`; derived from slippage if omitted |
| fromAddress | string | ✅ | Debit address |
| toAddress | string | ✅ | Recipient |
| txOrigin | string | ❌ | Initiator address passed to RFQ market makers; falls back to `fromAddress` |
| slippage | number | ❌ | Percentage (`1` = 1%); recommended value if omitted |
| market | string | ✅ | `market` from the quote |
| feeRate | number | ❌ | `0` or `0.0001`–`0.02`. Channel default if omitted; `0` for no fee |
| feeRecipientEnabled | bool | ❌ | Real-time fee sharing (only when `feeRate > 0`) |
| feeRecipientAddress | string | ❌ | Required when enabled, empty when disabled; configured in the API Portal |
| executorAddress | string | ❌ | Executor contract; required if `fromAddress` does not send the transaction |
| solMaxAccounts | string | ❌ | SOL only: cap on accounts; unlimited by default |
| feePayer | string | ❌ | SOL: who pays account creation fees (default `fromAddress`) |
| deadline | number | ❌ | Seconds. If omitted or `0`: `eth` 300, other chains 120. Max 10 minutes |
| protocols | string | ❌ | Protocol list; all supported protocols by default |
| requestMod | string | ❌ | `simple` or `rich` |
| solTxVersion | string | ❌ | SOL only: `v0` (default), `v1`, `preferV1`. Same value as in the quote |
| amountUnit | string | ❌ | `token` (default) or `wei`, see [Quote](#1-quote) |

**Response** (`data`)

| Field | Description |
|-------|-------------|
| id | Order ID (needed for `/send`) |
| market | Channel |
| contract | EVM: router to call (`to`) |
| calldata | EVM: hex data. SOL: unsigned serialized transaction, encoded as `encoding` |
| deadline | Validity in **seconds from now** (not a timestamp) |
| computeUnits | SOL compute unit limit (ignore on EVM) |
| amountUnit | Echoed as `wei` only when the request used `wei` |
| toAmount / minToAmount | Simple mode estimate and minimum |
| outAmount / minAmount | Rich mode estimate and minimum; rich mode also returns `slippage`, `priceImpact`, token prices, `routePath`, `gasFee`, `swapFee`, `swapTransaction` |
| version / encoding | SOL: `v0`/`v1`, `base58`/`base64` |
| priorityFeeLamports, loadedAccountsDataSizeLimit, heapSize | SOL v1 only |
| addressLookupTableAccount | SOL v0: lookup tables (not returned for v1) |
| instructionLists | SOL: `programId`, `accounts[]` (`pubkey`, `isSigner`, `isWritable`), `data` (base64) |

Responses carry `security-*` headers. Verify them before signing: [response-signature.md](response-signature.md).

### Building the EVM transaction

- `to` = `contract`, `data` = `calldata`
- `value` = input amount in wei when selling the native coin, otherwise `0`
- When selling an ERC-20, the owner must have approved `contract` for at least the input amount. Approve the exact amount rather than unlimited unless the user asks otherwise
- Gas, nonce and chain ID come from your RPC or [chain-query.md](chain-query.md)

---

## 3. Reverse Quote Swap (swapr)

`POST /bgw-pro/swapx/pro/swapr`

> This endpoint has **no public quota by default**; access is limited to scenarios such as solvers and payments. Request quota from bgw_devsupport@bitget.com.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| fromChain | string | ✅ | — | Chain |
| fromContract / toContract | string | ✅ | — | Tokens |
| amount | string | ✅ | — | Meaning depends on `requestMode` |
| requestMode | string | ✅ | — | `exactIn` (amount = input) or `minAmountOut` (amount = desired minimum output) |
| fromAddress / toAddress | string | ✅ | — | 1–256 characters |
| feeRate | float64 | ✅ | — | `0` or `0.0001`–`0.02` |
| slippage | string | ❌ | `"0.5"` | Percentage |
| deadline | int | ❌ | `eth` 600, others 300 | Seconds, max 10 minutes |
| executorAddress | string | ❌ | — | If the sender differs from `fromAddress` |

With `minAmountOut`, the transaction reverts if execution cannot satisfy the amount. Error `80008` means the reverse calculation did not converge.

**Response** (`data`): `id`, `amountIn`, `expectedAmountOut`, `minAmountOut`, `priceImpact`, `recommendSlippage`, `expiresAt` (Unix seconds), `market`, `txs[]`, `fee` (`totalAmountInUsd`, `platformFee.amountInUsd`, `platformFee.items[]`).

**`txs[]`**: `chainId`, `to`, `calldata`, `function`, `gasLimit`, `gasPrice`, `nonce`, `value`.

---

## 4. MEV Batch Send

`POST /bgw-pro/swapx/pro/send`

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| chain | string | ✅ | Chain name (≤64) |
| txs | object[] | ✅ | Up to 100 |
| txs[].id | string | ✅ | Order ID from `swap` / `swapr` |
| txs[].chain | string | ✅ | Chain name |
| txs[].rawTx | string | ✅ | Signed transaction (≤8192 characters) |
| txs[].from | string | ✅ | Sender |
| txs[].nonce | number | ✅ | ≥ 0 |
| txs[].provider | string | ❌ | Send provider |

**Response**: `data.result[]` with `id`, `code` (`0` = success), `txHash`, `message`. Check each item; `status: 0` does not mean every transaction was accepted.

---

## 5. Solana Fee-Exempt Cosign (signBgwSolTx)

`POST /bgw-pro/swapx/pro/signBgwSolTx`

For a **fee-exempt** Solana transaction you assembled from instructions and that needs a BGW cosignature before broadcast.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| chain | string | ✅ | `sol` |
| transaction | string | ✅ | base58 (v0) or base64 (v1), 1–8192 characters |

**Response** `data`: `transaction` (cosigned, same encoding), `version`, `encoding`.

---

## Fast Mode and Full Mode

| | Fast Mode | Full Mode |
|---|-----------|-----------|
| `market` | `bgwevmaggregator` (EVM), `bgwAggregator` (Solana) | `bgwaggregatorplus` |
| Sources | Curated RFQ + all AMM pools | All RFQ + all AMM pools |
| Strength | Fill rate and latency | Price on large orders |

Full Mode needs to be enabled by the business team and is Instruction Mode only. Do not use it as the sole quote source: quote both, simulate both, and use the route that passes simulation and offers the better price; fall back to Fast Mode otherwise.

---

## Integration Flows

### Standard (exactIn)

```
1. /quote → toAmount, market, slippage
2. User confirms
3. /swap with that market
4. Verify security-* headers
5. Build and sign (approve first if needed)
6. Broadcast via RPC or /send
```

### Reverse quote (minAmountOut)

```
1. /swapr with requestMode "minAmountOut"
2. Show amountIn; user confirms
3. Verify headers, sign txs, broadcast before expiresAt
```

### Solana transaction assembly

**Option A — serialized `calldata`**

```javascript
const bytes = data.encoding === "base64" ? Buffer.from(data.calldata, "base64") : bs58.decode(data.calldata);
const tx = VersionedTransaction.deserialize(bytes);
tx.sign([keypair]);
const txHash = await connection.sendRawTransaction(tx.serialize());
```

**Option B — `instructionLists` (v0)**

```javascript
const lookupTables = (await Promise.all(
    data.addressLookupTableAccount.map((a) => connection.getAddressLookupTable(new PublicKey(a)))
)).map((r) => r.value);

const instructions = data.instructionLists.map((ix) => new TransactionInstruction({
    programId: new PublicKey(ix.programId),
    keys: ix.accounts.map((a) => ({
        pubkey: new PublicKey(a.pubkey),
        isSigner: a.isSigner,
        isWritable: a.isWritable,
    })),
    data: Buffer.from(ix.data, "base64"),
}));

const { blockhash } = await connection.getLatestBlockhash();
const message = new TransactionMessage({
    payerKey: keypair.publicKey,
    recentBlockhash: blockhash,
    instructions,
}).compileToV0Message(lookupTables);

const tx = new VersionedTransaction(message);
tx.sign([keypair]);
```

**Solana v1**: `calldata` is base64 and must be broadcast with `encoding: "base64"`. `computeUnits`, `priorityFeeLamports` (total, not per CU), `loadedAccountsDataSizeLimit` and `heapSize` are already in `calldata`. If you assemble it yourself, set `transactionConfig` to those four values (leave heap size unset when not returned); `instructionLists` then has no ComputeBudget instructions. `@solana/web3.js` 1.99.0 can parse v1 messages but cannot serialize or sign them, so use `v0` unless your library fully supports v1.

---

## FAQ

### Q: `/swap` or `/swapr`?

`/swap` is `exactIn` only. `/swapr` also does reverse quoting but needs quota.

### Q: Cross-chain?

Not supported here; use [Order Mode](swap-order.md).

### Q: Why use `/send`?

It submits through private channels to avoid frontrunning.

### Q: How is `feeRate` expressed?

A decimal fraction: `0.01` = 1%. Allowed values: `0` or `0.0001`–`0.02`. Anything else returns `80018`.

### Q: Very large calldata?

Normal for multi-hop routes (EVM calldata can be several KB).
