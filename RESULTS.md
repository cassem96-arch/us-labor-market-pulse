# RESULTS: U.S. Labor Market Pulse (Payrolls, Unemployment & Wages)

*Independent portfolio project built on public data (FRED), Jan 2024 – Dec 2026.*

All numbers below were computed by `python src/pipeline.py` from the raw FRED snapshot in `data/raw/`. Analysis window: **2024-01-01 to 2026-10-01** (34 months).

## Data cleaning log

- Frequency: **monthly** (warm-up from `2023-01-01`)
- Rows loaded (incl. warm-up): **47**
- Holiday / all-missing rows dropped: **0**
- Partial rows after common end date dropped: **1**
- Single-series gap values forward-filled: **3**
- Missing values remaining after cleaning: **0**
- Observations in 2024-2026 analysis window: **34**

## Period summary (2024-01-01 to 2026-10-01)

| Series | Start (Pre-2024) | Latest | 2024-2026 Change | Min (Date) | Max (Date) | Unusual Moves | Latest Trend |
|---|---|---|---|---|---|---|---|
| Unemployment Rate (U-3) (`UNRATE`) | 3.80% | 4.10% | +0.30 pp | 3.70% (2024-01-01) | 4.50% (2025-11-01) | 1 | Downtrend |
| Broad Unemployment (U-6) (`U6RATE`) | 7.20% | 7.90% | +0.70 pp | 7.20% (2024-01-01) | 8.70% (2025-11-01) | 3 | Downtrend |
| Labor Force Participation Rate (`CIVPART`) | 62.50% | 61.90% | -0.60 pp | 61.40% (2026-07-01) | 62.70% (2024-03-01) | 5 | Uptrend |
| Total Nonfarm Payrolls (`PAYEMS`) | 156,857.0 | 159,215.0 | +1.50% | 157,032.0 (2024-01-01) | 159,215.0 (2026-10-01) | 7 | Uptrend |
| Average Hourly Earnings (`CES0500000003`) | $34.29 | $38.02 | +10.88% | $34.47 (2024-01-01) | $38.02 (2026-10-01) | 23 | Uptrend |
| JOLTS Job Openings (`JTSJOL`) | 8,520.0 | 7,739.0 | -9.17% | 6,550.0 (2025-12-01) | 8,440.0 (2024-02-01) | 2 | Uptrend |

## Calendar-year breakdown (2024, 2025, 2026 YTD)

| Series | Year | Observations | Start | End | Year Change | Unusual Moves | Up Flags | Down Flags |
|---|---|---|---|---|---|---|---|---|
| Unemployment Rate (U-3) | 2024 | 12 | 3.80% | 4.10% | +0.30 pp | 0 | 0 | 0 |
| Unemployment Rate (U-3) | 2025 | 12 | 4.10% | 4.40% | +0.30 pp | 1 | 1 | 0 |
| Unemployment Rate (U-3) | 2026 | 10 | 4.40% | 4.10% | -0.30 pp | 0 | 0 | 0 |
| Broad Unemployment (U-6) | 2024 | 12 | 7.20% | 7.60% | +0.40 pp | 1 | 1 | 0 |
| Broad Unemployment (U-6) | 2025 | 12 | 7.60% | 8.40% | +0.80 pp | 2 | 2 | 0 |
| Broad Unemployment (U-6) | 2026 | 10 | 8.40% | 7.90% | -0.50 pp | 0 | 0 | 0 |
| Labor Force Participation Rate | 2024 | 12 | 62.50% | 62.50% | +0.00 pp | 1 | 0 | 1 |
| Labor Force Participation Rate | 2025 | 12 | 62.50% | 62.40% | -0.10 pp | 1 | 0 | 1 |
| Labor Force Participation Rate | 2026 | 10 | 62.40% | 61.90% | -0.50 pp | 3 | 1 | 2 |
| Total Nonfarm Payrolls | 2024 | 12 | 156,857.0 | 158,316.0 | +0.93% | 6 | 6 | 0 |
| Total Nonfarm Payrolls | 2025 | 12 | 158,316.0 | 158,432.0 | +0.07% | 1 | 0 | 1 |
| Total Nonfarm Payrolls | 2026 | 10 | 158,432.0 | 159,215.0 | +0.49% | 0 | 0 | 0 |
| Average Hourly Earnings | 2024 | 12 | $34.29 | $35.69 | +4.08% | 10 | 10 | 0 |
| Average Hourly Earnings | 2025 | 12 | $35.69 | $37.02 | +3.73% | 7 | 7 | 0 |
| Average Hourly Earnings | 2026 | 10 | $37.02 | $38.02 | +2.70% | 6 | 6 | 0 |
| JOLTS Job Openings | 2024 | 12 | 8,520.0 | 7,295.0 | -14.38% | 1 | 0 | 1 |
| JOLTS Job Openings | 2025 | 12 | 7,295.0 | 6,550.0 | -10.21% | 0 | 0 | 0 |
| JOLTS Job Openings | 2026 | 10 | 6,550.0 | 7,739.0 | +18.15% | 1 | 1 | 0 |

