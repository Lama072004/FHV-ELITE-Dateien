# HW_PLC_1_Konfiguration – Hardwarekonfiguration CPU

> **Grundlage:** Screenshots „Device view / Device overview“, „Properties PLC_1“ (alle Register unter *General*) und „Manage general station description files“.
> **Stand:** Alle Register der CPU-Properties und der AI 8x12BIT (Slot 4) dokumentiert. Netzwerk und DP-Slaves → `HW_Netzwerk.md`.
> Was auf den Screenshots nicht zu sehen ist, ist mit **[fehlt]** markiert.

---

## 1. Übersicht

| Punkt | Wert |
|---|---|
| Projekt | Project_Pumping-Station |
| Gerät | PLC_1 |
| CPU | CPU 314C-2 DP |
| Artikelnummer | 6ES7 314-6CG03-0AB0 |
| Firmware | V2.6 |
| Baugruppenträger | Rail_0 (Rack 0) |

---

## 2. Device overview (Rack 0)

| Modul | Rack | Slot | E-Adresse | A-Adresse | Typ | Artikelnummer | Firmware |
|---|---|---|---|---|---|---|---|
| PS 307 2A_1 | 0 | 1 | – | – | PS 307 2A | 6ES7 307-1BA00-0AA0 | – |
| **PLC_1** | 0 | 2 | – | – | CPU 314C-2 DP | 6ES7 314-6CG03-0AB0 | V2.6 |
| ├ MPI interface_1 | 0 | 2 X1 | – | – | MPI interface | – | – |
| ├ DP interface_1 | 0 | 2 X2 | 1023* | – | DP interface | – | – |
| ├ DI 24/DO 16_1 | 0 | 2 2 | 124…126 | 124…125 | DI 24/DO 16 | – | – |
| ├ AI 5/AO 2_1 | 0 | 2 3 | 800…809 | 800…803 | AI 5/AO 2 | – | – |
| ├ Count_1 | 0 | 2 4 | 816…831 | 816…831 | Count | – | – |
| └ Positioning_1 | 0 | 2 5 | 832…847 | 832…847 | Positioning | – | – |
| *(leer)* | 0 | 3 | | | | | |
| AI 8x12BIT_1 | 0 | 4 | 256…271 | – | AI 8x12BIT | 6ES7 331-7KF02-0AB0 | – |
| *(leer)* | 0 | 5 … 11 | | | | | |

`1023*` = Diagnoseadresse der DP-Schnittstelle.

---

## 3. CPU – Catalog information

| Punkt | Wert |
|---|---|
| Short designation | CPU 314C-2 DP |
| Description | Work memory 96KB; 0.1ms/1000 instructions; DI24/DO16; AI5/AO2 integrated; 4 pulse outputs (2.5kHz); 4 channels counting and measuring with 24 V (60kHz) incremental encoders; integrated positioning function; MPI+DP interface (DP master or DP slave); multi-tier configuration up to 31 modules; capable of sending and receiving in direct data exchange; constant bus cycle time; routing; S7 communication (loadable FBs/FCs); firmware V2.6; also available as SIPLUS module with article number 6AG1 314-6CG03-2AY0. |
| Article number | 6ES7 314-6CG03-0AB0 |
| Firmware version | V2.6 |

---

## 4. Schnittstellen

### 4.1 MPI interface [X1]

| Parameter | Wert |
|---|---|
| Name | MPI interface_1 |
| Kommentar | – |
| Subnetz | MPI_1 |
| Adresse | 2 |
| Höchste Adresse | 31 |
| Übertragungsgeschwindigkeit | 187.5 kbps |

### 4.2 DP interface [X2]

| Parameter | Wert |
|---|---|
| Name | DP interface_1 |
| Kommentar | – |
| Subnetz | PROFIBUS_1 |
| Adresse | 11 |
| Höchste Adresse | 126 |
| Übertragungsgeschwindigkeit | 1.5 Mbps |
| Betriebsart | **DP master** |
| DP-Mastersystem | DP-Mastersystem (1) |
| Assigned DP Master | Not assigned (ausgegraut) |
| Test, commissioning and routing | nicht aktiv (ausgegraut) |
| Watchdog | aktiv (ausgegraut) |
| Uhrzeitsynchronisation (SIMATIC mode) | Synchronization type: None, Time interval: None |
| Diagnoseadresse (Start address) | 1023 |

