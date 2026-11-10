# _Overview – Project_Pumping-Station

> Übersicht über die Programmstruktur der CPU.
> **Grundlage:** Screenshots Project tree / Hardware sowie TIA-Druck `Program-Modules(Print)_2026_09_25`, `…_2026_09_26` und **`…_2026_10_09`** (aktueller Stand aller Bausteine, PLC-Variablen, HMI).
> Stand: **alle Bausteine der CPU dokumentiert**. Aufgaben und Aufrufstruktur sind aus dem Code bestätigt.
> Alle offenen, unklaren und vermuteten Punkte sind zusätzlich in **`Unklar.md`** gesammelt.
> Erklärung des Programmablaufs (Anlauf, Zyklus, Zeilen): Ordner **`_Program_Explanation`**, Einstieg `Program_Overview.md`.

---

## 1. Projekt / Hardware

| Punkt | Wert |
|---|---|
| Projektname | Project_Pumping-Station |
| Gerät | PLC_1 |
| CPU | CPU 314C-2 DP (S7-300), 6ES7 314-6CG03-0AB0, Firmware V2.6 |
| Weitere Baugruppen | PS 307 2A (Slot 1), AI 8x12BIT 6ES7 331-7KF02-0AB0 (Slot 4) |
| Netzwerke | MPI_1 (Adresse 2), PROFIBUS_1 (Adresse 11, DP-Master, 1.5 Mbps) |
| DP-Slaves (PROFIBUS_1) | LFA01-ASi (AS-i-Master, Adr. 12), CP202 / CP203 (Cerabar M 5x), CF204 (FEX300/FEX500), AA201 / AA202 / AA203 (ND9000P2), AP201 / AP202 (ABB FPBA-01) |
| HMI | HMI_PC (SIMATIC PC Station, CP 5711 MPI-Adresse 0, WinCC RT Advanced V16.0.0.0, 150 PowerTags) über MPI_1 |
| Remanenz | MB 0 … MB 15, Z 0 … Z 7 |
| GSD-Dateien | 597_1745 (= LFA01-ASi), yp0206ca (= AA201 … AA203), eh3x1553 (= CP202, CP203), abb_3430 (= CF204), abb0959 (= AP201, AP202), nel206ca (unbenutzt – am 25.09.2026 aus dem Projekt gelöscht) |
| Details Hardware | siehe `HW_PLC_1_Konfiguration.md`, `HW_Netzwerk.md` und `HW_HMI_PC.md` |
| Offene / unklare Punkte | siehe `Unklar.md` |
| TIA-Portal-Version | **V16** (laut Kommentar in UDT typAI: „Target: CPU 314C-2 DP (S7-300), TIA Portal V16“; WinCC RT Advanced 16.0.0.0) |
| Programmerstellung | FCs/FBs/UDTs aus einer **externen SCL-Quelle** generiert (Kommentar in UDT typAI); OBs und FC6 in KOP |
| Anlagenkennung | **LFA01** – „Pumping module“; Kennzeichen AA = Armatur, AP = Pumpe, CF = Durchfluss, CL = Füllstand, CP = Druck, CT = Temperatur |
| Weitere Ordner im Project tree | Device configuration, Online & diagnostics, Program blocks, System blocks, Technology objects (zugeklappt) |

---

## 2. Anzahl der Bausteine

| Typ | Anzahl | Nummern |
|---|---|---|
| Organisationsbausteine (OB) | 9 | OB1, OB35, OB82, OB85, OB86, OB87, OB100, OB121, OB122 |
| Funktionen (FC) | 8 | FC1 … FC8 |
| Funktionsbausteine (FB) | 6 | FB1 … FB6 |
| Datenbausteine (DB) | 16 | DB1, DB2, DB16 global; DB3 … DB15 Instanz |
| PLC-Datentypen (UDT) | 5 | UDT1 … UDT5 |
| System-FB (Program resources) | 1 | FB41 CONT_C |
| PLC-Variablen | 59 | Default tag table |

