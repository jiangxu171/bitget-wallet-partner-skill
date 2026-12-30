# RWA Trading

Swaps between any on-chain token and tokenized real-world assets (US equities and others).

> Due to limited underlying liquidity, RWA trading is currently **available to enterprise users only**.

## How to Trade

RWA swaps use the same APIs as any swap: [Order Mode](swap-order.md) or [Instruction Mode](swap-instruction.md). Set `fromContract` / `toContract` to the RWA token contract on the target chain. The aggregator picks the liquidity source; no extra parameters are needed, and multi-hop routes are built for you.

| Provider | Assets | Common chains (per quote) | Notes |
|----------|--------|---------------------------|-------|
| Reality | Tokenized US equities, ETFs (rTokens) | Arbitrum, Morph | Short quote validity; may be unavailable while US markets are closed |
| Ondo Finance | Tokenized USD, equities, metals, treasuries | ETH, Base, Solana, BNB | Same as above |
| XStocks | Tokenized equities, metals | Solana, ETH, TON, Ink, BSC, Mantle | Some tokens rebase (dividends change balances); watch pool depth |

Tips:

- Refresh the quote about every 5 seconds before signing
- Take supported chains and route type from `/quote` or `getSwapPrice`; do not hard-code them
- Watch `priceImpact`, slippage and minimum order size on thin routes
- `80023` market closed, `80024` amount limit

## Dividend Claim (Reality)

`POST /bgw-pro/swapx/pro/rwa/claim`

Returns unsigned claim transaction data. You sign and broadcast it.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| address | string | ✅ | User EVM address |
| chain | string | ✅ | Claim-enabled chain, e.g. `arbitrum` |

```json
{
  "status": 0,
  "error_code": 0,
  "data": {
    "claims": [
      {
        "sourceAsset": "0xSourceAsset...",
        "payoutAsset": "0xPayoutAsset...",
        "unclaimed": "12.345678901234567",
        "contract": "0xDistributor...",
        "calldata": "0x...",
        "value": "0"
      }
    ]
  },
  "msg": "success"
}
```

`claims` is `[]` when nothing is claimable. `contract` is the transaction `to`. Unsupported chains return `80013`, generation failures `80025`.

## RWA Market Data

`/bgw-pro/market/v3/rwa/` + `stockInfo`, `checkContractIsRwa`, `stockList`, `transactionList`, `kline`. See the [official docs](https://web3.bitget.com/en/docs/market/rwa).
