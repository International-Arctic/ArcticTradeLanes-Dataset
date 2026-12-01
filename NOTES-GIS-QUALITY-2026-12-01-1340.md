# GIS Quality Loop 2026-12-01 13:40 MSK

- Drift (pre-ship): none. ATL / c24e5823, /api/health ok, /data/atlas.3996 6300a7c8, /atlas.4326 898956b1, manifest a15d883a. UM bundle index-DqH8Mttq.js, /api/stats.json geoPinned 1169 / peopleOnMap 903 (UM host unicornsmap.com).
- Shipped: ARC-SHIP-034 Hyundai Heavy Industries (Arctic), Ulsan.
  - Moved 35.5000/129.3900 -> 35.5221718/129.4455523, about 5.6 km ENE.
  - The old pin was a rounded value in Jangsaengpo-dong, Nam-gu (Nominatim reverse gave parking way 1587332182). That is off the yard and outside Dong-gu.
  - Official source: hd-hhi.com company overview and contact page give the shipyard address as 1000 Bangeojinsunhwan-doro, Dong-gu, Ulsan 44032.
  - The new pin is the centroid of OSM way/299765722 (landuse=industrial 현대중공업, wikidata Q483231, Dong-gu, bbox 35.5006-35.5436/129.4274-129.4540). That is the same point as ARC-SHIP-058.
  - Neither OSM nor Nominatim has a house-number point for No. 1000, so the yard centroid was used.
  - The features are kept separate and cross-referenced; the duplicate decision is still pending.
- Gate (Zo atlas-proj/_sync_gen_1340.py, rebuilt f070e3a vs 9d54c07 from the canonical atlas-proj, ref/ne_10m_land.geojson present): PASS.
  - 1317 features, order unchanged. The only geometry diff is SHIP-034; 0 property diffs.
  - Lanes 25/25 water-routed, land 3749.0, prog fan 20/20, ship water fan 101/101, no port geometry changes.
  - Applied 13:48 MSK; 255 copies synced on Zo.
  - Live: 3996 6e1c7044, 4326 e2ee044b, manifest 06fef4a9.
- Commits: Dataset 9d54c07 (CSV + dataset/ copy, md5 4386ffd2), then atlas copies + notes. ATL edcc582 (105 atlas copies + 2 CSVs).
- Leads checked, not shipped:
  - FAC-321 ETFuels Näätäaapa: the YVA programme (ymparisto.fi) has two alternative plant sites, VEA and VEB, shown on maps only, with no coordinates. The site is undecided, so the swamp pin stays.
  - FAC-374: the pin is already the official GAM SIA DMS.
- GitHub: no outside issues, PRs or comments since 2026-12-01 13:00 MSK on either repo.
