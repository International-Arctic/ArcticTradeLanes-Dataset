# GIS Quality Loop 2026-11-30 16:41 MSK: arctic_rescue_centers.csv QA

Scope: first QA of arctic_rescue_centers.csv (7 rows, ARC-RSC-001..007, CRLF kept). Changes are metadata-only. Coordinates are unchanged, there was no atlas rebuild, and nothing was published.

## Metadata changes (official sources: mchs.gov.ru, FMBA)
- 001 Sabetta: renamed as the MChS AKASTs (rescuers on duty from 16 Feb 2026, formally opened 12 May 2026). The Yamal-Nenets administration was dropped as an operator. The record now notes that NOVATEK built the centre and transferred it to MChS free of charge, and that an FMBA unit has been co-located since 1 Mar 2026. URL is now mchs.gov.ru/.../5754288. Confidence 85 -> 90.
- 002 Pevek: began work 15 Mar 2024 and was formally opened 4 Jun 2024 (the first AKASTs). It has 50 staff, including 29 rescuers. The Khabarovsk aviation-rescue unit and the FMBA unit (since Jan 2025, 170+ assists) were added. URL is now mchs 5292380. Confidence 78 -> 88.
- 003 Tiksi: status changed from UNDER CONSTRUCTION to PLANNED / DESIGN STARTED. Per mchs 5624998 and 5717663, design and construction start in 2026 (brought forward from 2028), and no completion date has been published. The 4.07B RUB tender figure is attributed to ulus-media only.
- 004 Dikson: confirmed by mchs 5801430 (design and construction 2028-2031; joint MChS/FMBA/Marine Rescue Service duty; helicopter hangar). URL updated. Confidence 78 -> 88.
- 005 Murmansk: corrected to the FMBA Center for Medical-Sanitary Support of the NSR at the N.I. Pirogov Murmansk Multidisciplinary Center. The operator is now the FGBUZ MMTs im. Pirogova (FMBA); MChS and the regional authorities were removed as operators. The 170+ interventions are reattributed to the Chukotka unit. URL is now pirogova51.ru/kontakty. Confidence 82 -> 88.
- 006 Anadyr and 007 Khatanga: confirmed as planned rescue infrastructure (mchs 5801430). Khatanga is to be built from 2028 (mchs 5717663), and a Mi-38PS unit is planned for Anadyr (mchs 5704808). Confidence 60 -> 72.

## Pin leads (>1 km; NOT applied, awaiting decision)
- ARC-RSC-005 Murmansk: the pin (68.96, 33.07) is about 4.2 km from the official address, ul. Pavlika Morozova 6, 183031 Murmansk. That address comes from pirogova51.ru/kontakty and reg.fmba.gov.ru, and OSM/Nominatim places the building at 68.99532, 33.10956.
- ARC-RSC-002 Pevek: the pin (69.7008, 170.27) is about 1.7 km from the FNPP Akademik Lomonosov (OSM 69.70970, 170.30612). Sources place the centre on Cape Nagleynyn next to the FNPP (go-pevek.ru 2024-04-09; paluba.media), but no official coordinate has been published. This is a soft lead.

## Not resolved
- ARC-RSC-001 Sabetta: no official site location has been published. The pin is about 3.5 km from the OSM Sabetta settlement node (71.23605, 72.12699), so it stays unchanged.
- 003, 004, 006 and 007 are town-level pins for planned sites, so there is nothing to check yet.
