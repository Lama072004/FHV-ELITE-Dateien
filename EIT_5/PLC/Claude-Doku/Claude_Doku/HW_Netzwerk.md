# HW_Netzwerk – Netzwerksicht, PROFIBUS- und MPI-Konfiguration

> **Grundlage:** Screenshot *Devices & networks → Network view*, Properties von PROFIBUS_1 und MPI_1 sowie Properties und Device overview aller 9 DP-Slaves.
> **Stand:** Netzwerksicht komplett. **Alle 9 DP-Slaves komplett** (LFA01-ASi, AA201, AA202, AA203, CP202, CP203, CF204, AP201, AP202).
> Was auf den Screenshots nicht zu sehen ist, ist mit **[fehlt]** markiert. Abgeschnittene Texte sind mit „…“ übernommen.

---

## 1. Netzwerke

| Subnetz | Typ | Farbe in Netzwerksicht | Teilnehmer | Geschwindigkeit |
|---|---|---|---|---|
| **PROFIBUS_1** | PROFIBUS DP | magenta | PLC_1 (DP-Master, Adresse 11) + 9 DP-Slaves | 1.5 Mbps |
| **MPI_1** | MPI | orange | PLC_1 (MPI-Adresse 2) ↔ HMI_PC (CP 5711) | 187.5 kbps |

### 1.1 Properties PROFIBUS_1

**General / Network settings**

| Parameter | Wert |
|---|---|
| Name | PROFIBUS_1 |
| S7 subnet ID | 4689 - 1 |
| Highest PROFIBUS address | 126 |
| Transmission speed | 1.5 Mbps |
| **Profile** | **User-defined** (Vorgabe) |

**Cable configuration**

| Parameter | Wert |
|---|---|
| Take into account the following cable configuration | ☐ nicht aktiviert |
| Kupfer: Anzahl Repeater / Kabellänge | 0 / 0.001 (ausgegraut) |
| LWL: Anzahl OLMs, OBTs / Kabellänge | 0 / 0.001 (ausgegraut) |
| Optical ring, OLM/P12, OLM/G12, OLM/G12-EEC, OLM/G12-1300 | ☐ (ausgegraut) |

**Additional network devices**

| Parameter | not in project | Total |
|---|---|---|
| Take into account the following network devices | ☐ nicht aktiviert | |
| DP master | 0 | 1 |
| DP slaves or passive devices | 0 | 9 |
| Active devices with FDL/FMS/S7 communication load | 0 | 1 |
| Share of the FDL/FMS/S7 communication in the entire bus load | Medium (ausgegraut) | |

**Bus parameters**

| Parameter | Wert | | Parameter | Wert |
|---|---|---|---|---|
| Enable cyclic distribution of bus parameters | ✔ | | | |
| Tslot_Init | 100 t_Bit | | Tslot | 100 t_Bit |
| Max. Tsdr | 60 t_Bit | | Tid2 | 60 t_Bit |
| Min. Tsdr | 11 t_Bit | | Trdy | 11 t_Bit |
| Tset | 1 t_Bit | | Tid1 | 37 t_Bit |
| Tqui | 0 t_Bit | | **Ttr** (Target Rotation Time) | 20305 t_Bit = **13.500 ms** |
| Gap factor | 10 | | **Ttr typical** | 4802 t_Bit = **3.200 ms** |
| Retry limit | 1 | | **Watchdog** | 7500000 t_Bit = **5000.000 ms** |

> **Ausdruck `00_PLC_Distributed IO.pdf`:** Die einstellbaren Werte sind gleich. Tslot, Tid1, Tid2, Trdy und Ttr typical stehen im Ausdruck auf 0; der neue Screenshot (25.09.2026) bestätigt 100 / 37 / 60 / 11 / 4802 t_Bit → TIA druckt die berechneten Werte nicht mit (U-113 erledigt).

**Vergleich mit dem Standard-Profil „DP“** (Screenshot Martin: Profil testweise auf „DP“ umgestellt):

| Parameter | Projekt (User-defined) | Profil „DP“ (von TIA berechnet) |
|---|---|---|
| Tslot_Init / Tslot | 100 / 100 t_Bit | **300 / 300 t_Bit** |
| Max. Tsdr / Tid2 | 60 / 60 t_Bit | **150 / 150 t_Bit** |
| Min. Tsdr / Trdy | 11 / 11 t_Bit | 11 / 11 t_Bit |
| Tset / Tqui / Tid1 | 1 / 0 / 37 t_Bit | 1 / 0 / 37 t_Bit |
| Gap factor / Retry limit | 10 / 1 | 10 / 1 |
| Ttr | 20305 t_Bit = 13.5 ms | 34481 t_Bit = **23.0 ms** |
| Ttr typical | 4802 t_Bit = 3.2 ms | 5472 t_Bit = 3.6 ms |
| **Watchdog** | 7500000 t_Bit = **5000 ms** | 103131 t_Bit = **68.8 ms** |
| Recalculate | aktiv | ausgegraut |

**Bewertung *(Interpretation)*:**
- Im Profil „DP“ setzt TIA **Max. Tsdr = 150 t_Bit** – das ist genau der Wert aus den GSDs (MaxTsdr_1.5M = 150). Im Projekt sind **60 t_Bit** eingestellt, und die Slot-Zeit ist mit 100 statt 300 t_Bit nur ein Drittel. Antwortet ein Slave so langsam, wie es seine GSD erlaubt, wertet der Master das als fehlende Antwort → Wiederholungen / mögliche Slave-Ausfälle (OB86 ist leer, U-63).
- **Watchdog 5000 ms statt 68.8 ms:** Fällt der Master oder der Bus aus, halten die Slaves ihre Ausgänge bis zu **5 s** (Standard: rund 70 ms), bevor sie in den sicheren Zustand gehen (z. B. Antriebe Failsafe „Stop“).
- **Profil „User-defined“ ist eine Vorgabe (Martin, 25.09.2026; Kursanleitung 02)** und bleibt so. Laut Kurs-Screenshot stehen dabei aber **Tslot_Init 300 / Max. Tsdr 150** (nur der Watchdog wird geändert) → U-115. Der Grund wird bei der Gesamtdurchsicht betrachtet; die beiden Punkte oben sind nur als Hinweis festgehalten.


**Constant bus cycle time**

| Parameter | Wert |
|---|---|
| Enable constant bus cycle time | ☐ **nicht aktiviert** |
| Number of OPs/PGs/TDs on PROFIBUS – Not in project / Total | 0 / 0 (ausgegraut) |
| DP cycle time automatic minimum | ✔ (ausgegraut) |
| Constant DP bus cycle time | 0.000 ms (ausgegraut) |
| Automatic Ti/To values | ✔ (ausgegraut) |
| Time Ti / Time To | 0.000 ms / 0.000 ms (ausgegraut) |
| Detailed overview – PLC_1 isochronous | ☐ |

→ Kein Äquidistanz-/Taktsynchronbetrieb. Das passt zu den SYNC/FREEZE-Gruppen, die bei allen Slaves nicht aktiv sind.

