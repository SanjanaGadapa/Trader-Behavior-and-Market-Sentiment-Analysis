# Trader Behavior & Market Sentiment Analysis

## Overview

This project investigates the relationship between Bitcoin market sentiment and on-chain trader behavior using real trading data from the Hyperliquid perpetual futures platform, cross-referenced with the Bitcoin Fear & Greed Index. The goal was to move beyond surface-level metrics and ask a more meaningful question: does how the market *feels* on a given day actually change how profitably traders perform?

The analysis spans over 194,000 trades across 32 unique traders, covering data from 2023 through early 2025. The final output is a multi-page Power BI dashboard backed by cleaned, aggregated CSVs exported directly from the notebook.

---

## Datasets

**Hyperliquid Historical Trade Data** — raw trade-level records from the Hyperliquid DEX, including fields for account address, trade direction (Open Long, Close Long, Open Short, Close Short, Sell, Buy, etc.), execution price, size in USD and tokens, closed PnL, fees, and timestamps in both Unix milliseconds and IST.

**Bitcoin Fear & Greed Index** — daily sentiment scores from 0–100 classified into five buckets: Extreme Fear, Fear, Neutral, Greed, and Extreme Greed. The dataset was verified for completeness with zero missing days across the covered range.

---

## Technical Stack

- **Python** (Pandas, NumPy, Matplotlib, Seaborn) in Jupyter Notebook
- **Power BI Desktop** for the final interactive dashboard
- Data exported to CSV for Power BI ingestion: `merged_daily.csv`, `trader_summary.csv`, `direction_counts.csv`, `fear_greed_clean.csv`

---

## Analytical Approach

### 1. Exploratory Data Analysis — Trade Data

The notebook begins with a thorough audit of the raw trade data: shape, dtypes, null checks, duplicate detection, and timestamp validation (reconciling the IST-formatted column with the raw Unix millisecond column). Edge cases were explicitly investigated rather than silently handled — for instance, negative fees (rebates from maker orders), zero-size trades in specific directions, and the distinction between unique orders and individual trade records.

Key EDA findings documented with takeaways:
- Trade direction is heavily long-biased; Open Long and Close Long dominate volume
- Trade sizes follow a power-law distribution — the majority of trades are under $10K but a small number exceed $1M
- Trader activity is highly uneven — a handful of accounts drive a disproportionate share of total trade count
- Profitability follows a "winner-takes-most" pattern, consistent with crypto market dynamics

### 2. Exploratory Data Analysis — Fear & Greed Index

The sentiment dataset was explored separately before any merge: date range verification, gap analysis (no missing days confirmed), classification distribution (roughly 60% Greed days vs 40% Fear days in the trading period), and a time-series plot of sentiment across market cycles. The 2018–2022 median sentiment was compared against 2023–2025 to contextualize the trading window.

### 3. Daily Aggregation and Sentiment Merge

Trade-level records were aggregated to a per-trader per-day grain, computing: daily PnL (sum of closed PnL), trade count, average trade size in USD, daily win rate (percentage of closing trades with positive PnL), and intraday long/short ratio. This trader-day table was then joined to the Fear & Greed Index on date. Match rate was verified to confirm near-complete sentiment coverage across the trading period.

### 4. Trader Segmentation

Four segmentation analyses were conducted, each framed with an explicit question, hypothesis, and rationale before any code was written:

**Frequent vs Infrequent Traders** — traders were split by median daily trade count. Frequent traders were compared against infrequent traders on daily PnL and win rate, both overall and broken down by sentiment classification.

**Consistent vs Inconsistent Traders** — traders were split by PnL standard deviation. The counter-intuitive finding here drove one of the project's primary insights.

**Long-Biased vs Short-Biased Traders** — each trader's long/short ratio was computed from their Open Long and Open Short counts. Traders with no short positions (5 accounts) were classified as long-only and treated as long-biased; their infinite ratios were replaced with NaN to avoid computational errors while retaining them in analysis.

**Cross-Segment × Sentiment Analysis** — each segment was further broken down by sentiment classification (Extreme Fear through Extreme Greed) to test whether sentiment moderated within-segment performance differences.

---

## Key Findings

**Win rate does not predict profitability.** The correlation between a trader's win rate and total PnL was 0.008 — effectively zero. High win rates were not associated with high profits. This indicates that profit magnitude per trade matters far more than trade frequency or raw win percentage.

**Traders earned significantly higher profits during Greed periods.** Median daily PnL during Greed periods was 265, compared to 123 during Fear periods — a 2.15× difference. Importantly, median trade count was similar across sentiment conditions (Greed: 28, Fear: 31), meaning traders did not simply trade more during Greed. Sentiment affected profitability independently of activity level.

**Inconsistent traders substantially outperformed consistent traders.** Traders with high PnL variability had a median total PnL of ~409,000, versus ~70,000 for consistent traders — a 5.8× difference. Inconsistent traders also had lower win rates (78% vs 90%), confirming that their profits came from large directional wins rather than frequent small ones.

---

## Strategy Recommendations

**Defensive positioning during Fear periods.** Since market sentiment depresses profitability even when trading activity remains constant, traders should reduce position size and risk exposure during classified Fear and Extreme Fear periods rather than attempting to trade through negative sentiment at normal scale.

**Concentrating size during Greed periods for high-variability traders.** For traders in the inconsistent/high-variability segment, the data supports concentrating larger positions during Greed periods when large directional moves are more probable. Attempting to raise win rate by taking smaller, safer trades would directly undermine the mechanism driving their outperformance.

---

## Dashboard

The Power BI dashboard covers three pages:

**Trader Behavior & Market Sentiment** — overall KPIs (total trades, total PnL, median win rate, trader count), trade direction distribution, Fear vs Greed day split, and total daily PnL over time.

**Sentiment Analysis** — median daily PnL, median trade count, and mean win rate broken down by all five sentiment classifications; Fear & Greed Index time series.

**Trader Segments** — total PnL ranking by trader account, win rate vs profitability scatter, consistent vs inconsistent PnL comparison, and frequent vs infrequent PnL comparison.

---

## Author

Sanjana Gadapa
