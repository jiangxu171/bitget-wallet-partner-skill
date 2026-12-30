# Supported Chains

`chainID` is the identifier used in request parameters (`fromChain`, `toChain`, `chain`). **Chain ID** is the on-chain numeric ID.

These tables are a snapshot. For live Order Mode capability, markets, minimums and limits, call [`/bgw-pro/swapx/order/chains`](swap-order.md#6-get-supported-chains).

---

## Chain & API Support Matrix

| Network | chainID | Chain ID | [Instruction Mode](swap-instruction.md) | [Order Mode](swap-order.md) | [Market & Price](market-data.md) |
| :-- | :-- | :-- | :--: | :--: | :--: |
| Ethereum | eth | 1 | ✅ | ✅ | ✅ |
| Tron | trx | 6 | ❌ | Cross-chain only | ✅ |
| Optimism | optimism | 10 | ❌ | Cross-chain only | ✅ |
| Cronos | crol2 | 25 | ❌ | Cross-chain only | ✅ |
| BSC | bnb | 56 | ✅ | ✅ | ✅ |
| Fuse | fuse | 122 | ❌ | ❌ | ✅ |
| Polygon(Matic) | matic | 137 | ✅ | ✅ | ✅ |
| Manta | manta | 169 | ❌ | Cross-chain only | ✅ |
| opBNB | opbnb | 204 | ❌ | ❌ | ✅ |
| Fantom | ftm | 250 | ❌ | ❌ | ✅ |
| zkSync Era | zksv2 | 324 | ❌ | Cross-chain only | ✅ |
| Merlin | merlin | 4200 | ❌ | ❌ | ✅ |
| Base | base | 8453 | ✅ | ✅ | ✅ |
| Arbitrum | arbitrum | 42161 | ✅ | ✅ | ✅ |
| Celo | celo | 42220 | ❌ | Cross-chain only | ✅ |
| ZKFair | zkfair | 42766 | ❌ | ❌ | ✅ |
| Blast | blast | 81457 | ❌ | ❌ | ✅ |
| Bitcoin | btc | — | ❌ | Cross-chain only | ❌ |
| Solana | sol | 100278 | ✅ | ✅ | ✅ |
| Aptos | apt | 100279 | ❌ | ❌ | ✅ |
| TON | ton | 100280 | ❌ | ❌ | ✅ |
| Morph | morph | 2818 | ✅ | ✅ | ✅ |
| Degen | degen | 666666666 | ❌ | ❌ | ✅ |
| Core | coredao | 1116 | ❌ | ❌ | ✅ |
| Linea | linea | 59144 | ❌ | Cross-chain only | ✅ |
| Kaia | klay | 8217 | ❌ | ❌ | ✅ |
| Avalanche-C | avax_c | 43114 | ✅ | ✅ | ✅ |
| Sui | suinet | 100281 | ❌ | ❌ | ✅ |
| Hyperliquid | hyperliquid | 60011 | ✅ | ✅ | ✅ |
| FSC | fsc | 201022 | ❌ | ❌ | ✅ |
| Berachain | berachain | 80094 | ❌ | Cross-chain only | ✅ |
| Sonic | sonic_evm | 146 | ❌ | Cross-chain only | ✅ |
| Sei EVM | seiv2 | 1329 | ❌ | ❌ | ✅ |
| HyperEVM | hyper_evm | 999 | ✅ | ✅ | ✅ |
| Robinhood | robinhood | 4663 | ✅ | ✅ | ✅ |
| Ink | ink | 57073 | ✅ | ✅ | ✅ |
| Arc | arc | 5042 | ✅ | ✅ | ✅ |
| MegaETH | mega_eth | 4326 | ❌ | Cross-chain only | ❌ |
| Monad | monad | 143 | ❌ | Cross-chain only | ❌ |
| Plasma | plasma_mainnet | 9745 | ❌ | Cross-chain only | ❌ |
| BOB | bob | 60808 | ❌ | Cross-chain only | ❌ |
| Boba | boba | 288 | ❌ | Cross-chain only | ❌ |
| Katana | katana | 747474 | ❌ | Cross-chain only | ❌ |
| Mantle | mnt | 5000 | ❌ | Cross-chain only | ❌ |
| Mode | mode | 34443 | ❌ | Cross-chain only | ❌ |
| Plume | plumev2 | 98866 | ❌ | Cross-chain only | ❌ |
| Scroll | scroll | 534352 | ❌ | Cross-chain only | ❌ |
| Soneium | soneium | 1868 | ❌ | Cross-chain only | ❌ |
| Stable | stable | 988 | ❌ | Cross-chain only | ❌ |
| Unichain | unichain | 130 | ❌ | Cross-chain only | ❌ |
| World Chain | world_chain | 480 | ❌ | Cross-chain only | ❌ |
| X Layer | x_layer | 196 | ❌ | Cross-chain only | ❌ |
| Gnosis | xdai | 100 | ❌ | Cross-chain only | ❌ |

- **Instruction Mode**: same-chain swap only.
- **Order Mode**: ✅ means both same-chain and cross-chain.
- **Market & Price**: HTTP market endpoints (K-lines, trades, token snapshots).

---

## Trading Capabilities

| Network        | chainID        | Same-chain Swap | Cross-chain | noGas Min. Order (USD) |
|----------------|----------------|-----------------|-------------|------------------------|
| Ethereum       | eth            | ✅              | ✅          | 5                      |
| BSC            | bnb            | ✅              | ✅          | 2                      |
| Polygon(Matic) | matic          | ✅              | ✅          | 5                      |
| Base           | base           | ✅              | ✅          | 5                      |
| Arbitrum       | arbitrum       | ✅              | ✅          | 5                      |
| Solana         | sol            | ✅              | ✅          | 1                      |
| Morph          | morph          | ✅              | ✅          | 1                      |
| Avalanche-C    | avax_c         | ✅              | ✅          | ❌                     |
| HyperCore      | hyperliquid    | ✅              | ✅          | ❌                     |
| HyperEvm       | hyper_evm      | ✅              | ✅          | 2                      |
| Robinhood      | robinhood      | ✅              | ✅          | 1                      |
| Ink            | ink            | ✅              | ✅          | ❌                     |
| Arc            | arc            | ✅              | ✅          | 1                      |
| Tron           | trx            | ❌              | ✅          | 15                     |
| Optimism       | optimism       | ❌              | ✅          | ❌                     |
| Cronos         | crol2          | ❌              | ✅          | ❌                     |
| Manta          | manta          | ❌              | ✅          | ❌                     |
| zkSync Era     | zksv2          | ❌              | ✅          | ❌                     |
| Celo           | celo           | ❌              | ✅          | ❌                     |
| Bitcoin        | btc            | ❌              | ✅          | ❌                     |
| Linea          | linea          | ❌              | ✅          | ❌                     |
| Berachain      | berachain      | ❌              | ✅          | ❌                     |
| Sonic          | sonic_evm      | ❌              | ✅          | ❌                     |
| MegaETH        | mega_eth       | ❌              | ✅          | ❌                     |
| Monad          | monad          | ❌              | ✅          | ❌                     |
| Plasma         | plasma_mainnet | ❌              | ✅          | ❌                     |
| BOB            | bob            | ❌              | ✅          | ❌                     |
| Boba           | boba           | ❌              | ✅          | ❌                     |
| Katana         | katana         | ❌              | ✅          | ❌                     |
| Mantle         | mnt            | ❌              | ✅          | ❌                     |
| Mode           | mode           | ❌              | ✅          | ❌                     |
| Plume          | plumev2        | ❌              | ✅          | ❌                     |
| Scroll         | scroll         | ❌              | ✅          | ❌                     |
| Soneium        | soneium        | ❌              | ✅          | ❌                     |
| Stable         | stable         | ❌              | ✅          | ❌                     |
| Unichain       | unichain       | ❌              | ✅          | ❌                     |
| World Chain    | world_chain    | ❌              | ✅          | ❌                     |
| X Layer        | x_layer        | ❌              | ✅          | ❌                     |
| Gnosis         | xdai           | ❌              | ✅          | ❌                     |

The last column is the minimum order value (USD) for `no_gas` (paying gas with the input token); ❌ means not supported. The `features` field of the quote is authoritative.

---

## Cross-chain Limits

| From Chain     | liqBridge Limit | CCTP (Fast Mode) Limit | CCTP (Standard Mode) Limit | relaylink Limit | Across Limit | DeBridge Limit | LiFi Limit |
|----------------|-----------------|------------------------|----------------------------|-----------------|--------------|----------------|------------|
| Ethereum       | 1U–200,000U     | 1U–500,000U            | 10,000U–100,000U           | ≤10,000U        | 3U–10,000U   | 50U–3,000,000U | ❌         |
| BSC            | 1U–200,000U     | ❌                     | ❌                         | ❌              | 3U–10,000U   | 50U–3,000,000U | 3U–10,000U |
| Polygon(Matic) | 1U–50,000U      | 1U–500,000U            | 10,000U–100,000U           | ≤10,000U        | ❌           | ❌             | 1U–10,000U |
| Base           | 1U–200,000U     | 1U–500,000U            | 10,000U–100,000U           | ❌              | 3U–10,000U   | 50U–3,000,000U | 5U–10,000U |
| Arbitrum       | 1U–200,000U     | 1U–500,000U            | 10,000U–100,000U           | ✅              | 3U–10,000U   | ✅             | 3U–10,000U |
| Solana         | 10U–200,000U    | 3U–500,000U            | 10,000U–100,000U           | ❌              | ❌           | 50U–3,000,000U | ❌         |
| Morph          | 1U–50,000U      | 1U–500,000U            | 10,000U–100,000U           | ≤10,000U        | ❌           | ❌             | 3U–10,000U |
| Avalanche-C    | ❌              | ❌                     | ❌                         | ≤10,000U        | ❌           | 50U–3,000,000U | ❌         |
| HyperCore      | 1U–50,000U      | 1U–500,000U            | 10,000U–100,000U           | ≤10,000U        | ❌           | ❌             | ❌         |
| HyperEvm       | 1U–10,000U      | ❌                     | ❌                         | ≤10,000U        | ❌           | ✅             | 1U–10,000U |
| Robinhood      | 1U–50,000U      | ❌                     | ❌                         | 3U–10,000U      | ❌           | ✅             | ❌         |
| Ink            | ❌              | ❌                     | ❌                         | ≤10,000U        | ❌           | ❌             | ❌         |
| Arc            | 1U–50,000U      | 1U–50,000U             | 10,000U–100,000U           | ≤10,000U        | ❌           | ❌             | ❌         |
| Tron           | 10U–200,000U    | ❌                     | ❌                         | ❌              | ❌           | ❌             | ❌         |
| Optimism       | ❌              | ❌                     | ❌                         | ≤10,000U        | ❌           | ✅             | ❌         |
| Cronos         | ❌              | ❌                     | ❌                         | ≤10,000U        | ❌           | ❌             | ❌         |
| Manta          | ❌              | ❌                     | ❌                         | ≤10,000U        | ❌           | ❌             | ❌         |
| zkSync Era     | ❌              | ❌                     | ❌                         | ≤10,000U        | ❌           | ❌             | ❌         |
| Celo           | ❌              | ❌                     | ❌                         | ≤10,000U        | ❌           | ❌             | ❌         |
| Bitcoin        | ❌              | ❌                     | ❌                         | ≤10,000U        | ❌           | ❌             | 1U–10,000U |
| Linea          | ❌              | ❌                     | ❌                         | ≤10,000U        | ❌           | ✅             | ❌         |
| Berachain      | ❌              | ❌                     | ❌                         | ≤10,000U        | ❌           | ✅             | ❌         |
| Sonic          | ❌              | ❌                     | ❌                         | ≤10,000U        | ❌           | ✅             | ❌         |
| MegaETH        | ❌              | ❌                     | ❌                         | ≤10,000U        | ❌           | ✅             | ❌         |
| Monad          | ❌              | ❌                     | ❌                         | ≤10,000U        | ❌           | 50U–3,000,000U | ❌         |
| Plasma         | ❌              | ❌                     | ❌                         | ✅              | ❌           | ❌             | 3U–10,000U |
| BOB            | ❌              | ❌                     | ❌                         | ≤10,000U        | ❌           | ❌             | ❌         |
| Boba           | ❌              | ❌                     | ❌                         | ≤10,000U        | ❌           | ❌             | ❌         |
| Katana         | ❌              | ❌                     | ❌                         | ≤10,000U        | ❌           | ❌             | ❌         |
| Mantle         | ❌              | ❌                     | ❌                         | ≤10,000U        | ❌           | ❌             | ❌         |
| Mode           | ❌              | ❌                     | ❌                         | ≤10,000U        | ❌           | ❌             | ❌         |
| Plume          | ❌              | ❌                     | ❌                         | ≤10,000U        | ❌           | ❌             | ❌         |
| Scroll         | ❌              | ❌                     | ❌                         | ≤10,000U        | ❌           | ❌             | ❌         |
| Soneium        | ❌              | ❌                     | ❌                         | ≤10,000U        | ❌           | ❌             | ❌         |
| Stable         | ❌              | ❌                     | ❌                         | ≤10,000U        | ❌           | ❌             | ❌         |
| Unichain       | ❌              | ❌                     | ❌                         | ≤10,000U        | ❌           | ❌             | ❌         |
| World Chain    | ❌              | ❌                     | ❌                         | ≤10,000U        | ❌           | ❌             | ❌         |
| X Layer        | ❌              | ❌                     | ❌                         | ≤10,000U        | ❌           | ❌             | ❌         |
| Gnosis         | ❌              | ❌                     | ❌                         | ≤10,000U        | ❌           | ❌             | ❌         |

---

## Native Token Address

For fields such as `fromContract` and `toContract`:

| Chain | Request | Response |
|-------|---------|----------|
| Default | `""` | `""` |
| Arc | `""` or `0x3600000000000000000000000000000000000000` | Always `0x3600000000000000000000000000000000000000` (never `""`) |

---

## Zero Slippage (Cross-chain)

Transfers between tokens marked ✅ have zero slippage. BGB ↔ BGB is also zero slippage, but BGB ↔ stablecoin (⚠️) is not. Only available with `market: "bkbridgev3.liqbridge"`.

| Chain | USDT | USDC | BGB |
|-------|:----:|:----:|:---:|
| eth | ✅ | ✅ | ⚠️ |
| bnb | ✅ | ✅ | — |
| base | — | ✅ | — |
| sol | ✅ | ✅ | — |
| trx | ✅ | — | — |
| arbitrum | — | ✅ | — |
| matic | — | ✅ | — |
| morph | ✅ | ✅ | ⚠️ |
| hyper_evm | — | ✅ | — |

---

## Bridge Addresses

On-chain addresses of Bitget Wallet's self-built fund bridge.

### Ethereum (eth)

- `0x78ace9b2ee9a31737fad748015266a59f32dc79a`
- `0x08ec0883dec73e786ccf01461e4e543e23a731a7`

### BSC (bnb)

- `0xf62e87e0fd80a21c93a936fd42dd52d459f39269`
- `0xe179d95c057e8df82f7508750d45f52552957b39`

### Solana (sol)

- `5jahCqsAv9MSDeoE8sAhY2HP1dakWTW2zcpxe63nYsUq`
- `8Upjji1EmxJQi52FfTrs88zkdixWKZjHekUb4pHLW6x1`

### Base (base)

- `0x6e276e0e6a62ac0c07a4c4fe13b9660617c0e08e`
- `0x31cca7bbe2446fd2bdbd7aac3d7187d4c77379ab`

### Arbitrum (arbitrum)

- `0xa707a1e4d1CbBCE4941aAD3830CA622E1cC4486d`
- `0xa17f93b26c23a1accc50a08e56dee154b9709b43`

### Tron (trx)

- `TM8uyBjRKzFtQdMC7tQLvKeeWieaFvXDyc`
- `TZG47zhb8kcriWQ2rE719yHs1KqgzwMrvF`

### Morph (morph)

- `0x2eb16afcf1ed38676dc5fad124d40c2d3ab1a89d`
- `0x0c2ebc9ff9383a7cbb81d7fdc24881430c9933b6`

### Polygon(Matic) (matic)

- `0x2da2c1c167d58796979a6f71f02edada1780208b`
- `0x23e3d8fc6cba2c31071c2a849849615531907102`

### HyperEVM (hyper_evm)

- `0x9a0bde4f8f014d7be4d31d5283ed927ee1e6c909`
- `0x52b2f54b9e4ed315e56a9dae1cd4643bf04b6d51`

### Robinhood (robinhood)

- `0x8d541f1a680f9231bb5cb6784595cd9d3285b182`
- `0x44c1dec52c499b9a37f12ef9eb67e7612c191fe6`

### Arc (arc)

- `0xde76a089263627cc6ac658953474dc87ba96447c`
- `0x2b6920d5683e53f188c82301c3ea3a3a399a8c21`

### Hyperliquid (hyperliquid)

- `0x52b2f54b9e4ed315e56a9dae1cd4643bf04b6d51`
