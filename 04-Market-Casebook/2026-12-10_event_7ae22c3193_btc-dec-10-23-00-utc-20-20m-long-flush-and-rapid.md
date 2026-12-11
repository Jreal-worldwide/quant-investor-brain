---
id: event_7ae22c3193
type: market-event
event_date: '2026-12-10'
event_type: LONG_LIQUIDATION_CASCADE
assets:
- BTC
macro_regime: UNKNOWN
visibility: PRIVATE
tags:
- asset/btc
- event/long_liquidation_cascade
- leverage/oi-contraction
- liquidations/cascade
- microstructure/long-flush
- microstructure/spot-flow
- regime/unknown
- research/ungraded-episode
---

# BTC Dec 10 23:00 UTC: $20.20M long flush and rapid reclaim (Dec 11 Bangkok) (2026-12-10)

**Hubs:** [[BTC]] | **Event Type:** `LONG_LIQUIDATION_CASCADE` | **Macro Regime:** `UNKNOWN`

## Pre-Event Fingerprint
- **Sentiment Before:** No attributable pre-trigger reading established for this episode.
- **Leverage / Structure:** Direct OI down 0.1% over the cascade. Historical map stamped 22:58 UTC: +/-1% $219.25M longs and $0 shorts; +/-2% $496.37M longs and $41.78M shorts; 3.32x resting bid cover in the 2% band.
- **Catalyst:** External catalyst unverified; no headline in the provider rewind window.

## What Happened
On 2026-12-10 at 23:00 UTC (Dec 11 06:00 Bangkok), the largest reported cascade by liquidated USD among the six monitored Liquidate.Fun symbols through the scheduled cutoff liquidated $20.20M of BTC longs and $31K shorts in one minute. Provider cascade path $46,961 to $46,776, with a $46,675 low. In the 23:00:30 UTC 10-second bucket, net perp and spot flow were -$55.54M and -$6.66M; net maker bid change was -$38.89M, with $2.59M longs liquidated. The next 10-second bucket recorded the $13.60M peak; sell flow preceded the peak but not the start. BTC closed a 10-second bucket at $46,988.30 by 23:04 UTC, above the cascade's starting price. No scored forecast to audit.

## Aftermath
- 1W: `None%` | 1M: `None%` | 3M: `None%` | 6M: `None%`

## Durable Pattern Lesson
Treat map tilt and bid-side band cover as vulnerability, not direction. Separate completed 10-second flow buckets from the liquidation peak and use a fixed forward outcome for prospective alert evaluation. No source credit without a timestamped forecast.

---
Tags: #asset/btc #event/long_liquidation_cascade #leverage/oi-contraction #liquidations/cascade #microstructure/long-flush #microstructure/spot-flow #regime/unknown #research/ungraded-episode
