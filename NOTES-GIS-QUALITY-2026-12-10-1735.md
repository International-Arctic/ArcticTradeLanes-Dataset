# GIS Quality Loop 2026-12-10 17:35 MSK

- Drift: none. Live atlas 3996 daa9a119 / 4326 0f8d5611 / manifest 93139535 (same as the 17:16:49 MSK publish); ATL /api/health 200. UM /api/stats.json geoPinned 1515 / peopleOnMap 1177; bundle index-Bjca_7IV.js.
- No pin moved, no publish. Soft-precision (2-4 dp) Russian/Arctic SHIP/FAC rows outside the exhausted list were screened:
  - ARC-FAC-336 Kola Fairway (Kolsky Farvater, OOO "KF"): metadata-only. The operator site kolafairway.ru gives the office as 183052 Murmansk, pr. Kolsky 110-A (EGRUL legal address the same, INN 5190051232). That is OSM building way/43989105 (68.9286163/33.1177184), ~6.57 km SSE of the pin. The pin stays on the commercial port (68.9841/33.0610) because the row models the port-agency service, and no operator map placemark could be read (kolafairway.ru and rosatomflot.ru fetches failed from both the box and Zo). Office-vs-port choice left for review.
  - ARC-SHIP-052 Kolskaya verf: still no land plot published (ERDC: construction from 2027 after the plot is formalized). Blocked.
  - ARC-FAC-343 Tasiilaq: the kort.nunagis.gl REST catalogue has no address-register service (only a town/settlement geocoder), so there is still no building-level point. Blocked.
  - ARC-FAC-328 Murmansk LNG (postponed/planned; no official project-site source), ARC-FAC-346 (program row at Atomflot), ARC-FAC-347/354/370/397 (program/corridor anchors): skipped under the pin rules.
