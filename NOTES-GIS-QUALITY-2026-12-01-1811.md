# GIS Quality Loop 2026-12-01 18:11 MSK

- Drift check at 18:12 MSK: none. ATL / 200 c24e5823; /api/health ok. Live atlas matched the 17:39 baseline (3996 77fdb3a8, 4326 06062d26, manifest b70175e8). UM /api/stats.json geoPinned 1169, peopleOnMap 903. /api/people.json has 901 entries: 26 with null coords, 0 at null island, 0 out of range.
- ARC-PORT-074 / ARC-PORT-123 (lead 1): this is a duplicate record, not a mis-pin.
  - Both are the same planned City of Kotzebue Cape Blossom port (MARAD PIDP grant 693JF72444063 of $2,455,485; Denali Commission $2M Road & Port Phase II).
  - Both sit on the same sourced site pin (Cape Blossom GNIS 1412717 / OSM node 5908987347, 66.7341667/-162.4950000).
  - Both carry the same UN/LOCODE USOTZ in the Dataset (123 was fixed USKOT->USOTZ in a5fe1af on 2026-11-09).
  - build_atlas.py soft-dedupes 123 (duplicate_unlocode_coord, keeps 074). The rebuild therefore lacks 123 and has ARC-PORT-164 Lavna instead, still at 1317. Live keeps the old 123 and lacks 164; this was "held back" in earlier cycles.
  - Live 123 still showed USKOT, which is Kotlik AK, a different village.
- Shipped (gated properties-only, live 18:2x MSK): live ARC-PORT-123 unlocode USKOT->USOTZ, traced to Dataset a5fe1af. Coordinates unchanged.
  - Dataset 82be71f adds a DUPLICATE-of-074 flag to the 123 sources (not an atlas prop).
- Gate (atlas-proj/_sync_gen_1811.py; base aa0203f / try 82be71f; both builds from the canonical atlas-proj with ref/ne_10m_land.geojson present, each 1317 features, no rebuild-vs-rebuild diffs): PASS.
  - The value goes in through a MANUAL entry because 123 is absent from rebuilds. The entry is checked to be changed by a5fe1af and to equal the REV1 value.
  - 1317 features, order same, geom_diffs [], 1 prop diff (123 unlocode).
  - lanes 25/25 water-routed, land 3749.0/3749.0, prog fan 20/20, ship fan 101/101, port_geom [].
  - 255 copies in 51 dirs.
  - New live: 3996 812c94d7, 4326 efe09157, manifest bfe470dc.
- Pending decision (not a blocker): remove or merge the live 123 duplicate and publish 164 Lavna. This changes the live feature set (count stays 1317, but the id set changes).
