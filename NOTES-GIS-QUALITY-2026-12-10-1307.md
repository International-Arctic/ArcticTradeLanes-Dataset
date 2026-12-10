# GIS Quality Loop — 2026-12-10 13:07 MSK (metadata-only, nothing published)

Baseline: live 1320 features, sha256 9fefb2fb (3996) / 6696a7a5 (4326); Dataset 42869be, ATL 454e3f7.

## A) ARC-PORT-074 / ARC-PORT-123 (exact shared pin -162.495, 66.734167)
- Same facility: both are the planned City of Kotzebue Cape Blossom deep-water port (MARAD PIDP 693JF72444063, $2,455,485;
  Denali Commission $2M Road & Port Phase II), same Cape Blossom site pin (GNIS 1412717 / OSM node 5908987347), same UN/LOCODE USOTZ.
  Neither row is the existing Kotzebue city dock / small boat harbor, so no sourced pin move applies.
- Change: cross-reference notes appended to `sources` of both rows (ports.csv + legacy data/ports.csv). No delete/quarantine
  (count 1320 unchanged; merge pending Aleksei). `sources` is not an atlas property for ports, so there is no atlas diff.

## B) ARC-LANE-021 / ARC-LANE-022 typical_distance_nm (580 / 850; geodesic ratio 6.06 / 6.39)
- No official / port-authority / academic route distance found, so typical_distance_nm is unchanged.
  - 021 Oulu -> Murmansk: NGA Pub. 151 (11th ed., https://msi.nga.mil/Publications/DBP) gives Oulu -> Skagens Odde 979 nm alone
    (already > 580) but no Oulu-Murmansk or Skagens Odde-Murmansk entry.
  - 022: row inconsistent. end_port_id ARC-PORT-012 = Reykjavik, but name/waypoints end at Sabetta. Live line goes
    Kaliningrad -> 75N 40E -> Reykjavik. Pub. 151 has no Sabetta entry and no Baltiysk-Reykjavik figure.
- Change: findings appended to the lanes.csv `sources` (previously empty) for both lanes. `sources` is not an atlas lane property.
- Needs Aleksei: the LANE-022 endpoint (Reykjavik vs Sabetta) and whether the 074/123 duplicate is merged.

Gate: not run. There are zero atlas property or geometry diffs, so nothing is published. ATL repo is untouched.
