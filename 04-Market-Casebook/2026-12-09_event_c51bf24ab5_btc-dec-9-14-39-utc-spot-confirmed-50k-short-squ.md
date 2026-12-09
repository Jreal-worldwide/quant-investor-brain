---
id: event_c51bf24ab5
type: market-event
event_date: '2026-12-09'
event_type: SHORT_SQUEEZE
assets:
- BTC
macro_regime: UNKNOWN
visibility: PRIVATE
tags:
- asset/btc
- event/short_squeeze
- leverage/oi-expansion
- liquidations/cascade
- microstructure/short-squeeze
- microstructure/spot-flow
- regime/unknown
- research/ungraded-episode
---

# BTC Dec 9 14:39 UTC: spot-confirmed $50K short squeeze (2026-12-09)

**Hubs:** [[BTC]] | **Event Type:** `SHORT_SQUEEZE` | **Macro Regime:** `UNKNOWN`

## Pre-Event Fingerprint
- **Sentiment Before:** Not established at the trigger timestamp in this audit.
- **Leverage / Structure:** Estimated short-heavy ±2% map; spot and perp buying coincident with realized short liquidations; directly observed aggregate OI rose.
- **Catalyst:** External catalyst unverified.

## What Happened
On 2026-12-09 at 14:39 UTC, the largest BTC cascade reported in the Bangkok-day window liquidated $54.48M of shorts vs $540K of longs over 16 minutes; provider event path $49,703 to $50,501 (+1.60%). A historical heatmap requested for 14:38 UTC, data stamped 14:37, estimated $711.84M of shorts above versus $70.83M of longs below within 2%; ask-side band cover 2.28x versus bid-side band cover 20.48x. At 14:39:10 UTC, a 10-second bucket recorded $43.40M net spot buying, $139.62M net perp buying, and $5.23M in short liquidations. Direct-feed OI rose 1.4% across the cascade; this is net OI change, not evidence of who opened positions. Multiple net spot/perp buy buckets preceded the largest burst, but the external catalyst and repeatable predictive value are unverified. No graded call to score.

## Aftermath
- 1W: `None%` | 1M: `None%` | 3M: `None%` | 6M: `None%`

## Durable Pattern Lesson
Distinguish mapped fuel from executed flow and any ex-ante signal from the breakout burst. Benchmark tape confirmation prospectively; no automatic long off negative funding and a liquidation spike.

---
Tags: #asset/btc #event/short_squeeze #leverage/oi-expansion #liquidations/cascade #microstructure/short-squeeze #microstructure/spot-flow #regime/unknown #research/ungraded-episode