### 1.2 Properties MPI_1

| Parameter | Wert |
|---|---|
| Name | MPI_1 |
| S7 subnet ID | 4689 - 2 |
| Highest MPI address | 31 |
| Transmission speed | 187.5 kbps |

MPI-Adresse des HMI_PC (CP 5711_1): **0** – Details siehe `HW_HMI_PC.md`.

---

## 2. Netzwerksicht (Aufbau)

```
PLC_1  CPU 314C-2 DP
 │
 ├─ DP [X2] ── PROFIBUS_1  (DP-Mastersystem [1], 1.5 Mbps)
 │              ├─ LFA01-ASi   FLX ASI MA PB SF
 │              ├─ CP202       Cerabar M 5x
 │              ├─ CP203       Cerabar M 5x
 │              ├─ CF204       FEX300/FEX500…
 │              ├─ AA201       YP0 ND9000P2
 │              ├─ AA202       YP0 ND9000P2
 │              ├─ AA203       YP0 ND9000P2
 │              ├─ AP201       ABB Drives FPBA…
 │              └─ AP202       ABB Drives FPBA…
 │
 └─ MPI [X1] ── MPI_1
                └─ HMI_PC      SIMATIC PC Stat…  (CP 5711, WinCC RT Adv)
```

Anordnung in der Netzwerksicht: obere Reihe PLC_1, LFA01-ASi, CP202, CP203, CF204 – untere Reihe AA201, AA202, AA203, AP201, AP202 – darunter HMI_PC.

---

## 3. Teilnehmer

### 3.1 PROFIBUS_1

| Name | Gerät (laut Netzwerksicht) | Zugeordnet zu | PROFIBUS-Adresse | GSD-Datei |
|---|---|---|---|---|
| PLC_1 | CPU 314C-2 DP | – (DP-Master) | 11 | – |
| LFA01-ASi | FLX ASI MA PB SF | PLC_1 | 12 | 597_1745.gsd |
| CP202 | Cerabar M 5x | PLC_1 | 16 | eh3x1553.gsd |
| CP203 | Cerabar M 5x | PLC_1 | 17 | eh3x1553.gsd |
| CF204 | FEX300/FEX500 series | PLC_1 | 18 | abb_3430.gsd |
| AA201 | YP0 ND9000P2 | PLC_1 | 13 | yp0206ca.gsd |
| AA202 | YP0 ND9000P2 | PLC_1 | 14 | yp0206ca.gsd |
| AA203 | YP0 ND9000P2 | PLC_1 | 15 | yp0206ca.gsd |
| AP201 | ABB Drives FPBA-01 DP-V0 | PLC_1 | 19 | abb0959.gsd |
| AP202 | ABB Drives FPBA-01 DP-V0 | PLC_1 | 20 | abb0959.gsd |

**Zuordnung GSD-Dateien** (aus den Properties der Slaves):

| GSD-Datei | Gerät |
|---|---|
| 597_1745.gsd | LFA01-ASi (FLX ASI MA PB SF) – **bestätigt** |
| eh3x1553.gsd | CP202, CP203 (Cerabar M 5x) – **bestätigt** |
| abb_3430.gsd | CF204 (FEX300/FEX500 PA Flow) – **bestätigt** |
| abb0959.gsd | AP201, AP202 (ABB FPBA-01) – **bestätigt** |
| yp0206ca.gsd | AA201, AA202, AA203 (YP0 ND9000P2) – **bestätigt** |
| ~~nel206ca.gsd~~ | von keinem Slave verwendet → am **25.09.2026 von Martin als unbenutzte GSD aus dem Projekt gelöscht** (U-22) |

### 3.3 GSD-Dateien (Inhalt)

Quelle: GSD-Dateien in `C:\Claude_Workspace\PLC\GSD_FIles_Projekt` (Kopfdaten ausgelesen).

| Datei | Hersteller | Model_Name | Ident | GSD-Rev. | Revision / Stand | Geräte |
|---|---|---|---|---|---|---|
| 597_1745.gsd | Phoenix Contact | FLX ASI MA PB SF (AS-i-Gateway) | 0x1745 | 5 | 1.11.2.4, 01.07.2005 | LFA01-ASi |
| EH3X1553.GSD | Endress+Hauser | Cerabar M 5x | 0x1553 | 5 | Profile 3.02, V1.2 vom 15.10.2010 | CP202, CP203 |
| ABB_3430.gsd | ABB Automation | FEX300/FEX500 series („FEX300/FEX500 PA Flow“) | 0x3430 | 5 | 1.0.0, SW 00.01.02 | CF204 |
| yp0206ca.gsd | Metso Automation | YP0 ND9000P2 | 0x06CA | 3 | YP0 3.0, Version 2.00 vom 23.11.2005 | AA201, AA202, AA203 |
| ABB0959.gsd | ABB Oy | ABB Drives FPBA-01 DP-V0 | 0x0959 | 2 | 2.10, Stand 23.01.2019 | AP201, AP202 |

Außerdem im Ordner: Bitmaps der Geräte (5971745*, EH1553_*, FEX3_5_*, FPBAmap*, **nel06can.bmp**). `nel06can.bmp` ist das Gerätebild von **yp0206ca.gsd** (Bitmap_Device = „Nel06CAn“), nicht eine eigene GSD.

**Eigenschaften laut GSD**

| Datei | DPV1_Slave | C1 Read/Write | Fail_Safe | SYNC / FREEZE | MaxTsdr bei 1.5 Mbps | Module im Projekt |
|---|---|---|---|---|---|---|
| 597_1745.gsd | 1 | 1 | 1 | 1 / 1 | 150 t_Bit | 4 Byte Digital Input (0-7), 4 Byte Digital Output (0-7) |
| EH3X1553.GSD | 1 | 1 | – | 1 / 1 | 150 t_Bit | AI: OUT, DAO_EH: IN (Alternative „Free Place“) |
| ABB_3430.gsd | 1 | – | 1 | 0 / 0 | 150 t_Bit | alle 9 möglichen Module (Alternative „Not used (Empty Module)“) |
| yp0206ca.gsd | 1 | – | 0 | 0 / 0 | 150 t_Bit | SP+READBACK+POS_D (5 Byte aus / 7 Byte ein) |
| ABB0959.gsd | – („DP-V0“) | – | 1 | 0 / 0 | 100 t_Bit | PPO-04, 0 PKW + 6 PZD (konsistente Variante, 0xF5) |

**Auffälligkeiten**

