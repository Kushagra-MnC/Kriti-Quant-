Attached is the strategy and code which helped us get 2nd position in the Quant Module of the Inter Hostel Tech Competition IIT Guwahati (Kriti) 2026 Jan-Feb.


# Kriti 2026 — Quant Module: Regime-Aware Long-Only Equity Strategy

**2nd position, Quant Module — Inter Hostel Tech Competition (Kriti), IIT Guwahati, Jan–Feb 2026 · Team No. 2617**

A fully systematic, rules-based, long-only strategy on Indian equities (NSE universe), built for the *Quant Beyond IRR* problem set by **LevUp (BeyondIRR Group)**. The strategy combines a sector-quadrant stock filter, a market-breadth regime switch, a genetic-algorithm portfolio optimiser with Kelly sizing, and a multi-signal exit engine.

---

## Table of Contents

1. [Problem Statement](#1-problem-statement)
2. [Repository Contents](#2-repository-contents)
3. [Strategy Overview](#3-strategy-overview)
4. [Pipeline in Detail](#4-pipeline-in-detail)
5. [Key Parameters](#5-key-parameters)
6. [How to Run](#6-how-to-run)
7. [Outputs](#7-outputs)
8. [Results (2010–2020, in-sample)](#8-results-20102020-in-sample)
9. [Implementation Notes & Known Limitations](#9-implementation-notes--known-limitations)

---

## 1. Problem Statement

Design a **systematic, deterministic, rules-based, long-only** equity strategy using daily Indian equity data. Strategies are developed on **2010–2020** data; the frozen code is then run **unchanged** on an unseen **2020–2025** dataset in the same format. Only the 2020–2025 results count toward ranking (70%), alongside an audit of signal logic and robustness (30%).

**Input data** (daily, per stock): `date, symbol, open, high, low, close, value, volume, sector, mcap, mcap bucket (Large/Mid/Small), in_nse500`, plus major index prices. IPOs appear from listing date; delisted stocks disappear. No external datasets are allowed.

**Portfolio and capital rules**

| Rule | Requirement |
|---|---|
| Portfolio type | Long-only, no leverage, no short selling |
| Initial capital | ₹50,00,000 |
| Fractional shares | Not allowed |
| Holdings | Min 1, max 100 stocks (up to 100% cash allowed) |
| Rebalance frequency | ≥ 1 day (strategy's choice) |

**Execution (mandatory):** signal on day T → trade on day T+1 at the average of that day's Open, High, Low and Close → transaction costs deducted. No same-day execution.

**Transaction costs:** STT 0.10% + GST on STT 0.018% + Brokerage 0.10% + Slippage 0.05% = **0.268% per side (≈ 0.536% round trip)**.

**Required reporting (both periods):** CAGR, annualised standard deviation of daily returns, maximum drawdown, Information Ratio vs Nifty 500, up-capture and down-capture vs Nifty 500, and rolling (daily, overlapping) 1/3/5-year average outperformance and worst underperformance vs Nifty 500.

**Scoring:** Strategy construction and signal logic (30%) + out-of-sample performance (70%, min-max normalised, equal-weighted across CAGR, volatility, drawdown, IR, up/down capture and rolling statistics). Disqualification risks include look-ahead bias, overfitting, ignored costs and code that fails to run.

The original problem statement is in [`Kriti2026_H2(1).pdf`](Kriti2026_H2(1).pdf).

---

## 2. Repository Contents

| File | Description |
|---|---|
| `FINALCODEQUANT (1).py` | Complete, single-file implementation: index builder, strategy, simulation and performance reporting |
| `Strategy_Quant_Kmg (1).pdf` | Strategy documentation: discarded approaches, final architecture, hyperparameters |
| `Performance_Report.pdf` | 2010–2020 performance report with equity curve, drawdown and rolling-outperformance charts |
| `Kriti2026_H2(1).pdf` | Official problem statement |
| `README.md` | This file |

---

## 3. Strategy Overview

```mermaid
flowchart TD
    A[Daily OHLCV + mcap + GICS sector] --> B[Build per-sector indices<br/>market-cap weighted and inverse-vol weighted]
    B --> C[Classify 11 sectors into quadrants<br/>HH / HL / LH / LL]
    A --> D[Market breadth regime<br/>NORMAL vs DEFENSIVE]
    C --> E[Quadrant-specific stock scoring]
    D --> E
    E --> F[Walk-forward EMA trend filter<br/>+ 20% sector cap]
    F --> G[Genetic-algorithm weight optimiser<br/>Kelly + MPT + HRP penalties]
    G --> H[Execution with 0.268% per-side costs]
    H --> I[Daily exit engine: needs 2+ signals]
    I -->|holdings below threshold, regime switch, new quarter| E
```

**Core ideas**

- **Top-down sector quality, bottom-up stock scoring.** Sectors are sorted into quadrants by size-weighted versus risk-weighted performance; stocks are then scored with a feature set that suits their sector's quadrant.
- **Breadth-based regime detection.** Instead of relying on index levels or cross-sector correlations (which converge in crashes), the strategy measures what fraction of the stock pool is in a long-term uptrend, with a one-standard-deviation hysteresis band to avoid whipsaws.
- **Regime-dependent behaviour.** In a `NORMAL` regime the portfolio holds up to 100 stocks across the HH, HL and LH quadrants. In a `DEFENSIVE` regime it shifts to a concentrated basket (up to 25 stocks) ranked on safety and relative-strength features.
- **Optimiser built for a non-convex objective.** A genetic algorithm searches portfolio weights against a fitness function that rewards geometric growth and penalises weak Sharpe and concentration in correlated clusters.
- **Patient exits.** A position leaves only when at least two independent exit signals fire together.

The strategy document also records the approaches that were tried and dropped, with reasons: dual-index sector classification, Z-score ranking, RAAM sector allocation, MPT, HRP and standalone Kelly sizing.

---

## 4. Pipeline in Detail

### Stage 0 — Data preparation and sector indices
The input parquet is split per stock (`fid`) and organised into GICS sector folders. For each of the 11 sectors, two indices (rebased to 100) are built:

- **Market-cap weighted index (MCW)** from implied share counts (`mcap / ((O+H+L+C)/4)`).
- **Inverse-volatility weighted index ("smart beta", SB)** using weights proportional to 1 / annualised volatility.

Stocks with fewer than 500 observations are dropped.

### Stage 1 — Sector quadrant classification
For each sector and each index, a rolling 252-day risk-adjusted score is computed on the daily OHLC-average series. A sector is *High* or *Low* on each axis relative to the cross-sector median, giving four quadrants:

| | High SB | Low SB |
|---|---|---|
| **High MCW** | HH | HL |
| **Low MCW** | LH | LL |

Only **HH, HL and LH** are eligible in the `NORMAL` regime; **LL** is excluded.

### Stage 2 — Market-breadth regime
1. Breadth = fraction of pool stocks trading above their 200-day SMA (pool = stocks in the eligible quadrants at the end of warm-up), lagged one day.
2. Compute a 30-day and a 150-day SMA of breadth, and the rolling standard deviation σ of breadth over 150 days.
3. `DEFENSIVE` if fast < slow − σ; `NORMAL` if fast > slow + σ; otherwise keep the previous regime.

A regime switch queues a rebalance.

### Stage 3 — Stock scoring (180-day feature window)
Features are min-max normalised cross-sectionally and combined with fixed weights.

| Regime / Quadrant | Features (weight) |
|---|---|
| NORMAL — HH | Inertia, i.e. regression slope × R² (0.50); relative strength vs sector median (0.30); VPT slope (0.20) |
| NORMAL — HL | Gain-to-pain ratio (0.20); max drawdown duration, inverted (0.40); downside ratio, inverted (0.40) |
| NORMAL — LH | NVI slope (0.40); Bollinger bandwidth, inverted (0.20); OBV divergence (0.40) |
| DEFENSIVE — all stocks | VPT slope (0.50); relative strength vs sector (0.30); inertia (0.20) |

### Stage 4 — Filters and shortlist
- **Walk-forward EMA band trend filter:** per stock, the (fast, slow) EMA pair is chosen from a grid using only past data (with a 1% band), and the signal is lagged one day. Stocks without a long signal are rejected.
- **Sector cap:** at most 20% of the target number of names from any single sector.
- Top-ranked stocks fill up to **100** slots (`NORMAL`) or **25** (`DEFENSIVE`).

### Stage 5 — Genetic-algorithm portfolio optimiser
- Population 100, 40 generations; elitism, crossover (rate 0.7) and Gaussian mutation (σ = 0.05).
- Inputs: 180-day return matrix.
- **Fitness:** Kelly log-growth proxy − Sharpe penalty (portfolio Sharpe below 60% of the MPT tangency Sharpe) − HRP penalty (more than 35% of weight in the largest hierarchical correlation cluster).
- **Sizing:** a fractional Kelly multiplier (0.70) sets how much capital is invested; the rest stays as a cash buffer. A post-optimisation sector-cap safety net rescales overweight sectors.

### Stage 6 — Rebalance triggers and execution
A rebalance is queued when any of these occurs:
- **Quarterly:** first trading day of a new quarter.
- **Regime switch:** `NORMAL` ↔ `DEFENSIVE`.
- **Emergency:** holdings fall below 20 stocks, with a **15-day cooldown** between emergency rebalances.

Execution is "efficient delta": only the difference between current and target holdings is traded, in the order SELL → ADD / TRIM → BUY. Whole shares only; 0.268% is charged on every side.

### Stage 7 — Exit engine (checked daily)
A holding is sold when **at least 2** of these fire together:

| Signal | Definition |
|---|---|
| `EMA_BAND` | Walk-forward EMA signal turns bearish |
| `ATR_STOP` | Price falls below entry − k × ATR(14), with sector-specific k (1.6 for Utilities up to 3.0 for Materials) |
| `OBV_DIV` | On-balance-volume divergence versus price over 120 days |
| `LIQUIDITY` | Position size is too large relative to 200-day average daily traded value |

Exhaustion-volume and Chaikin-money-flow exits exist in the code but are disabled.

---

## 5. Key Parameters

| Parameter | Value |
|---|---|
| Initial capital | ₹50,00,000 |
| Transaction cost | 0.268% per side |
| Max holdings (Normal / Defensive) | 100 / 25 |
| Emergency threshold / cooldown | < 20 holdings / 15 days |
| Breadth SMA / fast / slow / band | 200 / 30 / 150 days / ±1σ |
| Feature and optimiser lookback | 180 days |
| EMA warm-up | 252 days; band 1% |
| ATR period | 14 days |
| Sector cap | 20% |
| GA population / generations | 100 / 40 |
| Kelly multiplier | 0.70 |
| HRP cluster cap / Sharpe floor | 35% / 60% of tangency Sharpe |
| Risk-free rate (optimiser) | 6.5% p.a. |
| Random seed | 42 |

All parameters are defined in the configuration blocks at the top of the script.

---

## 6. How to Run

### Requirements
Python 3.9+ and:

```bash
pip install pandas numpy scipy pyarrow matplotlib yfinance
```

### Steps
1. Place the price parquet in the working directory and set the filename at the top of the script:

   ```python
   PARQUET_FILE = "nse_prices_complete 1.parquet"
   ```

   The index-building step expects columns `fid`, `tradedate`, `gics_sector`, `open`, `high`, `low`, `close`, `mcap` and volume (`traded_volume`/`volume`).

2. Run:

   ```bash
   python "FINALCODEQUANT (1).py"
   ```

   This executes `merged_main()`, which (a) rebuilds the `dataset/`, `mcap_index/` and `smart_beta_index/` folders, then (b) runs the simulation and reporting.

3. **To evaluate on a new period** (for example the unseen 2020–2025 file), point `PARQUET_FILE` at the new parquet and update the `periods` list passed to `_perf_run_reporting(...)` at the end of the strategy `main()` so it covers the new window.

> Internet access is needed for the Nifty 500 benchmark download (see notes below). Runtime is dominated by the walk-forward EMA grid search and the GA, so expect a long run on the full universe.

---

## 7. Outputs

| File | Content |
|---|---|
| `quadrant_v5_strategy_results.csv` | Daily equity curve |
| `quadrant_v5_trade_log.csv` | Every BUY / SELL / ADD / TRIM with date, price, quantity, sector, regime |
| `exit_log_v4.csv` | Each exit with the signals that triggered it |
| `breadth_log_v4.csv` | Daily breadth, SMAs, σ-band and regime state |
| `quadrant_v5_performance_summary.csv` | CAGR, volatility, max drawdown, IR, up/down capture per period |
| `quadrant_v5_rolling_outperformance_daily.csv` | Daily rolling 1/3/5-year excess returns |
| `quadrant_v5_rolling_outperformance_stats.csv` | Average and worst rolling outperformance |
| `quadrant_v5_nifty500_*.csv` | Benchmark series used |
| `quadrant_v4_1_results.png` | Equity curve, drawdown, breadth and regime plots |

---

## 8. Results (2010–2020, in-sample)

Source: [`Performance_Report.pdf`](Performance_Report.pdf). The strategy was developed on this window; the 2020–2025 unseen-period report is not included in this repository.

| Metric | Strategy | Nifty 500 |
|---|---|---|
| CAGR | **24.41%** | 9.35% |
| Annualised volatility | 15.30% | 17.0% |
| Maximum drawdown | −16.98% | −38.3% |
| Information Ratio | 1.0845 | — |
| Up-capture | 106.26% | — |
| Down-capture | 25.19% | — |

**Rolling excess return vs Nifty 500 (annualised, daily overlapping windows)**

| Window | Average outperformance | Worst (minimum) excess return |
|---|---|---|
| 1 year | +24.71% | −10.12% |
| 3 years | +27.14% | +8.24% |
| 5 years | +27.47% | +15.47% |

Because the optimiser is stochastic, the report states these figures are averages over multiple runs.

---

## 9. Implementation Notes & Known Limitations

Stated plainly so that results are read in the right context:

- **Execution price.** Trades are filled at the previous day's close (used as a proxy for the next open), as noted in the code and strategy document. The problem statement's rule is T+1 execution at (Open+High+Low+Close)/4. Costs of 0.268% per side are applied on every trade.
- **Benchmark source.** Nifty 500 is downloaded via `yfinance` (tickers tried in order: `^CRSLDX`, `NIFTY500.NS`, `^NIFTY500`, `^NSE500`) and is used **only for performance reporting**, never for signals. It requires internet access.
- **Missing-price handling.** Aligned price panels are forward- and back-filled. Back-filling can assign a stock's first listed price to dates before it existed; masking pre-listing dates would be a stricter treatment.
- **Smart-beta index weights.** Inverse-volatility weights are static, computed from each stock's full-sample volatility, so the SB sector index is not strictly point-in-time.
- **Breadth pool.** The stock pool for breadth is fixed from the sector classification at the end of warm-up and not refreshed afterwards.
- **Stochasticity.** The GA is seeded (`np.random.seed(42)`) but small run-to-run differences can occur across environments.
- **Documentation vs code.** Where the strategy PDF and the script differ (for example GA elite share and mutation scale, per-quadrant feature sets, and the EMA rule selection), **the script is the source of truth**; this README follows the script.
- **Reporting window.** The default reporting call in the script covers 2010–2020 only; change the `periods` list for other windows.

---

## Disclaimer

Built for an academic competition. Backtested results are not indicative of future performance and this is not investment advice.