---

## 3. Organisationsbausteine (OB)

Alle OBs: Sprache KOP, Nummerierung Manual, Version 0.1.

| OB | Name | Aufgabe | Doku-Datei |
|---|---|---|---|
| OB1 | Main | Zyklus: Hilfsmerker AlwaysTRUE/FALSE, FC6, FB5, alle Gerätebausteine (ohne Bedingung) | `OB1_Main.md` |
| OB35 | CYC_INT5 | Weckalarm **100 ms**: FC5 Messwerte, FB4 Durchflussregelung, FB6 Mittelwert, FC7 Alarme | `OB35_CYC_INT5.md` |
| OB82 | I/O_FLT1 | Diagnosealarm – **leer** | `OB82_IO_FLT1.md` |
| OB85 | OBNL_FLT | Programmablauffehler – **leer** | `OB85_OBNL_FLT.md` |
| OB86 | RACK_FLT | Stationsausfall DP-Slave → FC8 zählt ausgefallene Teilnehmer (Meldung 37) | `OB86_RACK_FLT.md` |
| OB87 | COMM_FLT | Kommunikationsfehler – **leer** (neu 26.09.2026) | `OB87_COMM_FLT.md` |
| OB100 | COMPLETE RESTART | Anlauf: FC4 Messbereiche/Grenzwerte, DpFailCount := 0, Schrittkette := 0, ManRun AP201/AP202 := 0 (5 Netzwerke) | `OB100_COMPLETE_RESTART.md` |
| OB121 | PROG_ERR | Programmierfehler – **leer** | `OB121_PROG_ERR.md` |
| OB122 | MOD_ERR | Peripheriezugriffsfehler – **leer** | `OB122_MOD_ERR.md` |

> OB82, OB85, OB87, OB121, OB122 verhindern nur den CPU-STOP; OB86 wertet den PROFIBUS-Stationsausfall aus (U-63 erledigt).

---

## 4. Funktionen (FC)

Alle FCs: Nummerierung Automatic, Version 0.1.

| FC | Name | Sprache | Aufgabe | Doku-Datei |
|---|---|---|---|---|
| FC1 | Scale | SCL | Rohwert SM 331 (0 … 27648) → physikalischer Wert, begrenzt | `FC1_Scale.md` |
| FC2 | ProcessAI | SCL | verdrahteter Messwert: Fault nach NAMUR NE43, Skalierung (FC1), Grenzwerte mit 1 % Hysterese → typAI | `FC2_ProcessAI.md` |
| FC3 | ProcessAI_PA | SCL | PA-Messwert: Übernahme, Fault nur bei Status BAD, Grenzwerte mit Hysterese → typAI_PA | `FC3_ProcessAI_PA.md` |
| FC4 | InitMeasurements | SCL | schreibt Messbereiche und Grenzwerte in DB1 (aus OB100) | `FC4_InitMeasurements.md` |
| FC5 | ReadMeasurements | SCL | liest alle Messwerte (`:P`) und ruft FC2 (7 ×) / FC3 (3 ×) auf | `FC5_ReadMeasurements.md` |
| FC6 | Interlocks | KOP | Pumpenfreigaben AP201 / AP202 (Trockenlaufschutz, offene Ventile, AP201 läuft) | `FC6_Interlocks.md` |
| FC7 | BuildAlarms | SCL | packt Fehler-/Alarmbits in 3 Alarmwörter (DB16) für WinCC | `FC7_BuildAlarms.md` |
| FC8 | DpStationDiag | SCL | zählt ausgefallene PROFIBUS-Teilnehmer (aus OB86), neu 26.09.2026 | `FC8_DpStationDiag.md` |

---

## 5. Funktionsbausteine (FB) mit Instanz-DBs

Alle FBs: Sprache SCL, Nummerierung Automatic, Version 0.1. Instanz-DBs alle remanent.

