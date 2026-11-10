# Unklar – Offene und unklare Punkte

> Sammelliste aller Punkte, die in der Dokumentation noch fehlen, unklar oder widersprüchlich sind.
> Diese Datei ist ein **Zusatz**: In den einzelnen Dateien bleiben die Stellen weiterhin mit **[fehlt]**, **[offen]** oder *(vermutet)* markiert.
> Wenn ein Punkt geklärt ist, wird er hier auf **erledigt** gesetzt, mit der Antwort, und in der jeweiligen Datei nachgetragen.

**Art:**
- **Fehlt** – Information ist auf keinem Screenshot zu sehen
- **Unklar** – Information ist zu sehen, aber Bedeutung oder Grund ist nicht klar
- **Widerspruch** – zwei Screenshots zeigen unterschiedliche Werte
- **Vermutung** – aus Namen abgeleitet, muss noch bestätigt werden

---

## 1. Projekt allgemein

| Nr. | Art | Punkt | Datei / Abschnitt | Klärung durch | Status |
|---|---|---|---|---|---|

---

## 2. Hardware CPU (`HW_PLC_1_Konfiguration.md`)

| Nr. | Art | Punkt | Abschnitt | Klärung durch | Status |
|---|---|---|---|---|---|

---

## 3. Netzwerk / PROFIBUS / MPI (`HW_Netzwerk.md`)

| Nr. | Art | Punkt | Abschnitt | Klärung durch | Status |
|---|---|---|---|---|---|
| U-28 | Fehlt | CP202 / CP203: laut Variablen ist **AI: OUT_1 = Druck** („pressure, PA AI block 1“). Was liefert AI: OUT_2? (wird im Programm nicht benutzt) | `HW_Netzwerk.md` 7.3, 8.2; `PLCTags.md` 3.4 | Martin / Gerätepara. | offen |
| U-35 | Fehlt | AP201 / AP202: **Einheit des Failsafe Timeout = 30** (ms, 100 ms, s?) – auch die GSD nennt keine Einheit (Standardwert 30) | 10.3 | ABB-Handbuch FPBA-01 / Martin | offen |
| U-36 | Unklar | AP201 / AP202: **PZD1-Failsafe 1150 = 16#047E = Stopp-Steuerwort** (laut FB3: 16#047E = stop, OFF1) → geklärt. Offen: PZD3 … PZD6 (PPO-4) werden nicht benutzt – vorgesehen? | `HW_Netzwerk.md` 10.3; `FB3_Drive.md` 5.3 | Martin | Entscheidung 26.09.2026: in der Hardware lassen; PZD3 … 6 ggf. für Leistung (U-117) |

---

## 3a. HMI-PC (`HW_HMI_PC.md`)

| Nr. | Art | Punkt | Abschnitt | Klärung durch | Status |
|---|---|---|---|---|---|
| U-50 | Unklar | CP 5711_1: Schnittstelle ist als **MPI** projektiert, als *Interface parameter assignment used* steht aber **CP5711(PROFIBUS)**. Passt das für den Runtime-Betrieb, oder muss es CP5711(MPI) sein? | 2.3 | Martin / Test am HMI-PC | offen |
| U-51 | Unklar | HMI_RT_1 nutzt **150 PowerTags** (Stand 26.09.2026). Welche WinCC-Runtime-Advanced-Lizenz ist auf dem HMI-PC installiert (128 würde nicht reichen)? | 3.2, 4 | Martin / Automation License Manager | offen |
| U-54 | Unklar | *Date of last download* ist leer – wurde die Runtime schon aus diesem Projekt auf den HMI-PC geladen? | 3.2 | Martin | offen |

---

## 4. Programmstruktur (`_Overview.md`)

Alle Punkte zur Programmstruktur sind geklärt (siehe „Erledigt“).

---

## 5. Programmbausteine, Datentypen, Variablen