**SYNC/FREEZE**

| Gruppe | SYNC | FREEZE | Kommentar |
|---|---|---|---|
| 1 – 8 | ✔ | ✔ | – |

**DP-Slaves am DP-Mastersystem [1]** (aus *Overview of addresses*, vollständig in 7.12)

| Gerät | PROFIBUS-Adr. | Diagnoseadresse | Eingänge | Ausgänge | PIP |
|---|---|---|---|---|---|
| LFA01-ASi | 12 | 1022 | 0 … 3 | 0 … 3 | OB1-PI |
| AA201 | 13 | 1014 | 272 … 278 | 256 … 260 | OB1-PI |
| AA202 | 14 | 1015 | 279 … 285 | 261 … 265 | OB1-PI |
| AA203 | 15 | 1016 | 286 … 292 | 266 … 270 | OB1-PI |
| CP202 | 16 | 1021 | 293 … 302 | 271 … 280 | OB1-PI |
| CP203 | 17 | 1020 | 303 … 312 | 281 … 290 | OB1-PI |
| CF204 | 18 | 1019 | 313 … 344 | 291 … 297 | OB1-PI |
| AP201 | 19 | 1017 | 345 … 356 | 298 … 309 | OB1-PI |
| AP202 | 20 | 1018 | 357 … 368 | 310 … 321 | OB1-PI |

Die Spalte „Devic…“ der Adressübersicht enthält die PROFIBUS-Adresse des Slaves.
Alle DP-Slaves und ihre Properties → siehe **`HW_Netzwerk.md`**.

---

## 5. Integrierte Peripherie

### 5.1 DI 24/DO 16

| Parameter | Wert |
|---|---|
| Name | DI 24/DO 16_1 |
| Beschreibung | Digital input/output DI24 + DO16 |
| Eingänge | EB 124 … EB 126 |
| Ausgänge | AB 124 … AB 125 |
| Eingangsverzögerung Kanalgruppen 0–3, 4–7, 8–11, 12–15, 16–19, 20–23 | je **3 ms** |
| Prozessalarm Kanal 0 … 23 | steigende und fallende Flanke jeweils **nicht** aktiviert |
| Eingangsadressen | 124.0 … 126.7, Prozessabbild **OB1-PI**, Alarm-OB 40 |
| Ausgangsadressen | 124.0 … 125.7, Prozessabbild **OB1-PI** |

Für die Ausgänge DO 16 enthält der Ausdruck keine weiteren Parameter (nur die Adressen).
Quelle: `00_PLC_Local modules.pdf`.

> DI 24/DO 16 ist das **einzige** Modul der CPU mit Prozessabbild OB1-PI in den Moduleigenschaften; AI 5/AO 2, Count, Positioning und AI 8x12BIT haben „None“ (siehe U-10).

### 5.2 AI 5/AO 2

| Parameter | Wert |
|---|---|
| Name | AI 5/AO 2_1 |
| Beschreibung | Analog I/O AI5 + AO2 |
| Temperatureinheit | Degrees Celsius |

**Eingänge**

| Kanal | Messart | Messbereich | Störfrequenzunterdrückung | Integrationszeit |
|---|---|---|---|---|
| 0 | Voltage | ±10 V | 50 Hz | 20 ms |
| 1 | Voltage | ±10 V | 50 Hz | 20 ms |
| 2 | Voltage | ±10 V | 50 Hz | 20 ms |
| 3 | Voltage | ±10 V | 50 Hz | 20 ms |
| 4 | Resistor (2-wire) | 600 Ω | – | – |

**Ausgänge**

| Ausgang | Ausgabeart | Ausgabebereich |
|---|---|---|
| 0 | Voltage | ±10 V |
| 1 | Voltage | ±10 V |

**Adressen**

| | Start | Ende | Prozessabbild | Alarm-OB |
|---|---|---|---|---|
| Eingänge | 800 | 809 | None | 40 |
| Ausgänge | 800 | 803 | None | – |

