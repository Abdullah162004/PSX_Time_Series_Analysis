# PSX Stock Market — Time Series Analysis

A complete time series analysis of Pakistan Stock Exchange (PSX) intraday stock data using Python, Pandas, and Matplotlib.

---

## Overview

This project analyzes intraday price snapshots for 493 PSX-listed symbols across three trading sessions in December 2025. The analysis focuses on KEL (K-Electric Limited) as the primary stock due to its high liquidity and KSE100 membership, while also providing a market-wide overview across all symbols.

---

## Dataset

| Property | Value |
|---|---|
| File | `PSX_stocks.csv` |
| Source | PSX Market Watch |
| Period | December 21–24, 2025 |
| Rows | 19,494 |
| Symbols | 493 |
| Snapshots | 43 intraday timestamps |

**Key columns:**

- `symbol` — stock ticker
- `sector` — sector code
- `current_price` — price at snapshot time
- `open_price`, `high`, `low` — session OHLC values
- `volume` — cumulative volume
- `change_percent` — percentage change from previous close
- `scraped_at` — timestamp of the snapshot

---

## Project Structure

```
PSX-Time-Series-Analysis/
├── PSX_stocks.csv
├── PSX_Time_Series_Analysis.ipynb
├── README.md
└── output_plots/
    ├── kel_raw_series.png
    ├── kel_rolling_avg.png
    ├── kel_daily_summary.png
    ├── kel_anomalies.png
    ├── psx_market_overview.png
    └── psx_top_movers.png
```

---

## Analysis Sections

### 1. Raw Time Series
Plots KEL's current price alongside its intraday low-high range and cumulative volume across all 43 snapshots. Day boundaries are marked with vertical lines.

### 2. Rolling Averages
Computes and plots two rolling averages over the price series:
- **7-snapshot window** — captures short-term price momentum
- **30-snapshot window** — smooths out noise to reveal the medium-term trend

### 3. Highest and Lowest Values
Groups data by trading date and computes average, maximum, and minimum prices per session. Displayed as a grouped bar chart for quick comparison across Dec 21, 23, and 24.

### 4. Anomaly Detection
Uses the **Z-score method** (threshold = 1.5 standard deviations) to detect unusual price and volume behavior. Anomalies are annotated directly on the chart with their PKR values.

### 5. Market-Wide Overview
Aggregates all 493 symbols per snapshot to show:
- Average market price
- Total market volume
- Average change percentage (with green/red fill for direction)

### 6. Top Movers
Identifies the top 10 gainers and top 10 losers by `change_percent` from the most recent snapshot.

### 7. Insight Report
A 200-word written analysis summarizing the story the data tells — embedded as a markdown cell in the notebook.

---

## How to Run

### Option 1 — Google Colab (Recommended)

1. Open [Google Colab](https://colab.research.google.com)
2. Upload `PSX_Time_Series_Analysis.ipynb`
3. Upload `PSX_stocks.csv` using the file panel on the left
4. Click **Runtime > Run all**

### Option 2 — Local Jupyter

```bash
pip install pandas numpy matplotlib jupyter
jupyter notebook PSX_Time_Series_Analysis.ipynb
```

Place `PSX_stocks.csv` in the same directory as the notebook before running.

---

## Requirements

```
pandas
numpy
matplotlib
```

No additional libraries are needed. All plots are saved as `.png` files in the working directory.

---

## Key Findings

- KEL gained approximately **4.3%** on December 21, driven by strong opening momentum
- December 23 opened with a price spike to **PKR 6.12** (flagged as anomaly) followed by a sell-off — a classic profit-booking pattern
- December 24 showed **price stabilization** near PKR 6.00 as rolling averages converged
- Market-wide data confirms the same pattern: bullish Dec 21, volatile Dec 23 open, gradual equilibrium Dec 24
- The Z-score detector flagged the Dec 23 opening snapshot as both a **price and volume anomaly**

---

## Author

Time Series Analysis — PSX Market Data  
Dataset period: December 2025
