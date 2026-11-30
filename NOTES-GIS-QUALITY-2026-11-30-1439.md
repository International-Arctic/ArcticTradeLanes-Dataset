# GIS Quality Loop 2026-11-30 14:39 MSK

- Drift: none (ATL home c24e5823, /data/atlas.3996.geojson 6f1a2927, /data/ports.csv c6e72709, /api/health ok; UM index-DqH8Mttq.js, geoPinned 1148 / peopleOnMap 892, people.json 890 rows, 26 null coords).
- ARC-PORT-158 Sortland Havn KF: city_id blank -> ARC-CITY-020 Narvik. Wikidata Q1821203 (Sortland) P131=Q48844 Sortland Municipality -> P131 Q50630 Nordland; Q59101 (Narvik) P131=Q1215658 Narvik Municipality -> P131 Q50630 Nordland (fetched 2026-11-30). Nearest Nordland city row (86.6 km; Bodø ARC-CITY-019 163.4 km).
- ARC-PORT-159 Hadsel Havn KF (Stokmarknes): city_id blank -> ARC-CITY-020 Narvik. Wikidata Q288577 (Stokmarknes) P131=Q484043 Hadsel Municipality -> P131 Q50630 Nordland. Nearest Nordland city row (103.5 km; Bodø 145.1 km).
- Region-level link only (same convention as 112/128/045); a finer Vesterålen link would need a new city row (parked for owner decision, adds an atlas feature).
- Metadata-only, coords unchanged; root ports.csv and data/ports.csv updated identically (LF). Atlas port features carry no city_id, so no atlas change.
- ARC-PORT-078 Finnafjörður: NOT filled. Wikidata Q16423834 (Finnafjörður) has no P131. Row operator lists both Langanesbyggð (Q1713264 -> Northeastern Region Q241551) and Vopnafjarðarhreppur (Q3182530 -> Eastern Region Q220663) as FFPD shareholders, so the admin region is ambiguous. Vopnafjörður ARC-CITY-101 (42 km) is Eastern Region; Akureyri ARC-CITY-014 would be the Northeastern Region option. Needs an official municipal-boundary source before linking.
- Remaining blank city_id: 7 (078, 129, 130, 161, 169, 171, 173); none has an existing city row in its Wikidata admin region (nearest same-country rows 440-1715 km away; 129 Canada nearest row is Greenland).
