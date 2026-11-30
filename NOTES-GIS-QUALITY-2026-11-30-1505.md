# GIS Quality Loop 2026-11-30 15:05 MSK

## Drift check (no drift)
- ATL home md5 c24e5823, /data/atlas.3996.geojson 6f1a2927, /data/ports.csv c6e72709, /api/health ok.
- UM bundle index-DqH8Mttq.js; /api/stats.json geoPinned 1148 / peopleOnMap 892; /api/people.json 890 rows, 26 null coords.

## New axis: arctic_airports.csv code + pin QA (first pass ever on this file)
Method: IATA/ICAO codes in program_name and pins checked against OurAirports airports.csv
(https://davidmegginson.github.io/ourairports-data/airports.csv, fetched 2026-11-30) by IATA code.

| id | code | ref ident | pin offset |
|---|---|---|---|
| ARC-AIR-001 Nuuk | GOH/BGGH | BGGH | 0.06 km |
| ARC-AIR-002 Ilulissat | JAV/BGJN | BGJN | 0.33 km |
| ARC-AIR-003 Qaqortoq | JJU/BGJQ (wrong) | BGQO (GL-0012) | 5.73 km (6.16 km to AIP ARP) |
| ARC-AIR-004 Norman Wells | (none) YVQ | CYVQ | 0.01 km |
| ARC-AIR-005 Inuvik | (none) YEV | CYEV | 0.21 km |
| ARC-AIR-006 Shishmaref | (none) SHH | PASH | 0.03 km |
| ARC-AIR-007 Shaktoolik | (none) SKK | PFSH | 0.00 km |
| ARC-AIR-008 Unalakleet | UNK/PAUN | PAUN | 0.02 km |
| ARC-AIR-009 Wales | WAA/PAIW | PAIW | 0.01 km |
| ARC-AIR-010 Nuuk (KAIR) | GOH | BGGH | 0.14 km |

### Fix (metadata-only, coords unchanged)
- ARC-AIR-003 ICAO BGJQ -> BGQO. Sources: Naviair AIP Greenland AD 2.BGQO (16 APR 26, AIRAC AMDT 03/26,
  https://aim.naviair.dk/media/files/vifyviythd0/BG_AD_2_BGQO_en.pdf, md5 8186104e), Wikidata Q56295287 P239=BGQO/P238=JJU,
  OurAirports GL-0012 (ICAO BGQO, IATA JJU). BGJQ appears nowhere in these sources.
  The live atlas still carries "BGJQ" (1 hit in /data/atlas.3996.geojson); add AIR-003 to the properties-only rebuild queue.

### Flag (geometry, NOT changed - needs owner gate)
- ARC-AIR-003 pin 60.7153,-46.0294 is 0.05 km from the CLOSED Qaqortoq Heliport (BGJH, OurAirports 60.715684,-46.029919),
  i.e. the pre-2026 heliport, not the new airport. AIP ARP 60 45 58N 046 04 29W = 60.766111,-46.074722 (centre of RWY 11/29,
  1501 x 30 m), 6.16 km away. Proposed move to ARP is a geometry change, so it is parked for decision.
