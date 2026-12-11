# cbBTC/USDC on Base, 4 December 2026, 22:40–23:30 UTC

Derived tables behind §8 of the paper ("A test: cbBTC/USDC on Base, 4 December 2026"). `section8.py` reproduces every figure of that section from them, with pandas and numpy only:

```
python section8.py
```

Market: Morpho Blue on Base, cbBTC collateral, USDC loan, LLTV 0.86, liquidation cursor 0.3, so LIF = 1.043841 and σ\* = 4.20%. Market id `0x9103c3b4e834476c9a62ea009ba2c884ee42e94e6e314a26f04d312434191836`.

| File | Rows | What it holds |
|---|---|---|
| `liquidations.csv` | 4,337 | Every `Liquidate` event of the market in the window: time, block, log index, tx, a pseudonymous position id, debt repaid (USDC), collateral seized (cbBTC), and the seizure price the contract used, `repaid × LIF / seized`. |
| `sigma_by_tx.csv` | 465 | The transactions above $10k that sold all the collateral they seized inside the transaction, through pools whose legs we can price. USDC obtained, WETH left over (valued at Chainlink ETH/USD), route, and the realised slippage `sigma_hat = 1 − value / (sold × seizure price)`. |
| `btc_usd_feed.csv` | 207 | Every update of Chainlink BTC/USD on Base (`0x64c911996d3c6ac71f9b455b1e8e7266bcbd848f`), the feed the market reads, 21:00–24:00. The price at time t is the last update at or before t. |
| `pool_minutes.csv` | 120 | The main cbBTC/USDC pool (Uniswap v3 0.05%, `0xfbb6eed8e7aa03b138556eedaf5d271a5e1e43ef`) minute by minute, 22:00–24:00: last swap price, the oracle at the end of the minute, the gap at the last swap and at the worst swap. The full series for 2–6 December, and cbETH, is in `morpho-liquidation-records`, `data/oracle-vs-pool/`. |
| `depth_2026-12-10.json` | 6 | Depth within σ\* quoted end to end into the loan asset on 10 December 2026 (Uniswap QuoterV2, multi-hop), path by path. Measured six days after the event, so it describes the venue's shape, not the night's depth. |

## How the tables were built

- Liquidations: `Liquidate` events of Morpho Blue on Base, read from an archive node.
- Routes and slippage: the receipts of the 523 liquidating transactions above $10k, decoded leg by leg (Uniswap v3 and Slipstream swaps, Uniswap v2 and Aerodrome v2 swaps, Uniswap v4 PoolManager transfers, WETH withdrawals). A transaction is kept in `sigma_by_tx.csv` when it sold between 99% and 101% of what it seized and every leg is priced; 465 of the 523 qualify, repaying $24.1M.
- Slippage is measured against the price the contract itself seized at, not against an oracle reading matched by timestamp. The seizure price and the feed agree to the second for nearly every liquidation.
- Positions are numbered in order of first liquidation (`p0001`, …); addresses are left out, as in `morpho-liquidation-records`.

## Cross-checks

- Debt repaid in this market over 2–6 December, $325.6M, gives $339.9M seized at LIF; Dimanoshe's independent replay (Underkeel), published in `morpho-liquidation-records`, finds $339.7M.
- Dimanoshe's rerun of the same 465 transactions gives a median σ of 3.96% against 3.93% here, with the same single transaction past σ\*.

Licensed CC BY 4.0, like the rest of the repository.
