# _Doku_Todo – Was für eine aktuelle Dokumentation noch fehlt

> Sammelliste aller Änderungen am TIA-Projekt, die in der Doku **noch nicht** nachgezogen sind.
> Stand: **09.10.2026** – Druck `Program-Modules(Print)_2026_10_09` (alle Bausteine, PLC-Variablen, HMI) eingearbeitet: T-24, T-25, T-29, T-32 … T-35, T-39 im Druck bestätigt; **M0.2 entfernt** (T-42); FC5-Fehler CT204 gefunden und am selben Tag korrigiert (T-40); offen: OB100-Titel (T-41). Vorher: 08.10.2026 Inbetriebnahme Tag 1 (T-36 … T-38), 26.09.2026 T-01 … T-27.
> **Beim nächsten Druck bestätigen:** FC5 nach Korrektur (T-40, Screenshot liegt vor), OB100 NW3 Titel (T-41), Overview-Farben (T-37, Laufzeit), AA107-Koordinaten im Overview (T-27 – im HMI-Druck 09.10. keine Symboldetails).

---

## 1. Noch im TIA-Projekt zu ändern – danach Unterlage liefern

| Nr | Änderung | Unklar | Unterlage danach | Doku-Dateien |
|---|---|---|---|---|
| T-41 | **OB100 NW3 Titel** anpassen – enthält noch „…if "CommissioningRelease" is false…“ (U-129) | U-129 | OBs.pdf (OB100) | `OB100_COMPLETE_RESTART.md` |
| T-36 | **CT203 vorübergehend aus der Software genommen** (08.10.2026; Stand 09.10.2026: Zeile 0014 aus, Zeile 0021 – 0027 feste Werte ✔; Fühler nicht angeschlossen – Transmitter SE.BR / 23 mA, Rohwert 32767): FC5 Aufruf FC2 für CT203 auskommentiert, Raw/Value := 0, Fault/Alarme := FALSE (`code/2026-10-08/FC5_ReadMeasurements_CT203_aus.scl`). **Rückbau, sobald CT203 angeschlossen ist.** | – | FCs.pdf (FC5) | `FC5_ReadMeasurements.md`, `_Program_Explanation/05_FC5_ReadMeasurements.md` |
| T-31 | Bild Overview erweitern nach `Anlage_Bilder/Overview_ToDo.png` (Vorschlag Martin, 05.10.2026): weitere Handventile AA008, AA009, AA011, AA012, AA017, AA018, AA019, AA024, AA025 mit Leitungen; Druckanzeigen CP001 / CP003. **Achtung:** CP001 / CP003 sind laut R&I **Vor-Ort-Manometer** (Kreissymbol „paikallinen“) und stehen nicht in der E/A-Liste → kein Signal in der SPS, nur als Symbol/Beschriftung möglich. AA016 im Overview als „(manual)“ beschriftet, ist aber ein Rückschlagventil | – | Screenshot Overview | `HMI_Screen1_Overview.md`, `HMI_Bilder/Screen1_Overview.png` |

## 2. Zurückgestellt

| Nr | Änderung | Unklar | Unterlage danach | Doku-Dateien |
|---|---|---|---|---|
| T-14 | PROFIBUS-Busparameter (Tslot_Init 300 / Max. Tsdr 150) | U-115 | Screenshot Bus parameters | `HW_Netzwerk.md` 1.1 |
| T-28 | Antriebsleistung CE201/CE202 lesen und anzeigen | U-117 | FBs.pdf (FB3), UDT typDrive, Pop-ups | `FB3_Drive.md`, `UDT5_typDrive.md`, `HMI_Popups.md` |

## 3. Online-Tests (nicht über Drucke prüfbar)

**Stand Inbetriebnahme 08.10.2026:** HMI-Verbindung läuft (PC Adapter USB, S7ONLINE → PC Adapter.MPI.1; nicht gleichzeitig mit TIA online, U-50). Messwerte ✔, alle Auf/Zu-Ventile und Stellventile im Handbetrieb ✔. **Offen:** AP202 Fault 5091 Safe torque off (STO-Kreis XSTO offen – Hardware/Not-Halt, kein Programmfehler); AP201 Handstart und Handbetrieb ✔ (08.10.2026, bestätigt Review-Befund B2 / FB3 ManRun). Noch offen: AP202 Handstart (nach STO), Sequenz, Regler.

- STOP → RUN (ohne M0.2, seit 09.10.2026): FC4 schreibt Messbereiche (DB1 prüfen); Programm läuft sofort; von Hand geöffnete Ventile öffnen wieder (gewollt, U-130), Pumpen bleiben aus.
- Overview: Ventile grün bei offen, Pumpen grün bei Running (T-37, Laufzeit).
- CT204: `"Measurements".CT204.Value` aktualisiert sich wieder (nach Korrektur T-40).
- Sequenz komplett (Schritte 10 … 80), FaultCodes 1xx / 2xx, Regler abstimmen (U-77, U-82, U-83, U-88, U-93).
- PROFIBUS-Stecker ziehen → Meldung 37, DpFailCount zählt; wieder stecken → 0.

---

## 4. Erledigt

