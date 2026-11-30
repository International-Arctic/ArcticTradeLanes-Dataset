# GIS quality notes 2026-11-30 13:14 MSK (metadata-only, coords unchanged)

- ARC-PORT-040 Honningsvag Port: city_id ARC-CITY-043 was dangling (no ARC-CITY-043 row in cities.csv). Relinked to existing ARC-CITY-086 Honningsvåg (Finnmark, Nordkapp kommune).
  - UN/LOCODE NO HVG = Honningsvåg, 7058N 02558E (service.unece.org/trade/locode/no.htm), matching the row's unlocode NOHVG.
  - Port pin 70.9813562/25.9712896 is 110 m from the ARC-CITY-086 centre (70.9823/25.9704) and 97 m from sibling ARC-PORT-096 (NOHVG, already ARC-CITY-086).
- Updated root ports.csv and data/ports.csv together (byte-identical). Coordinates unchanged, so legacy www copies are not touched.
- Still open city_id leads: 039 (no Kivalliq row), 041-044/048/166 (no Anadyr row), 045, 046.
- Rebuild queue (metadata-only, for a future gated properties-only rebuild): 151, 067, 148, 166, 040.
