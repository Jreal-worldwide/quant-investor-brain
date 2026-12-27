---
id: pm_5ce8ff5d38
type: post-mortem
asset: ZEC
horizon: 3M
target_type: THESIS
target_id: thesis_5f9ee49973
verdict_bucket: RIGHT_RIGHT_REASON
root_cause: BAD_TIMING
source_credits: {}
tags:
- asset/zec
- audit/process
- cause/bad_timing
- horizon/midterm-1-6m
- not-a-matured-forecast
- verdict/right_right_reason
- weekly-filter
---

# Post-Mortem: ZEC [3M] — RIGHT_RIGHT_REASON

**Hub:** [[ZEC]] | **Target:** [[thesis_5f9ee49973]] | **Root Cause:** `BAD_TIMING`

## What Happened
Process audit of v3 weekly filter only, not a maturity win. Dec 21 near $609 we explicitly withheld bearish flip below $660 before weekly close. Coinbase Dec 22–26 daily closes all above $660, last $803.57.

## Why We Were Right or Wrong
The specified clock prevented a premature bearish flip. BAD_TIMING is the avoided error. The initial squeeze retraced to a $712 close but the reclaim persisted. No conclusion on organic demand or 3M outcome.

## Playbook Upgrade Rule
None

## Signal Source Credits
- None scored

---
Tags: #asset/zec #audit/process #cause/bad_timing #horizon/midterm-1-6m #not-a-matured-forecast #verdict/right_right_reason #weekly-filter
