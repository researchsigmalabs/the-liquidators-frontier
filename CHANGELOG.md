# Changelog

## Version 2 (draft), December 2026

The first test of the frontier on data, and two corrections that came out of the review in issue #1 and on the Morpho forum.

**Corrections**

- *What the cap asserts* (§7). Version 1 said that "nothing reverts" past σ\*. The protocol checks nothing there, but a liquidation paid for out of its own sale (a flash loan, or the callback inside `liquidate`) must repay before the transaction ends, so past σ\* it reverts. Recorded slippage is therefore cut at σ\* by construction, and its maximum is not evidence for the frontier. Point made by Dimanoshe (Underkeel).
- *What σ measures* (remark in §3). σ is the gap over the whole path to the loan asset, with each intermediate asset counted at what it fetches in the loan asset, not at its own oracle; a path's capacity is that of its tightest step. Valuing WETH at its oracle made a closed route look open on 4 December.

- *The oracle's clock* (§8). The first draft read Chainlink BTC/USD at its rounds' timestamps. On Base the feed is a Chainlink SVR feed: a round the market can read at once only if it is bought at auction, otherwise about 31 s later. Reading the oracle as the market read it moves the start of the second pause to 23:08:05, when the round timestamped 23:07:34 became readable; the figure stays at $9.3M (it is $4.1M counted from 23:08:00). Pool-vs-oracle gaps in §8 now use the readable round, which changes several by a few tenths of a percent; the cbBTC/WETH route's worst minute close is 2.7% under the oracle, not 0.96% as the draft said. Found by Dimanoshe (Underkeel), who reran the test with the oracle read at every block.

**Added**

- §8, *A test: cbBTC/USDC on Base, 4 December 2026.*
  - Slippage measured against the contract's own seizure price, `r × LIF / s`, by route (Table 3) and by band (Table 4). Two in three transactions sat within 50 bp under σ\*; one in 465 exceeded it.
  - No sign of trades sized against the frontier: σ does not rise with size.
  - The test that does not depend on reverted transactions: in two pauses (22:48–22:51 and 23:08:05–23:12), $3.65M and $9.3M of debt liquidatable throughout were left untouched while the pool sat beyond σ\*, and cleared once it came back.
  - End-to-end depth, a first reading of the recovery time Δ (about four minutes on one venue), and a conjecture: while debt is queued, the pool's discount to the oracle is pinned near σ\*.
- §9, *Clearing without a sale* (warehousing). A liquidator can re-post the seized collateral and borrow against it in the same transaction. It needs e = 1 − ℓ′·LIF ≥ β of equity per unit repaid, so β is also the least capital a holder must bring. The market's liquidity cannot block it, σ\* applies to the mid rather than to the impact, and the clearing race becomes a holding race; the cascade condition gains a warehousing capacity W. Worked example: PT-reUSD, 25 August 2026 (srAgustll's case, 96% warehoused, W = $34.7M). Counter-example: cbBTC/USDC, 3–5 December 2026 (Dimanoshe, Underkeel: at most 8.3%, gone within the hour).
- *What the cap asserts* now reads the cap as "trades within σ\* at size, or someone with β of equity will hold it".
- Authors on the title page: Amaury Denny (Université Paris Dauphine – PSL) and Vincent Danos (ENS Ulm).
- Abstract paragraph, updated *What this does not settle* (warehousing capacity added), acknowledgements.
- `data/2026-12-04-cbbtc-usdc-base/`: the derived tables and `section8.py`, which reproduces every figure of §8, and `oracle_clock.py`, which finds when the market could read each oracle round.
- §8, *What the cut at σ\* does not show*: how much of the cut is mechanical. In Dimanoshe's replay (Underkeel), of the 483 transactions above $10k that sold at least 99.9% of the seized cbBTC in the same transaction, 445 repaid from the sale itself (369 through Morpho's callback, 76 through a Morpho flash loan) and would have reverted past σ\*; 38, $1.14M in all, paid with their own USDC, for which crossing σ\* would have been a loss rather than a revert.
- The oracle's clock in §8: 13 of 207 rounds were bought at auction that night, all between 22:41 and 23:20, and liquidations in the blocks that released them repaid $21.3M of $46.7M. None was bought during the second pause.

**Next**

- The case of collateral with no primary exit, which neither episode covers.

## Version 1, 10 September 2026

Published 12 October 2026. Tagged `v1`.
