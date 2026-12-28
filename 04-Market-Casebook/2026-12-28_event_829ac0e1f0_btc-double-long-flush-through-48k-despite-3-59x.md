---
id: event_829ac0e1f0
type: market-event
event_date: '2026-12-28'
event_type: LIQUIDATION_CASCADE
assets:
- BTC
- ETH
- SOL
macro_regime: UNKNOWN
visibility: PRIVATE
tags:
- asset/btc
- asset/eth
- asset/sol
- event/liquidation_cascade
- flow/long-liquidations
- regime/deleveraging
- regime/unknown
- research/double-flush
---

# BTC double long flush through $48K despite 3.59x nearby bid cover (2026-12-28)

**Hubs:** [[BTC]] [[ETH]] [[SOL]] | **Event Type:** `LIQUIDATION_CASCADE` | **Macro Regime:** `UNKNOWN`

## Pre-Event Fingerprint
- **Sentiment Before:** N/A
- **Leverage / Structure:** Direct OI -0.8% then +0.2%
- **Catalyst:** Unconfirmed

## What Happened
07:08 UTC map: 98% of unswept ±1% leverage long, ±2% tilt -0.84. Four consecutive 10s spot and perp net selling buckets from 07:09:20, liquidations already underway. BTC $24.24M then $20.14M longs in separate ≥$1M/min runs starting 07:10 and 07:17; lows $47,866 then $47,729. ETH threshold at 07:09, SOL at 07:10. Observation only; no graded call.

## Aftermath
- 1W: `None%` | 1M: `None%` | 3M: `None%` | 6M: `None%`

## Durable Pattern Lesson
Band bids did not prevent a second low. Test repeated joint selling against map alone for volatility, not direction.

---
Tags: #asset/btc #asset/eth #asset/sol #event/liquidation_cascade #flow/long-liquidations #regime/deleveraging #regime/unknown #research/double-flush
