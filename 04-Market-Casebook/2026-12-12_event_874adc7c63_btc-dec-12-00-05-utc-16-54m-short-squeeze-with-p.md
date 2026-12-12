---
id: event_874adc7c63
type: market-event
event_date: '2026-12-12'
event_type: SHORT_SQUEEZE
assets:
- BTC
macro_regime: UNKNOWN
visibility: PRIVATE
tags:
- asset/btc
- event/short_squeeze
- leverage/oi-contraction
- liquidations/cascade
- microstructure/short-squeeze
- microstructure/spot-flow
- regime/unknown
- research/ungraded-episode
---

# BTC Dec 12 00:05 UTC: $16.54M short squeeze with pre-burst buying (2026-12-12)

**Hubs:** [[BTC]] | **Event Type:** `SHORT_SQUEEZE` | **Macro Regime:** `UNKNOWN`

## Pre-Event Fingerprint
- **Sentiment Before:** No attributable pre-trigger sentiment reading established.
- **Leverage / Structure:** Direct OI fell 0.5% across the two-minute cascade. Pre-event heatmap requested 00:04 UTC, stamped 00:03: ±1% $116.60M shorts vs $1.83M longs; ±2% $350.73M shorts vs $117.33M longs; ask-side band cover 4.93x.
- **Catalyst:** External catalyst unverified; no headlines in provider rewind window.

## What Happened
Dec 12 07:05 Bangkok: largest default-threshold cascade by liquidated USD reported across BTC, ETH, SOL, HYPE, ZEC and GOLD in the scheduled local-day window. $16.54M shorts liquidated over two minutes as BTC rose $46,973 to $47,238 (+0.56%), peaking at $47,316. At 00:03:00 UTC, net perp and spot taker flows were +$1.14M and +$1.02M in a completed 10-second bucket with no shorts liquidated. At 00:04:10 UTC, +$3.11M perp / +$4.96M spot coincided with ~$53K of early short liquidations, before the threshold-defined 00:05 onset. The 00:05:30 burst had +$127.00M perp and +$5.34M spot with $2.67M shorts liquidated; the 00:05:40 bucket liquidated $6.32M. BTC closed the 00:14:50 bucket at $47,110.80, giving back part of the move. No graded tactical forecast identified.

## Aftermath
- 1W: `None%` | 1M: `None%` | 3M: `None%` | 6M: `None%`

## Durable Pattern Lesson
Separate buying before the first recorded liquidation from buying during early liquidations and the main burst. Map tilt identifies nearby vulnerability; it does not validate continuation. No forecast truth bucket or source credit without a timestamped forecast.

---
Tags: #asset/btc #event/short_squeeze #leverage/oi-contraction #liquidations/cascade #microstructure/short-squeeze #microstructure/spot-flow #regime/unknown #research/ungraded-episode