### 5.3 Count

| Parameter | Wert |
|---|---|
| Name | Count_1 |
| Beschreibung | 4 channels; counting and frequency measurement at 60 kHz, pulse width modulation at 2.5 kHz switching frequency |
| Alarmauswahl | None |
| Kanal 0 – 3, Betriebsart | Not configured |
| Eingänge | 816 … 831, Prozessabbild None, Alarm-OB 40 |
| Ausgänge | 816 … 831, Prozessabbild None |

→ Die Zählfunktion wird **nicht benutzt**.

### 5.4 Positioning

| Parameter | Wert |
|---|---|
| Name | Positioning_1 |
| Beschreibung | 1 channel; positioning with analog and digital outputs, counting frequency |
| Alarmauswahl | None |
| Kanal 0, Betriebsart | None |
| Eingänge | 832 … 847, Prozessabbild None, Alarm-OB 40 |
| Ausgänge | 832 … 847, Prozessabbild None |

→ Die Positionierfunktion wird **nicht benutzt**.

---

## 6. Zusätzliche Baugruppe Slot 4 – AI 8x12BIT

### 6.1 General / Catalog information

| Parameter | Wert |
|---|---|
| Name | AI 8x12BIT_1 |
| Autor | AI4622 |
| Kommentar | – |
| Rack / Slot | 0 / 4 |
| Short designation | AI 8x12BIT |
| Description | Analog input module AI8 x U/I/R/RTD/TC; 12 bits of resolution; accuracy appr. 1%; grouping 2; common mode voltage appr. 2.3VDC; configurable diagnostics; hardware interrupts; 20-pin front connector |
| Artikelnummer | 6ES7 331-7KF02-0AB0 |
| Firmware | – (leer) |

### 6.2 Inputs – General

| Parameter | Wert |
|---|---|
| Diagnosealarm | ☐ nicht aktiviert |
| Prozessalarm bei Grenzwertüberschreitung | ☐ nicht aktiviert (Event name, Hardware interrupt „---“, Priorität leer) |

### 6.3 Kanäle

| Kanalgruppe | Messart | Messbereich | Stellung Messbereichsmodul | Störfrequenz­unterdrückung | Integrationszeit | Sammeldiagnose | Drahtbruchprüfung |
|---|---|---|---|---|---|---|---|
| 0 – 1 | Current (**4-wire** transducer) | 4 … 20 mA | [C] | 50 Hz | 20 ms | ☐ | ☐ |
| 2 – 3 | Current (**2-wire** transducer) | 4 … 20 mA (fest) | [D] | 50 Hz | 20 ms | ☐ | ☐ |
| 4 – 5 | Current (**2-wire** transducer) | 4 … 20 mA (fest) | [D] | 50 Hz | 20 ms | ☐ | ☐ |
| 6 – 7 | Current (**4-wire** transducer) | 4 … 20 mA | [C] | 50 Hz | 20 ms | ☐ | ☐ |

Prozessalarm-Grenzwerte (High/Low limit) für Kanal 0 und Kanal 2: leer (ausgegraut, da Prozessalarm nicht aktiv).

### 6.4 I/O addresses

| Parameter | Wert |
|---|---|
| Startadresse | 256 |
| Endadresse | 271 |
| Prozessabbild | None (ausgegraut) |
| Alarm-OB | 40 |

### 6.5 Kanal → Adresse

| Kanal | Adresse | Messart |
|---|---|---|
| 0 | EW 256 | 4 … 20 mA, 4-Draht |
| 1 | EW 258 | 4 … 20 mA, 4-Draht |
| 2 | EW 260 | 4 … 20 mA, 2-Draht |
| 3 | EW 262 | 4 … 20 mA, 2-Draht |
| 4 | EW 264 | 4 … 20 mA, 2-Draht |
| 5 | EW 266 | 4 … 20 mA, 2-Draht |
| 6 | EW 268 | 4 … 20 mA, 4-Draht |
| 7 | EW 270 | 4 … 20 mA, 4-Draht |

Belegung laut PLC-Variablen (`PLCTags.md` 3.3):

