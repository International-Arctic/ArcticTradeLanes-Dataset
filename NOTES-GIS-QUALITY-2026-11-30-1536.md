# GIS Quality Loop 2026-11-30 15:36 MSK: owner-gated atlas publish

## Change
- ARC-AIR-003 Qaqortoq Airport pin moved from 60.7153,-46.0294 (0.05 km from the closed heliport BGJH) to the AIP aerodrome reference point 60.766111,-46.074722. Source: Naviair AIP Greenland AD 2.BGQO (16 APR 26, AIRAC AMDT 03/26; ARP 60 45 58N 046 04 29W; PDF md5 8186104e). The move is 6.16 km. Commit 2c3171a; the ICAO change BGJQ->BGQO is in ada686b.
- Published: 312 property values on 178 features (ports, tankers, icebreakers, airports). Each one traces to a committed CSV change in a4168e2..2c3171a, across 129 commits. iso2 for 017/144 follows their committed UN/LOCODE (SJ). Ports 151 and 067 have no atlas-visible field changes (their changes are in sources/city_id, which the builder doesn't export). 148 (RUURA, operator) and 166 (RUDYR) are published.

## Gate
- Builder: the canonical Zo ArcticTradeLanes.com/atlas-proj/build_atlas.py with ref/ne_10m_land.geojson present. The input was a clean clone of this repo.
- Reproducibility check: a rebuild of a4168e2 matched the live atlas exactly (same features, IDs and order; only `generated` differed).
- A full rebuild of 2c3171a does NOT pass the gate. Diffs held back from publication:
  - ARC-PORT-123 Cape Blossom is dropped and ARC-PORT-164 Lavna coal terminal is added (feature-set change; count stays 1317).
  - Anchor moves on ARC-ICE-010 (route text now Sabetta/Ob Bay, from 460f960), ARC-ICE-055 (new route text from c72f730 anchors it in the Baltic at [19,58], a likely regression) and the restacked ICE-011/012/013/029/030.
  - The ICE-010/055 route text itself, and the derived position_stack_* / position_anchor / display_offset / position_quality values.
- Published file = live atlas + the spliced AIR-003 geometry + the traced properties. This follows the _sync_gen_1016 path; the script is atlas-proj/_sync_gen_1536.py.
- Rebuild-vs-rebuild check (ada686b vs 2c3171a): only AIR-003 differs (geometry and sources).
- Result vs live: 1317 features, same IDs and order. The only geometry diff is ARC-AIR-003, with no port geometry diffs. 25/25 lanes are water-routed, lane land km 3749.0 = live, ship water fan 101 = live, program pins unchanged.

## Live (gen 2026-11-30T12:44:19Z = 15:44 MSK)
- /data/atlas.3996.geojson f6b438c6, /atlas.4326.geojson and /data/atlas.4326.geojson 58c73e2c, manifest ba95bf5d. AIR-003 is at [-46.074722, 60.766111] with name "Qaqortoq Airport (JJU/BGQO)".
- Home c24e5823 (unchanged), /api/health ok, /data/ports.csv c6e72709 (unchanged).
- Site commit: Arctic-Trade-Lanes db00ec9 (105 atlas copies). Dataset atlas copies: 9d44490.

## Also
- Codes filled for ARC-AIR-004 YVQ/CYVQ, 005 YEV/CYEV, 006 SHH/PASH and 007 SKK/PFSH (FAA LID 2C7). Sources: FAA NFDC (effective 11/26/2026), OurAirports, Wikidata. Commit 23533a2. Metadata only; the atlas picks these up at the next gated rebuild.

## Needs owner decision
- Whether to apply PORT-123/164 and the ICE-010/055 anchors.