| FB | Name | Aufgabe | Instanz-DBs | Doku-Datei |
|---|---|---|---|---|
| FB1 | ValveOnOff | Auf/Zu-Ventil am AS-i: Auto/Hand, Verriegelung, Laufzeitüberwachung 15 s | DB3 AA101, DB4 AA102, DB5 AA104, DB6 AA106, DB7 AA107 | `FB1_ValveOnOff.md` |
| FB2 | ValveCtrl | Stellventil ND9000P: Auto/Hand, Sollwert 0 … 100 %, Status 16#80 | DB8 AA201, DB9 AA202, DB10 AA203 | `FB2_ValveCtrl.md` |
| FB3 | Drive | ACS880 mit FPBA-01 (PPO-4): Steuer-/Statuswort, Drehzahl 100 % = 20000 | DB11 AP201, DB12 AP202 | `FB3_Drive.md` |
| FB4 | FlowControl | PI-Regler (CONT_C) Durchfluss CF204 → Drehzahl AP202, Toleranzband | DB13 FlowControl_CF204 | `FB4_FlowControl.md` |
| FB5 | Sequence | Schrittkette Umwälzbetrieb Behälter → Pumpen → Behälter, Durchfluss halten | DB14 Sequence_DB | `FB5_Sequence.md` |
| FB6 | FlowAverage | Ringpuffer 100 Werte (10 s), Mittelwert CF204 | DB15 FlowAverage_CF204 | `FB6_FlowAverage.md` |

### Anlagenkennzeichen und Busgeräte

| Kennzeichen | Bedeutung | Gerät | Baustein |
|---|---|---|---|
| AA101, AA102, AA104, AA106, AA107 | Auf/Zu-Ventile (AA101 „line selection“, AA107 „water to drain“) | über AS-i (LFA01-ASi) | FB1 |
| AA201 … AA203 | Stellventile | YP0 ND9000P2 (PROFIBUS, Adr. 13 … 15) | FB2 |
| AP201, AP202 | Pumpenantriebe | ABB ACS880 / FPBA-01 (PROFIBUS, Adr. 19 / 20) | FB3 |
| CF203 | Durchfluss nach den Pumpen 0 … 5 l/s | AI 8x12BIT Kanal 0 | FC2 |
| CF204 | Durchfluss, Regelgröße (l/min) | ABB FEX300/FEX500 PA (Adr. 18) | FC3, FB4, FB6 |
| CL101 | Hochstand-Schalter Behälter BB001 | integrierte DI I124.0 | FC5 |
| CL201 | Füllstand Behälter BB001 0 … 100 % | AI Kanal 1 | FC2, FC6 |
| CP201 | Druck nach den Pumpen 0 … 6 bar | AI Kanal 2 | FC2 |
| CP202, CP203 | Druck | Cerabar M 5x PA (Adr. 16 / 17) | FC3 |
| CT201 … CT204 | Temperaturen (CT201 Behälter BB001) | AI Kanal 3, 4, 7, 6 | FC2 |

---

## 6. Globale Datenbausteine

| DB | Name | Inhalt | Doku-Datei |
|---|---|---|---|
| DB1 | Measurements | alle Messwerte (7 × typAI, 3 × typAI_PA, CL101_High), 298 Byte | `DB1_Measurements.md` |
| DB2 | Devices | alle Geräte (5 × typValveOnOff, 3 × typValveCtrl, 2 × typDrive), 160 Byte | `DB2_Devices.md` |
| DB16 | HmiAlarms | 3 Alarmwörter für WinCC | `DB16_HmiAlarms.md` |

Alle globalen DBs: alle Elemente remanent, Startwerte 0 / false (auch Messbereiche und Grenzwerte in DB1).

---

## 7. PLC-Datentypen, Variablen, System-Bausteine