- **DPV1 status:** Das Feld ist ausgegraut und lässt sich nicht anklicken → von TIA fest aus der GSD vorgegeben, nicht änderbar (U-21 erledigt). Die unterschiedlichen Werte der Slaves passen zu den GSD-Einträgen: 0x80 bei den Slaves mit *C1_Read_Write_supp* (LFA01-ASi, CP202/203), 0x40 bei *Fail_Safe* = 1 (LFA01-ASi, CF204), 0x08 im 3. Byte bei den GSDs mit *Prm_Block_Structure* (CP202/203, CF204) *(Interpretation)*.
- **ABB0959.gsd passt nicht zum Projekt:** Im Ordner ist Stand 2019 mit PZD1 … **PZD12** Failsafe values („09.11.2012 Added Failsafe values for PPO7/8“), Länge User Data **30**, SYNC und FREEZE nicht unterstützt. Im Projekt sind es PZD1 … **PZD10**, Länge **26** (0x1A), und FREEZE ist aktiviert (ausgegraut) → AP201/AP202 wurden mit einem **älteren Stand** dieser GSD angelegt. **Bestätigt** durch Screenshot AP201 Device-specific parameters (25.09.2026): Length of User Data 26, PZD1 … PZD10. Im Dialog *Installed GSDs* ist bei keiner GSD eine Version eingetragen. Bei **PPO-04** werden nur PZD1 … PZD6 übertragen, PZD7 … PZD12 haben keine Wirkung → **keine Aktion nötig** *(Interpretation)*; relevant erst bei Geräteaktualisierung (U-114 erledigt).
- **Max. Tsdr:** Die GSDs geben bei 1.5 Mbps MaxTsdr = **150 t_Bit** (bzw. 100 t_Bit bei FPBA-01) an. Am PROFIBUS_1 (Profil User-defined) ist Max. Tsdr = **60 t_Bit** und Tslot = 100 t_Bit eingestellt → kleiner als die Antwortzeit laut GSD. Bestätigt durch den Vergleich mit Profil „DP“ (1.1): dort berechnet TIA Max. Tsdr = 150 t_Bit, Tslot = 300 t_Bit *(siehe U-38)*.
- Das Failsafe-Timeout von FPBA-01 (Standard 30) hat auch in der GSD **keine Einheit** (U-35 bleibt offen).

### 3.2 MPI_1

| Name | Gerät | Schnittstelle | Adresse |
|---|---|---|---|
| PLC_1 | CPU 314C-2 DP | MPI interface_1 [X1] | 2 |
| HMI_PC | SIMATIC PC Stat… | CP 5711_1 | 0 |

Auf dem HMI_PC läuft **WinCC RT Advanced V16.0.0.0** (HMI_RT_1). Hardware des HMI_PC → `HW_HMI_PC.md`, die HMI-Projektierung wird separat dokumentiert.

---

## 4. Zusammenhang Busteilnehmer ↔ Programmbausteine *(vermutet, aus gleichen Kennzeichen)*

| Busteilnehmer | Baustein / Instanz-DB |
|---|---|
| AA201, AA202, AA203 (ND9000P2) | FB2 ValveCtrl → DB8 ValveCtrl_AA201, DB9 ValveCtrl_AA202, DB10 ValveCtrl_AA203 |
| AP201, AP202 (ABB FPBA-01) | FB3 Drive → DB11 Drive_AP201, DB12 Drive_AP202 |
| CF204 (FEX300/FEX500) | FB4 FlowControl → DB13 FlowControl_CF204, FB6 FlowAverage → DB15 FlowAverage_CF204 |
| CP202, CP203 (Cerabar M 5x) | vermutlich FC3 ProcessAI_PA / FC5 ReadMeasurements → DB1 Measurements |
| LFA01-ASi (AS-i-Master) | Endlagen und Befehle der Auf/Zu-Ventile AA101 … AA107 (FB1 ValveOnOff) – **bestätigt**, Bitbelegung siehe `OB1_Main.md` 7.1 |

Die Auf/Zu-Ventile AA101 … AA107 sind **nicht** als eigene PROFIBUS-Teilnehmer in der Netzwerksicht.

---

## 5. DP-Slave LFA01-ASi

### 5.1 General

| Parameter | Wert |
|---|---|
| Name | LFA01-ASi |
| Autor | AI4622 |
| Kommentar | – |
| Slot | 0 |

### 5.2 Catalog information

| Parameter | Wert |
|---|---|
| Short designation | FLX ASI MA PB SF |
| Description | (597_1745.gsd) |
| Article number | – (leer) |
| Firmware version | V1.0 |
| GSD file | **597_1745.gsd** |
| Install date | Thursday, September 24, 2026 14:42 |
| Installed by | AF0374 |

### 5.3 Identification & Maintenance

| Parameter | Wert |
|---|---|
| Plant designation | – |
| Location identifier | – |
| Installation date | Friday, September 18, 2026 18:00 |
| Additional information | – |

### 5.4 PROFIBUS address

| Parameter | Wert |
|---|---|
| Subnetz | PROFIBUS_1 |
| Adresse | **12** |
| Höchste Adresse | 126 |
| Übertragungsgeschwindigkeit | 1.5 Mbps |

### 5.5 General DP parameters

| Parameter | Wert |
|---|---|
| **DP interrupt mode** | **DPV0** |

> ⚠ **Wichtiger Parameter** (Hinweis von Martin). Der Slave läuft im DP-V0-Modus, d. h. zyklischer Datenaustausch und Standarddiagnose, ohne DPV1-Alarme.
> Grund, warum DPV0 hier wichtig ist → **[fehlt]**.

### 5.6 Device-specific parameters

| Parameter | Wert |
|---|---|
| Language | No change |
| AS-i Flags | in Diagnosis |
| List of Configuration Errors | in Diagnosis |
| List of Peripheral Faults | in Diagnosis |
| Earth Fault | in Diagnosis |
| Noise and Over Voltage | not in Diagnosis |
| ExtDiag on Configuration Errors | enabled |
| ExtDiag on AS-i Power Fail | enabled |
| ExtDiag on Peripheral Faults | disabled |
| ExtDiag on Earth Fault | disabled |
| Freeze Diagnosis | disabled |
| AS-i Input Change Buffers | disabled |
| Download Slave Parameters | enabled |
| AS-i Parameter Slave 1/1A … 31/31A | jeweils F hex / 1111 bin |
| AS-i Parameter Slave 1B … 31B | jeweils F hex / 1111 bin |

Alle 62 AS-i-Parameter (A- und B-Slaves) stehen auf dem Standardwert **F hex** – keine Slave-spezifische Parametrierung (Screenshots 25.09.2026, U-25 erledigt).

### 5.7 Hex parameter assignment

| Bereich | Werte |
|---|---|
| DPV1 status (0 to 2) | C0,00,00 (ausgegraut) |
| User_Prm_Data (3 to 10) | 8B,06,00,F0,FF,FF,FF,FF |
| User_Prm_Data (11 to 18) | FF,FF,FF,FF,FF,FF,FF,FF |
| User_Prm_Data (19 to 26) | FF,FF,FF,F0,FF,FF,FF,FF |
| User_Prm_Data (27 to 34) | FF,FF,FF,FF,FF,FF,FF,FF |
| User_Prm_Data (35 to 37) | FF,FF,FF |

### 5.8 Watchdog

| Parameter | Wert |
|---|---|
| Watchdog activated | ✔ |

### 5.9 SYNC/FREEZE

