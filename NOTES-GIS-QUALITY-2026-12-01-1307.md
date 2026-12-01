# GIS Quality Loop 2026-12-01 13:07 MSK

- Drift (pre-ship): none. ATL / c24e5823, /data/atlas.3996 0f9e6951, /atlas.4326 78926bae, manifest 01a8adff, /api/health ok. UM /api/stats.json geoPinned 1169 / peopleOnMap 903, bundle index-DqH8Mttq.js.
- Shipped (dcce0eb): ARC-FAC-312 Kystutviklingssenteret and ARC-FAC-360 Sør-Varanger Energiklynge moved to 69.7274/30.0830, which is Nothing Hill, Dr. Palmstrøms vei 15, Kirkenes (gnr 27 bnr 9).
  - ARC-FAC-312: from 69.7275/30.0520, house at Fridtjof Nansens gate 16 (OSM Nominatim reverse node 2888644667). About 1.20 km E.
  - ARC-FAC-360: from 69.7270/30.0505, house at Haganesveien 2 (Nominatim node 2888646213). About 1.25 km E.
  - Sources:
    - Brønnøysund Enhetsregisteret (data.brreg.no): Sør-Varanger Utvikling AS, org 917790531. Forretningsadresse and underenhet 917891516 beliggenhetsadresse are both Dr. Palmstrøms vei 15, 9901 Kirkenes.
    - sorvarangerutvikling.no footer: "Besøk oss: Nothing Hill, Dr. Palmstrøms vei 15, 9900 Kirkenes".
    - Kartverket Geonorge adresse-API: address point 69.727410/30.083043 (EUREF89).
    - SVU is the operator named in both rows; ARC-FAC-312 key_benefits already cites the VR centre at Nothing Hill.
- Gate (_sync_gen_1307.py, rebuild 0d91ee9 vs dcce0eb from the canonical atlas-proj with ref/ne_10m_land.geojson): PASS.
  - 1317 features. The only geometry diffs are FAC-312 and FAC-360, plus 4 traced properties (sources and verified @dcce0eb).
  - Lanes 25/25 water-routed, land 3749.0 km, fans 101/20, port geometry unchanged.
  - Applied 13:13 MSK; 255 copies synced on Zo.
  - New live hashes: 3996 6300a7c8, 4326 898956b1, manifest a15d883a.
- Noted, not fixed: in the ATL repo's data/ and dataset/ CSVs, ARC-FAC-312 key_benefits is truncated ("...countering depopulation"). The Dataset copy has "& sanctions-driven restructuring". The ATL row was edited at field level only.
- Not moved: ARC-FAC-361 Maritime Industrial Cluster Kirkenes AS. Its Brreg address is "c/o Kimek AS, Storgata 4", but Kartverket has only Storgata 4A and 4B (gnr 27 bnr 44). That is a c/o shell address, so it is a weak site.
- Not moved: ARC-FAC-313 Statlig beredskapshub. It is a 2026 budget line with no sited building.