| Objekt | Inhalt | Doku-Datei |
|---|---|---|
| UDT1 typAI | verdrahteter Messwert (32 Byte) | `UDT1_typAI.md` |
| UDT2 typAI_PA | PA-Messwert (24 Byte) | `UDT2_typAI_PA.md` |
| UDT3 typValveOnOff | Auf/Zu-Ventil (2 Byte) | `UDT3_typValveOnOff.md` |
| UDT4 typValveCtrl | Stellventil (30 Byte) | `UDT4_typValveCtrl.md` |
| UDT5 typDrive | Antrieb (30 Byte) | `UDT5_typDrive.md` |
| PLC-Variablen | 58 Variablen, Default tag table (M0.2 am 09.10.2026 entfernt) | `PLCTags.md` |
| FB41 CONT_C | Siemens-PID-Regler V1.5 (Multiinstanz in FB4) | in `FB4_FlowControl.md` 6 |

---

## 8. Programmstruktur

Alle Aufrufe ohne Bedingung (EN an der Stromschiene) – die Freigabe M0.2 "CommissioningRelease" ist seit 09.10.2026 entfernt.

```
OB100 COMPLETE RESTART
 ├─ NW1  FC4 InitMeasurements                              → DB1 (Bereiche, Grenzwerte)
 ├─ NW2  MOVE 0 → DB16.DpFailCount
 ├─ NW3  MOVE 0 → DB14.Step (Schrittkette idle)
 └─ NW4/5  R DB11/DB12.ManRun (gespeicherter Handstart AP201/AP202)

OB1 Main – zyklisch
 ├─ NW1  M0.0 "AlwaysTRUE"  setzen
 ├─ NW2  M0.1 "AlwaysFALSE" rücksetzen
 ├─ NW3  FC6 Interlocks                            → DB2 AP201/202.Interlock
 ├─ NW4  FB5 Sequence / DB14                       → DB2 Seq…, DB13 Auto/SP
 ├─ NW5–9   FB1 ValveOnOff / DB3–DB7 (AA101 … AA107)  ↔ DB2, I0.0 … I1.7 / Q1.x
 ├─ NW10–12 FB2 ValveCtrl  / DB8–DB10 (AA201 … AA203) ↔ DB2, PROFIBUS :P
 └─ NW13–14 FB3 Drive      / DB11, DB12 (AP201, AP202) ↔ DB2, PROFIBUS :P

OB35 CYC_INT5 – alle 100 ms
 ├─ NW1  FC5 ReadMeasurements                      → DB1
 │        ├─ FC2 ProcessAI (7 ×) ── FC1 Scale
 │        └─ FC3 ProcessAI_PA (3 ×)
 ├─ NW2  FB4 FlowControl / DB13 ── FB41 CONT_C   
 │        PV = CF204.Value → Out = AP202.SeqSpeed
 ├─ NW3  FB6 FlowAverage / DB15                  
 └─ NW4  FC7 BuildAlarms                           → DB16 HmiAlarms

OB86 RACK_FLT
 └─ NW1  FC8 DpStationDiag (EvClass)                       → DB16.DpFailCount

OB82 / OB85 / OB87 / OB121 / OB122   Fehler-OBs, leer
```

### Datenfluss (vereinfacht)

```
Peripherie ─► FC5/FC2/FC3 ─► DB1 Measurements ─┬─► FC6 Interlocks ─► DB2.APxxx.Interlock
                                               ├─► FB4 FlowControl ─► DB2.AP202.SeqSpeed
                                               ├─► FB6 FlowAverage
                                               └─► FC7 BuildAlarms ─► DB16 ─► HMI (Alarme)
HMI ─► DB14 (Start/Stopp) ─► FB5 Sequence ─► DB2 (Seq…/HmiAuto), DB13 (Auto/SP)
DB2 ◄─► FB1 / FB2 / FB3 ◄─► Peripherie (AS-i, ND9000, ACS880)
```

### Inbetriebnahme-Freigabe M0.2 – entfernt (09.10.2026)

