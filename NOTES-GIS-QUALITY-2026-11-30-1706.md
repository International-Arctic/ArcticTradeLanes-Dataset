# GIS Quality Loop 2026-11-30 17:06 MSK: owner-gated atlas publish

## Change
- ARC-RSC-005 Murmansk FMBA NSR medical-support centre (at the N.I. Pirogov Murmansk Multidisciplinary Centre): pin moved from 68.96,33.07 to 68.99532,33.10956, a move of 4.23 km. The new point is the hospital (стационар) address 183031 Murmansk, ul. Pavlika Morozova 6, taken from pirogova51.ru/kontakty (re-fetched 2026-11-30; the page also lists the polyclinic at ul. Volodarskogo 2/12) and reg.fmba.gov.ru. Geocoding is OSM way 44053598 (amenity=hospital, "Национальный Медико-Хирургический центр им. Пирогова ФГУ", addr 6 ул. Павлика Морозова, 183031). Nominatim forward and reverse lookups both return this way at 68.9953199,33.1095626. Commit 5c890a8 (CRLF kept).
- Published 52 property values on 11 features, each traced to a committed CSV change in 2c3171a..5c890a8:
  - ARC-AIR-004..007: name, sources and verified (codes, 23533a2).
  - ARC-RSC-001..007: name, status, operator, url, confidence, sources, benefits and verified (d669bfa). RSC-005 sources also come from 5c890a8.

## Gate
- Builder: the canonical Zo atlas-proj/build_atlas.py with ref/ne_10m_land.geojson. Input was a clean clone at 2c3171a (base) and at 5c890a8 (try). Splice script: atlas-proj/_sync_gen_1706.py, the same path as _sync_gen_1536.
- Rebuild-vs-rebuild diff (2c3171a vs 5c890a8): RSC-005 geometry plus the AIR/RSC properties. Held back:
  - ARC-ICE-054/055 route text (3f9c942). It moves their anchor from [19,58] to [90,73], which is a geometry change.
  - The derived position_stack_* values on ICE-001..004/007/028/038/039.
- Result vs live: 1317 features, same IDs and order. The only geometry diff is ARC-RSC-005; there are 0 extra property diffs and no port geometry diffs. 25/25 lanes are water-routed, lane land km 3749.0 = live, ship water fan 101 = live, program fan 20 = live.

## Live (published 2026-11-30 ~17:20 MSK)
- /data/atlas.3996.geojson 8fc5232b, /atlas.4326.geojson and /data/atlas.4326.geojson 0436276a, manifest f8da2cfd. RSC-005 is at [33.10956, 68.99532].
- Home c24e5823 and /data/ports.csv c6e72709 are unchanged; /api/health ok.
- 255 byte-identical copies synced on Zo. Site Arctic-Trade-Lanes 28e01b9 (105 copies).

## Still held, awaiting owner
- PORT-123 drop / PORT-164 add.
- ICE-010 and ICE-054/055 anchor/route.
- ICE-011/012/013/029/030 restack.
