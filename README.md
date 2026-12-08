# Momentum Tracker

A public, timestamped, out-of-sample record of a monthly momentum strategy, compared with a 60/40 portfolio.

At the end of every month, the strategy's position for the next month is published in this repository **before the month starts**. The commit history shows when each signal was published, so the record can't be fitted to the results after the fact.

> **Status:** M0 — rules locked, repository set up. The first live signal covers January 2027.

## Why this exists

A backtest shows how a strategy would have done in the past, but it can always be tuned after the fact. A signal published before the period it covers can't be. This repository builds that out-of-sample record one month at a time.

## Strategy

Version 1.0 is Gary Antonacci's Global Equities Momentum (GEM). The full, locked rules are in [STRATEGY.md](STRATEGY.md). In short, after the last trading day of each month:

1. If SPY's 12-month total return beats T-bills (BIL), hold whichever of SPY or VEU has the higher 12-month return.
2. Otherwise, hold AGG (US aggregate bonds).

The position is 100% in one ETF for the whole next month.

**Benchmark:** 60% SPY / 40% AGG, rebalanced monthly.

## How the record stays honest

- The rules were locked before the backtest was run. Any change gets a new version in [STRATEGY.md](STRATEGY.md), and results under older versions stay as they were.
- Published signals are never edited. A correction is added as a new entry with an explanation.
- Backtest and live results are always reported separately.

## Roadmap

- [x] **M0:** rules locked, public repository (December 2026)
- [ ] **M1:** backtest engine and metrics (December 2026)
- [ ] **M2:** first public signal, for January 2027
- [ ] **M3:** monthly signals published automatically with GitHub Actions (January 2027)
- [ ] **M4:** public results page (February 2027)

## Disclaimer

This is an educational paper-trading experiment, not investment advice. This repository does not trade real money. Simulated and past performance does not guarantee future results.

## Author

Andrija Dimić, Faculty of Organizational Sciences, University of Belgrade

## License

[MIT](LICENSE)
