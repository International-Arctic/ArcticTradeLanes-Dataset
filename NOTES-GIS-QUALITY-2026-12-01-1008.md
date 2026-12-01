# GIS Quality Loop 2026-12-01 10:08 MSK: ARC-RSC-003 Tiksi AKASTs procurement/contract sourcing (gated properties-only publish)

## Drift check (pre-change, 10:09 MSK): none
- ATL home c24e5823, /api/health ok, /data/atlas.3996.geojson cbce4b5a, /atlas.4326.geojson = /data/atlas.4326.geojson 8b896aa6, manifest 9e974333 (= 09:40 publish).
- UM bundle index-DqH8Mttq.js + index-gVH1dlrw.css unchanged; /api/stats.json geoPinned 1169, peopleOnMap 903.

## Change (Dataset d517b2c, live)
ARC-RSC-003 (arctic_rescue_centers.csv, CRLF kept, other rows byte-identical):
- status: PLANNED / DESIGN STARTED -> CONTRACTED / DESIGN & CONSTRUCTION.
- Source: EIS procurement 0373100046926000012 (customer FKU "Upravlenie kapitalnogo stroitelstva MChS Rossii"). Mirrors used: tenderdata.net/notice/0373100046926000012 and tenderguru.ru/tender/94032936; zakupki.gov.ru itself timed out from both the box and Zo.
  - Object: "Kompleksny obyekt dlya sovmestnogo razmeshcheniya arkticheskikh podrazdeleniy MChS Rossii, FMBA Rossii i Rosmorrechflota v p. Tiksi" (design, surveys, construction and equipment).
  - Initial maximum contract price RUB 4,064,756,690.77. This confirms the 4.07B figure, which was previously ulus-media only. Place of works: Bulunsky district, p. Tiksi.
  - Bids 2026-04-29 to 2026-06-11; results 2026-06-17 (1 bid, admitted).
  - Contract 1770767119726000021 dated 2026-06-30 with OOO SZ TREST at RUB 4,064,656,690.77, term to 2028-12-08; 1 amendment (last 2026-10-12).
- confidence 80 -> 85, last_verified 2026-12-01.
- Pin 71.64,128.86 stays a rounded settlement-level pin. The land plot is only in the tender GPZU/EGRN attachments, which can't be fetched (zakupki unreachable). Not moved.

## Gate (Zo atlas-proj/_sync_gen_1008.py, 0940 template; clean clones b12e185 base / d517b2c try)
- Rebuild vs rebuild: only ARC-RSC-003 properties differ. Nothing was held back.
- Result vs live: 1317 features, same IDs and order, 0 geometry diffs. 4 traced property diffs (status, sources, confidence, last_verified @d517b2c), 0 extra, 0 port geometry diffs. Lanes 25/25 water-routed, land km 3749.0 = live, ship water fan 101 = live, programs fan 20 = live.

## Live (~10:15 MSK)
- /data/atlas.3996.geojson aa42564e, /atlas.4326.geojson = /data/atlas.4326.geojson = /atlas.wgs84.geojson 4661b0bb, manifest bb657127. Home c24e5823 unchanged; /api/health ok.
- 255 byte-identical copies synced on Zo. Box repos: Arctic-Trade-Lanes 105 copies, Dataset 15 copies.
