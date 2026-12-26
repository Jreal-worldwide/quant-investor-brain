---
id: event_a174ed408f
type: market-event
event_date: '2026-12-26'
event_type: LIQUIDATION_CASCADE
assets:
- BTC
- ETH
macro_regime: HOLIDAY
visibility: PRIVATE
tags:
- asset/btc
- asset/eth
- event/liquidation_cascade
- flow/long-liquidations
- pattern/retest
- regime/holiday
---

# BTC 03:55 UTC long flush into $48,850–48,875 with ETH (2026-12-26)

**Hubs:** [[BTC]] [[ETH]] | **Event Type:** `LIQUIDATION_CASCADE` | **Macro Regime:** `HOLIDAY`

## Pre-Event Fingerprint
- **Sentiment Before:** N/A
- **Leverage / Structure:** 03:54:50 UTC ±1% $199.24M longs below vs $1.80M shorts above; bids 5.51x. ±2% $413.33M vs $30.94M.
- **Catalyst:** Unconfirmed

## What Happened
03:54:50 bucket already had $893k long liquidations. 03:55:50 net taker sales $137.98M perp and $10.12M spot with $3.93M forced longs. 03:56:00 $10.18M longs; 03:56:40 low $48,871 in largest mapped downside bin. Two-minute BTC longs $14.34M; ETH $3.30M. Direct BTC OI -0.8%. Last complete 04:04:50 bucket closed $48,970; later 04:07 low $48,776. No attributable prediction.

## Aftermath
- 1W: `None%` | 1M: `None%` | 3M: `None%` | 6M: `None%`

## Durable Pattern Lesson
Band bids did not prevent a sweep. Track the first mapped-bin hit separately from a durable floor. No directional credit for concurrent selling.

---
Tags: #asset/btc #asset/eth #event/liquidation_cascade #flow/long-liquidations #pattern/retest #regime/holiday