| Nr. | Art | Punkt | Datei / Abschnitt | Klärung durch | Status |
|---|---|---|---|---|---|
| U-83 | Offen | Code-Kommentar FB3: „Node 19 still has to be checked“ → AP201 (Adresse 19) vor Ort prüfen (PPO4, ABB DRIVES, 1,5 Mbit/s). | `FB3_Drive.md` 8 | vor Ort | offen |
| U-85 | Fehlt | FB4 `PV_Range` = 100 l/min (Standard) – Messbereichsendwert des CF204? | `FB4_FlowControl.md` | Gerätepara. CF204 | offen |
| U-87 | Unklar | FB5 FlowSP 50 % = 50 l/min = **Warngrenze LimitH** von CF204 (FC4). Passt das? | `FB5_Sequence.md` 9 | Martin | Entscheidung 26.09.2026: LimitH CF204 anheben, sobald Messbereich bekannt (U-85) |
| U-93 | Unklar | DB1 Startwerte RangeMin/Max und Grenzwerte = 0; ohne FC4 würde FC2 alle Werte auf 0 skalieren. | `DB1_Measurements.md` 3 | Online-Werte | offen |
| U-129 | Hinweis | **OB100 NW3** Titel „Initial Reset on Sequence for Safety reason if "CommissioningRelease" is false and "Sequence_DB".Step isnt 0“ – M0.2 gibt es nicht mehr, der MOVE läuft immer. Titel anpassen, z. B. „Initial Reset on Sequence for Safety reason“. | `OB100_COMPLETE_RESTART.md` 4 | Martin (TIA) | offen (09.10.2026) |

---

## 7. HMI (`HMI_*.md`)

| Nr. | Art | Punkt | Datei / Abschnitt | Klärung durch | Status |
|---|---|---|---|---|---|
| U-110 | Unklar | Keine Berechtigungen an Bedienobjekten, Vollbild und Task-Umschaltsperre aus → Bedienung ohne Anmeldung, Windows erreichbar. Absicht (Testbetrieb)? | `HMI_Textlisten_Benutzer.md` 2, `HMI_Runtime_Settings.md` 2 | Martin | teilweise: Vollbild ein (26.09.2026); Berechtigungen / Benutzerverwaltung bewusst nicht (Testbetrieb) – offen für Endstand |
| U-115 | **Fehler** | PROFIBUS_1 Busparameter: **Tslot_Init 100 / Max. Tsdr 60 t_Bit**; Kurs-Screenshot (02, Profil User-defined) zeigt **300 / 150** (= TIA-Wert „DP“, = MaxTsdr der GSDs). Kurs: nur Watchdog ändern, sonst nichts, nicht Recalculate. → Tslot_Init 300, Max. Tsdr 150 eintragen, Profil User-defined und Watchdog 7500000 bleiben. | `HW_Netzwerk.md` 1.1, `Projektpruefung_Aufgabenstellung.md` K9 | Martin | **zurückgestellt** (Martin 25.09.2026: vorerst so lassen; bei Gesamtdurchsicht) |
| U-116 | Unklar | DP/PA-Koppler: Geräteliste (Rev1 2012) nennt **P+F SK1 KFD2-BR-1.PA.93 = 93,75 kbit/s** DP-seitig; Projekt und Kurs-Screenshot **1,5 Mbps**; GSD-Kommentare nennen SK2/SK3. Typenschild des Kopplers prüfen – bei SK1 muss PROFIBUS_1 auf 93,75 kbit/s. | `HW_Netzwerk.md` 1.1 | Vor Ort / Tutor | offen |
| U-117 | Fehlt | Messstellenliste 09: **LFA01CE201 / CE202 (kW, PROFIBUS DP)** = Leistung der Umrichter AP201/AP202. Nicht gelesen/angezeigt (PZD3 … 6 ungenutzt, U-36). Aufgabe: „All system inputs … shown in control display“. | `FB3_Drive.md`, HMI | Martin / Tutor | zurückgestellt (Martin 26.09.2026) |
| U-120 | Hinweis | Trockenlaufschutz nur über CL201 (LL + Fault); Messstellenliste: CL201 „Too short sensor“. Grenzwert LL passend zum wirklichen Sensorbereich wählen / vor Ort prüfen. | `FC6_Interlocks.md`, `FC4_InitMeasurements.md` | Vor Ort | offen |
| U-125 | Vermutung | **Datenkonsistenz PROFIBUS:** PA-Werte (Real + Statusbyte = 5 Byte, FC5) und PPO-4-Daten der Antriebe (12 Byte, konsistente Variante 0xF5, FB3/OB1) werden mit einzelnen `:P`-Zugriffen gelesen/geschrieben. Bei der S7-300 empfiehlt Siemens für konsistente Bereiche > 4 Byte SFC14 DPRD_DAT / SFC15 DPWR_DAT. Prüfen, ob die Einzelzugriffe fehlerfrei laufen (kein OB122, plausible Werte). | `_Program_Explanation/05_FC5_ReadMeasurements.md` 6 | Online-Test | offen |
| U-126 | Hinweis | **Warnungen 11 / 12 im Stillstand:** FC7 meldet `AP201/AP202.InterlockMissing` immer, wenn die Freigabe fehlt. Im Ruhezustand (Ventile zu, AP201 steht) stehen beide Warnungen dauerhaft an, auch ohne Startwunsch. Möglichkeit: in FC7 nur melden, wenn ein Laufbefehl ansteht (z. B. `InterlockMissing AND (SeqStart OR NOT AutoMode)`), oder Meldungen entfernen und nur „INTERLOCKED“ im Pop-up zeigen. | `_Program_Explanation/06_FC6_Interlocks.md` 8, `FC7_BuildAlarms.md` | Martin / Online-Test | offen |

