# Strategy rules: v1.0

**Strategy:** Global Equities Momentum (GEM), as described by Gary Antonacci in *Dual Momentum Investing* (2014).  
**Locked:** December 2026. The commit that adds this file is the official timestamp.

## Instruments

| Role | ETF | Tracks |
| --- | --- | --- |
| US equities | SPY | S&P 500 |
| International equities | VEU | FTSE All-World ex US |
| Bonds | AGG | US aggregate bond market |
| Cash hurdle | BIL | 1–3 month US Treasury bills |

## Monthly decision

The decision is made after the US market closes on the last trading day of each month.

1. **Absolute momentum:** compare SPY's 12-month total return with BIL's 12-month total return.
2. **Relative momentum:** if SPY's return is strictly higher, hold whichever of SPY and VEU has the higher 12-month total return. A tie goes to SPY.
3. **Defense:** otherwise, hold AGG.

The **12-month total return** is the adjusted close on the last trading day of the month, divided by the adjusted close on the last trading day of the same month one year earlier, minus 1. Adjusted closes include reinvested dividends.

## Execution and costs

- **Position:** 100% in the selected ETF for the whole next month.
- **Execution price:** close of the first trading day of the next month.
- **Costs:** 0.10% of the traded value on every buy and every sale, so a switch between ETFs costs 0.20% in total.
- **Currency and taxes:** all returns are in USD; taxes and exchange rates are not modelled.

## Benchmark

60% SPY / 40% AGG, rebalanced to target weights every month at the same execution price and with the same costs.

## History before an ETF existed

The backtest uses the closest substitute and documents it in the code: EFA before VEU existed, and the 3-month T-bill rate before BIL existed.

## Publishing rules

1. Each signal is published before the market opens on the first trading day of the month it covers.
2. If price data is missing or incomplete, no signal is published until it is complete.
3. Published signals and results are never edited. A correction is added as a new entry with an explanation.
4. Rules change only through a new version in the changelog below. Results under earlier versions stay in the record unchanged.

## Changelog

| Version | Date | Change |
| --- | --- | --- |
| 1.0 | December 2026 | Initial rules: GEM with SPY, VEU, AGG and BIL |
