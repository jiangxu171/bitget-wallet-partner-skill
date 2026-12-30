# Error Codes

Instruction Mode, Order Mode and the other trading endpoints share one `error_code` set.

## Handling Order

1. Check the HTTP status is `200`. Otherwise report the error immediately (the body may be plain text).
2. Check `status` in the body. `0` → parse `data`. `1` → failed.
3. Match `error_code` below. Treat unknown codes as `80000`.

## HTTP Status Codes

| Code | Description |
|------|-------------|
| 200 | Success |
| 400 | Bad request |
| 403 | Forbidden (not whitelisted or signature error), see [authentication.md](authentication.md#faq) |
| 429 | Rate limited |

## Error Code List

| Code | Description | Recommended Action |
|------|-------------|--------------------|
| 80000 | Internal error | Retry, then contact support with `trace` |
| 80001 | Insufficient token balance | Check balance, reduce amount |
| 80002 | Amount below minimum | Increase amount ([limits](chains.md#cross-chain-limits)) |
| 80003 | Amount above maximum | Decrease amount |
| 80004 | Order expired | Quote and create the order again |
| 80005 | Insufficient liquidity | Smaller amount or another route |
| 80006 | Illegal request (format, missing field, out of range) | Check parameters |
| 80007 | Partner not found or invalid | Check your API Key / partner configuration |
| 80008 | Reverse quote did not converge (`swapr` `minAmountOut`) | Lower `amount` or raise `slippage` |
| 80009 | Failed to get token info | Check the contract address and chain |
| 80010 | Failed to get token or gas price | Retry later |
| 80011 | Failed to generate calldata (PayFi Swap only) | Retry, then contact support |
| 80012 | Quote failed (no route) | Another pair or amount |
| 80013 | Unsupported chain | Check [chains.md](chains.md) |
| 80014 | Order not found (in `checkOrdersFee`, one bad ID fails the whole request) | Verify `orderId` |
| 80015 | Order already submitted (Order Mode) | Do not resubmit; query the order |
| 80016 | Insufficient native coin for gas | Fund gas, or use `no_gas` |
| 80017 | NoGas not available for this transaction | Submit without `feature` |
| 80018 | Invalid fee rate | Use `0` or `0.0001`–`0.02` |
| 80019 | Market not allowed for this partner | Use another market or contact your representative |
| 80020 | Quote value deviation too large (output far below input) | Do not trade; check token and liquidity |
| 80021 | NoGas minimum not met | Increase amount ([minimums](chains.md#trading-capabilities)) |
| 80022 | Risk check failed | Do not retry; contact support |
| 80023 | RWA market closed | Retry in market hours |
| 80024 | RWA amount limit exceeded | Adjust amount |
| 80025 | RWA claim unavailable | Retry later |
| 80026 | Multi-sign address not supported | Use a single-signature address |
| 80027 | Solana re-sign not allowed | Create a new order |
| 80028 | Fee recipient parameters error | Provide `feeRecipientEnabled` and `feeRecipientAddress` consistently |
| 80029 | Fee recipient address not whitelisted | Configure it in the API Portal |
| 80030 | Fee recipient address format error | Check the address for the chain |

## Error Response Example

```json
{
  "status": 1,
  "error_code": 80000,
  "data": null,
  "msg": "system err",
  "title": "",
  "timestamp": 1769580545990,
  "trace": "Root=1-6979a801-6ba8a7696bc0d4256c5b603c"
}
```
