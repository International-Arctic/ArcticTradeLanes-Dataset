# GIS quality notes 2026-11-30 11:37 MSK (metadata-only, coords unchanged)

- data/ports.csv was stale relative to canonical root ports.csv (last updated in a5fe1af). 152 of 156 rows differed in metadata only (sources, last_verified, max_depth_m, operator, berth_count, cargo capacity, unlocode, city_id); all 156 coordinates were already identical, and match live https://arctictradelanes.com/data/ports.csv.
- Synced data/ports.csv to root ports.csv (byte-identical copy), per the rule that every ports.csv copy mirrors the canonical one. No values invented; all changes come from earlier committed root updates.