| Kanal | Adresse | Messstelle |
|---|---|---|
| 0 | IW256 | CF203 Durchfluss nach den Pumpen 0 … 5 l/s |
| 1 | IW258 | CL201 Füllstand Behälter BB001 0 … 100 % |
| 2 | IW260 | CP201 Druck nach den Pumpen 0 … 6 bar |
| 3 | IW262 | CT201 Temperatur Behälter BB001 0 … 60 °C |
| 4 | IW264 | CT202 Temperatur 0 … 60 °C |
| 5 | IW266 | Reserve (LFA01_Spare_AI) |
| 6 | IW268 | CT204 Temperatur 0 … 60 °C |
| 7 | IW270 | CT203 Temperatur 0 … 30 °C |

Zugriff im Programm mit `:P` (FC5).

---

## 7. CPU-Parameter

### 7.1 Startup (Anlauf)

| Parameter | Wert |
|---|---|
| Anlauf bei Soll ≠ Ist-Ausbau | ✔ aktiviert |
| Anlauf nach NETZ-EIN | Warm restart (Neustart) |
| Überwachungszeit Fertigmeldung Baugruppen | 650 × 100 ms = 65 s |
| Überwachungszeit Parameterübertragung | 100 × 100 ms = 10 s |

### 7.2 Cycle (Zyklus)

| Parameter | Wert |
|---|---|
| Zyklusüberwachungszeit | 150 ms |
| Zyklusbelastung durch Kommunikation | 20 % |
| OB85-Aufruf bei Peripheriezugriffsfehler | No OB85 call |

### 7.3 Clock memory (Taktmerker)

| Parameter | Wert |
|---|---|
| Taktmerker | **nicht aktiviert** (Merkerbyte 0 ausgegraut) |

### 7.4 Interrupts (Alarm-OBs)

**Uhrzeitalarme**

| OB | Priorität | Aktiv | Ausführung | Startzeit |
|---|---|---|---|---|
| OB10 | 2 | ☐ nein | None | 1994-01-01 00:00:00.000 |

**Verzögerungsalarme**

| OB | Priorität | Prozessabbild |
|---|---|---|
| OB20 | 3 | None |

**Weckalarme (zyklisch)**

| OB | Priorität | Takt | Phasenversatz |
|---|---|---|---|
| **OB35** | 12 | **100 ms** | 0 ms |

**Prozessalarme**

| OB | Priorität | Prozessabbild |
|---|---|---|
| OB40 | 16 | None |

**Alarme für DPV1**

| OB | Priorität |
|---|---|
| OB55 | 2 |
| OB56 | 2 |
| OB57 | 2 |

**Asynchrone Fehleralarme**

| OB | Priorität |
|---|---|
| OB82 | 26 |
| OB85 | 26 |
| OB86 | 26 |
| OB87 | 26 |

### 7.5 Diagnostics system

| Parameter | Wert |
|---|---|
| STOP-Ursache melden | ✔ aktiviert |

### 7.6 System diagnostics

| Parameter | Wert |
|---|---|
| Systemdiagnose für dieses Gerät aktivieren | ☐ **nicht aktiviert** |
| Diagnostic status DB | RSE_DIAGNOSTIC_STATUS_DB, Nr. 127 (ausgegraut) |
| Query for status „activated/deactivated“ after startup | ☐ |
| Send alarm if status changes | ☐ |

Systemdiagnose-Bausteine (ausgegraut, da nicht aktiviert):

| Typ | Name | Nummer |
|---|---|---|
| FB | RSE_FB | 49 |
| DB | RSE_DB | 49 |
| Global DB | RSE_GLOBAL_DB | 50 |
| FC | RSE_FC | 49 |

### 7.7 Time of day (Uhrzeit)

| Parameter | Wert |
|---|---|
| Synchronisation im AS – Art | None |
| Synchronisation im AS – Intervall | None (ausgegraut) |
| Synchronisation am MPI – Art | None |
| Synchronisation am MPI – Intervall | None (ausgegraut) |
| Korrekturfaktor | 0 ms |

### 7.8 Operating mode (Betriebsart)

