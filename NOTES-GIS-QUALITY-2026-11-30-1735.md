# GIS Quality Loop 2026-11-30 17:35 MSK: rail_corridors.csv first pin QA

Layer: `rail_corridors.csv` (14 rows, atlas layer `rail`, count 14). Each pin was checked against the place named in its own `city` field, using OSM Nominatim (queried 2026-11-30). Live atlas copy checked: `/data/atlas.4326.geojson` md5 0436276a. Its ARC-RAIL coordinates match the CSV.

## Applied (metadata only, coordinates unchanged)
- ARC-RAIL-012 `city`: "Khandyga, Aldansky District" changed to "Khandyga, Tomponsky District". Source: OSM relation 7596162 (Хандыга, городское поселение Хандыга, Томпонский улус, Республика Саха (Якутия)). The atlas picks this up at the next gated rebuild as a traced property diff.

## Pin leads (NOT applied: need a sourced anchor and the atlas regression gate)
| id | CSV pin | named anchor (OSM) | distance |
|---|---|---|---|
| ARC-RAIL-012 | 57.3700, 137.6000 | Khandyga 62.6477939, 135.5750942 (relation 7596162) | 597.5 km |
| ARC-RAIL-009 | 62.8981, 135.3215 | Nizhny Bestyakh 61.9570660, 129.9113460 (way 153970303) | 297.4 km (30.7 km from Khandyga) |
| ARC-RAIL-014 | 56.6957, 113.7603 | Severomuysk 56.1721340, 113.5746150 (way 199249424) | 59.3 km |
| ARC-RAIL-011 | 61.8654, -121.2363 | Fort Simpson 61.8631427, -121.3542760 (relation 9495325) | 6.2 km |

Notes:
- ARC-RAIL-009: the coordinates were kept by owner decision on 2026-10-19, and the row is held for Aleksei. The pin sits about 30.7 km from Khandyga, not at Nizhny Bestyakh. This is flagged only.
- ARC-RAIL-012: the pin is south of the Yakutia corridor. The likely fix is the Khandyga hub named in the row. It needs a sourced terminal or bridge location (gtrksakha.ru 2026-09-02 mentions a combined bridge near Khandyga) before it goes through the gate.
- ARC-RAIL-014: the row names the eastern portal. The portal coordinate needs a source (RZD or tunnel2.ru) before any move. The `city` text also mentions the "Novaya Chara valley". This was not verified and is left unchanged.
- Rows 001-008, 010 and 013 are within the expected settlement or route areas named in their rows (no lead).
