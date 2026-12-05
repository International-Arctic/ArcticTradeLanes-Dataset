# 2026-12-05 — Chernogorsky GOK + UAE Arctic entities

Additive only. No existing row edited except the bearing string inside the new ARC-FAC-401 row itself.

| id | layer | what | coords | conf |
|----|-------|------|--------|------|
| ARC-FAC-401 | industry | Chernogorsky GOK — Chernogorskoye Cu-Ni-PGM mine + concentrator, Phase 1 commissioned 2026-12-02 | 69.2171, 88.2915 | 92 |
| ARC-FAC-402 | industry | DP World Group — Jebel Ali HQ area; Rosatom NSR container JV | 24.9805, 55.0599 (venue_approx: port area) | 90 |
| ARC-PROG-735 | programs | Emirates Polar Programme (EPP) — UAE national polar programme, Abu Dhabi secretariat | 24.4539, 54.3773 (venue_approx: Abu Dhabi city) | 88 |

Name disambiguation carried in each row's `sources`/`status`: ARC-FAC-401 is distinct from ARC-FAC-347 (Nornickel Norilsk PGM cluster row, Norilsk centroid 69.3492/88.2026, ~15.1 km NNW) and from the unrelated Chernogorskoye oil field in Khanty-Mansi AO (OSM node 12755484971, 61.4179/76.9488).

Verification: primary reports (Kremlin transcript of the 2026-11-30 Putin–Bazhaev meeting; Reuters 2026-12-02 launch report; Mining.com 2026-11-30; Interfax/RBC/TASS coverage) plus Rosatom and EPP official pages; coordinates anchored to OSM admin centroids (Norilsk node, Jebel Ali Port node, Abu Dhabi city node) rather than to any single media figure. Facility is not asserted to be sanctions-designated.

Atlas rebuilt: 1320 features (ports 155, cities 103, shipyards 69, programs 714, airports 10, industry 111, rail 14, lanes 27, tankers 51, icebreakers 55, rescue 7). Gates: facility-dedupe OK, unresolved_lane_waypoints 0, 22-language fact pages + routes manifest rebuilt (29,415 URLs).

Note: `arctic_reference.csv` still holds only the eight Arctic states, so an AED-first currency ordering cannot be expressed in this repo's reference layer yet.
