---
id: event_3ff4b88e9e
type: market-event
event_date: '2027-01-02'
event_type: LIQUIDITY_SHIFT
assets:
- BTC
macro_regime: RISK_OFF
visibility: PRIVATE
tags:
- asset/btc
- event/liquidity_shift
- flow/spot-selling
- regime/risk_off
- research/spot-proxy
- timing/concurrent
---

# BTC 00:13 UTC spot sell burst fails ten-minute reclaim (2027-01-02)

**Hubs:** [[BTC]] | **Event Type:** `LIQUIDITY_SHIFT` | **Macro Regime:** `RISK_OFF`

## Pre-Event Fingerprint
- **Sentiment Before:** N/A
- **Leverage / Structure:** N/A
- **Catalyst:** N/A

## What Happened
Binance BTCUSDT Jan 2 Bangkok midnight to 23:30: strongest net spot sell minute $8.4391M narrowly exceeded 04:40 $8.4382M. 07:13 Bangkok opened 47086.25; prior 10s +271041, first 10s -7806003 closed 46895.02. Low 46712.57 at 07:14:04, no subsequent 1s close back to open through 07:22:59, close 46949.11 (-0.291%). Spot proxy only, no verified liquidation ranking or historical map. No attributable prediction.

## Aftermath
- 1W: `None%` | 1M: `None%` | 3M: `None%` | 6M: `None%`

## Durable Pattern Lesson
Clock the signal at bucket completion. The initial plunge was already in the price. Score subsequent returns separately.

---
Tags: #asset/btc #event/liquidity_shift #flow/spot-selling #regime/risk_off #research/spot-proxy #timing/concurrent
