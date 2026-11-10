# Checkliste Assignment 4 (AI4623)

Zum Abhaken. Details zu jedem Punkt stehen in `Assignment4_Schritt_fuer_Schritt.md`.

## Vorbereitung
- [x] Teil 0: Stand A3 als PDF gesichert; Referenz 0.2a gelesen

## Loops
- [x] Teil 2.1: **SS** angelegt (FBD, $NAME pr:AI4623-SS.F, GP01, 1000 ms, Order 10)
- [x] Teil 2.2: **SS** Bedienknopf-Block, Ausgänge `:OUT` und `:CASC`
- [x] Teil 2.3: **SS** speichern + Check
- [x] Teil 3: **FI-2** Alarme ±9999
- [x] Teil 3: **FI-1** neu (5.7.0m, 0…200, H 170)
- [x] Teil 3: **LZ-3** Text „LEVEL LOW“
- [x] Teil 4: **HS-1** und **HS-2**: SS → a (ohne Inverter)
- [x] Teil 4: **HS-3**: SS → Inverter → a; Ausgang `:CLOSED`
- [ ] Teil 5: **P-2**: SS-Freigabe e2, `:CUR`, `:RPM`
- [ ] Teil 5: **P-1** neu (Adressen 5.11.x)
- [ ] Teil 6: Zwischen-Download, Tests G1–G5 ok
- [ ] Teil 7: FIC-1 → **FFIC-1**, LIC-2 → **HC-2**; alte Loops gelöscht
- [ ] Teil 8: **HC-2**: Verriegelung entfernt; `ma` = 0, `mac` = 0 (nur M)
- [ ] Teil 9: **FFIC-1**: Messwert FI-2/FI-1·100, `MEMA` = 100; 0 %-Zwang bei P-2 aus; Auto nach 3 s per ccob mode=1 → `ma`
- [ ] Teil 10: **FIC-1** neu: `MEMA` = 200, `COMI`/`COMA` = 20/100, `SP2U` = 1, `sp2` ← LIC-1, `isp` ← CASC (1/2); 20 %-Zwang; Auto nach 3 s per ccob mode=1 → `ma`
- [ ] Teil 10: **P-1**: EXT1 ersetzt durch `pr:AI4623-FIC-1:con`
- [ ] Teil 11: **LIC-1** neu: `MEMA` = 100, `COMA` = 200; `conb` ← FIC-1:me (Tracking); ccob mode=3 (CASC) → `ma`; `colma`/`colmi` über cmp + disa (98/22 %, normal 200/0)

## Test
- [ ] Teil 12: Referenzsuche sauber, Download ohne Fehler
- [ ] Teil 12: Tests T1–T16 mit Screenshots

## Display
- [ ] Teil 13: Titel, P-1, Messwerte, Faceplates, SS-Button, CASCADE-Button
- [ ] Teil 13: LV-1 → FFIC-1, LV-2 → HC-2

## Tuning
- [ ] Teil 14: Tuning FIC-1 (Sprungtest, Excel, 2 Sätze, Begründung)
- [ ] Teil 14: Tuning FFIC-1
- [ ] Teil 14: Tuning LIC-1 (integrierend)
- [ ] Teil 14: Summary-Blatt

## Abgabe
- [ ] Teil 15: PDF FbCAD-Loops
- [ ] Teil 15: PDF Display
- [ ] Teil 15: PDF Tuning
- [ ] Teil 15: Präsentation gebucht bzw. gehalten (bis 11.12.2026)
