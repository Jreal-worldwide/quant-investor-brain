---
id: event_69487f0cee
type: market-event
event_date: '2026-12-14'
event_type: LONG_LIQUIDATION
assets:
- BTC
macro_regime: UNKNOWN
visibility: PRIVATE
tags:
- asset/btc
- event/long_liquidation
- leverage/oi-contraction
- liquidations/cascade
- microstructure/bid-withdrawal
- microstructure/spot-flow
- regime/unknown
- research/ungraded-episode
---

# BTC 22:45 UTC second wave liquidates $75.13M longs (2026-12-14)

**Hubs:** [[BTC]] | **Event Type:** `LONG_LIQUIDATION` | **Macro Regime:** `UNKNOWN`

## Pre-Event Fingerprint
- **Sentiment Before:** N/A
- **Leverage / Structure:** 22:43 UTC map: $302.13M longs within 1% vs zero unswept shorts; $733.58M vs $6.32M within 2%, bid cover 2.18x. Cascade direct OI -1.1%.
- **Catalyst:** Unverified; no headline in replay.

## What Happened
Dec 15 Bangkok 05:45. Largest 24h core cascade using $3M/min. After 22:33 UTC $71.93M flush, Bybit $45430 bid shrank $18.51M to $5.5k at 22:44:28, zero reported trades. Spot and perp net selling in 22:44:40 and :50 buckets before 22:45 onset. Four-minute low $45063; $19.46M longs liquidated in 22:48:10 bucket. Both flows positive next four buckets; 22:54:50 closed $45237. No attributable forecast.

## Aftermath
- 1W: `None%` | 1M: `None%` | 3M: `None%` | 6M: `None%`

## Durable Pattern Lesson
Displayed band cover did not prevent a second flush. Test volatility warnings separately from direction; hyp_50efe4c0b46b finds no directional lift.

---
Tags: #asset/btc #event/long_liquidation #leverage/oi-contraction #liquidations/cascade #microstructure/bid-withdrawal #microstructure/spot-flow #regime/unknown #research/ungraded-episode