| Parameter | Wert |
|---|---|
| Capable of SYNC | ✔ |
| Capable of FREEZE | ✔ (ausgegraut) |
| Gruppen 1 … 8 | alle **nicht aktiv** (Group property: SYNC/FREEZE) |

### 5.10 Device overview (Module und Adressen)

Pfad im Projekt: *Project_Pumping-Station → Ungrouped devices → LFA01-ASi*

| Modul | Rack | Slot | E-Adresse | A-Adresse | Typ | Firmware |
|---|---|---|---|---|---|---|
| LFA01-ASi | 0 | 0 | 1022* | – | FLX ASI MA PB SF | V1.0 |
| 4 Byte Digital Input (0-7)_1 | 0 | 1 | **0 … 3** | – | 4 Byte Digital Input… | – |
| 4 Byte Digital Output (0-7)_1 | 0 | 2 | – | **0 … 3** | 4 Byte Digital Outp… | – |
| *(leer)* | 0 | 3 | | | | |
| *(leer)* | 0 | 4 | | | | |

`*` = Diagnoseadresse. Spalte „Type“ ist abgeschnitten.

**Datenumfang:** 4 Byte Eingänge (EB 0 … EB 3) und **4 Byte Ausgänge (AB 0 … AB 3)**.

**Diagnostics addresses** (Properties): Start address **1022** – bestätigt.

---

## 6. DP-Slaves AA201, AA202, AA203 (Stellventile, YP0 ND9000P2)

Die drei Slaves sind bis auf Name, PROFIBUS-Adresse und Diagnoseadresse identisch parametriert.

### 6.1 Gegenüberstellung

| Parameter | AA201 | AA202 | AA203 |
|---|---|---|---|
| Name | AA201 | AA202 | AA203 |
| Autor | AI4622 | AI4622 | AI4622 |
| Kommentar | – | – | – |
| Rack / Slot | 0 / 0 | 0 / 0 | 0 / 0 |
| Short designation | YP0 ND9000P2 | YP0 ND9000P2 | YP0 ND9000P2 |
| Description | (yp0206ca.gsd) | (yp0206ca.gsd) | (yp0206ca.gsd) |
| Article number | – (leer) | – (leer) | – (leer) |
| Firmware version | All | All | All |
| GSD file | yp0206ca.gsd | yp0206ca.gsd | yp0206ca.gsd |
| Install date | Thursday, October 23, 2025 10:36 | Thursday, October 23, 2025 10:36 | Thursday, October 23, 2025 10:36 |
| Installed by | AA8641 | AA8641 | AA8641 |
| Subnetz | PROFIBUS_1 | PROFIBUS_1 | PROFIBUS_1 |
| **PROFIBUS-Adresse** | **13** | **14** | **15** |
| Höchste Adresse | 126 | 126 | 126 |
| Übertragungsgeschwindigkeit | 1.5 Mbps | 1.5 Mbps | 1.5 Mbps |
| **DP interrupt mode** | **DPV0** | **DPV0** | **DPV0** |
| DPV1 status (0 to 2) | 00,00,00 (ausgegraut) | 00,00,00 (ausgegraut) | 00,00,00 (ausgegraut) |
| User_Prm_Data | keine | keine | keine |
| Watchdog activated | ✔ | ✔ | ✔ |
| **Diagnoseadresse** | **1014** | **1015** | **1016** |

### 6.2 Register

Im Properties-Baum dieser Slaves gibt es nur: General (inkl. Catalog information), PROFIBUS address, General DP parameters, Hex parameter assignment, Watchdog, Diagnostics addresses.
Im Unterschied zu LFA01-ASi gibt es **keine** *Device-specific parameters*, *Identification & Maintenance* und *SYNC/FREEZE*.

### 6.3 Module / E/A-Adressen

Aus *Device view → Device overview* der drei Slaves:

| Slave | Modul | Rack | Slot | E-Adresse | A-Adresse | Typ |
|---|---|---|---|---|---|---|
| AA201 | AA201 | 0 | 0 | 1014* | – | YP0 ND9000P2 |
| | SP+READBACK+POS_D_1 | 0 | Analog Output | **272 … 278** | **256 … 260** | SP+READBACK+PO… |
| AA202 | AA202 | 0 | 0 | 1015* | – | YP0 ND9000P2 |
| | SP+READBACK+POS_D_1 | 0 | Analog Output | **279 … 285** | **261 … 265** | SP+READBACK+PO… |
| AA203 | AA203 | 0 | 0 | 1016* | – | YP0 ND9000P2 |
| | SP+READBACK+POS_D_1 | 0 | Analog Output | **286 … 292** | **266 … 270** | SP+READBACK+PO… |

`*` = Diagnoseadresse. Slot = „Analog Output“ (vollständig aus `00_PLC_Distributed IO.pdf`); Type im Screenshot abgeschnitten („SP+READBACK+PO…“) = Modul **SP+READBACK+POS_D** laut yp0206ca.gsd.

**Datenumfang je Ventil:** 7 Byte Eingänge, 5 Byte Ausgänge.

**Bedeutung des Moduls** (bestätigt durch die Symbole in OB1, siehe `OB1_Main.md` 7.2):

| Teil | Richtung | Vermuteter Inhalt |
|---|---|---|
| SP (Setpoint) | Ausgang, 5 Byte | Stellungssollwert (REAL, 4 Byte) + Status (1 Byte) |
| READBACK | Eingang, 5 Byte | Stellungsrückmeldung (REAL, 4 Byte) + Status (1 Byte) |
| POS_D (Position discrete) | Eingang, 2 Byte | Diskrete Stellung (z. B. Auf/Zu/Zwischen) + Status |

Die Eingänge der Ventile (ab 272) schließen direkt an die AI 8x12BIT (256 … 271) an; es gibt keine Überschneidung.

### 6.4 Zuordnung zum Programm *(vermutet)*

| Slave | PROFIBUS-Adr. | Instanz-DB |
|---|---|---|
| AA201 | 13 | DB8 ValveCtrl_AA201 (FB2 ValveCtrl) |
| AA202 | 14 | DB9 ValveCtrl_AA202 (FB2 ValveCtrl) |
| AA203 | 15 | DB10 ValveCtrl_AA203 (FB2 ValveCtrl) |

---

## 7. DP-Slave CP202 (Druck, Cerabar M 5x)

### 7.1 General / Catalog information / I&M

| Parameter | Wert |
|---|---|
| Name | CP202 |
| Autor | AI4622 |
| Kommentar | – |
| Slot | 0 |
| Short designation | Cerabar M 5x |
| Description | Cerabar M 5x (eh3x1553.gsd) |
| Article number | – (leer) |
| Firmware version | 1 |
| GSD file | **eh3x1553.gsd** |
| Install date | Thursday, January 22, 2026 18:14 |
| Installed by | AF5238 |
| Plant designation / Location identifier / Additional information | – (leer) |
| Installation date (I&M) | Friday, September 18, 2026 18:09 |

### 7.2 PROFIBUS / DP-Parameter

