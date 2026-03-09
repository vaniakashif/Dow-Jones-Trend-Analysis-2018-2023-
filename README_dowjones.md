# Dow Jones Trend Analysis (2018-2023)

Analyzes 5 years of Dow Jones daily price data covering major market events including the COVID crash, the fastest recovery in history, and the 2022 rate hike bear market.

---

## The Dataset

- Source: Yahoo Finance
- Period: May 2018 — April 2023
- Records: 1,258 trading days
- Columns: Date, Open, High, Low, Close, Adjusted Close, Volume

---

## What This Project Covers

```
Step 1 → Price trend visualisation
Step 2 → Moving averages (20, 50, 200 day)
Step 3 → Daily returns and best/worst days
Step 4 → Rolling volatility analysis
Step 5 → Bull and bear market identification
```

---

## Key Results

```
Start Price    : 24,099  (May 2018)
End Price      : 34,098  (April 2023)
Total Return   : +41.5%  over 5 years

Best Day       : March 24, 2020  → +11.37%  (Fed stimulus announced)
Worst Day      : March 16, 2020  → -12.93%  (COVID lockdowns announced)

Bull Market    : 763 days (60.7% of the time)
Bear Market    : 495 days (39.3% of the time)

Avg Volatility : 1.11% per day
Max Volatility : 5.76% per day (COVID crash)
```

---

## Key Findings

**1. Best and worst days cluster together**
```
The best and worst single days in 5 years happened in the same week.
Panic selling on March 16 was followed by the biggest single day 
gain on March 24 when the Fed announced a $2 trillion stimulus package.
Investors who sold during the panic missed the recovery entirely.
```

**2. The 200-day moving average predicted market regimes**
```
Every time price crossed below the 200-day MA → bear market followed
Every time price crossed above the 200-day MA → bull market followed
This single indicator correctly identified all major trend changes.
```

**3. Volatility is not constant**
```
Normal volatility  → 1.11% per day
COVID volatility   → 5.76% per day (5x normal)
Markets are calm most of the time then suddenly explosive during crises.
Models that assume constant volatility completely fail during crashes.
```

**4. Markets are bullish more often than bearish**
```
Bull days  → 60.7%  avg return +0.090% per day
Bear days  → 39.3%  avg return -0.045% per day
Markets drift upward over time despite periodic crashes.
```

---

## Moving Averages Explained

| MA | Window | What it shows |
|---|---|---|
| 20-day | 1 month | Short term momentum |
| 50-day | 2.5 months | Medium term trend |
| 200-day | 1 year | Long term bull/bear regime |

```
Price > 20MA > 50MA > 200MA → strong uptrend
Price < 20MA < 50MA < 200MA → strong downtrend
```

---

## Major Events Visible in the Data

```
Late 2018        → US-China trade war → market dip
March 2020       → COVID crash → -38% in 4 weeks
April 2020       → Fed stimulus → fastest recovery in history
2021             → Bull market peak → Dow hits 36,000
2022             → Fed rate hikes → bear market
Early 2023       → Recovery begins
```

---

## What I Learned

- How moving averages smooth noisy price data to reveal trends
- Why the 200-day MA is the most watched indicator by professional traders
- How volatility spikes during crises and why constant volatility models fail
- Why the best and worst market days cluster together during crashes
- How to classify bull and bear markets programmatically

---

## Tech Stack

```
Language   : Python 3
Libraries  : pandas, numpy, matplotlib, seaborn
Data       : Yahoo Finance dataset (Kaggle)
```

---

> Built as a self-directed learning project in quantitative finance and financial data analysis.
> Completed with AI assistance (Claude by Anthropic) as a guided learning exercise.