---

## 8. Erledigt

| Nr. | Punkt | Antwort | Datum |
|---|---|---|---|
| – | Kanalparameter AI 8x12BIT | geliefert, dokumentiert in `HW_PLC_1_Konfiguration.md` 6 | 25.09.2026 |
| – | Gerätetyp und GSD von LFA01-ASi | FLX ASI MA PB SF, 597_1745.gsd | 25.09.2026 |
| – | E/A-Adressen AA201 … AA203 | aus Device overview, siehe `HW_Netzwerk.md` 6.3 | 25.09.2026 |
| – | Properties, GSD und Adressen CP203 | identisch wie CP202, Adr. 17, Diag. 1020, E 303 … 312, A 281 … 290 – siehe `HW_Netzwerk.md` 8 | 25.09.2026 |
| – | Device overview + Diagnoseadresse LFA01-ASi | 4 Byte DI (EB 0 … 3) **und 4 Byte DO (AB 0 … 3)**, Diag. 1022 – siehe `HW_Netzwerk.md` 5.10 | 25.09.2026 |
| – | Properties, GSD und Adressen CF204 | abb_3430.gsd, Adr. 18, Diag. 1019, E 313 … 344, A 291 … 297 – siehe `HW_Netzwerk.md` 9 | 25.09.2026 |
| – | Properties, GSD und Adressen AP201 | abb0959.gsd, Adr. 19, Diag. 1017, PPO-4 (0 PKW + 6 PZD), E 345 … 356, A 298 … 309 – siehe `HW_Netzwerk.md` 10 | 25.09.2026 |
| U-23 | Zuordnung abb0959.gsd | AP201 und AP202 nutzen abb0959.gsd | 25.09.2026 |
| U-31 | Properties und Device overview aller DP-Slaves | alle 9 Slaves dokumentiert; AP202: Adr. 20, Diag. 1018, E 357 … 368, A 310 … 321, sonst identisch mit AP201 – siehe `HW_Netzwerk.md` 11 | 25.09.2026 |
| – | Properties PROFIBUS_1 und MPI_1 | S7 subnet ID 4689-1 / 4689-2, Busparameter, keine Äquidistanz – siehe `HW_Netzwerk.md` 1.1, 1.2 | 25.09.2026 |
| U-24 | MPI-Adresse HMI_PC | CP 5711_1 = MPI-Adresse 0 – siehe `HW_HMI_PC.md` 2.2 | 25.09.2026 |
| – | Bedeutung Spalte „Devic…“ = 12 in Overview of addresses | PROFIBUS-Adresse von LFA01-ASi | 25.09.2026 |
| – | Aufrufe OB100, OB35, OB82 | OB100 → FC4; OB35 → FC5, FB4/DB13, FB6/DB15, FC7; OB82 leer | 25.09.2026 |
| U-27 | Aufteilung ND9000-Modul SP+READBACK+POS_D | bestätigt durch Symbole in OB1: RB_Value (Real) + RB_Status, PosD_Value + PosD_Status (Eingänge), SP_Value (Real) + SP_Status (Ausgänge) | 25.09.2026 |
| U-41 | Zuordnung Instanz-DBs → FBs | alle bestätigt: DB3 … DB7 → FB1, DB8 … DB10 → FB2, DB11 / DB12 → FB3, DB13 → FB4, DB14 → FB5, DB15 → FB6 | 25.09.2026 |
| – | Aufrufe OB1 | NW1/2 Hilfsmerker, FC6, FB5, FB1 ×5, FB2 ×3, FB3 ×2 – siehe `OB1_Main.md` | 25.09.2026 |
| – | OB85, OB86, OB121, OB122 | alle leer, dokumentiert | 25.09.2026 |
| U-01 | TIA-Portal-Version | **V16** laut Kommentar in UDT typAI („Target: CPU 314C-2 PN/DP (S7-300), TIA Portal V16“) | 25.09.2026 |
| U-13 | Messstelle je AI-Kanal | aus PLC-Variablen: K0 CF203, K1 CL201, K2 CP201, K3 CT201, K4 CT202, K5 Reserve, K6 CT204, K7 CT203 – siehe `PLCTags.md` 3.3 | 25.09.2026 |
| U-14 | Drahtbruch AI 8x12BIT | Erkennung im Programm über den Rohwert in FC2 (≥ 32512 / ≤ −4608) – siehe `FC2_ProcessAI.md` | 25.09.2026 |
| U-30 | Cerabar über FC3 | bestätigt: FC5 ruft FC3 für CF204, CP202, CP203 auf | 25.09.2026 |
| U-40 | Aufgaben der FCs/FBs/DBs | aus dem Code bestätigt – siehe Einzeldokus | 25.09.2026 |
| U-42 | Aufrufe innerhalb FCs/FBs | FC5 → FC2 (7 ×) / FC3 (3 ×), FC2 → FC1, FB4 → FB41 (Multiinstanz) | 25.09.2026 |
| U-43 | FB4 nutzt FB41 | bestätigt: Multiinstanz `PID : CONT_C`, PI-Regler, CYCLE 100 ms | 25.09.2026 |
| U-62 | InTolerance / Average nicht beschaltet | InTolerance liest FB5 direkt aus DB13; Average bleibt in DB15 (Nutzung durch HMI offen → U-95) | 25.09.2026 |
| U-65 | OB-Eigenschaften und Temp | aus TIA-Druck ergänzt (Manual, Version 0.1, Standard-Temp-Variablen) | 25.09.2026 |
| U-69 | OB1 nach Network 14 | OB1 endet mit Network 14 (TIA-Druck) | 25.09.2026 |
| U-70 | Aufbau DB2 | bestätigt – siehe `DB2_Devices.md` | 25.09.2026 |
| – | Doku aller CPU-Bausteine aus TIA-Druck | OBs ergänzt, FC1 … FC7, FB1 … FB6, DB1/DB2/DB16, Instanz-DBs, UDT1 … UDT5, PLC-Variablen, FB41 | 25.09.2026 |
| U-86 | Wer setzt FlowControl_CF204.Auto / SP | FB5 Sequence, solange die Kette aktiv ist; sonst Bediener über HMI-Bild „Control“ | 25.09.2026 |
| U-75 | Alarm-Bitbelegung („project notes“) | HMI-Bitmeldungen 1 … 36 passen 1:1 zu FC7 – siehe `HMI_Alarms.md` | 25.09.2026 |
| U-95 | Verwendung FB6 Average | wird im HMI-Bild Control angezeigt („Average (100 val.)“) | 25.09.2026 |
| – | HMI-Doku aus TIA-Druck | Runtime, Bilder 1 … 4, Template, 10 Pop-ups, 146 Variablen, 36 Meldungen, Textlisten, Benutzer | 25.09.2026 |
| U-52 | Device overview HMI_PC | HMI_RT_1 (Index 1, 16.0.0.0), CP 5711_1 (Index 2, 6GK1 571-1AA00, V7.1.1) – Screenshot `06_HMI_Dvice configuration` | 25.09.2026 |
| U-101 | 147 vs. 146 HMI-Variablen | Excel-Export `HMITags.xlsx` enthält ebenfalls 146 Variablen – Doku vollständig | 25.09.2026 |
| – | Einzeldrucke HMI (Screens, Template, Pop-ups, Alarms, Textlisten), Runtime-Screenshots | inhaltlich identisch mit `HMI_Doku.pdf`; Runtime-Screenshots ergänzt in `HMI_Runtime_Settings.md` 2.1 | 25.09.2026 |
| U-100 | Inhalt der Gruppen im Bild Overview | aus `Overview_ungrouped.pdf`: 10 Gerätesymbole (Farbe über Opened/Readback/Running, Click → ShowPopupScreen Toggle), Mode-Felder, „!“-Störanzeigen, 15 Messwertfelder – siehe `HMI_Screen1_Overview.md` | 25.09.2026 |
| U-11 | Overview of addresses unvollständig | vollständige Screenshots nachgeliefert: alle 9 DP-Slaves inkl. LFA01-ASi-Ausgänge AB 0 … 3; alle Adressen stimmen mit den Device overviews überein – siehe `HW_PLC_1_Konfiguration.md` 7.12 | 25.09.2026 |
| U-12 | DI 24/DO 16 übrige Kanalgruppen | `00_PLC_Local modules.pdf`: alle 6 Kanalgruppen Eingangsverzögerung 3 ms, keine Prozessalarme; Ausgänge ohne Parameter; Prozessabbild OB1-PI – siehe `HW_PLC_1_Konfiguration.md` 5.1 | 25.09.2026 |
| U-15 | Quellpfad GSD-Dateien | GSD-Dateien von Martin abgelegt in `C:\Claude_Workspace\PLC\GSD_FIles_Projekt`; Inhalt in `HW_Netzwerk.md` 3.3 | 25.09.2026 |
| U-32 | CF204 Slot-Bezeichnungen | `00_PLC_Distributed IO.pdf`: AI1 Q Flowrate, TOT1/TOT2 Q Flowrate, AI2 Int. Totalizer >F, AI3 Int. Totalizer <R, AI4 Diagnostics, AO Density Adjust, DI Alarm Info, DO Cyclic Control; AA2xx Slot „Analog Output“, CP DAO „DAO_EH: IN“ | 25.09.2026 |
| U-37 | SYNC bei AP201/AP202 aus | laut ABB0959.gsd *Sync_Mode_supp* = 0 → FPBA-01 unterstützt SYNC nicht | 25.09.2026 |
| U-25 | AS-i-Parameter ab Slave 23 | Screenshots: alle Slaves 1/1A … 31/31A und 1B … 31B = F hex / 1111 bin | 25.09.2026 |
| U-113 | Busparameter im Ausdruck = 0 | Screenshot bestätigt Tslot 100, Tid2 60, Trdy 11, Tid1 37, Ttr typical 4802 t_Bit → Ausdruck enthält die berechneten Werte nicht | 25.09.2026 |
| U-38 | PROFIBUS-Profil User-defined | **Vorgabe** (Martin) – bleibt so; Grund folgt bei der Gesamtdurchsicht. Vergleich mit „DP“ (Tslot/Max. Tsdr/Watchdog) als Hinweis in `HW_Netzwerk.md` 1.1 | 25.09.2026 |
| U-53 | Info-Meldungen CP 5711_1 / PROFIBUS_1 / LFA01-ASi | Info → General enthält nur „Project Project_Pumping-Station opened.“ (allgemeine Projektmeldung), Compile leer → keine gerätebezogenen Meldungen | 25.09.2026 |
| U-10 | Prozessabbild None ↔ OB1-PI | Nur DI 24/DO 16 (Adr. < 128) hat OB1-PI, alle Module ab Adr. 256 „None“ (ausgegraut, fest); Adressübersicht zeigt nur die nominelle Zuordnung. Programm greift ab 128 korrekt mit `:P` zu (FC5-Kommentar) – *Interpretation* | 25.09.2026 |
| U-21 | DPV1 status je Slave unterschiedlich | Feld ausgegraut/nicht anklickbar → von TIA aus der GSD vorgegeben, nicht änderbar; Werte passen zu den GSD-Eigenschaften (`HW_Netzwerk.md` 3.3); Slaves laufen mit DP interrupt mode DPV0 | 25.09.2026 |
| U-22 | nel206ca.gsd unbenutzt | Martin hat sie am 25.09.2026 über *GSDs in the project → Find unused GSDs* aus dem Projekt gelöscht | 25.09.2026 |
| U-34 | CF204 Condensed Status | Enabled; bei CF204 wählbar (GSD 0/1), bei CP202/203 fest (GSD nur 1) → alle PA-Geräte mit Condensed Status, passt zu FC3 | 25.09.2026 |
| U-114 | ABB0959.gsd ↔ AP201/202 | Screenshot bestätigt: Projekt mit älterem GSD-Stand (Länge 26, PZD1 … PZD10). Bei PPO-04 nur PZD1 … 6 genutzt → keine Aktion nötig (*Interpretation*) | 25.09.2026 |
| U-02 | AA103 / AA105 | Existieren nicht – Topologie DP39.1 und R&I zeigen nur AA101, AA102, AA104, AA106, AA107 | 25.09.2026 |
| U-20 | Warum DPV0 | Kursvorgabe 02_Modules_in_DP38: „Set the DP interrupt mode for all devices to DPV0“; FPBA-01-Readme: S7-kompatibler Master → alle Teilnehmer DP-V0 | 25.09.2026 |
| U-26 | AS-i-Belegung AA101/AA102 | Entspricht den Stromlaufplänen 11_ (AA101 Befehl Slave 2 DO-1, Endlagen Slave 1 DI-1/2; AA102 REV2 Slave 2 DO-2, Slave 1 DI-3/4) und der Tutor-Variablentabelle | 25.09.2026 |
| U-73 | AS-i-Kommentare / AA106 | Wie U-26; AA106-Endlagen I1.6/I1.7 laut Kursunterlage (Korrektur 10.11.2025) | 25.09.2026 |
| U-61 | Regelung nur AP202 | Aufgabenstellung: nur ein Regelkreis „CF204 mit Drehzahl AP202“ → AP201 mit fester Drehzahl zulässig | 25.09.2026 |
| U-76 | Einheiten | Messstellenliste 09: CP202/CP203 bar, CF204 l/min, CF203 l/s | 25.09.2026 |
| U-90 | FB2-Kommentar „PROFIBUS PA“ | Richtig: ND9000P hängen laut Topologie am PA-Segment LFA01-PA1 hinter dem DP/PA-Koppler (transparent, in TIA DP-Slaves) | 25.09.2026 |
| U-103 | AA004 nur im Bild | Handventil (Kennzeichen 8. Zeichen = 0, R&I) – Bedieneraufgabe; weiter in U-118 | 25.09.2026 |
| U-66 | AA203 ohne M0.1 | Seit 25.09.2026 hängt AA203 wie alle Bausteine an der Sperre M0.2 (OB1 NW13) ; seit 09.10.2026 ohne Bedingung (M0.2 entfernt) | 25.09.2026 |
| U-106 | pop_AA107 schrieb auf AA102 | Korrigiert – neuer Druck Popups.pdf 25.09.2026: alle Tasten auf Devices_AA107_… | 25.09.2026 |
| U-64 | FC7 in OB35 | Entscheidung Martin: so lassen (100 ms reichen) | 26.09.2026 |
| U-67 | Ventile ohne Verriegelung | Entscheidung Martin: so lassen (Pumpen verriegelt) | 26.09.2026 |
| U-68 | SeqAutoReq/SeqManReq unbenutzt | Entscheidung Martin: so lassen, FB5 nutzt HmiAuto-Puls | 26.09.2026 |
| U-84 | Setpoint-Kennung | Entscheidung Martin: ignorieren (ohne Wirkung) | 26.09.2026 |
| U-92 | FaultTimeout selbstquittierend | Entscheidung Martin: so lassen | 26.09.2026 |
| U-121 | FC2 + FC3 statt ein FC | Entscheidung Martin: so lassen, in der Abgabe begründen | 26.09.2026 |
| U-29 | DAO_EH-Ausgänge Cerabar | Entscheidung Martin: Module in der Hardware lassen | 26.09.2026 |
| U-33 | übrige CF204-Module | Entscheidung Martin: Module in der Hardware lassen | 26.09.2026 |
| U-102 | kein Meldearchiv | Entscheidung Martin: weglassen, Meldeanzeige reicht | 26.09.2026 |
| U-104 | zweimal „Flow (PV):“ im Bild Control | Kein Fehler: hinter io_PVpct steht ein Textfeld „%“, hinter io_PV „l/min“ – gleicher Messwert in zwei Einheiten (Martin) | 26.09.2026 |
| U-03 | OB87 angelegt? | OB87 COMM_FLT neu angelegt (leer) – `OB87_COMM_FLT.md` | 26.09.2026 |
| U-60 | Inbetriebnahme-Sperre M0.2 | M0.2 „CommissioningRelease“, Schließer vor allen Aufrufen, nur von Hand gesetzt, 0 nach Urlöschen = gesperrt; OB1 NW3 gelöscht – `OB1_Main.md` 6.1 – **am 09.10.2026 wieder entfernt** (U-130) | 26.09.2026 |
| U-63 | Fehler-OBs leer | OB86 ruft FC8 DpStationDiag → DB16.DpFailCount → FC7 Word3 Bit 7 → Meldung 37; übrige Fehler-OBs bewusst leer | 26.09.2026 |
| U-71 | CPU-Kommentar typAI | Kommentar auf „CPU 314C-2 DP“ geändert | 26.09.2026 |
| U-72 | PPO-03 in Kommentaren | Kommentare typDrive / FB3 auf PPO-04 geändert | 26.09.2026 |
| U-74 | CL101-Alarmlogik | FC7 invertiert (1 = Schalter OK), Meldung 29 und Kreis im Overview angepasst | 26.09.2026 |
| U-78 | FC2 Unterlaufschwelle | FC2 neu: Fehler nach NAMUR NE43 (≥ 29376 / ≤ −691) | 26.09.2026 |
| U-79 | Hysterese Grenzwerte | FC2/FC3 mit 1 % Hysterese | 26.09.2026 |
| U-80 | FC3 UNCERTAIN | FC3: Fault nur noch bei Status BAD | 26.09.2026 |
| U-81 | Kommentar CT204 | DB1-Kommentar „hardwired analog 4..20 mA“ | 26.09.2026 |
| U-89 | FB5 FaultCode 60 | FaultCodes 100 + Schritt / 200 + Schritt, Textliste SequenceFaults erweitert (Texte 130 … 160 siehe U-123) | 26.09.2026 |
| U-91 | FB2 Deviation | FB2 neu: Abweichung > 5 % länger als 30 s → Fault; Meldungen 6–8 und tf_Fault „VALVE FAULT“ | 26.09.2026 |
| U-105 | Sequence-Tasten Activate | SetBit auf Ereignis Click | 26.09.2026 |
| U-107 | Handsollwerte nicht eingebbar | io_HmiSP / io_HmiSpeed Ein/Ausgabe, io_SpeedAct Ausgabe | 26.09.2026 |
| U-108 | Mode-Feld pop_AA201 | auf Ausgabe geändert | 26.09.2026 |
| U-109 | Statustexte übereinander | exklusive Anzeige-Bits ShowReady/ShowStopped (typDrive/FB3) und DispRunning/DispStopped (FB5) als Sichtbarkeit | 26.09.2026 |
| U-111 | Only master on the bus | ausgeschaltet | 26.09.2026 |
| U-119 | Regler-AUTO ↔ AP202 | FB5: Flanke Regler-AUTO → AP202 Auto; AP202.SeqStart auch außerhalb der Sequenz bei Regler AUTO und AP201 läuft | 26.09.2026 |
| U-118 | Handventile / Bedienerhinweis | 7 Handventile im Overview eingezeichnet, Hinweistext „Before START – manual valves (on site)“ mit OPEN/CLOSED-Liste im Bild Sequence (HMI-Foto 08.10.2026 und Druck 09.10.2026 bestätigt) | 26.09.2026 |
| U-122 | AA107 im Rücklauf gezeichnet | AA107 als Ablassventil in eigenen Abgang verschoben (Leitung 203 teilt sich in AA203 Rücklauf und AA107 Ablass, wie R&I) – Screenshot Overview 26.09.2026 | 26.09.2026 |
| U-123 | Textliste SequenceFaults 130 … 160 | Texte vervollständigt („Device fault / mode change (…)“) – Angabe Martin, im HMI-Druck 09.10.2026 bestätigt | 26.09.2026 |
| U-77 | Testbetrieb FC6 / FB1 | entfällt: alle Bausteine laufen (seit 09.10.2026 ohne M0.2) (FB1 liefert Opened) – nur noch Online-Test | 26.09.2026 |
| U-88 | Testbetrieb FB5 Schritt 10 | entfällt: FB1/FB2 laufen (seit 09.10.2026 ohne M0.2) – nur noch Online-Test | 26.09.2026 |
| U-112 | Farbbereiche Stellventil-Symbole | Symbol library_8/9/10: 0 grau, 1 … 110 grün (nur ganze Zahlen; Werte dazwischen/außerhalb → statisch grau) – Screenshots Appearance | 26.09.2026 |
| U-124 | Anlaufverhalten STOP → RUN | OB100 (29.09.2026): NW1 M0.2 := 0 (Wiederanlaufsperre), NW4 Sequence_DB.Step := 0 → nichts läuft von selbst weiter. Handbefehle der Ventile (CmdOpen, HmiSP) bleiben bewusst erhalten (Martin). **09.10.2026:** M0.2 entfernt (U-130) → OB100 nur noch 5 NW, Step := 0 jetzt NW3 | 29.09.2026 |
| U-127 | FC6 prüft nur erstes Ventil | FC6 erweitert (05.10.2026): AP201 = LevelOK AND ((AA104 AND AA202 > 5 %) OR (AA102 AND AA201 > 5 %)) AND AA203 > 5 %; AP202 zusätzlich AA201 > 5 % AND AA203 > 5 %. AA106/AA107 werden nicht benutzt. im Druck 09.10.2026 bestätigt | 05.10.2026 |
| U-82 | FB3 Handstart nur ein Zyklus | FB3 neu (05.10.2026): gespeicherter Handstart `ManRun`, Quittierbit 1 s; OB100 NW4/5 (bis 08.10. NW5/6) löschen `ManRun` beim Anlauf – im Druck 09.10.2026 bestätigt (FB3, DB11/DB12 ManRun 22.0, ResetActive 22.1, ResetStart 24.0) | 05.10.2026 |
| U-128 | FB5 schließt Förderweg in Schritt 70 | FB5 Zeile 0174 (vorher 0166) `cmdRoute := Step >= 20 AND Step <= 75` – im Druck 09.10.2026 bestätigt | 05.10.2026 |
| U-130 | M0.2 entfernt / Wiederanlauf ohne Sperre | **Entscheidung Martin (09.10.2026): so lassen.** M0.2 bewusst gelöscht, weil die Erstinbetriebnahme abgeschlossen ist. Nach jedem Anlauf läuft das Programm sofort; Handbefehle der Ventile (`CmdOpen`, `HmiSP`) wirken gleich wieder – gewollt. Pumpen bleiben aus (ManRun), Kette in Schritt 0. | 09.10.2026 |

| U-131 | FC5 CT203/CT204 vertauscht | Im Druck 09.10.2026 war Zeile 0015 (CT204) statt 0014 (CT203) auskommentiert – am 09.10.2026 korrigiert (Screenshot Martin, T-40) | 09.10.2026 |