| Parameter | Wert |
|---|---|
| Subnetz | PROFIBUS_1 |
| **PROFIBUS-Adresse** | **16** |
| Höchste Adresse | 126 |
| Übertragungsgeschwindigkeit | 1.5 Mbps |
| **DP interrupt mode** | **DPV0** |
| Device-specific parameters – Condensed Status | Enabled (ausgegraut) |
| DPV1 status (0 to 2) | **80,00,08** (ausgegraut) |
| User_Prm_Data (3 to 7) | 05,41,00,00,01 |
| Watchdog activated | ✔ |
| Capable of SYNC / FREEZE | ✔ / ✔ (ausgegraut) |
| SYNC/FREEZE-Gruppen 1 … 8 | alle nicht aktiv |
| **Diagnoseadresse** | **1021** |

### 7.3 Device overview (Module und Adressen)

| Modul | Rack | Slot | E-Adresse | A-Adresse | Typ | Firmware |
|---|---|---|---|---|---|---|
| CP202 | 0 | 0 | 1021* | – | Cerabar M 5x | 1 |
| AI: OUT_1 | 0 | AI: OUT | **293 … 297** | – | AI: OUT | – |
| AI: OUT_2 | 0 | AI: OUT | **298 … 302** | – | AI: OUT | – |
| DAO_EH: IN_1 | 0 | DAO_EH: IN | – | **271 … 275** | DAO_EH: IN | – |
| DAO_EH: IN_2 | 0 | DAO_EH: IN | – | **276 … 280** | DAO_EH: IN | – |

`*` = Diagnoseadresse. Slot „DAO_EH: IN“ vollständig aus `00_PLC_Distributed IO.pdf`.

**Datenumfang:** 2 × 5 Byte Eingänge, 2 × 5 Byte Ausgänge.

**Bedeutung der Module *(vermutet, aus den Modulnamen – wird bei FC3 ProcessAI_PA / FC5 bestätigt)*:**

| Modul | Richtung | Vermuteter Inhalt |
|---|---|---|
| AI: OUT_1 | Eingang, 5 Byte | Messwert 1 aus dem Analog-Input-Block des Geräts (REAL 4 Byte + Status 1 Byte) |
| AI: OUT_2 | Eingang, 5 Byte | Messwert 2 aus einem zweiten Analog-Input-Block (REAL + Status) |
| DAO_EH: IN_1 | Ausgang, 5 Byte | Wert von der SPS an das Gerät (E+H-spezifisch, z. B. Anzeigewert; REAL + Status) |
| DAO_EH: IN_2 | Ausgang, 5 Byte | zweiter Wert von der SPS an das Gerät (REAL + Status) |

Was an AI: OUT_1 und AI: OUT_2 konkret gemessen wird (z. B. Druck, Füllstand) → **[fehlt]**.

### 7.4 Zuordnung zum Programm *(vermutet)*

Das Format „REAL + Statusbyte“ passt zum Bausteinnamen **FC3 ProcessAI_PA**; Ablage vermutlich in **DB1 Measurements** über **FC5 ReadMeasurements**.

### 7.5 Hinweise

- **DPV1 status 80,00,08** weicht von den anderen Slaves ab (LFA01-ASi C0,00,00; AA201 … AA203 00,00,00), obwohl DP interrupt mode ebenfalls **DPV0** ist. Das Feld ist ausgegraut, also von TIA aus der GSD vorgegeben – passt zu den GSD-Eigenschaften, siehe 3.3 *(Interpretation)*.
- **Condensed Status: Enabled** – das Gerät liefert zusammengefasste Statuscodes im Statusbyte *(Interpretation)*.

---

## 8. DP-Slave CP203 (Druck, Cerabar M 5x)

CP203 ist **identisch wie CP202 parametriert** (gleiches Gerät, gleiche GSD, gleiche DP-Parameter). Unterschiede nur bei Adressen und I&M-Datum.

### 8.1 Gegenüberstellung CP202 ↔ CP203

| Parameter | CP202 | CP203 |
|---|---|---|
| Name | CP202 | CP203 |
| Autor | AI4622 | AI4622 |
| Kommentar | – | – |
| Slot | 0 | 0 |
| Short designation | Cerabar M 5x | Cerabar M 5x |
| Description | Cerabar M 5x (eh3x1553.gsd) | Cerabar M 5x (eh3x1553.gsd) |
| Article number | – (leer) | – (leer) |
| Firmware version | 1 | 1 |
| GSD file | eh3x1553.gsd | eh3x1553.gsd |
| Install date | Thursday, January 22, 2026 18:14 | Thursday, January 22, 2026 18:14 |
| Installed by | AF5238 | AF5238 |
| Plant designation / Location identifier / Additional information | – (leer) | – (leer) |
| Installation date (I&M) | Friday, September 18, 2026 18:09 | Friday, September 18, 2026 **18:10** |
| Subnetz | PROFIBUS_1 | PROFIBUS_1 |
| **PROFIBUS-Adresse** | **16** | **17** |
| Höchste Adresse / Geschwindigkeit | 126 / 1.5 Mbps | 126 / 1.5 Mbps |
| **DP interrupt mode** | **DPV0** | **DPV0** |
| Condensed Status | Enabled (ausgegraut) | Enabled (ausgegraut) |
| DPV1 status (0 to 2) | 80,00,08 (ausgegraut) | 80,00,08 (ausgegraut) |
| User_Prm_Data (3 to 7) | 05,41,00,00,01 | 05,41,00,00,01 |
| Watchdog activated | ✔ | ✔ |
| Capable of SYNC / FREEZE | ✔ / ✔ (ausgegraut) | ✔ / ✔ (ausgegraut) |
| SYNC/FREEZE-Gruppen 1 … 8 | alle nicht aktiv | alle nicht aktiv |
| **Diagnoseadresse** | **1021** | **1020** |

### 8.2 Device overview CP203 (Module und Adressen)

| Modul | Rack | Slot | E-Adresse | A-Adresse | Typ | Firmware |
|---|---|---|---|---|---|---|
| CP203 | 0 | 0 | 1020* | – | Cerabar M 5x | 1 |
| AI: OUT_1 | 0 | AI: OUT | **303 … 307** | – | AI: OUT | – |
| AI: OUT_2 | 0 | AI: OUT | **308 … 312** | – | AI: OUT | – |
| DAO_EH: IN_1 | 0 | DAO_EH: IN | – | **281 … 285** | DAO_EH: IN | – |
| DAO_EH: IN_2 | 0 | DAO_EH: IN | – | **286 … 290** | DAO_EH: IN | – |

`*` = Diagnoseadresse. Slot „DAO_EH: IN“ vollständig aus `00_PLC_Distributed IO.pdf`.
Bedeutung der Module wie bei CP202 → siehe 7.3 *(vermutet)*.
Was an AI: OUT_1 und AI: OUT_2 von CP203 gemessen wird → **[fehlt]**.

### 8.3 Zuordnung zum Programm *(vermutet)*

Wie CP202: Verarbeitung vermutlich über **FC3 ProcessAI_PA**, Ablage in **DB1 Measurements** über **FC5 ReadMeasurements**.

