---
title: "TEM Harvest Trim at Target — 2026-12-01 10:48 ET"
date: 2026-12-01
---
# TEM Harvest Trim at Target — 2026-12-01 10:48 ET

**Action:** TRIM_AT_TARGET — sell 2 of 11 sh (limit, day)
**Limit price:** $63.46
**Filled price:** **$63.59**
**Order ID:** `84446fc7-d9b6-4b74-8e89-3c488417fd65`
**Entry:** $52.23
**Realized:** **+$22.73** (2 sh × $11.37)

## Trigger

Price past the thesis target ($59.50), flagged by Harvest in the 2026-12-01 morning Autopilot and the two runs before it.
Blocked until now because the OTO stop leg held every share (Alpaca rejects resizing an OTO leg). Operator approved
the trim on 2026-12-01 (option A), after the procedure passed an end-to-end test on the Alpaca paper account.

## Execution

`scripts/trim_position.py --symbol TEM --qty 2 --reason TRIM_AT_TARGET --apply`: canceled the OTO stop leg, sold 2
with a limit order, placed a standalone GTC stop for the remaining 9 sh at the unchanged $57.96. Log:
`journal/harvest-trims.log`.

## After

9 sh held, stop $57.96 (above entry: profit on the remainder is locked). `scripts/stop_ratchet.py` keeps
trailing it.
