# GIS Quality Loop 2026-11-30 18:40 MSK: gated cherry-pick publish of ARC-RAIL-014

## Change (live)
- ARC-RAIL-014 Second Severomuysky Tunnel: atlas pin moved from [113.7603, 56.6957] to [113.541211, 56.194057], a move of 57.38 km. The new point is the eastern portal of the existing Severomuysky tunnel: the eastern end of OSM way 30726778 (wikidata Q1520900). mintrans.gov.ru/press-center/news/12772 says SMT-2 runs parallel to the existing tunnel and is bored from the eastern portal. Dataset commit faf9d7b.
- 5 traced property values on 2 features:
  - ARC-RAIL-012 city (8d3d764).
  - ARC-RAIL-014 city, url, sources and verified (faf9d7b).

## Gate
- Builder: the canonical Zo atlas-proj/build_atlas.py with ref/ne_10m_land.geojson. Inputs were clean clones at 4477348 (base) and faf9d7b (try). Splice script: atlas-proj/_sync_gen_1840.py, from the _sync_gen_1706 template. The coordinate check tolerance is 1e-6 deg because the builder writes 6 decimals; this is not a snap radius.
- Rebuild-vs-rebuild: the only differences are the RAIL-014 geometry and the 5 traced properties. Nothing was held back.
- Result vs live: 1317 features, same IDs and order. The only geometry diff is ARC-RAIL-014; there are 0 extra property diffs and 0 port geometry diffs. 25/25 lanes are water-routed, lane land km 3749.0 = live, ship water fan 101 = live, programs fan 20 = live.

## Live (2026-11-30 ~18:45 MSK)
- /data/atlas.3996.geojson 0af11c79, /atlas.4326.geojson and /data/atlas.4326.geojson ebc972b9, manifest 795ba06f.
- Home c24e5823 is unchanged; /api/health ok.
- 255 byte-identical copies synced on Zo. Site repo 105 copies, Dataset 15 copies.

## Still held for owner
PORT-123/164, ICE-010, ICE-054/055, ICE-011/012/013/029/030, UM Sydney swap, Bergen LANE-026, RAIL-009 coordinates.
Open leads: RAIL-012 (597 km from Khandyga) and RAIL-011 (6.2 km from Fort Simpson).