---

## 9. DP-Slave CF204 (Durchfluss, ABB FEX300/FEX500)

### 9.1 General / Catalog information / I&M

| Parameter | Wert |
|---|---|
| Name | CF204 |
| Autor | AI4622 |
| Kommentar | – |
| Slot | 0 |
| Short designation | FEX300/FEX500 series |
| Description | FEX300/FEX500 PA Flow (abb_3430.gsd) |
| Article number | – (leer) |
| Firmware version | 00.01.02 |
| GSD file | **abb_3430.gsd** |
| Install date | Friday, December 12, 2025 11:24 |
| Installed by | AF0153 |
| Plant designation / Location identifier / Additional information | – (leer) |
| Installation date (I&M) | Friday, September 18, 2026 18:11 |

### 9.2 PROFIBUS / DP-Parameter

| Parameter | Wert |
|---|---|
| Subnetz | PROFIBUS_1 |
| **PROFIBUS-Adresse** | **18** |
| Höchste Adresse | 126 |
| Übertragungsgeschwindigkeit | 1.5 Mbps |
| **DP interrupt mode** | **DPV0** |
| Operation if preset configuration does not match actual configuration | ☐ nicht aktiviert |
| Device-specific parameters – Condensed Status | **Enabled** (Feld hier **wählbar**, bei CP202/CP203 ausgegraut). Grund: abb_3430.gsd erlaubt 0/1, EH3X1553.GSD nur 1 (fest Enabled). Alle drei PA-Geräte liefern also Condensed Status – passt zur Statusauswertung in FC3 (U-34 erledigt). |
| DPV1 status (0 to 2) | **40,00,08** (ausgegraut) |
| User_Prm_Data (3 to 7) | 05,41,00,00,01 |
| Watchdog activated | ✔ |
| **Diagnoseadresse** | **1019** |

Im Properties-Baum gibt es **kein** Register *SYNC/FREEZE* (im Unterschied zu LFA01-ASi, CP202, CP203).

### 9.3 Device overview (Module und Adressen)

| Modul | Rack | Slot | E-Adresse | A-Adresse | Typ | Firmware |
|---|---|---|---|---|---|---|
| CF204 | 0 | 0 | 1019* | – | FEX300/FEX500 ser… | 00.01.02 |
| Analog Input (AI)_1 | 0 | AI1 Q Flowrate | **313 … 317** | – | Analog Input (AI) | – |
| Totalizer(TOTAL)_1 | 0 | TOT1 Q Flowrate | **318 … 322** | – | Totalizer(TOTAL) | – |
| Totalizer(TOTAL)_2 | 0 | TOT2 Q Flowrate | **323 … 327** | – | Totalizer(TOTAL) | – |
| Analog Input (AI)_2 | 0 | AI2 Int. Totalizer >F | **328 … 332** | – | Analog Input (AI) | – |
| Analog Input (AI)_3 | 0 | AI3 Int. Totalizer <R | **333 … 337** | – | Analog Input (AI) | – |
| Analog Input (AI)_4 | 0 | AI4 Diagnostics | **338 … 342** | – | Analog Input (AI) | – |
| Analog Output (AO)_1 | 0 | AO Density Adjust | – | **291 … 295** | Analog Output (AO) | – |
| Discrete Input (DI)_1 | 0 | DI Alarm Info | **343 … 344** | – | Discrete Input (DI) | – |
| Discrete Output (D0)_1 | 0 | DO Cyclic Control | – | **296 … 297** | Discrete Output (D0) | – |

`*` = Diagnoseadresse. Slot-Bezeichnungen vollständig aus `00_PLC_Distributed IO.pdf` (U-32 erledigt).
„D0“ in *Discrete Output (D0)_1* ist so im Screenshot geschrieben (Ziffer 0 statt Buchstabe O).

**Datenumfang:** 32 Byte Eingänge (313 … 344), 7 Byte Ausgänge (291 … 297).

**Bedeutung der Module** (aus den Slot-Bezeichnungen; Inhalt „REAL + Status“ aus der Byte-Länge *(vermutet)*):

| Modul | Slot-Bezeichnung | Richtung | Länge | Inhalt |
|---|---|---|---|---|
| AI_1 | AI1 Q Flowrate | Eingang | 5 Byte | Durchfluss Q – im Programm benutzt |
| TOTAL_1 | TOT1 Q Flowrate | Eingang | 5 Byte | Mengenzähler 1 (Durchfluss) |
| TOTAL_2 | TOT2 Q Flowrate | Eingang | 5 Byte | Mengenzähler 2 (Durchfluss) |
| AI_2 | AI2 Int. Totalizer >F | Eingang | 5 Byte | interner Zähler „>F“ *(vermutlich Vorwärts)* |
| AI_3 | AI3 Int. Totalizer <R | Eingang | 5 Byte | interner Zähler „<R“ *(vermutlich Rückwärts)* |
| AI_4 | AI4 Diagnostics | Eingang | 5 Byte | Diagnosewert |
| AO_1 | AO Density Adjust | Ausgang | 5 Byte | Dichtevorgabe von der SPS an das Gerät |
| DI_1 | DI Alarm Info | Eingang | 2 Byte | Alarminformation |
| DO_1 | DO Cyclic Control | Ausgang | 2 Byte | zyklische Steuerung des Geräts |

Laut abb_3430.gsd sind das genau die maximal möglichen 9 Module („4xAI, 2xTOT, 1xAO, 1xDI, 1xDO“); statt eines Moduls könnte auch „Not used (Empty Module)“ gesteckt werden. Ob die ungenutzten Module gebraucht werden → U-33.

### 9.4 Zuordnung zum Programm *(vermutet)*

| Baustein | Instanz-DB |
|---|---|
| FB4 FlowControl | DB13 FlowControl_CF204 |
| FB6 FlowAverage | DB15 FlowAverage_CF204 |

Welche der Module im Programm tatsächlich gelesen/geschrieben werden → **[fehlt]** (Code FB4, FB6, FC5).

---

## 10. DP-Slave AP201 (Pumpenantrieb, ABB Drives FPBA-01)

### 10.1 General / Catalog information

| Parameter | Wert |
|---|---|
| Name | AP201 |
| Autor | AI4622 |
| Kommentar | – |
| Rack / Slot | 0 / 0 |
| Short designation | **ABB Drives FPBA-01 DP-V0** |
| Description | (abb0959.gsd) |
| Article number | **68469325** |
| Firmware version | V2.00 |
| GSD file | **abb0959.gsd** |
| Install date | Monday, October 06, 2025 00:35 |
| Installed by | AG8041 |

Kein Register *Identification & Maintenance* vorhanden.

### 10.2 PROFIBUS / DP-Parameter

