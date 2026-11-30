# GIS Quality Loop 2026-11-30 14:04 MSK

- Drift: none (ATL home c24e5823, /data/atlas.3996.geojson 6f1a2927, /data/ports.csv c6e72709, /api/health ok; UM index-DqH8Mttq.js, geoPinned 1148 / peopleOnMap 892, people.json 890 rows, 26 null coords).
- ARC-PORT-112 Bolungarvík: city_id NULL -> ARC-CITY-063 Isafjordur. Wikidata Q891664 (Bolungarvík) P131=Q1798343 -> Q727267 Westfjords Region; Q106896 (Ísafjörður) P131=Q291780 -> Q727267 (fetched 2026-11-30). Pin to city row 10.9 km.
- ARC-PORT-128 Indiga: city_id blank -> ARC-CITY-064 Varandey. Wikidata Q3798263 (Indiga) P131=Q4457328 -> Q1364436 Zapolyarny District -> Q2164 Nenets AO; Q3327106 (Varandey) P131=Q1364436 (fetched 2026-11-30). Only city row in that district/okrug.
- Metadata-only, coords unchanged; root ports.csv and data/ports.csv updated identically (LF). Atlas port features carry no city_id, so no atlas change.
- Lead review, no change: ARC-PORT-045 Ambarchik -> ARC-CITY-007 Tiksi is consistent with the region-level convention (Wikidata Q2629730: Nizhnekolymsky District, Sakha Republic; Tiksi row region = Sakha Republic). 041-044/048/166 -> Pevek (Chukotka) and 039 -> Iqaluit (Nunavut) are region-consistent too; a finer link would need new city rows (Anadyr, Rankin Inlet). Each new row adds a cities-layer atlas feature (1317 -> 1318), so this needs the owner's OK before any gated rebuild.
