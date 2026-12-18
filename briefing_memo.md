# Market Briefing Memo: U.S. Labor Market Pulse (Payrolls, Unemployment & Wages)

**As of 2026-10-01**  |  Prepared by Elliot Cassem

*Independent portfolio project built on public data (FRED), Jan 2024 – Dec 2026.*

## Bottom line

As of **2026-10-01**, **Unemployment Rate (U-3) (`UNRATE`)** stood at **4.10%**, a move of **+0.30 pp** since the end of 2023. Its moving-average trend currently reads **Downtrend**, with **1** unusual-move alerts flagged across the 34-month window.

## Current dashboard snapshot

- **Unemployment Rate (U-3) (`UNRATE`)**: latest **4.10%** (+0.30 pp since end-2023), range 3.70% to 4.50%, currently in **Downtrend** (MA3: 4.13%, MA6: 4.17%).
- **Broad Unemployment (U-6) (`U6RATE`)**: latest **7.90%** (+0.70 pp since end-2023), range 7.20% to 8.70%, currently in **Downtrend** (MA3: 7.73%, MA6: 7.85%).
- **Labor Force Participation Rate (`CIVPART`)**: latest **61.90%** (-0.60 pp since end-2023), range 61.40% to 62.70%, currently in **Uptrend** (MA3: 61.77%, MA6: 61.67%).
- **Total Nonfarm Payrolls (`PAYEMS`)**: latest **159,215.0** (+1.50% since end-2023), range 157,032.0 to 159,215.0, currently in **Uptrend** (MA3: 159,118.0, MA6: 158,998.2).
- **Average Hourly Earnings (`CES0500000003`)**: latest **$38.02** (+10.88% since end-2023), range $34.47 to $38.02, currently in **Uptrend** (MA3: $37.89, MA6: $37.73).
- **JOLTS Job Openings (`JTSJOL`)**: latest **7,739.0** (-9.17% since end-2023), range 6,550.0 to 8,440.0, currently in **Uptrend** (MA3: 7,484.7, MA6: 7,418.0).

## Extremes and risk alerts

- **Unemployment Rate (U-3) period low**: 3.70% on **2024-01-01**.
- **Unemployment Rate (U-3) period high**: 4.50% on **2025-11-01**.
- **Regime thresholds (Unemployment Rate)**: Low <= **4.1**, High > **4.3**.

## What to watch

- Whether headline unemployment (U-3) and broad underemployment (U-6) remain contained near recent moving averages.
- Whether JOLTS job openings and wage growth signal a cooling or re-tightening labor market.

*Data: Federal Reserve Bank of St. Louis (FRED) series UNRATE, U6RATE, CIVPART, PAYEMS, CES0500000003, JTSJOL. Every figure is computed directly by `src/pipeline.py`; see `RESULTS.md`. Portfolio demonstration only; not investment advice.*