| Parameter | Wert |
|---|---|
| Subnetz | PROFIBUS_1 |
| **PROFIBUS-Adresse** | **19** |
| Höchste Adresse | 126 |
| Übertragungsgeschwindigkeit | 1.5 Mbps |
| **DP interrupt mode** | **DPV0** (ausgegraut – fest durch die GSD „DP-V0“) |
| Watchdog activated | ✔ |
| **Capable of SYNC** | ☐ **nicht aktiviert** (einziger Slave ohne SYNC; laut ABB0959.gsd *Sync_Mode_supp* = 0 → vom Gerät nicht unterstützt) |
| Capable of FREEZE | ✔ (ausgegraut) |
| SYNC/FREEZE-Gruppen 1 … 8 | alle nicht aktiv |
| **Diagnoseadresse** | **1017** |

### 10.3 Device-specific parameters

| Parameter | Wert | Bemerkung |
|---|---|---|
| DP Mode | DPV0 | ausgegraut |
| Process Alarm | Disabled | ausgegraut |
| Diagnostic Alarm | Disabled | ausgegraut |
| Update Alarm | Disabled | ausgegraut |
| Alarm Mode | type mode | ausgegraut |
| Prm Structure | Enabled | ausgegraut |
| Length of User Data | 26 | |
| Structure Type | 129 | |
| Slot | 0 | |
| Reserved | 0 | |
| **Fail Safe mode** | **Stop** | Verhalten des Antriebs bei Kommunikationsausfall *(Interpretation)* |
| Control-zero mode | Use data | |
| **Failsafe Timeout** (0 = No timeout) | **30** | Einheit → **[fehlt]** |
| **PZD1 Failsafe value** | **1150** | |
| PZD2 … PZD10 Failsafe value | 0 | |

### 10.4 Hex parameter assignment

| Bereich | Werte |
|---|---|
| User_Prm_Data (0 to 7) | 00,00,08,1A,81,00,00,00 |
| User_Prm_Data (8 to 15) | 00,1E,04,7E,00,00,00,00 |
| User_Prm_Data (16 to 23) | 00,00,00,00,00,00,00,00 |
| User_Prm_Data (24 to 29) | 00,00,00,00,00,00 |

Die Hex-Werte passen zu den Device-specific parameters (Umrechnung):
`1A` = 26 (Length of User Data), `81` = 129 (Structure Type), `1E` = 30 (Failsafe Timeout), `04,7E` = 0x047E = **1150** (PZD1 Failsafe value).

### 10.5 Device overview (Module und Adressen)

| Modul | Rack | Slot | E-Adresse | A-Adresse | Typ | Artikelnr. | Firmware |
|---|---|---|---|---|---|---|---|
| AP201 | 0 | 0 | 1017* | – | ABB Drives FPBA-0… | 68469325 | V2.00 |
| PPO-04, 0 PKW + 6 PZD_1 | 0 | 1 | **345 … 356** | **298 … 309** | PPO-04, 0 PKW + 6 … | – | – |
| *(leer)* | 0 | 2 … 7 | | | | | |

`*` = Diagnoseadresse.

**Datenumfang:** PPO-Typ 4 = **kein Parameterkanal (0 PKW)**, **6 Prozessdatenworte (PZD)** = 12 Byte Eingänge + 12 Byte Ausgänge.

**PZD-Belegung** (PZD1 / PZD2 bestätigt durch die Symbole in OB1, siehe `OB1_Main.md` 7.3):

| PZD | Ausgang (SPS → Antrieb) | Adresse | Eingang (Antrieb → SPS) | Adresse |
|---|---|---|---|---|
| PZD1 | Steuerwort | AW 298 | Statuswort | EW 345 |
| PZD2 | Drehzahlsollwert | AW 300 | Drehzahlistwert | EW 347 |
| PZD3 … PZD6 | **[fehlt]** | AW 302 … 308 | **[fehlt]** | EW 349 … 355 |