| Parameter | Wert |
|---|---|
| Betriebsart | **Test mode** (Testbetrieb) |
| Process mode | ☐ nicht gewählt |
| Max. Zykluszeiterhöhung durch Testfunktionen | – (ausgegraut, leer) |

### 7.9 Retentive memory (Remanenz)

| Bereich | Anzahl | Remanenter Bereich |
|---|---|---|
| Merkerbytes ab MB 0 | 16 | MB 0 … MB 15 |
| S7-Zeiten ab T 0 | 0 | keine |
| S7-Zähler ab Z 0 | 8 | Z 0 … Z 7 |

### 7.10 Protection (Schutz)

| Parameter | Wert |
|---|---|
| Schutzstufe | **Depending on the mode selector setting** (abhängig von der Schlüsselschalterstellung) |
| Write protection | ☐ |
| Write/Read protection | ☐ |
| Can be canceled with password | ☐ |
| Passwort | nicht vergeben (Felder ausgegraut) |

### 7.11 Connection resources (Verbindungsressourcen)

| Reserviert für | Anzahl |
|---|---|
| PG-Kommunikation | 1 |
| OP-Kommunikation | 1 |
| S7-Basiskommunikation | 0 |
| S7-Kommunikation | 0 (already configured) |
| **Max. Anzahl S7-Verbindungsressourcen** | **12** |

### 7.12 Overview of addresses (Adressübersicht)

Filter: Inputs ✔, Outputs ✔, Address gaps ☐, Slot ✔

