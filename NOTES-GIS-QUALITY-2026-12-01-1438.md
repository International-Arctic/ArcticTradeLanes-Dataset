# GIS Quality Loop 2026-12-01 14:38 MSK

- Drift (pre-ship, 14:39 MSK): none. ATL / 200 c24e5823; /api/health ok; /data/atlas.3996 6e1c7044; /atlas.4326 e2ee044b; manifest 06fef4a9. UM bundle index-DqH8Mttq.js, /api/stats.json geoPinned 1169 / peopleOnMap 903.
- Scan: 32 live Point features with <=2-decimal coords (list in this cycle's log). Checked FAC-365 Port Alliance (68.98/33.07 already on MCSP works way 101176537, ~30 m from MCSP office Portovy proezd 19 -> no move). PROG-594 Nuuk MoU pin is a parking lot in Nuuk Centrum; Sikuki official container terminal = Issortarfimmut 1 / Umiarsualiviup Qeqertai (lead for later).
- Shipped: ARC-PROG-557 Glacies Technologies NRCan demo at B2Gold Goose Mine.
  - 65.33/-108.45 -> 65.5423222/-106.4850000 (~94 km E). Old pin was a rounded value WEST of the licensed Back River Project Area (65d29'-66d42'N, 106d11'-107d50'W).
  - Source: Nunavut Water Board Type A Water Licence 2AM-BRP1831 (Amendment No. 1), Part A Scope table: Goose Main Camp Site 65d32'32.36"N 106d29'6"W (public.nwb-oen.ca registry PDF, saved nwb.pdf). Corroborated by Canada Gazette II SOR/2020-109 (Goose Property = pits, mill, camp hub) and NRI 2017 compendium Goose Camp 65d32.701'/106d25.718' (~2.7 km).
  - Also appended sourcing note to sources and last_verified 2026-12-01.
- Gate (Zo atlas-proj/_sync_gen_1438.py; builds /tmp/atl_base_1438 @7241683 vs /tmp/atl_try_1438 @c7af724 from canonical atlas-proj, ref/ne_10m_land.geojson present): PASS. 1317 feats, order same, geom diff only PROG-557, 2 prop diffs (sources, verified) traced to c7af724, lanes 25/25 water-routed, land 3749.0, prog fan 20/20, ship water fan 101/101, no port geometry changes, no HELD rebuild diffs.
  - Applied 14:42 MSK, 255 copies / 51 dirs on Zo. Live: 3996 f8d1e749, 4326 16425e5e, manifest b710d867.
- Commits: Dataset c7af724 (CSV) + atlas sync commit; ATL atlas sync commit (see report).
- Next leads: PROG-594 (Sikuki container terminal, Issortarfimmut 1), PROG-284 Graphite Creek (needs official NI 43-101 / USACE coords), PROG-716 Bilibino plant, PROG-589 Khibiny campsite, FAC-354/370 schematic, SHIP-029 unverified.
