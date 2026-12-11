# GIS Quality Loop 2026-12-11 11:04 MSK

- Drift before publish: none. Live atlas 3996 e1e73549 / 4326 de820607 / manifest 54046427 (= 10:49 MSK publish of ARC-PROG-507), 1320 features; /api/health ok. UM stats geoPinned 1515 / peopleOnMap 1177; bundle index-Bjca_7IV.js.
- Pin win: ARC-PROG-513 NUKIGA — Greenland-Denmark Arctic Innovation & Entrepreneurship Network. Pin 56.1629/10.2039 -> 56.0608630/10.1660900 (~11.59 km S).
  - Old pin was an Aarhus city-centre point (OSM Nominatim reverse: 36A Livøsmøgen, Aarhus 8000), not the organisation's registered address.
  - Registered address of Foreningen NUKIGA, CVR 40393366: C/O NUKIGA, Nymarksvej 18E, 8320 Mårslet (Aarhus Municipality), per CVR mirrors https://www.proff.dk/firma/foreningen-nukiga/m%C3%A5rslet/medlemsorganisationer/0O1RPYI10PU , https://ownr.dk/companies/public-profile/40393366 (address registered 15-01-2026) and https://cvrindex.dk/virksomheder/foreningen-nukiga-40393366 .
  - New pin: OSM node/342044944, addr:housenumber 18E, addr:street Nymarksvej, addr:postcode 8320, source=Danmarks Adresseregister, 56.0608630/10.1660900.
  - Not co-sited: no other atlas point within 3 km of the new pin, and none within 0.8 km of the old pin except ARC-PROG-513 itself.
- Dataset 0ee84ea: entrepreneur_programs.csv, ARC-PROG-513 latitude/longitude/sources/last_verified only.
- Gate: canonical Zo atlas-proj (ref/ne_10m_land.geojson present), build_atlas.py --dataset/--out into /tmp/gis1211_1104. Base rebuilt from Dataset 3ee8867, try from 0ee84ea. Rebuild-vs-rebuild: only ARC-PROG-513 geometry plus sources/verified. Publish gate PASS: 1320 features, order same, geometry diffs [ARC-PROG-513] only, property diffs sources/verified traced to 0ee84ea, lanes 25/27 water_routed unchanged, land_km 3749.0 unchanged, prog_fan 19/19, ship_water_fan 101/101, port geometry unchanged.
- Published about 11:10 MSK. Live https://arctictradelanes.com/data/atlas.3996.geojson md5 90a07553, 4326/wgs84/atlas.geojson 687bac36, manifest 45c2bdf8. PROG-513 live coordinates [10.16609, 56.060863]. Served copies synced on Zo: 105 copies in 21 dirs.
- Not moved: ARC-PROG-492 Qillaq Innovations (Cambridge Bay; operator street address "6 Zebra" on the GN NNI registry, but no geocodable point found this cycle). ARC-FAC-382 Rovnoye shares its CSV coordinate with ARC-PROG-708; live PROG-708 carries a co_site_nudge, so left for a later check.
- Left parked, not re-raised: Homer ARC-PORT-067, FAC-381 Sukhodol, FAC-391, UM Sydney speaker swap, Issue #62 reply.
