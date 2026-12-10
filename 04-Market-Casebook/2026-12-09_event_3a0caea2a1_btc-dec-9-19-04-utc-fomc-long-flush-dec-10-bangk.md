---
id: event_3a0caea2a1
type: market-event
event_date: '2026-12-09'
event_type: LONG_LIQUIDATION_CASCADE
assets:
- BTC
macro_regime: FOMC_EVENT
visibility: PRIVATE
tags:
- asset/btc
- event/long_liquidation_cascade
- leverage/oi-contraction
- liquidations/cascade
- macro/fomc
- microstructure/long-flush
- microstructure/spot-flow
- regime/fomc_event
- research/ungraded-episode
---

# BTC Dec 9 19:04 UTC FOMC long flush (Dec 10 Bangkok) (2026-12-09)

**Hubs:** [[BTC]] | **Event Type:** `LONG_LIQUIDATION_CASCADE` | **Macro Regime:** `FOMC_EVENT`

## Pre-Event Fingerprint
- **Sentiment Before:** No attributable pre-trigger reading established for this episode.
- **Leverage / Structure:** Direct OI fell across the cascade while the 19:00 UTC hourly cohort snapshot showed +5.73% trailing 24h OI. Opposite signs on different clocks, not conflicting measurements.
- **Catalyst:** FOMC statement and projections published 19:00 UTC; tape repricing was concurrent with release.

## What Happened
Largest BTC cascade reported in the Dec 10 Bangkok-day window: three minutes from 19:04 UTC with $27.97M in long liquidations and $360k in shorts. BTC went $50,573 to $50,011; low $49,601. Direct OI $23.11B to $22.77B (provider reports -1.4%). Ten-second tape at the 19:00 UTC Fed release shows -$76.95M net perp and -$6.05M net spot with -$123.04M maker net bid change and $1.12M in long liquidations. Bybit $50,330 bid was pulled from $23.49M to $2.11M at 19:02:42 UTC with $0 reported traded. Historical map requested 19:03, stamped 19:02, showed $62.34M mapped longs versus $5.26M shorts within 1%, but $136.87M longs versus $407.09M shorts within 2%. At 19:06:30 the 10-second tape recorded $12.33M long liquidations. No timestamped tactical call found to grade.

## Aftermath
- 1W: `None%` | 1M: `None%` | 3M: `None%` | 6M: `None%`

## Durable Pattern Lesson
Match heatmap distance and OI lookback to the tactical horizon. A pulled bid with no executions is not absorption. Validate any event-time alert prospectively; no directional rule from one cascade or hourly OI proxies.

---
Tags: #asset/btc #event/long_liquidation_cascade #leverage/oi-contraction #liquidations/cascade #macro/fomc #microstructure/long-flush #microstructure/spot-flow #regime/fomc_event #research/ungraded-episode
