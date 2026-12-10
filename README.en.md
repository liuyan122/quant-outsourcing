# Quantitative Research & Data Engineering · Outsourcing Services

[English](README.en.md) | [中文](README.md)

Quantitative technology outsourcing for individual investors, small funds, and research teams: **data pipelines, backtesting engineering, market-wide screening, and monitoring automation**. We build engineering tools and research assets — not investment advice.

> This repository showcases our capabilities. Engagement process, delivery boundaries, and disclaimers are in [docs/](docs/). Detailed pricing: [Pricing Guide](docs/pricing.en.md).

## Services

| Service | Scope | Indicative Pricing (USD) |
|---|---|---|
| Data pipelines | Market/fundamental data ingestion, cleaning, storage, incremental updates with cross-validation | $420 – $2,800 / project |
| Backtesting engineering | Idea → reproducible backtest: vectorized computation, performance reports, parameter sensitivity | $280 – $1,100 / project |
| Market-wide screening | Technical formulas rewritten as vectorized equivalents; full-market wide-table computed in seconds | $280 – $1,400 / project |
| Monitoring & automation | Signal alerts, scheduled jobs, anomaly notifications via GitHub Actions / cloud workers | $140 – $700 / project |
| Research subscription | Daily data digests, factor tracking, custom information monitoring | $28 – $56 / month |

*Final quotes are scoped per project and documented in a signed Statement of Work.*

## Verified Track Record

The following case studies come from our own research projects. Data and results can be reproduced live during engagement:

- **TSMOM vs. cross-sectional momentum in Chinese commodity futures**: time-series momentum beat cross-sectional momentum, with net Sharpe of **0.91** (3-month lookback) and **0.98** (12-month), net of cost assumptions. Known limitation — continuous contracts without roll adjustment — is disclosed in the report. See [portfolio/case-tsmom.en.md](portfolio/case-tsmom.en.md).
- **Dual Thrust full-universe retest**: a full-universe scan located positive expectancy in a narrow coal-led segment only — evidence against treating the strategy as universally valid. See [portfolio/case-dual-thrust.en.md](portfolio/case-dual-thrust.en.md).
- **Vectorized full-market screening**: A-share daily data as wide tables, technical formulas rewritten as pandas vectorized equivalents, shipped only after randomized parity checks and zero-difference diffs across the entire market — two orders of magnitude faster than per-symbol loops.

## Engagement Process

1. Scoping call → sign the [Statement of Work](docs/statement-of-work.en.md) (deliverables, boundaries, payment milestones)
2. 30% deposit → development
3. Full delivery + [Disclaimer](docs/disclaimer.en.md) → acceptance review
4. Final 20% due within 7 days of acceptance

## Ground Rules

- No stock picks, no discretionary trading on your behalf, no profit guarantees, no profit-sharing schemes
- Web scraping code of conduct: no CAPTCHA circumvention, no personal data collection, no resale of raw datasets, no high-concurrency hammering
- Clients provide compliant market data sources and API keys
- Delivered code is licensed for the client's internal use; resale or redistribution is not permitted

## Working With Us

- **Time zone**: Beijing time (UTC+8); asynchronous collaboration friendly, overlapping hours with EU mornings and US evenings
- **Communication**: English or Chinese, via GitHub Issues or profile contact
- Describe your use case and expected deliverables; we reply with a scoping assessment within 24 hours.

---

*Content in this repository is a technical capability showcase and does not constitute investment advice. Past backtest performance does not guarantee future results.*