Der PZD1-Failsafe-Wert 1150 (= 16#047E) ist vermutlich das Steuerwort, das der Antrieb bei Kommunikationsausfall übernimmt *(vermutet)*.

### 10.6 Zuordnung zum Programm *(vermutet)*

FB3 Drive → **DB11 Drive_AP201**.

---

## 11. DP-Slave AP202 (Pumpenantrieb, ABB Drives FPBA-01)

AP202 ist **identisch wie AP201 parametriert** (gleiches Gerät, gleiche GSD, gleiche Device-specific parameters und Hex-Werte, gleiches PPO-Modul). Unterschiede nur bei den Adressen.

### 11.1 Gegenüberstellung AP201 ↔ AP202

| Parameter | AP201 | AP202 |
|---|---|---|
| Name | AP201 | AP202 |
| Autor | AI4622 | AI4622 |
| Kommentar | – | – |
| Rack / Slot | 0 / 0 | 0 / 0 |
| Short designation | ABB Drives FPBA-01 DP-V0 | ABB Drives FPBA-01 DP-V0 |
| Description | (abb0959.gsd) | (abb0959.gsd) |
| Article number | 68469325 | 68469325 |
| Firmware version | V2.00 | V2.00 |
| GSD file | abb0959.gsd | abb0959.gsd |
| Install date | Monday, October 06, 2025 00:35 | Monday, October 06, 2025 00:35 |
| Installed by | AG8041 | AG8041 |
| Subnetz | PROFIBUS_1 | PROFIBUS_1 |
| **PROFIBUS-Adresse** | **19** | **20** |
| Höchste Adresse / Geschwindigkeit | 126 / 1.5 Mbps | 126 / 1.5 Mbps |
| DP interrupt mode | DPV0 (ausgegraut) | DPV0 (ausgegraut) |
| DP Mode / Process / Diagnostic / Update Alarm | DPV0 / Disabled / Disabled / Disabled | DPV0 / Disabled / Disabled / Disabled |
| Alarm Mode / Prm Structure | type mode / Enabled | type mode / Enabled |
| Length of User Data / Structure Type | 26 / 129 | 26 / 129 |
| Slot / Reserved | 0 / 0 | 0 / 0 |
| Fail Safe mode | Stop | Stop |
| Control-zero mode | Use data | Use data |
| Failsafe Timeout | 30 | 30 |
| PZD1 Failsafe value | 1150 | 1150 |
| PZD2 … PZD10 Failsafe value | 0 | 0 |
| User_Prm_Data (0 to 7) | 00,00,08,1A,81,00,00,00 | 00,00,08,1A,81,00,00,00 |
| User_Prm_Data (8 to 15) | 00,1E,04,7E,00,00,00,00 | 00,1E,04,7E,00,00,00,00 |
| User_Prm_Data (16 to 23) | 00,00,00,00,00,00,00,00 | 00,00,00,00,00,00,00,00 |
| User_Prm_Data (24 to 29) | 00,00,00,00,00,00 | 00,00,00,00,00,00 |
| Watchdog activated | ✔ | ✔ |
| Capable of SYNC | ☐ | ☐ |
| Capable of FREEZE | ✔ (ausgegraut) | ✔ (ausgegraut) |
| SYNC/FREEZE-Gruppen 1 … 8 | alle nicht aktiv | alle nicht aktiv |
| **Diagnoseadresse** | **1017** | **1018** |

### 11.2 Device overview AP202 (Module und Adressen)

| Modul | Rack | Slot | E-Adresse | A-Adresse | Typ | Artikelnr. | Firmware |
|---|---|---|---|---|---|---|---|
| AP202 | 0 | 0 | 1018* | – | ABB Drives FPBA-0… | 68469325 | V2.00 |
| PPO-04, 0 PKW + 6 PZD_1 | 0 | 1 | **357 … 368** | **310 … 321** | PPO-04, 0 PKW + 6 … | – | – |
| *(leer)* | 0 | 2 … 7 | | | | | |

`*` = Diagnoseadresse.

**PZD-Belegung *(vermutet, wie AP201 – siehe 10.5)*:**

| PZD | Ausgang (SPS → Antrieb) | Adresse | Eingang (Antrieb → SPS) | Adresse |
|---|---|---|---|---|
| PZD1 | Steuerwort | AW 310 | Statuswort | EW 357 |
| PZD2 | Drehzahlsollwert | AW 312 | Drehzahlistwert | EW 359 |
| PZD3 … PZD6 | **[fehlt]** | AW 314 … 320 | **[fehlt]** | EW 361 … 367 |

### 11.3 Zuordnung zum Programm *(vermutet)*

FB3 Drive → **DB12 Drive_AP202**.

---

## Adressübersicht PROFIBUS (komplett)

| Teilnehmer | PROFIBUS-Adresse | Diagnoseadresse | E-Adressen | A-Adressen |
|---|---|---|---|---|
| PLC_1 (DP-Master) | 11 | 1023 | – | – |
| LFA01-ASi | 12 | 1022 | 0 … 3 | 0 … 3 |
| AA201 | 13 | 1014 | 272 … 278 | 256 … 260 |
| AA202 | 14 | 1015 | 279 … 285 | 261 … 265 |
| AA203 | 15 | 1016 | 286 … 292 | 266 … 270 |
| CP202 | 16 | 1021 | 293 … 302 | 271 … 280 |
| CP203 | 17 | 1020 | 303 … 312 | 281 … 290 |
| CF204 | 18 | 1019 | 313 … 344 | 291 … 297 |
| AP201 | 19 | 1017 | 345 … 356 | 298 … 309 |
| AP202 | 20 | 1018 | 357 … 368 | 310 … 321 |
| HMI_PC (MPI) | MPI-Adresse 0 | – | – | – |

**Gesamt DP-Slaves:** Eingänge **0 … 3** (LFA01-ASi) und **272 … 368**, Ausgänge **0 … 3** (LFA01-ASi) und **256 … 321** – lückenlos, ohne Überschneidung.

---

## Bemerkungen

- Die **Overview of addresses** der CPU (vollständig, `HW_PLC_1_Konfiguration.md` 7.12) bestätigt alle Adressen dieser Tabelle: Diagnose-, E- und A-Adressen aller 9 Slaves stimmen mit deren Device overview überein. Alle Slave-Module stehen dort auf PIP **OB1-PI**.
- Alle 9 DP-Slaves laufen im **DPV0**-Modus mit aktiviertem Watchdog. Die Ansprechüberwachung (Watchdog) auf PROFIBUS_1 ist **5000 ms** (Profil „DP“ würde 68.8 ms ergeben, siehe 1.1).
- PROFIBUS_1 läuft mit Profil **User-defined** (nicht Standard-Profil „DP“), Ttr = 13.5 ms, Ttr typical = 3.2 ms.
- Die Adressen der DP-Slaves sind lückenlos hintereinander vergeben: Eingänge ab 272 (nach der AI 8x12BIT 256 … 271), Ausgänge ab 256.
- Die **Diagnoseadressen** laufen dagegen von oben nach unten: 1023 (DP interface), 1022 (LFA01-ASi), 1021 (CP202), 1020 (CP203), 1019 (CF204), 1018 (AP202), 1017 (AP201), 1016 … 1014 (AA203 … AA201) – lückenlos.
- Die PROFIBUS-Adressen laufen fortlaufend: 11 (Master), 12 LFA01-ASi, 13 … 15 AA201 … AA203, 16 / 17 CP202 / CP203, 18 CF204, 19 AP201, 20 AP202.
- **PA-Segment (Topologie DP39.1):** AA201 … AA203, CP202, CP203 und CF204 hängen physikalisch am **PROFIBUS-PA-Segment LFA01-PA1** hinter einem DP/PA-Koppler (transparent, nicht projektiert). Koppler-Typ / Baudrate → U-116. Busparameter laut Kursanleitung → U-115.
- Die HMI ist **über MPI** (nicht über PROFIBUS) angebunden, PC-seitig über einen **CP 5711**.
- LFA01-ASi hat **4 Byte Eingänge (EB 0 … 3) und 4 Byte Ausgänge (AB 0 … 3)**. Beide stehen auch in der *Overview of addresses* der CPU.

---

## Quelle

- Screenshot Devices & networks → Network view
- Screenshots Properties LFA01-ASi: General, PROFIBUS address, General DP parameters, Device-specific parameters, Hex parameter assignment, Watchdog, SYNC/FREEZE, Diagnostics addresses
- Screenshot Device overview LFA01-ASi
- Screenshots Overview of addresses PLC_1, vollständig (aus HW_PLC_1_Konfiguration 7.12)
- Screenshots 25.09.2026: Bus parameters PROFIBUS_1 (User-defined und testweise „DP“), LFA01-ASi Device-specific parameters komplett
- Ausdruck `00_PLC_Distributed IO.pdf` (DP-Mastersystem, PROFIBUS_1, Overview of addresses mit vollständigen Slot-Namen)
- GSD-Dateien aus `C:\Claude_Workspace\PLC\GSD_FIles_Projekt`
- Screenshots Properties AA201, AA202, AA203: General, PROFIBUS address, General DP parameters, Hex parameter assignment, Watchdog, Diagnostics addresses
- Screenshots Device view → Device overview AA201, AA202, AA203
- Screenshots CP202: Device overview, General, PROFIBUS address, General DP parameters, Device-specific parameters, Hex parameter assignment, Watchdog, SYNC/FREEZE, Diagnostics addresses
- Screenshots CP203: Device overview, General, PROFIBUS address, General DP parameters, Device-specific parameters, Hex parameter assignment, Watchdog, SYNC/FREEZE, Diagnostics addresses
- Screenshots CF204: Device overview, General, PROFIBUS address, General DP parameters, Device-specific parameters, Hex parameter assignment, Watchdog, Diagnostics addresses
- Screenshots AP201: Device overview, General, PROFIBUS address, General DP parameters, Device-specific parameters, Hex parameter assignment, Watchdog, SYNC/FREEZE, Diagnostics addresses
- Screenshots AP202: Device overview, General, PROFIBUS address, General DP parameters, Device-specific parameters, Hex parameter assignment, Watchdog, SYNC/FREEZE, Diagnostics addresses
- Screenshots Properties PROFIBUS_1: General, Network settings, Cable configuration, Additional network devices, Bus parameters, Constant bus cycle time
- Screenshots Properties MPI_1: General, Network settings
