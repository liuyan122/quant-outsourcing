# Case Study: TSMOM vs. Cross-Sectional Momentum in Chinese Commodity Futures

[English](case-tsmom.en.md) | [中文](case-tsmom.md)

## Background

The commissioning party (in-house research) wanted to test: in the commodity futures market, whether time-series momentum (TSMOM) or cross-sectional momentum is the better foundation for a strategy.

## Method

- Data: 82 commodity futures continuous main contracts, multi-timeframe bars
- Comparison: TSMOM (3 / 6 / 12-month lookback) vs. cross-sectional momentum portfolio
- Costs: double-sided commissions plus slippage assumptions included
- Implementation: fully vectorized computation, no per-symbol loops

## Results

| Approach | Net Sharpe (3M lookback) | Net Sharpe (12M lookback) |
|---|---|---|
| Cross-sectional momentum | Low | Low |
| TSMOM | **0.91** | **0.98** |

**Conclusion**: TSMOM clearly outperforms cross-sectional momentum and serves as the base framework for subsequent strategy research.

![TSMOM vs. cross-sectional momentum performance](case-tsmom.png)

## Known Limitations (Fully Disclosed)

- Continuous main contracts without roll adjustment — long-horizon backtests carry roll bias
- Results depend on specific cost assumptions; live slippage may be worse
- Past backtest performance does not guarantee future results

## What This Demonstrates

A complete research loop — data cleaning → vectorized backtest → performance attribution → limitation disclosure — with a report the client can independently verify.
