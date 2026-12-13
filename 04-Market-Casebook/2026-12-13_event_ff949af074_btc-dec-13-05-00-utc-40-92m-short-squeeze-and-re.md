---
id: event_ff949af074
type: market-event
event_date: '2026-12-13'
event_type: SHORT_SQUEEZE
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
- event/short_squeeze
- leverage/oi-contraction
- liquidations/cascade
- microstructure/short-squeeze
- microstructure/spot-flow
- regime/unknown
- research/ungraded-episode
---

# BTC Dec 13 05:00 UTC: $40.92M short squeeze and retracement (2026-12-13)

**Hubs:** [[BTC]] [[ETH]] [[SOL]] | **Event Type:** `SHORT_SQUEEZE` | **Macro Regime:** `UNKNOWN`

## Pre-Event Fingerprint
- **Sentiment Before:** No attributable pre-trigger sentiment reading established.
- **Leverage / Structure:** Direct OI fell 0.6% across the two-minute cascade. Pre-event map requested 04:55 UTC, stamped 04:54: ±1% $204.07M shorts vs $6.84M longs; ±2% $504.88M shorts vs $160.16M longs; 3.36x resting ask cover at ±2%.
- **Catalyst:** External catalyst unverified; no headline in provider rewind window.

## What Happened
Largest default-threshold cascade by liquidated USD reported across BTC, ETH, SOL, HYPE, ZEC and GOLD in the scheduled Bangkok-day window. $40.92M of BTC shorts liquidated over two minutes as BTC rose $48,084 to $48,448 (+0.76%), peaking at $48,679; direct OI -0.6% over cascade. At 04:59:40 UTC a 10-second bucket had +$4.46M perp and +$0.91M spot net taker flow with zero observed liquidations in that bucket; the next bucket was negative on both. Small short liquidations had already printed earlier in the rewind. At 05:00:30 UTC, +$64.77M perp and +$3.21M spot coincided with $475k short liquidations; the 05:00:50 bucket cleared $20.68M shorts. The 05:09:50 bucket closed near $48,413. ETH and SOL also had short cascades at 05:00 UTC. No attributable tactical forecast identified.

## Aftermath
- 1W: `None%` | 1M: `None%` | 3M: `None%` | 6M: `None%`

## Durable Pattern Lesson
Do not treat a single pre-burst buy bucket as persistent confirmation when the next bucket reverses. The large buying burst coincided with forced covers; short-skewed map is vulnerability, not continuation. No forecast truth bucket or source credit without a timestamped forecast.

---
Tags: #asset/btc #asset/eth #asset/sol #event/short_squeeze #leverage/oi-contraction #liquidations/cascade #microstructure/short-squeeze #microstructure/spot-flow #regime/unknown #research/ungraded-episode
