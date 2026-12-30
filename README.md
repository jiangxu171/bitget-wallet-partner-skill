# Bitget Wallet Partner Skill

Agent skill for partners of the Bitget Wallet Open Platform: execute trades through the ToB API, and integrate or troubleshoot it.

## What It Does

- ✅ **Trade execution** — quote, create, verify, sign, submit and track same-chain and cross-chain swaps, with user confirmation and pre-sign checks
- ✅ **Quick diagnosis** — root cause from error codes, symptoms and parameters
- ✅ **Actionable solutions** — code examples and parameter guidance

## API Coverage

| Module | Doc | Core Capabilities |
|--------|-----|-------------------|
| Authentication | [authentication.md](docs/authentication.md) | HMAC-SHA256 signing (Node/Python/Go/Java), official SDKs |
| Order Mode | [swap-order.md](docs/swap-order.md) | Same-chain/cross-chain swaps, gasless (EIP-7702), MEV protection, order tracking, reconciled fees |
| Instruction Mode | [swap-instruction.md](docs/swap-instruction.md) | Calldata / Solana instructions, reverse quote, batch send |
| Response Verification | [response-signature.md](docs/response-signature.md) | RSA verification of trade responses |
| Chains | [chains.md](docs/chains.md) | Support matrix, limits, zero slippage, bridge addresses |
| Error Codes | [error-codes.md](docs/error-codes.md) | 80000–80030 with actions |
| Chain Query | [chain-query.md](docs/chain-query.md) | Balance, gas price, broadcast, transaction detail |
| RWA | [rwa.md](docs/rwa.md) | RWA swaps, dividend claim |
| Market Data | [market-data.md](docs/market-data.md) | K-line, transaction stats, batch queries, WebSocket |
| Token | [token.md](docs/token.md) | Token info, rankings, liquidity, security audit |

## Getting Started

1. **Install** — ask your agent: `Install https://github.com/bitget-wallet-ai-lab/bitget-wallet-partner-skill`
2. **Get credentials** — apply at https://portal-web3.bitget.com
3. **Set environment variables** on the machine where the agent runs:

   | Variable | Purpose |
      |----------|---------|
   | `TOB_API_KEY`, `TOB_API_SECRET` | API authentication |
   | `EVM_PRIVATE_KEY`, `<CHAIN>_RPC_URL` | Signing and checks on EVM chains |
   | `SOL_PRIVATE_KEY` | Signing on Solana |

4. **Trade** — e.g. `Use bitget-wallet-partner Order Mode to swap 2 USDC for native ETH on Base mainnet.`

> ⚠️ Trades move real funds. Use a dedicated wallet with a limited balance, never paste keys into the chat, and review each confirmation.

## Supported Chains

- **Swaps**: EVM chains, Solana, Tron, Bitcoin and more, with different same-chain / cross-chain support per chain
- **Gasless**: Ethereum, BNB Chain, Base, Arbitrum, Polygon, Solana, Morph, HyperEVM, Robinhood, Arc, Tron (cross-chain)

Full tables and minimums: [chains.md](docs/chains.md).

## Official Docs

- [Documentation home](https://web3.bitget.com/en/docs)
- [Authentication](https://web3.bitget.com/en/docs/authentication)
- [Order Mode API](https://web3.bitget.com/en/docs/trading/order-mode)
- [Instruction Mode API](https://web3.bitget.com/en/docs/trading/instruction-mode)
- [Market & Price API](https://web3.bitget.com/en/docs/market/market-price)
- [Token API](https://web3.bitget.com/en/docs/market/token)

## License

MIT
