# GIS Quality Loop 2026-12-02 09:43 MSK

- Drift/health 09:44 MSK: none. ATL / 1ab6062e, 3996 d1a2128b, 4326 a36d7fb5, manifest 5749c56a, /data/ports.csv 91418f13 (= 0909 state); /api/health ok.
- UM: bundle index-DqH8Mttq.js unchanged; stats geoPinned 1169 / peopleOnMap 903; people.json 901 entries, 26 null coords. No change.
- Win: ARC-FAC-308 Evenes Industrial Seaport 68.4940/16.6650 -> 68.4670230/16.7686309 (~5.20 km ESE).
  - Source: evenes-seaport.no (official): owner of cadastres 14/6, 14/10, 14/13, 14/14, 14/17 Evenes (being merged), 300,000 m2, Nerveien 251 8534 Liland.
  - Kartverket eiendom API kommune 1853 gnr 14 bnr 6: main teig lokalid 195468574 ~237,500 m2, centroid inside. bnr 10/13/14/17 return no teig.
  - Kartverket address Nerveien 251 = 68.4645803/16.7755436 (gnr 14/6) = ARC-PORT-126 pin (same EIS). Kept separate, cross-referenced (~393 m apart).
  - Dataset f0e1ec2 (arctic_industrial_facilities.csv + legacy data/ copy).
- Dead ends this cycle: zakupki (RSC-003) times out from Zo; PROG-298 hydropower.gl gives only reserved licence areas (Tasersiaq ~26,900 km2, Imarsuup ~25,300 km2; shapefile areas_reserved_for_hydropower_bid_round.zip), and the 7e study has no dam/powerhouse coordinates -> no site pin. NOTE: hydropower.gl says prequalification opened 24-Nov-2026 (PROG-298 status metadata lead).
- ARC-CITY-051: left as is (its pin is the Wikidata Q5598339 bay coordinate, distinct from PORT-052 by design).
- Gate (Zo atlas-proj/_sync_gen_0943.py from 0909 template; only PIDS/REV/tmp paths changed; REV0 2f2f29c, REV1 f0e1ec2): PASS.
  - Built from canonical atlas-proj (ref/ne_10m_land.geojson). 1317 feats, order same, geom_diffs [ARC-FAC-308] only, prop diffs only FAC-308 sources+last_verified (traced f0e1ec2), port_geom [], lanes 25/25 water-routed, land 3749.0/3749.0, prog fan 20/20, ship fan 101/101. No lane snapping (FAC, not a lane endpoint).
  - Published 09:51 MSK; 255 copies in 51 dirs. New live: 3996 9ddb2b0a, 4326 b792a1d3, manifest 0d0798c3. ports.csv untouched (91418f13). /api/health ok.
