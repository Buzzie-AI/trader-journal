---
title: "Harvest Action: QBTS"
date: 2026-12-21
ticker: QBTS
---

# Harvest Action: QBTS

**Date:** 2026-12-21
**Action:** TRIM_AT_TARGET
**Triggered by:** Rule 2, thesis target 10.40 hit (price 10.455 at the autopilot_morning Harvest check)

## Trade Details

| Field | Value |
|-------|-------|
| Entry | $8.6665 |
| Original shares | 86 |
| Shares before trim | 86 |
| Shares trimmed | 43 |
| Shares remaining | 43 |
| Trim price | $10.48 (limit 10.45) |
| Realized P&L | $77.98 ((10.48 - 8.6665) x 43) |
| Old stop | $10.34 (86 sh) |
| New stop | $10.34 (43 sh; rule's entry + 0.5R = 8.95 is below the ratcheted stop, never lowered) |

Order: 1024eb4d-a6e4-4a14-8eb0-cc4835d73963 (scripts/trim_position.py --apply)
Thesis: journal/theses/2026-12-16-QBTS-buy.md
Run: journal/autopilot-runs/2026-12-21-1005-morning.md
