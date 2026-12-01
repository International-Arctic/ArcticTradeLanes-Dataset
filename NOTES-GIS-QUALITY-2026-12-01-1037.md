# GIS Quality Loop 2026-12-01 10:37 MSK: ARC-SHIP-052 Kolskaya verf official sourcing + soft-pin flag (metadata-only)

## Drift check (10:38 MSK): none
- ATL home c24e5823, /api/health ok, /data/atlas.3996.geojson aa42564e, /atlas.4326.geojson = /data/atlas.4326.geojson 4661b0bb, manifest bb657127 (= 10:15 publish).
- UM bundle index-DqH8Mttq.js + index-gVH1dlrw.css unchanged; /api/stats.json geoPinned 1169, peopleOnMap 903.

## Change (Dataset 881b792; mirrored to Arctic-Trade-Lanes 602f2cc)
ARC-SHIP-052 (shipbuilding_facilities.csv + dataset/ copy, CRLF kept, other rows byte-identical):
- Added official sources: KRDV/ERDC news 2026-05-20 (https://erdc.ru/news/novyy-rezident-azrf-planiruet-postroit-v-murmanske-tsekh-po-proizvodstvu-malomernykh-sudov/) and Murmansk Oblast Ministry of Arctic Development and Economy 2026-05-20 (https://mininform.gov-murman.ru/info/news/568076/). Both say: OOO "Kolskaya verf" is a new AZRF resident under an agreement with KRDV. Plans: a 1,500 sq m shipbuilding workshop (~RUB 27M) with assembly, finishing and mechanical shops on the Kola Bay shore, outside the port zone, plus a slipway, quay wall and hydraulic works. Construction starts in 2027 after the land plot is formalized, with completion by 2031. GD is Sergei Shapovalov.
- Pin flag: no plot or address has been published. OSM Nominatim reverse geocoding (2026-12-01) of 69.0600/33.2000 returns locality "mys Chalmpushka" (node 3505465626, ~0.8 km) inside the industrial area of FGUP "82 SRZ MO RF", so the pin sits on a different, unrelated yard. Not moved: there is no sourced target yet.
- last_verified 2026-12-01; confidence unchanged (75).

## Gate (Zo atlas-proj/_sync_gen_1037.py, copied from _sync_gen_1008.py; clean clones 064a4a0 base / 881b792 try; ref/ne_10m_land.geojson present)
- Rebuild vs rebuild: 0 differences. Shipyard atlas features carry no sources/last_verified props, so this change is CSV-only.
- Result vs live: 1317 features, same order, 0 geometry diffs, 0 property diffs. Lanes 25/25 water-routed, land km 3749.0 = live, ship water fan 101, programs fan 20, 0 port geometry diffs. GATE PASS (dry). No publish needed: live atlas unchanged (aa42564e / 4661b0bb / bb657127).

## Other
- SHIP-029 Northern Marine Repair (Anchorage): web search still finds no such yard (only ATL's own pages and an unrelated NY firm). Stays UNVERIFIED.
- GitHub: no new outside activity since the last check (#62 last comment 2026-11-09; PR #63 2026-10-25; PR #16 2026-09-07).
