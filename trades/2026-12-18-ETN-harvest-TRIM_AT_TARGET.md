---
title: "Harvest Action: ETN"
date: 2026-12-18
ticker: ETN
---

# Harvest Action: ETN

**Date:** 2026-12-18
**Action:** TRIM_AT_TARGET
**Triggered by:** Rule 2, thesis target $336 hit (price $336.745 at 12:47 ET, autopilot_midday)

## Trade Details

| Field | Value |
|-------|-------|
| Entry | $307.366 |
| Original shares | 3 |
| Shares before trim | 3 |
| Shares trimmed | 1 |
| Shares remaining | 2 |
| Trim price | $336.55 (limit 335.60) |
| Realized P&L | $29.18 |
| Old stop | $324.41 (ratcheted) |
| New stop | $324.41 on 2 shares (Rule 2 level entry + 0.5R = $313.05 is below the ratcheted stop; stops never lowered) |

## Order IDs

| Order | ID | Status |
|-------|-----|--------|
| Sell (limit) | 435e9e01-c0b4-40a4-b71a-69d9de3a97c0 | Filled |
| New Stop | placed by scripts/trim_position.py (2 sh @ 324.41) | Live |

## Rationale

Thesis target ($336, journal/theses/2026-12-16-ETN-buy.md) reached: Harvest trims floor(3 x 50%) = 1 share; the runner keeps the ratcheted stop at $324.41.
