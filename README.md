# Dynamic-leverage wstETH/WETH looping on Morpho Blue

A backtest on [fractal-defi](https://github.com/Logarithm-Labs/fractal-defi) 1.4.0 of a looping strategy on the Morpho Blue wstETH/WETH market with LLTV 94.5% (`0xd0e50cdac92fe2172043f5e0c36532c6369d24947e40968f34a5e8819ca9ec5d`), whose leverage follows the spread between the Lido staking APR and the WETH borrow rate. It is compared with WETH supply, holding wstETH, static leverage and the optimiser of Baude, Danos and El Khalloufi ([arXiv:2601.14005](https://arxiv.org/abs/2601.14005)).

The write-up is in [`paper/main.pdf`](paper/main.pdf); notebook's result tables and figures in `data/results_*.csv`.

## In short

- After gas and sale cost, the spread rule (`L_max` = 5) earned **3.1–3.5% a year** on the test period, against 2.6% for holding wstETH and 1.7–2.0% for supplying WETH.
- Without costs, the optimiser of Baude et al. is at or near the top (4.3–4.8%). With costs it drops to 0.5–1.4% (20 bp rule) or to between −1.3% and 0.7% (re-optimised every day). On market 1 it traded on 191 days and sold about 2,700 ETH of wstETH from 10 ETH of capital, so the sale cost and gas ate almost all of its gain.
- The rule **does not beat a static ×5 loop**: the gap is within ±0.2 points and its sign depends on the market. In the calibration period the spread was positive almost all the time, so the calibration simply picked "stay levered" (both thresholds ended up on the edge of the grid). I read this as a near-null result.
- No run was liquidated. In this backtest the risk that mattered most was the price at which wstETH can be sold on the exit day: a discount `d` costs roughly `L · d` of equity.

This is a backtest on one price path, not investment advice.

## The strategy

A loop posts wstETH as collateral, borrows WETH, turns it into more wstETH and posts that too. A flash loan packs all rounds into one transaction. With staking APR `y`, borrow rate `r` and leverage `L` (collateral over equity) it earns roughly `y + (L − 1)(y − r)`.

In this project the signal is the 14-day median of the Lido APR minus the rate at target of the interest-rate model (the Morpho API reports APY, hence the logarithm):

```math
s_t = \mathrm{median}_{14\,\mathrm{d}}(\mathrm{Lido\ APR}) - \ln(1 + \mathrm{rateAtTarget}_t)
```

The target leverage is 1 below `s0`, `L_max` above `s1` and linear in between:

```math
L^*(s) = 1 + (L_{\max} - 1)\,\min\left(1,\ \max\left(0,\ \frac{s - s_0}{s_1 - s_0}\right)\right)
```

- the position is moved to `L*` only when `|L − L*| > 0.5`, so small drifts of the leverage do not trigger a trade;
- an increase of debt may use at most 90% of the free liquidity of the market;
- every change of the position is one flash-loan transaction that pays gas.

Only `s0` and `s1` are calibrated. The 14-day window and the 0.5 band are fixed.

## Setup

| | |
|---|---|
| Markets | **market 1**: `0xd0e50cdac92fe2172043f5e0c36532c6369d24947e40968f34a5e8819ca9ec5d`, LLTV 94.5% (main)<br>**market 2**: `0xb8fc70e82bc5bb53e773626fcc6a23f7eefa036918d7ef216ecfb1950a94a85e`, LLTV 96.5% <br>Both use AdaptiveCurveIRM and an oracle that prices wstETH at its exchange rate |
| Data | daily bars at 00:00 UTC, 26 March 2024 – 30 November 2026 (980 bars per market) |
| Splits | **A**: calibrate 26 Mar – 31 Dec 2024, test 1 Jan 2025 – 30 Nov 2026<br>**B**: calibrate 1 Jan – 31 Mar 2025 (the sample period of Baude et al.), test 1 Apr 2025 – 30 Nov 2026 |
| Capital | 10 ETH |
| Costs | gas: 560,000 units per transaction × daily average gas price (Etherscan)<br>wstETH → WETH: sold at the exchange rate minus 2 bp (a rough estimate of DEX fee and slippage)<br>WETH → wstETH: stake and wrap at the exchange rate, free; Morpho flash loans are free |
| Own impact | the position's debt raises utilization and moves the borrow rate along the AdaptiveCurveIRM |
| Calibration | grid `s0` ∈ {−0.5, −0.25, 0, 0.25, 0.5}%, `s1` ∈ {0.25, 0.5, 1, 2, 4}%, `s1` > `s0`; best CAGR after costs on the calibration period |
| Baselines | WETH supply on the same market; hold wstETH; static loops ×3 and ×5 (never rebalanced); the Baude et al. optimiser on one market, re-optimised every day or only when the expected yield improves by more than 20 bp |

## Results

CAGR on the test period, %. M1, M2: markets; A, B: splits.

| Strategy | M1 A | M1 B | M2 A | M2 B | | M1 A | M1 B | M2 A | M2 B |
|---|---:|---:|---:|---:|---|---:|---:|---:|---:|
| | **with costs** | | | | | **no gas, no sale cost** | | | |
| Dynamic, `L_max` 5 | 3.38 | 3.09 | 3.46 | 3.42 | | 3.59 | 3.28 | 3.77 | 3.70 |
| Dynamic, `L_max` 7 | 2.67 | 2.24 | 2.87 | 3.85 | | 2.97 | 2.53 | 3.06 | 4.28 |
| Baude, 20 bp rule | 0.53 | 0.78 | 1.24 | 1.44 | | 4.79 | 4.53 | 4.40 | 4.28 |
| Baude, every day | −1.32 | −0.62 | 0.29 | 0.70 | | 4.81 | 4.54 | 4.39 | 4.27 |
| Static ×5 | 3.31 | 3.01 | 3.66 | 3.60 | | 3.43 | 3.08 | 3.77 | 3.68 |
| Static ×3 | 3.32 | 3.17 | 3.14 | 3.10 | | 3.41 | 3.22 | 3.23 | 3.15 |
| Hold wstETH | 2.59 | 2.56 | 2.59 | 2.56 | | 2.66 | 2.59 | 2.66 | 2.59 |
| WETH supply | 1.74 | 1.78 | 2.00 | 1.99 | | 1.80 | 1.80 | 2.06 | 2.01 |

More leverage did not help: with `L_max` = 7 the rule is worse than with 5 in three of four cases.

![NAV over capital, split A](figures/nav_split_A.png)

### Check against Baude et al.

Their rule in their setting (Q1 2025, every day, no fee, no gas), run on each market alone:

| APY, % | Market 1 alone | Market 2 alone | Baude et al., Table 2 (two markets) |
|---|---:|---:|---:|
| Leveraged, USD 10k | 7.00 | 5.24 | 5.8 |
| Leveraged, USD 10m | 3.26 | 3.44 | 3.7 |
| Staking (hold wstETH) | 3.10 | 3.10 | 3.1 |

Staking matches. With USD 10k a single market should not beat their two-market optimiser, yet market 1 gives 7.00% against 5.8%, so the model here looks about 1.2 points optimistic for small positions. Their numbers are not reproduced and no replication is claimed. Possible causes, not tested: daily data, and the daily snapshot of the borrow rate instead of its one-day moving average.

## Limitations

- One price path of 20–23 months.
- The sale cost is a constant 2 bp and does not grow with size. Gas per transaction comes from a small number of real loop transactions.
- A depeg enters only at the exit, not during the run.
- In the own-impact model only the position's debt moves utilization; rateAtTarget and other users do not react.
- The calibrated thresholds sit on the edge of the grid.

## Repository layout

```
├── wsteth_dynamic_leverage.ipynb   data, model, baselines, metrics, experiments (with outputs)
├── requirements.txt
├── data/
│   ├── panel_daily.csv              cached daily panel, market 1 (Morpho + Lido)
│   ├── panel_daily_market2.csv      cached daily panel, market 2
│   ├── etherscan_avg_gas_price.csv  Etherscan "Average Gas Price" chart, CSV export
│   └── results_*.csv                result tables written by the notebook (section 5.6)
├── figures/                         figures saved by the notebook, plus the two README figures
└── paper/                           whitepaper: main.tex, main.pdf, figures/
```

## How to run

The notebook needs Python 3.10–3.13. With `REFRESH = False` (the default) it reads the cached panels in `data/` and needs no API key.

Locally:

```bash
git clone https://github.com/larmork/wsteth-dynamic-leverage.git
cd wsteth-dynamic-leverage
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt jupyterlab
jupyter lab wsteth_dynamic_leverage.ipynb
```

In Google Colab, open the notebook and run this first, so that the relative `data/` path points to the cached files:

```python
!git clone https://github.com/larmork/wsteth-dynamic-leverage.git
%cd wsteth-dynamic-leverage
```

To rebuild the panels from the sources, set `REFRESH = True`. The Morpho API needs no key; the Lido subgraph is queried through The Graph and needs an API key in the environment variable `THEGRAPH_API_KEY` (or a Colab secret with the same name). Do not put the key in the notebook. The gas CSV is a manual export from [etherscan.io/chart/gasprice](https://etherscan.io/chart/gasprice).

## Data sources

| Data | Source |
|---|---|
| Market state: borrow and supply APY, utilization, rateAtTarget, supplied and borrowed WETH | Morpho API via fractal-defi `MorphoMarketLoader` |
| Staking APR (net of the protocol fee) and the wstETH exchange rate | Lido subgraph, `totalRewards` ([docs](https://docs.lido.fi/integrations/subgraph)) |
| Gas price | Etherscan, Average Gas Price chart |
| ETH price in USD (only for the check against Baude et al.) | Morpho API |

## References

1. B. Baude, V. Danos, H. El Khalloufi, "Leveraged positions on decentralized lending platforms,"
   [arXiv:2601.14005](https://arxiv.org/abs/2601.14005), 2026.
2. Logarithm Labs, [fractal-defi](https://github.com/Logarithm-Labs/fractal-defi), version 1.4.0.
3. Lido, [wstETH](https://docs.lido.fi/contracts/wsteth) and [Lido Lend](https://docs.lido.fi/lend).
4. Morpho, [Interest Rate Model](https://docs.morpho.org/learn/concepts/irm) and
   [free flash loans](https://docs.morpho.org/morpho/tutorials/free-flash-loans).

## LLM use

LLM assistants were used for code development and drafting this text (README.md).
