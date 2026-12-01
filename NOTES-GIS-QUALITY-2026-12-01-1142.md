# GIS Quality Loop 2026-12-01 11:42-12:20 MSK: ARC-FAC-357 + ARC-FAC-307 Berlevåg pin fixes (gated cherry-pick publish)

## Drift check (pre-change): none
- ATL home c24e5823, /api/health ok, /data/atlas.3996.geojson 4ddc3dcd, /atlas.4326.geojson e9ee552e, manifest 5f858d64 (= 11:05 publish; Zo out/ identical).
- UM bundle index-DqH8Mttq.js; /api/stats.json geoPinned 1169, peopleOnMap 903 (unchanged, re-checked 12:17 MSK).

## Changes (live)
| id | old pin | new pin | moved | anchor | Dataset |
|---|---|---|---|---|---|
| ARC-FAC-357 Green Ammonia Berlevåg | 70.857,29.092 (house 3 Samfunnsgata, village centre) | 70.8529,29.1186 | ~1.08 km ESE | centroid of 'Fabrikktomt' on Storelvberget, GAB/Multiconsult konsesjonssøknad rev.03 19.07.2024 (NVE case 202213406, doc 3440446, Figur 14) + Berlevåg Industripark planID 54402021001 (area I_2); ±60 m | 92e27bd |
| ARC-FAC-307 Varanger KraftHydrogen Berlevåg hydrogen pilot | 70.8610,29.0983 (Storgata, town centre; OSM Nominatim reverse way 565509141) | 70.8545,29.1172 | ~1.0 km SE | mean of matrikkel parcels gnr 9 bnr 40/41/42 (hjemmelshaver Varanger Krafthydrogen AS) on Revnes | 24fe8e5 |

ARC-FAC-307 sources (official):
- Berlevåg kommune, Detaljregulering for Berlevåg Industripark, planID 54402021001, planbeskrivelse 15.09.2022: s.5.2 p.24 "Varanger Kraft med partnere har et pilotprosjekt for hydrogenproduksjon som befinner seg i planområdet" (Revnes); s.5.4 p.25-26 eiendomsforhold: 9/42 and 9/40 Varanger Krafthydrogen AS 1229 m2 each, 9/41 Varanger Krafthydrogen AS 1192 m2.
- Kartverket matrikkel via Geonorge Eiendom API (https://ws.geonorge.no/eiendom/v1/geokoding?kommunenummer=5630&gardsnummer=9&bruksnummer=40|41|42, EPSG:4258): teig 9/40 lokalid 236831434 point 70.85459/29.11678; 9/41 lokalid 6280025095 point 70.85436/29.11719; 9/42 lokalid 6280026482 point 70.85449/29.11778. Pin = the mean of these points, precision about ±100 m (the parcels' extent). OSM shows no pilot building, and the row's status is unchanged.
- The FAC-307 pin sits about 180 m NW of the FAC-357 pin. Both are on the same Revnes industrial area, and they stay separate features (different projects).

## Gate (Zo atlas-proj/_sync_gen_1142.py, copied from 1105; build_atlas.py with ref/ne_10m_land.geojson; clean clones bef9e8c base / 24fe8e5 try)
- Rebuild vs rebuild: only FAC-357 and FAC-307 differ. Nothing was held back.
- Result vs live, in all 4 geojsons: 1317 features, same IDs and order. The only geometry diffs are ARC-FAC-307 and ARC-FAC-357. 4 traced property diffs (sources and verified, at 92e27bd and 24fe8e5), 0 extra, 0 port geometry diffs. Lanes 25/25 water-routed, land km 3749.0 = live, ship water fan 101 = live, programs fan 20 = live. GATE PASS. No tolerances were changed and no snaps were added.

## Live (12:16 MSK)
- /data/atlas.3996.geojson 0f9e6951 (2288988 B); /atlas.4326.geojson = /data/atlas.4326.geojson = /atlas.wgs84.geojson 78926bae (2270506 B); manifest 01a8adff. Home c24e5823 unchanged; /api/health ok.
- 255 byte-identical copies synced on Zo (51 dirs). ATL repo 294bd37 (105 atlas copies + 2 CSV row mirrors); Dataset: 15 atlas copies (this commit).

## Still held for owner
RAIL-009, ICE-054/055 route-text move, PORT-123/164, ICE-010/011/012/013/029/030, Bergen LANE-026, UM Sydney lat/lng swap, SHIP-034/058 duplicate question, SHIP-052 pin.