| Nr | Änderung | nachgetragen am |
|---|---|---|
| T-40 | FC5: CT203/CT204 vertauscht (U-131) – Zeile 0014 CT203 aus, Zeile 0015 CT204 aktiv; korrigiert laut Screenshot, Doku FC5, Erklärungen 02/05, Program_Overview nachgezogen | 09.10.2026 |
| T-39 | Bitmasken binär (`WORD#2#…` / `BYTE#2#…`) in FC3, FC7, FB2, FB3 – im Druck 09.10.2026 bestätigt, Doku-Code und Erklärungen 03, 07, 10, 11 nachgezogen | 09.10.2026 |
| T-42 | **M0.2 „CommissioningRelease“ entfernt** (Druck 09.10.2026): OB1/OB35 alle Aufrufe ohne Bedingung, OB100 nur noch 5 NW (FC4, DpFailCount, Step, ManRun ×2), PLC-Variablen 58. Doku: OB1, OB35, OB100, alle Bausteindoku, PLCTags, _Overview, Program_Overview, Erklärungen 04 – 14 (U-130) | 09.10.2026 |
| T-43 | Code aller FCs/FBs aus Druck 09.10.2026 in die Bausteindoku übernommen (FB5 273 Zeilen, FB4 41 Zeilen, FC5 einzeilig – Kommentare von Martin); Zeilennummern in Erklärungen 02, 03, 05, 09, 12, 13 und Program_Overview angepasst | 09.10.2026 |
| T-01 / T-06 | M0.2 „CommissioningRelease“, Schließer, OB1 NW3 gelöscht (am 09.10.2026 wieder entfernt → T-42) | 26.09.2026 |
| T-02 | PLC-Variablen (59; seit 09.10.2026 58) | 26.09.2026 |
| T-03 / T-04 | FC7 CL101 invertiert, Meldung 29 | 26.09.2026 |
| T-05 / T-18 | FB5 neu (U-119, U-89, DispRunning/DispStopped) | 26.09.2026 |
| T-07 | Pop-ups Ein-/Ausgabefelder | 26.09.2026 |
| T-08 / T-09 | FC2 / FC3 neu | 26.09.2026 |
| T-11 / T-21 | Kommentare typAI, typDrive, FB3, DB1, OB1 | 26.09.2026 |
| T-16 | Sammelpunkt – aufgeteilt in T-24 … T-28 | 26.09.2026 |
| T-17 | FB2 Abweichungsüberwachung | 26.09.2026 |
| T-19 | DB16 DpFailCount, FC8, OB86, OB100 NW2, FC7 Word3 Bit 7, OB87 | 26.09.2026 |
| T-20 | HMI: Meldung 37, Meldungen 6–8, tf_Fault, Vollbild, Only master aus, Sequence-Tasten Click | 26.09.2026 |
| T-22 | ShowReady/ShowStopped, DispRunning/DispStopped, 156 HMI-Tags, Sichtbarkeiten | 26.09.2026 |
| T-23 | Overview: 7 Handventile (Hinweistext → T-25) | 26.09.2026 |
| T-30 | Hinweistext Handventile Bild Sequence neu (OPEN/CLOSE aufsteigend) – auf HMI-Foto 08.10.2026 bestätigt | 08.10.2026 |
| T-37 | Overview: Farbanimation der 10 Gerätesymbole auf Vordergrundfarbe umgestellt (Ventile grün bei offen, Pumpen grün bei Running) – laut Martin umgesetzt; HMI-Druck 09.10.2026: Pumpen statisch grau ✔, Grün zur Laufzeit noch testen | 08.10.2026 |
| T-38 | Pop-ups: Tasten mit Maus nicht bedienbar (überdeckendes Objekt) – Reihenfolge korrigiert, Tasten und Ventile funktionieren | 08.10.2026 |
| T-33 | FB5 Zeile 0166 (jetzt 0174) `cmdRoute … <= 75` (U-128) – im Druck 09.10.2026 bestätigt | 05.10.2026 |
| T-34 | FB3 neu (ManRun, Quittierung 1 s, U-82) – im Druck 09.10.2026 bestätigt (FBs.pdf, DBs.pdf DB11/DB12) | 05.10.2026 |
| T-35 | OB100 NW5/6 (jetzt NW4/5) R ManRun (Schließer ‖ Öffner auf M0.0) – im Druck 09.10.2026 bestätigt | 05.10.2026 |
| T-32 | FC6: Weg-Prüfung über Readback AA201/AA202/AA203 > 5 % (U-127) – im Druck 09.10.2026 bestätigt | 05.10.2026 |
| T-29 | OB100: NW1 R M0.2 (Wiederanlaufsperre), NW2 FC4 ohne Bedingung, NW3 DpFailCount, NW4 Sequence_DB.Step := 0 – Druck 09.10.2026: NW1 R M0.2 entfernt (T-42), Rest bestätigt | 29.09.2026 |
| T-24 | Textliste SequenceFaults 130 … 160 vollständig (U-123) – im HMI-Druck 09.10.2026 bestätigt | 26.09.2026 |
| T-25 | Hinweistext Handventile im Bild Sequence (U-118) – HMI-Foto 08.10. und Druck 09.10.2026 bestätigt | 26.09.2026 |
| T-26 | Farbbereiche Stellventil-Symbole 0 / 1 … 110 (U-112) – Screenshots Appearance | 26.09.2026 |
| T-27 | AA107 als Ablassventil in eigenen Abgang (U-122) – Screenshot Overview | 26.09.2026 |
| – | pop_AA107 Tasten auf AA107 (U-106) | 25.09.2026 |
