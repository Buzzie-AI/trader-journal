---
title: "NBIS Harvest Trim at Target — 2026-12-01 10:48 ET"
date: 2026-12-01
---
# NBIS Harvest Trim at Target — 2026-12-01 10:48 ET

**Action:** TRIM_AT_TARGET — sell 6 of 12 sh (limit, day)
**Limit price:** $106.53
**Filled price:** **$106.74**
**Order ID:** `f1cad874-01f2-48aa-bb06-3ab68c3fe512`
**Entry:** $77.92
**Realized:** **+$172.92** (6 sh × $28.82)

## Trigger

Price past the thesis target ($92.00), flagged by Harvest in the 2026-12-01 morning Autopilot and the two runs before it.
Blocked until now because the OTO stop leg held every share (Alpaca rejects resizing an OTO leg). Operator approved
the trim on 2026-12-01 (option A), after the procedure passed an end-to-end test on the Alpaca paper account.

## Execution

`scripts/trim_position.py --symbol NBIS --qty 6 --reason TRIM_AT_TARGET --apply`: canceled the OTO stop leg, sold 6
with a limit order, placed a standalone GTC stop for the remaining 6 sh at the unchanged $96.47. Log:
`journal/harvest-trims.log`.

## After

6 sh held, stop $96.47 (above entry: profit on the remainder is locked). `scripts/stop_ratchet.py` keeps
trailing it.
