---
title: "PANW Harvest Trim at Target — 2026-12-01 10:48 ET"
date: 2026-12-01
---
# PANW Harvest Trim at Target — 2026-12-01 10:48 ET

**Action:** TRIM_AT_TARGET — sell 1 of 3 sh (limit, day)
**Limit price:** $398.32
**Filled price:** **$399.35**
**Order ID:** `9e13016e-aa19-4813-87c0-837a480add94`
**Entry:** $344.05
**Realized:** **+$55.30** (1 sh × $55.30)

## Trigger

Price past the thesis target ($390.00), flagged by Harvest in the 2026-12-01 morning Autopilot and the two runs before it.
Blocked until now because the OTO stop leg held every share (Alpaca rejects resizing an OTO leg). Operator approved
the trim on 2026-12-01 (option A), after the procedure passed an end-to-end test on the Alpaca paper account.

## Execution

`scripts/trim_position.py --symbol PANW --qty 1 --reason TRIM_AT_TARGET --apply`: canceled the OTO stop leg, sold 1
with a limit order, placed a standalone GTC stop for the remaining 2 sh at the unchanged $380.12. Log:
`journal/harvest-trims.log`.

## After

2 sh held, stop $380.12 (above entry: profit on the remainder is locked). `scripts/stop_ratchet.py` keeps
trailing it.