## Regime analysis (Unemployment Rate terciles)

Tercile cut points computed from `UNRATE` over the analysis window: Low <= **4.1**, Medium, High > **4.3**.

| Series | Regime | Observations | Avg Level | Avg Change | Avg |Change| | Unusual Moves | Share Flagged |
|---|---|---|---|---|---|---|---|
| Unemployment Rate (U-3) | Low | 14 | 4.01% | -0.03 pp | +0.09 pp | 0 | 0.0% |
| Unemployment Rate (U-3) | Medium | 15 | 4.25% | +0.03 pp | +0.07 pp | 1 | 6.7% |
| Unemployment Rate (U-3) | High | 5 | 4.42% | +0.04 pp | +0.08 pp | 0 | 0.0% |
| Broad Unemployment (U-6) | Low | 14 | 7.55% | -0.01 pp | +0.08 pp | 0 | 0.0% |
| Broad Unemployment (U-6) | Medium | 15 | 7.91% | +0.05 pp | +0.17 pp | 2 | 13.3% |
| Broad Unemployment (U-6) | High | 5 | 8.24% | +0.02 pp | +0.22 pp | 1 | 20.0% |
| Labor Force Participation Rate | Low | 14 | 62.36% | +0.01 pp | +0.09 pp | 2 | 14.3% |
| Labor Force Participation Rate | Medium | 15 | 62.21% | -0.05 pp | +0.12 pp | 3 | 20.0% |
| Labor Force Participation Rate | High | 5 | 62.38% | +0.00 pp | +0.08 pp | 0 | 0.0% |
| Total Nonfarm Payrolls | Low | 14 | 158,046.6 | +0.07% | +0.08% | 5 | 35.7% |
| Total Nonfarm Payrolls | Medium | 15 | 158,475.5 | +0.04% | +0.05% | 1 | 6.7% |
| Total Nonfarm Payrolls | High | 5 | 158,454.6 | -0.02% | +0.05% | 1 | 20.0% |
| Average Hourly Earnings | Low | 14 | $35.74 | +0.32% | +0.32% | 11 | 78.6% |
| Average Hourly Earnings | Medium | 15 | $36.55 | +0.30% | +0.30% | 9 | 60.0% |
| Average Hourly Earnings | High | 5 | $36.97 | +0.28% | +0.28% | 3 | 60.0% |
| JOLTS Job Openings | Low | 14 | 7,590.5 | -1.06% | +3.52% | 1 | 7.1% |
| JOLTS Job Openings | Medium | 15 | 7,271.9 | +1.20% | +3.38% | 1 | 6.7% |
| JOLTS Job Openings | High | 5 | 6,931.4 | -1.92% | +3.37% | 0 | 0.0% |
