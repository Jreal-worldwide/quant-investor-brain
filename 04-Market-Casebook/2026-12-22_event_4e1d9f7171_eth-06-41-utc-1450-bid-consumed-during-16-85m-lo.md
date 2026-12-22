---
id: event_4e1d9f7171
type: market-event
event_date: '2026-12-22'
event_type: LONG_LIQUIDATION
assets:
- ETH
macro_regime: UNKNOWN
visibility: PRIVATE
tags:
- asset/eth
- event/long_liquidation
- liquidations/cascade
- microstructure/bid-withdrawal
- microstructure/wall-consumption
- regime/unknown
- research/ungraded-episode
---

# ETH 06:41 UTC $1450 bid consumed during $16.85M long flush (2026-12-22)

**Hubs:** [[ETH]] | **Event Type:** `LONG_LIQUIDATION` | **Macro Regime:** `UNKNOWN`

## Pre-Event Fingerprint
- **Sentiment Before:** N/A
- **Leverage / Structure:** 06:39 UTC map: ±1% $202.83M longs vs $662k shorts; ±2% $325.73M vs $26.26M, 2.88x bid cover. Cascade direct OI -0.3%.
- **Catalyst:** No headline in replay; cause unconfirmed.

## What Happened
Largest single-asset run at $1M/min across core five and GOLD through Bangkok 23:30. Bybit pulled $1450 bid at 06:39:36 UTC with zero trades reported. Perp net -$73.02M at 06:41:10 already included a liquidation interval. Binance $1450 bid eaten with $18.49M traded at 06:41:20 during $14.94M liquidation bucket. Composite low $1449.43 at 06:42:40, last complete bucket closed $1450.73 at 06:50:50. No graded tactical prediction.

## Aftermath
- 1W: `None%` | 1M: `None%` | 3M: `None%` | 6M: `None%`

## Durable Pattern Lesson
Separate venue withdrawal from executed depletion at the same price. Hourly ETH p99 study hyp_7d16a524482a is volatility context only, not a match for today's minute.

---
Tags: #asset/eth #event/long_liquidation #liquidations/cascade #microstructure/bid-withdrawal #microstructure/wall-consumption #regime/unknown #research/ungraded-episode
