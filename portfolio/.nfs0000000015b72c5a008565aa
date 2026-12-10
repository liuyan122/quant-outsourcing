# Case Study: Dual Thrust Full-Universe Retest on Chinese Commodity Futures

[English](case-dual-thrust.en.md) | [中文](case-dual-thrust.md)

## Background

Dual Thrust is a classic opening-range breakout strategy. Many implementations circulate online, but few come with verification. This case demonstrates a "scan the full universe first, then locate the valid domain" retesting approach.

## Method

- Data: 82 commodity futures continuous main contracts, multi-timeframe bars
- Steps: full-universe parameter grid backtest → per-symbol/per-timeframe segmentation → locate where positive expectancy concentrates
- Implementation: vectorized computation; the entire grid computed in one pass

## Results

- Equal-weight across all symbols: unprofitable overall
- Segmented analysis: **positive expectancy concentrates only in a narrow coal-led segment** (the combination turns positive when restricted to coking coal + rebar)
- All other symbol/timeframe combinations: broadly dead after costs

**Conclusion**: the strategy is not universally valid — its edge exists only in a specific symbol and timeframe. That is exactly the value of a full-universe scan: it stops a failed strategy from reaching live capital.

## Known Limitations (Fully Disclosed)

- Continuous main contracts without roll adjustment
- Limited sample size in the narrow segment; overfitting risk remains
- Past backtest performance does not guarantee future results

## What This Demonstrates

"First prove it doesn't make money, then find the corner where it does" — negative results are delivered with the same rigor, saving the client real-money trial-and-error.
