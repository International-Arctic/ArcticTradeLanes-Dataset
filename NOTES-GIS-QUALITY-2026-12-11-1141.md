# GIS Quality Loop 2026-12-11 11:41 MSK

- Drift before publish: none. Live atlas 3996 90a07553 / 4326 687bac36 / manifest 45c2bdf8 (= 11:10 MSK publish of ARC-PROG-513), 1320 features; /api/health ok. UM stats geoPinned 1515 / peopleOnMap 1177; bundle index-Bjca_7IV.js.
- Pin win: ARC-PROG-335 Tribal Resources Investment Corporation (TRICORP). Pin 54.3150/-130.3208 -> 54.3141651/-130.2672279 (~3.48 km E).
  - Old pin was a Prince Rupert downtown point (OSM Nominatim reverse: Art Studio, 309 McBride Street, Prince Rupert), not the TRICORP office.
  - Head office: 100 Grassy Bay Lane, Prince Rupert, BC V8J 3T1, per official https://tricorp.ca/contact/ and the City of Prince Rupert directory https://www.princerupert.ca/index-pages/directory-listings/tricorp . TRICORP moved into its Grassy Bay building in Sept 2013 (The Northern View 2013-09-01).
  - New pin: BC Address Geocoder https://geocoder.api.gov.bc.ca civic-number match for "100 Grassy Bay Lane, Prince Rupert, BC" (score 99, isOfficial=true, locationDescriptor=parcelPoint, locationPositionalAccuracy=high), 54.3141651/-130.2672279. The point falls on OSM building way/1268439298, which carries addr 100 Grassy Bay Lane (currently tagged Petro-Canada convenience store).
  - Not co-sited: no other atlas point within 5 km of the old or new pin; non-stacked program pin.
- Dataset 58191b0: entrepreneur_programs.csv, ARC-PROG-335 latitude/longitude/sources/last_verified only.
- Gate: canonical Zo atlas-proj (ref/ne_10m_land.geojson present, lane_route available), build_atlas.py --dataset/--out into /tmp/gis1211_1141. Base rebuilt from Dataset 6b41027, try from 58191b0. Rebuild-vs-rebuild: only ARC-PROG-335 geometry plus sources/verified. Publish gate PASS: 1320 features, order same, geometry diffs [ARC-PROG-335] only, property diffs sources/verified traced to 58191b0, lanes 25/27 water_routed unchanged, land_km 3749.0 unchanged, prog_fan 19/19, ship_water_fan 101/101, port geometry unchanged.
- Published 11:52:07 MSK. Live https://arctictradelanes.com/data/atlas.3996.geojson md5 17ebeb85, 4326/wgs84/atlas.geojson b2c1f7ce, manifest 173ebffb. PROG-335 live coordinates [-130.267228, 54.314165]. Served copies synced on Zo: 105 copies in 21 dirs.
- Screened, not moved:
  - ARC-PROG-492 Qillaq Innovations (Cambridge Bay): GN NNI registry lists "6 Zebra", but no Zebra street/lane exists in OSM (Cambridge Bay map extract), the NRCan geolocator, or the hamlet street lists. The operator's own contact page qillaq.ca/contact gives "18 Koihok Maghagak Rd" (hamlet directory agrees), but no civic address point for #18 is available (OSM/NRCan only have the street and #16). Address conflict plus no authoritative point, so not moved.
  - ARC-FAC-382 Rovnoye: live FAC-382 is co-sited with ARC-PROG-708 (co_site_ids), and PROG-708 carries co_site_nudge, so skipped.
  - ARC-PROG-610 NOVINOR (Val-d'Or, 1070 3e Avenue Est): only an OSM address-interpolation line (way/175295807, 1058-1100) is available, about 226 m from the pin; no civic point.
- ARC-FAC-336 sources note (Dataset 942af91) is still not in the live atlas (live verified 2026-09-08). Metadata only; not published on its own.
- Left parked, not re-raised: Homer ARC-PORT-067, FAC-381 Sukhodol, FAC-391, UM Sydney speaker swap, Issue #62 reply, FAC-002 draft-plan pin.
