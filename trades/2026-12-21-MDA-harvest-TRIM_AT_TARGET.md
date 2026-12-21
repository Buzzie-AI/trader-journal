---
title: "Harvest Action: MDA"
date: 2026-12-21
ticker: MDA
---

# Harvest Action: MDA

**Date:** 2026-12-21
**Action:** TRIM_AT_TARGET
**Triggered by:** Rule 2, thesis target 32.90 hit (price 33.01 at the autopilot_midday Harvest check)

## Trade Details

| Field | Value |
|-------|-------|
| Entry | $30.3236 |
| Original shares | 16 |
| Shares before trim | 16 |
| Shares trimmed | 8 |
| Shares remaining | 8 |
| Trim price | $32.91 (limit 32.82) |
| Realized P&L | $20.69 ((32.91 - 30.3236) x 8) |
| Old stop | $31.19 (16 sh) |
| New stop | $31.19 (8 sh; rule's entry + 0.5R = 31.18 is below the ratcheted stop, never lowered) |

Order: f139b29e-9e41-4dcd-8b58-9dfc2df8a6d6 (scripts/trim_position.py --apply)
Thesis: journal/trades/2026-12-17-MDA-buy.md (pipeline journal/pipeline/2026-12-17-1047-MDA/)
Run: journal/autopilot-runs/2026-12-21-1250-midday.md
Trims today: 2 of 2 (QBTS, MDA)
