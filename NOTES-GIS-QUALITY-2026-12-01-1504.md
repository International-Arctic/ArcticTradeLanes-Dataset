# GIS Quality Loop 2026-12-01 15:04 MSK

- Drift (pre-ship, 15:05 MSK): none. ATL / 200 c24e5823; /api/health ok; /data/atlas.3996 f8d1e749; /atlas.4326 16425e5e; manifest b710d867. UM bundle index-DqH8Mttq.js, /api/stats.json geoPinned 1169 / peopleOnMap 903.
- Shipped: ARC-PROG-284 Graphite One - Graphite Creek (DoD DPA Title III / FAST-41 / EXIM).
  - 64.98/-164.80 -> 65.038424/-165.540990 (~35.4 km W). Old pin was a rounded value ~35 km E of the mine site.
  - Source: Graphite One (Alaska) Inc., Graphite Creek Project Environmental Evaluation Document Rev 0 (Mar 2026), s1.2 Project Location: "The mine site (area of disturbance), located at 65.038424° North and 165.540990° West" (graphiteoneinc.com/wp-content/uploads/2026/03/Graphite-Creek_Environmental-Evaluation-Document_REV-0.pdf, saved as eed.pdf). Same doc: ~37 mi N of Nome, 16 mi W of Mary's Igloo.
  - Also appended a PIN UPDATE note to sources; last_verified 2026-09-04 -> 2026-12-01.
- Gate (Zo atlas-proj/_sync_gen_1504.py; /tmp/atl_base_1504 @27699db vs /tmp/atl_try_1504 @51be763, canonical atlas-proj, ref/ne_10m_land.geojson present): PASS. 1317 feats, order same, geom diff only PROG-284, 2 prop diffs (sources, verified) traced to 51be763, lanes 25/25 water-routed, land 3749.0, prog fan 20/20, ship water fan 101/101, no port geometry changes, no HELD rebuild diffs.
  - Applied 15:09 MSK, 255 copies / 51 dirs on Zo. Live (verified 15:09 MSK): 3996 c2fb7a99, 4326 fd8a80a9, manifest 46c7da95; live PROG-284 = [-165.54099, 65.038424].
- Commits: Dataset 51be763 (CSV, pushed from Zo) + atlas copies/notes (box); ATL atlas copies (box).
- Not touched: Zo workspace legacy copy /home/workspace/ArcticTradeLanes-Dataset/entrepreneur_programs.csv already differs from the GitHub repo at line 542 (pre-existing), so I left it alone.
- Stale text to look at (not changed): PROG-284 says the FAST-41 decision is projected for 29-Sep-2026. Graphite One's Oct-2026 investor deck says federal permits are expected Sep 2027 and production in 2030. City text says ~35 mi, but the EED says ~37 mi.
- PROG-594 check: Sikuki's official port map (sikuki.gl/the-ports/port-of-nuuk/port-map/) puts CONTAINERTERMINAL 101+102+103 at 64.169048,-51.712152, only ~149 m from the live pin at 64.17/-51.71, so it's a small precision win. PORT OFFICE is at 64.1839692,-51.7193598.
- GitHub since 14:38 MSK (11:38Z): only our own commits. No new issues, PRs or comments. PR #63 and #16 are unchanged.
- Next leads: PROG-594 snap to Sikuki container terminal (official marker, ~149 m), PROG-716 Bilibino plant, PROG-589 Khibiny campsite, FAC-354/370 schematic, SHIP-029 unverified, PROG-284 status text refresh (permits Sep 2027).
