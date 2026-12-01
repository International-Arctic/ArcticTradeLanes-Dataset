# GIS Quality Loop 2026-12-01 18:35 MSK

- Drift/health 18:35 MSK: none. ATL / 200 c24e5823, /api/health ok; live 3996 812c94d7, 4326 efe09157, manifest bfe470dc (= 18:11 baseline). UM /api/stats.json geoPinned 1169 / peopleOnMap 903; /api/people.json 901 entries, 26 null coords.
- Shipped (gated, live 18:39 MSK): ARC-FAC-361 Maritime Industrial Cluster Kirkenes AS (org 919061847) pin 69.7225/30.0565 -> 69.7271258/30.0386922 (~858 m).
  - 4-decimal schematic pin -> registered business address. Brreg Enhetsregisteret API enheter/919061847: forretningsadresse "c/o Kimek AS, Storgata 4, 9900 Kirkenes", kommune 5605, not bankrupt/not in liquidation.
  - Geocode: Kartverket address register ws.geonorge.no/adresser/v1 (EPSG:4258) Storgata 4A, gnr 27 bnr 44 -> 69.72712581/30.03869221.
  - FLAG: Storgata 4B on same parcel is 76 m SW (69.72657661/30.03750339); Brreg gives no letter. kimek.no also gives Storgata 4.
  - Dataset 06c4ae3 (root + legacy data/arctic_industrial_facilities.csv; legacy copy is otherwise stale since Oct, only the 361 row edited).
- Gate (Zo atlas-proj/_sync_gen_1835.py = 1811 pattern, REV0 04f6b4a, REV1 06c4ae3, PIDS FAC-361, FILES +FAC, MANUAL {}; both builds from canonical atlas-proj with ref/ne_10m_land.geojson): PASS.
  - 1317 feats, order same, geom_diffs [ARC-FAC-361], 2 prop diffs (sources, verified) traced to 06c4ae3, extra [].
  - lanes 25/25 water-routed, land 3749.0/3749.0, prog fan 20/20, ship fan 101/101, port_geom [].
  - 255 copies / 51 dirs on Zo. New live: 3996 aa96600d, 4326 8bbc855b, manifest c42479c0.
- New duplicate finding (no change): ARC-PORT-031 Lavna Coal Terminal and ARC-PORT-164 Murmansk coal terminal 'Lavna' share the same pin 69.0341207/33.0244586 and the same project/operator -> duplicate record like 074/123. 164 is not live (rebuild includes it in place of 123). Fold into the pending 123/164 decision.
- Next leads: FAC-313 (Statlig beredskapshub, 69.7300/30.0410) and FAC-314 KILA (Brreg 986879781 address "Sydvaranger Industriområde", 69.7220/30.0550) rounded Kirkenes pins; PORT-052 Grays Bay pinned at bay centre (needs NIRB project-description port site); PORT-166 EMO row at Anadyr town 4-dec pin, ~760 m from PORT-044.
