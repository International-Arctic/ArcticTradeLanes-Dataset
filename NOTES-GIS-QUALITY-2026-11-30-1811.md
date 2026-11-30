# GIS Quality Loop 2026-11-30 18:11 MSK: ARC-RAIL-014 anchor + official_url QA

## Drift check: none
- ATL home c24e5823, /api/health ok, /data/atlas.3996.geojson 8fc5232b, /atlas.4326.geojson 0436276a (same as 17:35).
- UM /api/stats.json geoPinned 1148, peopleOnMap 892; bundle index-DqH8Mttq.js.

## Applied to rail_corridors.csv (Dataset only; LF line endings kept)
- ARC-RAIL-014 Second Severomuysky Tunnel: pin moved from 56.6957,113.7603 to 56.1940575,113.5412105, a move of 57.4 km.
  - The new point is the eastern end of OSM way 30726778 "Северомуйский тоннель" (railway=rail, tunnel=yes, wikidata Q1520900), i.e. the existing tunnel's eastern portal. It is 3.2 km from Severomuysk village (OSM node 658227409) and 0.18 km from OSM node 2897435936, the memorial "В честь открытия Северомуйского тоннеля (2003 г.)".
  - mintrans.gov.ru/press-center/news/12772 (22-Jun-2026) says the new tunnel runs parallel to the existing one, to its right in the west-to-east direction, and that construction starts from the eastern portal. The exact SMT-2 portal coordinates are not published, so this is an anchor at the existing eastern portal.
  - The old pin was 59.3 km from Severomuysk and matched no named place.
- official_url: tunnel2.ru now serves a registrar placeholder ("Сайт в процессе разработки", i7.ru). It is replaced by mintrans.gov.ru/press-center/news/12772. Added sources: Mintrans 12946 (02-Sep-2026; 4 TBMs for the East and West portals) and kremlin.ru 80672 (02-Sep-2026).

## Not live yet
- The ATL atlas still has the old RAIL-014 pin. This change goes live at the next gated cherry-pick rebuild. That rebuild may change only RAIL-014's geometry, plus traced properties from 8d3d764 (the RAIL-012 city) and this commit.
- RAIL-012 (597 km) and RAIL-011 (6.2 km) are still open as leads. RAIL-009 is owner-held.