| Typ | Von | Bis | Größe | Modul | Rack | Slot | Gerät | Devic… | Master / IO-System | PIP |
|---|---|---|---|---|---|---|---|---|---|---|
| I* | 1023 | 1023 | 0 Bits | DP interface_1 | 0 | 2 X2 | PLC_1 [CPU 314C-2 DP] | - | - | — |
| I | 124 | 126 | 3 Bytes | DI 24/DO 16_1 | 0 | 2 2 | PLC_1 [CPU 314C-2 DP] | - | - | OB1-PI |
| O | 124 | 125 | 2 Bytes | DI 24/DO 16_1 | 0 | 2 2 | PLC_1 [CPU 314C-2 DP] | - | - | OB1-PI |
| I | 800 | 809 | 10 Bytes | AI 5/AO 2_1 | 0 | 2 3 | PLC_1 [CPU 314C-2 DP] | - | - | OB1-PI |
| O | 800 | 803 | 4 Bytes | AI 5/AO 2_1 | 0 | 2 3 | PLC_1 [CPU 314C-2 DP] | - | - | OB1-PI |
| I | 816 | 831 | 16 Bytes | Count_1 | 0 | 2 4 | PLC_1 [CPU 314C-2 DP] | - | - | OB1-PI |
| O | 816 | 831 | 16 Bytes | Count_1 | 0 | 2 4 | PLC_1 [CPU 314C-2 DP] | - | - | OB1-PI |
| I | 832 | 847 | 16 Bytes | Positioning_1 | 0 | 2 5 | PLC_1 [CPU 314C-2 DP] | - | - | OB1-PI |
| O | 832 | 847 | 16 Bytes | Positioning_1 | 0 | 2 5 | PLC_1 [CPU 314C-2 DP] | - | - | OB1-PI |
| I | 256 | 271 | 16 Bytes | AI 8x12BIT_1 | 0 | 4 | PLC_1 [CPU 314C-2 DP] | - | - | OB1-PI |
| I* | 1022 | 1022 | 0 Bits | LFA01-ASi | 0 | 0 | LFA01-ASi | 12 | DP-Mastersystem [1] | — |
| I | 0 | 3 | 4 Bytes | 4 Byte Digital Input (0-7)_1 | 0 | 1 | LFA01-ASi | 12 | DP-Mastersystem [1] | OB1-PI |
| O | 0 | 3 | 4 Bytes | 4 Byte Digital Output (0-7)_1 | 0 | 2 | LFA01-ASi | 12 | DP-Mastersystem [1] | OB1-PI |
| I* | 1021 | 1021 | 0 Bits | CP202 | 0 | 0 | CP202 | 16 | DP-Mastersystem [1] | — |
| I | 293 | 297 | 5 Bytes | AI: OUT_1 | 0 | AI: OUT | CP202 | 16 | DP-Mastersystem [1] | OB1-PI |
| I | 298 | 302 | 5 Bytes | AI: OUT_2 | 0 | AI: OUT | CP202 | 16 | DP-Mastersystem [1] | OB1-PI |
| O | 271 | 275 | 5 Bytes | DAO_EH: IN_1 | 0 | DAO_EH: IN | CP202 | 16 | DP-Mastersystem [1] | OB1-PI |
| O | 276 | 280 | 5 Bytes | DAO_EH: IN_2 | 0 | DAO_EH: IN | CP202 | 16 | DP-Mastersystem [1] | OB1-PI |
| I* | 1020 | 1020 | 0 Bits | CP203 | 0 | 0 | CP203 | 17 | DP-Mastersystem [1] | — |
| I | 303 | 307 | 5 Bytes | AI: OUT_1 | 0 | AI: OUT | CP203 | 17 | DP-Mastersystem [1] | OB1-PI |
| I | 308 | 312 | 5 Bytes | AI: OUT_2 | 0 | AI: OUT | CP203 | 17 | DP-Mastersystem [1] | OB1-PI |
| O | 281 | 285 | 5 Bytes | DAO_EH: IN_1 | 0 | DAO_EH: IN | CP203 | 17 | DP-Mastersystem [1] | OB1-PI |
| O | 286 | 290 | 5 Bytes | DAO_EH: IN_2 | 0 | DAO_EH: IN | CP203 | 17 | DP-Mastersystem [1] | OB1-PI |
| I* | 1019 | 1019 | 0 Bits | CF204 | 0 | 0 | CF204 | 18 | DP-Mastersystem [1] | — |
| I | 313 | 317 | 5 Bytes | Analog Input (AI)_1 | 0 | AI1 Q Flowrate | CF204 | 18 | DP-Mastersystem [1] | OB1-PI |
| I | 318 | 322 | 5 Bytes | Totalizer(TOTAL)_1 | 0 | TOT1 Q Flowrate | CF204 | 18 | DP-Mastersystem [1] | OB1-PI |
| I | 323 | 327 | 5 Bytes | Totalizer(TOTAL)_2 | 0 | TOT2 Q Flowrate | CF204 | 18 | DP-Mastersystem [1] | OB1-PI |
| I | 328 | 332 | 5 Bytes | Analog Input (AI)_2 | 0 | AI2 Int. Totalizer >F | CF204 | 18 | DP-Mastersystem [1] | OB1-PI |
| I | 333 | 337 | 5 Bytes | Analog Input (AI)_3 | 0 | AI3 Int. Totalizer <R | CF204 | 18 | DP-Mastersystem [1] | OB1-PI |
| I | 338 | 342 | 5 Bytes | Analog Input (AI)_4 | 0 | AI4 Diagnostics | CF204 | 18 | DP-Mastersystem [1] | OB1-PI |
| O | 291 | 295 | 5 Bytes | Analog Output (AO)_1 | 0 | AO Density Adjust | CF204 | 18 | DP-Mastersystem [1] | OB1-PI |
| I | 343 | 344 | 2 Bytes | Discrete Input (DI)_1 | 0 | DI Alarm Info | CF204 | 18 | DP-Mastersystem [1] | OB1-PI |
| O | 296 | 297 | 2 Bytes | Discrete Output (D0)_1 | 0 | DO Cyclic Control | CF204 | 18 | DP-Mastersystem [1] | OB1-PI |
| I* | 1018 | 1018 | 0 Bits | AP202 | 0 | 0 | AP202 | 20 | DP-Mastersystem [1] | — |
| I | 357 | 368 | 12 Bytes | PPO-04, 0 PKW + 6 PZD_1 | 0 | 1 | AP202 | 20 | DP-Mastersystem [1] | OB1-PI |
| O | 310 | 321 | 12 Bytes | PPO-04, 0 PKW + 6 PZD_1 | 0 | 1 | AP202 | 20 | DP-Mastersystem [1] | OB1-PI |
| I* | 1017 | 1017 | 0 Bits | AP201 | 0 | 0 | AP201 | 19 | DP-Mastersystem [1] | — |
| I | 345 | 356 | 12 Bytes | PPO-04, 0 PKW + 6 PZD_1 | 0 | 1 | AP201 | 19 | DP-Mastersystem [1] | OB1-PI |
| O | 298 | 309 | 12 Bytes | PPO-04, 0 PKW + 6 PZD_1 | 0 | 1 | AP201 | 19 | DP-Mastersystem [1] | OB1-PI |
| I* | 1016 | 1016 | 0 Bits | AA203 | 0 | 0 | AA203 | 15 | DP-Mastersystem [1] | — |
| I | 286 | 292 | 7 Bytes | SP+READBACK+POS_D_1 | 0 | Analog Output | AA203 | 15 | DP-Mastersystem [1] | OB1-PI |
| O | 266 | 270 | 5 Bytes | SP+READBACK+POS_D_1 | 0 | Analog Output | AA203 | 15 | DP-Mastersystem [1] | OB1-PI |
| I* | 1015 | 1015 | 0 Bits | AA202 | 0 | 0 | AA202 | 14 | DP-Mastersystem [1] | — |
| I | 279 | 285 | 7 Bytes | SP+READBACK+POS_D_1 | 0 | Analog Output | AA202 | 14 | DP-Mastersystem [1] | OB1-PI |
| O | 261 | 265 | 5 Bytes | SP+READBACK+POS_D_1 | 0 | Analog Output | AA202 | 14 | DP-Mastersystem [1] | OB1-PI |
| I* | 1014 | 1014 | 0 Bits | AA201 | 0 | 0 | AA201 | 13 | DP-Mastersystem [1] | — |
| I | 272 | 278 | 7 Bytes | SP+READBACK+POS_D_1 | 0 | Analog Output | AA201 | 13 | DP-Mastersystem [1] | OB1-PI |
| O | 256 | 260 | 5 Bytes | SP+READBACK+POS_D_1 | 0 | Analog Output | AA201 | 13 | DP-Mastersystem [1] | OB1-PI |

