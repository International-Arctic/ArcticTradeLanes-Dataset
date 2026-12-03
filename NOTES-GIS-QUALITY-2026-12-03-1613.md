# GIS Quality Loop 2026-12-03 16:13 MSK
- Drift 16:13 MSK: none. ATL / 1ab6062e, health ok, 3996 b35f6624, 4326 b92a43ea, manifest 85cfafa0, 1317 feats. UM index-DqH8Mttq.js, stats geoPinned 1169 / peopleOnMap 903, people.json 901 (UM not touched).
- Shipped: ARC-PROG-247 Andoya Spaceport. Rounded 69.117,15.682 (inland, ~5 km E of the pads) -> 69.1084299,15.5892897, the area centroid of OSM Pad A (way/1372369263, aeroway=launchpad, operator=Isar Aerospace), ~3.80 km.
  - Official sources: andoyaspace.no/spaceport/nyttig-info-spaceport (PAD A + AIT in Borvagen, south of Nordmela); nfk.no area-plan notice 1871_202106 (Multiconsult for ASX, 02-Feb-2022; BN2 pads on Borvagneset).
  - Kartverket cross-checks: SSR Borvagen (bay, stedsnummer 139262) 69.10691,15.57813, ~0.6 km; address register Nordmelaveien 796 (gnr 34/184, the PAD A building-case address, Andoy kommune case 22/213 via Norsk Byggedata) 69.10722,15.59178, ~0.16 km.
  - Nearest other feature is ARC-FAC-376 (Bleik/Oksebasen, ~27 km), so no stacking.
  - Gate _sync_gen_1203_1613.py (REV0 11d3a25 REV1 2a43b45): PASS 1317, order same, geom_diffs [PROG-247], props city/sources/verified traced, extra [], port_geom [], lanes 25/25, land 3749.0/3749.0, prog fan 20/20, ship fan 101/101; ne_10m_land present.
  - Published 16:17 MSK: 255 copies / 51 dirs. Live 3996 a3057b16, 4326 4da6fdee, manifest 19d02fd7; home 1ab6062e unchanged.
  - Commits: Dataset 2a43b45 (data) + 10ccf30 (atlas sync, 15 files); ATL 078fb23 (105 atlas copies).
- Next candidates: FAC-316, FAC-385, PROG-734 (an areawide lease sale, so a point pin may be acceptable as-is), RAIL-013.
