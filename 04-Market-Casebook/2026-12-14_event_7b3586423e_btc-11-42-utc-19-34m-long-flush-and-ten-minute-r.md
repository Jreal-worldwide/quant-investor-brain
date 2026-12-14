---
id: event_7b3586423e
type: market-event
event_date: '2026-12-14'
event_type: LONG_LIQUIDATION
assets:
- BTC
- ETH
macro_regime: UNKNOWN
visibility: PRIVATE
tags:
- asset/btc
- asset/eth
- event/long_liquidation
- leverage/oi-contraction
- liquidations/cascade
- microstructure/spot-flow
- regime/unknown
- research/ungraded-episode
---

# BTC 11:42 UTC $19.34M long flush and ten-minute recovery (2026-12-14)

**Hubs:** [[BTC]] [[ETH]] | **Event Type:** `LONG_LIQUIDATION` | **Macro Regime:** `UNKNOWN`

## Pre-Event Fingerprint
- **Sentiment Before:** No pre-trigger sentiment attributed
- **Leverage / Structure:** 11:40 UTC map: ±1% $232.64M longs vs $16.47M shorts, ±2% $475.29M vs $66.39M. $55.4M mapped at $46,700–46,750. Direct OI -0.3% over cascade.
- **Catalyst:** Unverified; synchronized selling preceded liquidation peak within same minute.

## What Happened
Largest BTC cascade in Bangkok day through 23:30 at $1M/min threshold. ETH $3.69M longs same minute. BTC 11:42:20 UTC bucket net perp -$26.22M and spot -$3.06M with no longs liquidated in bucket; 11:42:50 bucket $14.37M longs, low $46,683.70. Last complete bucket before 11:52 closed $46,890.60. No attributable graded forecast.

## Aftermath
- 1W: `None%` | 1M: `None%` | 3M: `None%` | 6M: `None%`

## Durable Pattern Lesson
Map identified exposure, not continuation. Top-decile hourly long liquidations with >65% accounts long: 383 cases, 4h typical move 1.73x normal, no directional lift. Separate completed-hour alerts from intraminute warnings.

---
Tags: #asset/btc #asset/eth #event/long_liquidation #leverage/oi-contraction #liquidations/cascade #microstructure/spot-flow #regime/unknown #research/ungraded-episode
