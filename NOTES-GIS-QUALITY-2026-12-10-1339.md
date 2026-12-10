# GIS Quality Loop — 2026-12-10 13:39 MSK (metadata-only, nothing published)

Drift at 13:40 MSK: none. Live atlas md5 3cfbde16 (3996) / 00550691 (4326) / 671b281c (manifest, generated 2026-12-09T15:46:18Z = 18:46 MSK); 1320 features; /api/health ok.
UM: index-Bjca_7IV.js; /api/stats.json geoPinned 1515 / peopleOnMap 1177.

## Change: ARC-FAC-352 cross-reference update (metadata-only)
- ARC-FAC-352 is the quarantined duplicate of ARC-FAC-005 (Buksefjord hydropower expansion). lat/lon are blank, so it has no atlas feature.
- Its `sources` described FAC-005 at the GEM/WD point 63.9211/-50.8909. FAC-005 was re-pinned on 2026-12-09 (gis-loop-1209-1507)
  to 63.983333/-50.2. That point is the official Government of Greenland Planportal HP_ID 06.b-2 new-station site per the NunaGreen VVM
  change notice (https://www.eib.org/attachments/registers/238128259.pdf). I added a note with this, and last_verified is now 2026-12-10.
  Root and data/ copies are synced. Coordinates, count and atlas are unchanged, so there is no publish and the gate was not needed.

## FAC-391 (Provideniya hub, 10:09 cycle patch): never went live and is not committed
- Re-running the 10:09 gate (_sync_gen_1210_1009.py dry) gives **GATE FAIL**. Moving FAC-391 onto the ARC-PORT-043 harbour point
  triggers the builder co-site nudge. FAC-391 gains display_offset/position_anchor/co_site_ids and renders at -173.199199/64.406389,
  not at the CSV point. ARC-PORT-043 gains co_site_ids. None of these is a committed CSV property, so under the gate rules
  it is not publishable. Left unpublished; needs a decision from Aleksei on whether builder-derived co-site properties may be allowed.

## Leads checked, no sourced pin move
- ARC-FAC-339 Jan Mayen CLS: Space Norway (2026-01-20) gives no site. Lovdata FOR-2010-11-19-1456 §2 exempts only the Olonkinbyen/
  met station/airfield activity area and a small Kvalrossbukta area. The landing site is unpublished, so the pin is unchanged.
