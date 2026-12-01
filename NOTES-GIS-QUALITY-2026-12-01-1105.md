# GIS Quality Loop 2026-12-01 11:05 MSK: ARC-FAC-325 Paltamo biomethanol plant pin fix (gated cherry-pick publish)

## Drift check (pre-change, 11:05 MSK): none
- ATL home c24e5823, /api/health ok, /data/atlas.3996.geojson aa42564e, /atlas.4326.geojson 4661b0bb, manifest bb657127 (= 10:08 publish).
- UM bundle index-DqH8Mttq.js; /api/stats.json geoPinned 1169, peopleOnMap 903 (unchanged).

## Change (Dataset f768fd8, live)
| id | old pin | new pin | moved | anchor |
|---|---|---|---|---|
| ARC-FAC-325 Northern Green Fuels Oy Paltamo biomethanol plant (Project Hybrid) | 64.4058,27.8370 (OSM Nominatim reverse: residential street Harjutie, way 229639931, in Paltamo village) | 64.3944,27.9191 | 4.14 km ESE | Interior of block 301, about the area-weighted centre of asemakaava blocks 297-301 (Biotuotetehtaan asemakaava). The blocks lie between Vt 22 Kajaanintie and railway 531. |

Sources (official, Paltamo municipality):
- https://www.paltamo.fi/tyo-ja-elinkeinot/investoi-paltamoon/paltamon-biometanolilaitos.html : Energy Land Finland Ky (Saato Energia) planning reservation of about 50 ha. Site map: biometanolilaitos-suunnitteluvaraus.png.
- https://www.paltamo.fi/media/kaavat/paltamo_kaavoituskatsaus-2026.pdf s.4.1.3: blocks 297-301 of the bioproduct-mill plan are reserved for the biomethanol plant; start target 2028.
- https://www.paltamo.fi/media/investoi-paltamoon/investoi_paltamoon_esite.pdf p.2: map of blocks 297-301 between Kajaanintie and the railway, with plot areas.
- https://www.paltamo.fi/media/kaavat/biotuotetehtaan-ak-voimassa/biotuotetehdas-ak_hyvaksytty.pdf : the plan, approved by the municipal council on 3.6.2019 s.29.

Method: the plan was georeferenced onto OSM Vt 22 way 38292963 (Hautaniementie junction node 178366395), railway way 1429567909 and Kylänpurontie. The road-to-rail strip width ratio cross-checks (plan 2.05 vs OSM 1.96). Precision is about ±150 m. The plant has no OSM feature yet because it is not built. LF line endings were kept. The row is mirrored in the ATL repo data/ and dataset/ CSVs.

## Gate (Zo atlas-proj/_sync_gen_1105.py, from the 1037 template; build_atlas.py with ref/ne_10m_land.geojson; clean clones 315ad8f base / f768fd8 try)
- Rebuild vs rebuild: only ARC-FAC-325 differs. Nothing was held back.
- Result vs live: 1317 features, same IDs and order. The only geometry diff is ARC-FAC-325. 2 traced property diffs (sources and verified @f768fd8), 0 extra, 0 port geometry diffs. Lanes 25/25 water-routed, land km 3749.0 = live, ship water fan 101 = live, programs fan 20 = live. GATE PASS.

## Live (~11:25 MSK)
- /data/atlas.3996.geojson 4ddc3dcd; /atlas.4326.geojson = /data/atlas.4326.geojson = /atlas.wgs84.geojson e9ee552e; manifest 5f858d64. Home c24e5823 unchanged; /api/health ok.
- 255 byte-identical copies synced on Zo. ATL repo 04766a8 (105 atlas copies + 2 CSV mirrors); Dataset 15 atlas copies.

## Still held for owner
RAIL-009, ICE-054/055 route-text move, PORT-123/164, ICE-010/011/012/013/029/030, Bergen LANE-026, UM Sydney lat/lng swap, SHIP-034/058 duplicate question, SHIP-052 pin.
