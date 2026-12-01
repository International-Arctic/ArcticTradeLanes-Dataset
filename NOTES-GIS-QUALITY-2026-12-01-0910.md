# GIS Quality Loop 2026-12-01 09:10 MSK: ARC-RAIL-012 + ARC-RAIL-011 pin fixes (gated cherry-pick publish)

## Drift check (pre-change, 09:10 MSK): none
- ATL home c24e5823, /api/health ok, /data/atlas.3996.geojson 0af11c79, /atlas.4326.geojson and /data/atlas.4326.geojson ebc972b9, manifest 795ba06f (= 2026-11-30 18:40 publish).
- UM bundle index-DqH8Mttq.js + index-gVH1dlrw.css (unchanged), home md5 8e7497bb. /api/stats.json geoPinned 1169 (was 1148), peopleOnMap 903 (was 892): data growth, bundle unchanged.

## Change (Dataset bef3bb1, live)
| id | old pin | new pin | moved | anchor |
|---|---|---|---|---|
| ARC-RAIL-012 SVK Nizhny Bestyakh-Khandyga-Magadan | 57.3700,137.6000 (Nominatim reverse: Ayano-Maysky District, Khabarovsk Krai) | 62.6477939,135.5750942 | 597.48 km | Khandyga town, OSM node 436918452 (place=town, wikidata Q2619416), the linked place of relation 7596162. This is the "Phase-1 terminus & logistics hub" named in the row's city field. |
| ARC-RAIL-011 Mackenzie Valley Highway | 61.8654,-121.2363 (Nominatim reverse: Dehcho Region, outside the village) | 61.8631427,-121.3542760 | 6.19 km | Fort Simpson village, OSM node 1842940606 (place=village, wikidata Q1240735), the linked place of relation 9495325. This is the "corridor hub" named in the row's city field. |

- A pin provenance note was appended to `sources` on both rows. LF line endings were kept, and the other rows are byte-identical.
- RAIL-012 caveat: the exact terminal and Aldan bridge coordinates are not published. The pin is the settlement anchor; refine it if ZhDYa or the government publishes a site.

## Gate (Zo atlas-proj/_sync_gen_0910.py, from the 1840 template; builder build_atlas.py with ref/ne_10m_land.geojson; clean clones 4b85b68 base / bef3bb1 try)
- Rebuild vs rebuild: only the RAIL-011/012 geometry and their `sources` differ. Nothing was held back.
- Result vs live: 1317 features, same IDs and order. The only geometry diffs are ARC-RAIL-011 and ARC-RAIL-012. 2 traced property diffs (sources@bef3bb1), 0 extra, 0 port geometry diffs. Lanes 25/25 water-routed, land km 3749.0 = live, ship water fan 101 = live, programs fan 20 = live. Coordinate check tolerance is 1e-6 deg (6-decimal writer).

## Live (~09:14 MSK)
- /data/atlas.3996.geojson fff650b3, /atlas.4326.geojson = /data/atlas.4326.geojson = /atlas.wgs84.geojson a21e09b8, manifest 05fa8cb0. Home c24e5823 unchanged; /api/health ok.
- 255 byte-identical copies synced on Zo. Site repo 105 copies, Dataset 15 copies.

## Still held for owner
RAIL-009 coordinates, ICE-054/055 route-text geometry, PORT-123/164, ICE-010/011/012/013/029/030, Bergen LANE-026, UM Sydney lat/lng swap.