`I*` = Diagnoseadresse. Reihenfolge wie in TIA angezeigt. Slot-Texte vollständig aus `00_PLC_Distributed IO.pdf` / `00_PLC_Local modules.pdf`.

Die Adressen stimmen mit der Device overview der einzelnen Slaves überein (`HW_Netzwerk.md`).

**Belegte Adressbereiche (zusammengefasst)**

| Bereich | Eingänge | Ausgänge |
|---|---|---|
| DP-Slave LFA01-ASi | EB 0 … EB 3 | AB 0 … AB 3 |
| DP-Slaves AA201 / AA202 / AA203 | 272 … 278 / 279 … 285 / 286 … 292 | 256 … 260 / 261 … 265 / 266 … 270 |
| DP-Slave CP202 | 293 … 302 | 271 … 280 |
| DP-Slave CP203 | 303 … 312 | 281 … 290 |
| DP-Slave CF204 | 313 … 344 | 291 … 297 |
| DP-Slave AP201 | 345 … 356 | 298 … 309 |
| DP-Slave AP202 | 357 … 368 | 310 … 321 |
| Integrierte DI/DO | EB 124 … EB 126 | AB 124 … AB 125 |
| AI 8x12BIT (Slot 4) | EW 256 … EW 270 (8 Kanäle) | – |
| Integrierte AI 5/AO 2 | EW 800 … EW 808 (5 Kanäle) | AW 800 … AW 802 (2 Kanäle) |
| Count (nicht konfiguriert) | 816 … 831 | 816 … 831 |
| Positioning (nicht konfiguriert) | 832 … 847 | 832 … 847 |
| Diagnoseadressen | 1014 … 1022 (DP-Slaves), 1023 (DP interface_1) | – |

---

## 8. GSD-Dateien

Dialog *Manage general station description files → Installed GSDs*.
Quellpfad in TIA (abgeschnitten): `C:\Users\AI4622\Documents\Project_Pumping-Station_2026-09-24_19-55\AdditionalFi…`

