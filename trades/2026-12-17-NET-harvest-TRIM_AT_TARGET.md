---
title: "Harvest Action: NET"
date: 2026-12-17
ticker: NET
---

# Harvest Action: NET

**Date:** 2026-12-17
**Action:** TRIM_AT_TARGET
**Triggered by:** Rule 2, thesis target $360 hit (price $363.36 at 10:12 ET)

## Trade Details

| Field | Value |
|-------|-------|
| Entry | $327.67 |
| Original shares | 3 |
| Shares before trim | 3 |
| Shares trimmed | 1 |
| Shares remaining | 2 |
| Trim price | $363.67 (limit 361.82) |
| Realized P&L | $36.00 |
| Old stop | $339.00 (ratcheted 09:35 ET from 327.67) |
| New stop | $339.00 on 2 shares (= entry + 0.5R, the Rule 2 post-trim level; unchanged) |

## Order IDs

| Order | ID | Status |
|-------|-----|--------|
| Sell (limit) | 5e1e4e93-97f2-4b48-88bf-2d7ca18a208a | Filled |
| New Stop | placed by scripts/trim_position.py (2 sh @ 339.00) | Live |

## Rationale

Thesis target ($360, journal/theses/2026-12-15-NET-buy.md) reached: Harvest trims floor(3 x 50%) = 1 share; the runner keeps a stop at entry + 0.5R.

Run: autopilot_morning, journal/autopilot-runs/2026-12-17-1005-morning.md
