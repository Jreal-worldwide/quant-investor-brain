---
id: event_1684425569
type: market-event
event_date: '2026-12-27'
event_type: LIQUIDATION_CASCADE
assets:
- ETH
- BTC
macro_regime: HOLIDAY
visibility: PRIVATE
tags:
- asset/btc
- asset/eth
- event/liquidation_cascade
- flow/long-liquidations
- pattern/map-divergence
- regime/holiday
---

# ETH 13:33 UTC long flush against upside map skew (2026-12-27)

**Hubs:** [[ETH]] [[BTC]] | **Event Type:** `LIQUIDATION_CASCADE` | **Macro Regime:** `HOLIDAY`

## Pre-Event Fingerprint
- **Sentiment Before:** N/A
- **Leverage / Structure:** 13:32:50 UTC ±2% shorts above $259.16M vs longs below $174.76M; 4.9x bid cover.
- **Catalyst:** Unconfirmed

## What Happened
13:32:20–49 UTC three completed 10s buckets with net spot and perp selling before first observed long liquidations at 13:32:50. At 13:33:20 net perp sales $101.90M, net spot sales $2.30M and bids net -$55.34M concurrent with $4.47M forced longs. Next bucket $8.56M liquidated. ETH minute longs $13.09M; direct OI -2.5%; BTC longs $8.70M. ETH low $1569.65, 13:42:50 bucket close $1578.10. No attributable prediction.

## Aftermath
- 1W: `None%` | 1M: `None%` | 3M: `None%` | 6M: `None%`

## Durable Pattern Lesson
Test early joint selling against false alarms separately from simultaneous bid loss. Aggregate cover is not a floor. A flush does not establish rebound odds.

---
Tags: #asset/btc #asset/eth #event/liquidation_cascade #flow/long-liquidations #pattern/map-divergence #regime/holiday