**Ablage der GSD-Dateien (von Martin bereitgestellt):** `C:\Claude_Workspace\PLC\GSD_FIles_Projekt` – Inhalt siehe `HW_Netzwerk.md` 3.3. Die Datei **nel206ca.gsd** liegt dort **nicht** (U-22).

| Datei | Version | Sprache | Status |
|---|---|---|---|
| 597_1745.gsd | – | Default | Already installed |
| abb_3430.gsd | – | Default | Already installed |
| abb0959.gsd | – | Default | Already installed |
| eh3x1553.gsd | – | Default | Already installed |
| nel206ca.gsd | – | Default | Already installed |
| yp0206ca.gsd | – | Default | Already installed |

Zuordnung zu den Geräten → siehe **`HW_Netzwerk.md`**, Abschnitt 3.1 – alle Zuordnungen bestätigt, Hersteller und Gerätetyp aus den GSD-Dateien (Abschnitt 3.3).

---

## 9. Bemerkungen

- **OB35** läuft alle **100 ms**.
- **AI 8x12BIT:** alle 8 Kanäle 4 … 20 mA (Kanal 0, 1, 6, 7 = 4-Draht, Kanal 2 … 5 = 2-Draht). Die Messbereichsmodule an der Baugruppe müssen entsprechend auf **C** (4-Draht) bzw. **D** (2-Draht) stecken. Diagnosealarm, Sammeldiagnose und Drahtbruchprüfung sind **aus** – ein Drahtbruch wird von der Baugruppe nicht gemeldet.
- **Prozessabbild – widersprüchliche Anzeige:** In den Moduleigenschaften von AI 5/AO 2, Count, Positioning und AI 8x12BIT steht „Process image: None“ (ausgegraut), in der *Overview of addresses* steht bei denselben Modulen „OB1-PI“. Die Analogadressen liegen ab 256 bzw. 800. Wie im Programm darauf zugegriffen wird (EW/AW oder Peripheriezugriff PEW/PAW bzw. `:P`), wird bei FC2/FC5 geprüft.
- **Remanenz:** MB 0 … MB 15 und Z 0 … Z 7 sind remanent, keine S7-Zeiten.
- **Betriebsart:** Test mode (nicht Process mode).
- **Schutz:** kein Passwort, Schutz nur über Schlüsselschalter.
- **Uhrzeit:** keine Uhrzeitsynchronisation (AS, MPI und DP jeweils None).
- **PROFIBUS:** 9 DP-Slaves am DP-Mastersystem [1] (siehe `HW_Netzwerk.md`). Die Adressübersicht (7.12) ist jetzt vollständig; alle Slave-Adressen stimmen mit deren Device overview überein, alle Module stehen auf **OB1-PI** (siehe U-10).
- **Count** und **Positioning** sind nicht konfiguriert, belegen aber die Adressen 816–847.
- **Taktmerker** ist nicht aktiviert.
- **OB85** wird bei Peripheriezugriffsfehler **nicht** aufgerufen („No OB85 call“).
- **Systemdiagnose** (RSE-Bausteine) ist **nicht** aktiviert.
- OB87 ist in der Alarmliste vorhanden, aber im Programm (Program blocks) nicht angelegt.

---

## 10. Quelle

- Screenshot Device view / Device overview PLC_1
- Screenshots Properties PLC_1: Catalog information, MPI interface, DP interface (2×), DI 24/DO 16, AI 5/AO 2 (3×), Count (2×), Positioning, Startup, Cycle, Clock memory, Interrupts (2×), Diagnostics system, System diagnostics
- Screenshot Manage general station description files
- Screenshots Properties PLC_1 (Teil 2): Time of day, Operating mode, Retentive memory, Protection, Connection resources, Overview of addresses
- Screenshots Overview of addresses PLC_1, vollständig (nachgeliefert 25.09.2026)
- Ausdrucke `00_PLC_Local modules.pdf` (PS 307, PLC_1, AI 8x12BIT – alle Werte abgeglichen) und `00_PLC_Distributed IO.pdf`
- Screenshots Properties AI 8x12BIT_1: General, Inputs (Channel 0-1 bis 6-7), I/O addresses