Bis 08.10.2026 hingen alle Anwenderbausteine in OB1/OB35 an M0.2 "CommissioningRelease", und OB100 setzte M0.2 bei jedem Anlauf auf 0 (Wiederanlaufsperre). Im Druck vom 09.10.2026 ist M0.2 komplett entfernt: Das Programm läuft nach STOP → RUN **sofort**. Folge: Handbefehle der Ventile (`CmdOpen`, `HmiSP`, remanent) wirken gleich nach dem Anlauf; Pumpen bleiben aus (ManRun wird in OB100 gelöscht), die Schrittkette steht auf 0 (U-130).

---

## 9. Stand der Dokumentation

| Bereich | Status |
|---|---|
| Hardwarekonfiguration CPU (`HW_PLC_1_Konfiguration.md`) | erledigt |
| Netzwerk / PROFIBUS / MPI (`HW_Netzwerk.md`) | erledigt (alle 9 DP-Slaves) |
| Hardware HMI_PC (`HW_HMI_PC.md`) | erledigt (offen: Properties PC-Station, Catalog information CP 5711) |
| OB1, OB35, OB82, OB85, OB86, OB87, OB100, OB121, OB122 | erledigt (TIA-Druck 09.10.2026) |
| FC1 – FC8 | erledigt (TIA-Druck 09.10.2026) |
| FB1 – FB6 inkl. Instanz-DBs DB3 – DB15 | erledigt (TIA-Druck 09.10.2026) |
| DB1, DB2, DB16 | erledigt (TIA-Druck) |
| UDT1 – UDT5, PLC-Variablen, FB41 | erledigt |
| HMI (Bilder, Variablen, Meldungen) | erledigt |

---

## 10. HMI (HMI_PC / HMI_RT_1, WinCC RT Advanced V16)

| Datei | Inhalt |
|---|---|
| `HMI_Runtime_Settings.md` | Runtime-Einstellungen, Verbindung HMI_Connection_1 (MPI, CPU Adr. 2) |
| `HMI_Template_Main.md` | Vorlage mit Navigation, Global screen, Slide-ins (alle aus) |
| `HMI_Screen1_Overview.md` | Startbild – Anlagenschema LFA01 mit Behälter BB001, Pumpen, Ventilen, Messwerten |
| `HMI_Screen2_Control.md` | Durchflussregler CF204 (FB4): Werte, Parameter, Auto/Hand, Trend |
| `HMI_Screen3_Sequence.md` | Schrittkette (FB5): Start/Stopp/Quittieren, Schritt-/Fehlertexte, Einstellungen, Betriebsarten |
| `HMI_Screen4_Alarms.md` | Meldeanzeige |
| `HMI_Popups.md` | 10 Faceplates: 5 × Auf/Zu-Ventil, 3 × Stellventil, 2 × Antrieb |
| `HMI_Tags.md` | 156 HMI-Variablen (alle absolut, 1 s), Adressen gegen PLC geprüft |
| `HMI_Alarms.md` | 36 Bitmeldungen auf DB16 (= FC7), Meldeklassen |
| `HMI_Textlisten_Benutzer.md` | Textlisten, Benutzer/Gruppen, leere Abschnitte |
| `HMI_Bilder/` | Hardcopies der Bilder und Pop-ups aus dem Druck |

```
Template_Main  [Overview] [Control] [Sequence] [Alarms]
 ├─ Screen 1 Overview (Startbild) ── Klick auf Gerätesymbol → pop_AA101 … pop_AP202 (Toggle)
 ├─ Screen 2 Control   ↔ DB13 FlowControl_CF204, DB15, DB1.CF204, DB2.AP202
 ├─ Screen 3 Sequence  ↔ DB14 Sequence_DB, DB2.*.AutoMode
 └─ Screen 4 Alarms    ← DB16 HmiAlarms (36 Bitmeldungen)
```

**Wichtigste Befunde HMI:** Handsollwerte Stellventile/Antriebe nicht eingebbar (U-107); keine Zugriffsrechte (U-110).

---

## Projektprüfung

Abgleich mit Aufgabenstellung, Kursanleitung, Topologie, E/A-Liste und Stromlaufplänen: **`Projektpruefung_Aufgabenstellung.md`** (25.09.2026).
