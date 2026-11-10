# PLCTags – PLC-Variablentabelle

> **Grundlage:** `Program-Modules(Print)_2026_10_09/03_PLCTags_Show_all_Tags.xlsx` (Export „Show all tags“, 09.10.2026).
> **Änderung 09.10.2026:** `CommissioningRelease` (%M0.2) gelöscht – sonst keine Änderung gegenüber dem Export vom 26.09.2026.
> Offene Punkte zusätzlich in `Unklar.md`.

---

## 1. Übersicht

| Punkt | Wert |
|---|---|
| Variablentabelle | Default tag table (einzige Tabelle) |
| Anzahl Variablen | 58 (Export 09.10.2026; bis 08.10.2026 59 inkl. M0.2) |
| HMI visible / accessible / writeable | bei **allen** Variablen True |
| Typeobject ID / Version ID | leer |

---

## 2. Alle Variablen (nach Adresse sortiert)

| Name | Datentyp | Adresse | Kommentar |
|---|---|---|---|
| LFA01AA101_LS_Open | Bool | %I0.0 | AA101 line selection valve - open limit (ASi slave 1, DI-1) |
| LFA01AA101_LS_Closed | Bool | %I0.1 | AA101 line selection valve - closed limit (ASi slave 1, DI-2) |
| LFA01AA102_LS_Open | Bool | %I0.2 | AA102 valve - open limit (ASi slave 1, DI-3) |
| LFA01AA102_LS_Closed | Bool | %I0.3 | AA102 valve - closed limit (ASi slave 1, DI-4) |
| LFA01AA107_LS_Open | Bool | %I1.0 | AA107 water to drain - open limit (ASi slave 3, DI-1) |
| LFA01AA107_LS_Closed | Bool | %I1.1 | AA107 water to drain - closed limit (ASi slave 3, DI-2) |
| LFA01AA104_LS_Open | Bool | %I1.4 | AA104 valve - open limit (ASi slave 2, DI-1) |
| LFA01AA104_LS_Closed | Bool | %I1.5 | AA104 valve - closed limit (ASi slave 2, DI-2) |
| LFA01AA106_LS_Open | Bool | %I1.6 | AA106 valve - open limit (ASi slave 2, DI-3) - corrected 10.11.2025 |
| LFA01AA106_LS_Closed | Bool | %I1.7 | AA106 valve - closed limit (ASi slave 2, DI-4) - corrected 10.11.2025 |
| LFA01CL101_High | Bool | %I124.0 | Water tank BB001 high level switch (1 = switch OK) |
| LFA01CF203_Raw | Int | %IW256 | Flow after pumps, 0..5 l/s  - read as :P |
| LFA01CL201_Raw | Int | %IW258 | Tank BB001 level, 0..100 %  - read as :P |
| LFA01CP201_Raw | Int | %IW260 | Pressure after pumps, 0..6 bar  - read as :P |
| LFA01CT201_Raw | Int | %IW262 | Tank BB001 temperature, 0..60 C  - read as :P |
| LFA01CT202_Raw | Int | %IW264 | Temperature, 0..60 C  - read as :P |
| LFA01_Spare_AI | Int | %IW266 | Spare analog channel |
| LFA01CT204_Raw | Int | %IW268 | Temperature, 0..60 C  - read as :P |
| LFA01CT203_Raw | Int | %IW270 | Temperature, 0..30 C  - read as :P |
| LFA01AA201_RB_Value | Real | %ID272 | AA201 valve position readback, IEEE-754  - read as :P |
| LFA01AA201_RB_Status | Byte | %IB276 | AA201 readback status byte  - read as :P |
| LFA01AA201_PosD_Value | Byte | %IB277 | AA201 discrete position / limit info  - read as :P |
| LFA01AA201_PosD_Status | Byte | %IB278 | AA201 discrete position status byte  - read as :P |
| LFA01AA202_RB_Value | Real | %ID279 | AA202 valve position readback, IEEE-754  - read as :P |
| LFA01AA202_RB_Status | Byte | %IB283 | AA202 readback status byte  - read as :P |
| LFA01AA202_PosD_Value | Byte | %IB284 | AA202 discrete position  - read as :P |
| LFA01AA202_PosD_Status | Byte | %IB285 | AA202 discrete position status  - read as :P |
| LFA01AA203_RB_Value | Real | %ID286 | AA203 valve position readback, IEEE-754  - read as :P |
| LFA01AA203_RB_Status | Byte | %IB290 | AA203 readback status byte  - read as :P |
| LFA01AA203_PosD_Value | Byte | %IB291 | AA203 discrete position  - read as :P |
| LFA01AA203_PosD_Status | Byte | %IB292 | AA203 discrete position status  - read as :P |
| LFA01CP202_Value | Real | %ID293 | CP202 pressure, PA AI block 1, IEEE-754  - read as :P |
| LFA01CP202_Status | Byte | %IB297 | CP202 PA status byte  - read as :P |
| LFA01CP203_Value | Real | %ID303 | CP203 pressure, PA AI block 1, IEEE-754  - read as :P |
| LFA01CP203_Status | Byte | %IB307 | CP203 PA status byte  - read as :P |
| LFA01CF204_Value | Real | %ID313 | CF204 flow, controlled variable of the loop  - read as :P |
| LFA01CF204_Status | Byte | %IB317 | CF204 PA status byte  - read as :P |
| LFA01AP201_StatusWord | Word | %IW345 | AP201 status word, PZD1 in   - read as :P |
| LFA01AP201_SpeedAct | Int | %IW347 | AP201 actual speed, PZD2 in  - read as :P |
| LFA01AP202_StatusWord | Word | %IW357 | AP202 status word, PZD1 in   - read as :P |
| LFA01AP202_SpeedAct | Int | %IW359 | AP202 actual speed, PZD2 in  - read as :P |
| LFA01AA107_Cmd | Bool | %Q1.0 | AA107 open command (ASi slave 3, DO-1) |
| LFA01AA101_Cmd | Bool | %Q1.4 | AA101 open command (ASi slave 2, DO-1) |
| LFA01AA102_Cmd | Bool | %Q1.5 | AA102 open command (ASi slave 2, DO-2) |
| LFA01AA104_Cmd | Bool | %Q1.6 | AA104 open command (ASi slave 2, DO-3) |
| LFA01AA106_Cmd | Bool | %Q1.7 | AA106 open command (ASi slave 2, DO-4) |
| LFA01AA201_SP_Value | Real | %QD256 | AA201 position setpoint, IEEE-754  - write as :P |
| LFA01AA201_SP_Status | Byte | %QB260 | AA201 setpoint status byte, must be 16#80 - write as :P |
| LFA01AA202_SP_Value | Real | %QD261 | AA202 position setpoint  - write as :P |
| LFA01AA202_SP_Status | Byte | %QB265 | AA202 setpoint status byte, must be 16#80  - write as :P |
| LFA01AA203_SP_Value | Real | %QD266 | AA203 position setpoint  - write as :P |
| LFA01AA203_SP_Status | Byte | %QB270 | AA203 setpoint status byte, must be 16#80  - write as :P |
| LFA01AP201_CtrlWord | Word | %QW298 | AP201 control word, PZD1 out - write as :P |
| LFA01AP201_SpeedRef | Int | %QW300 | AP201 speed reference, PZD2 out, 20000 = 100 %  - write as :P |
| LFA01AP202_CtrlWord | Word | %QW310 | AP202 control word, PZD1 out - write as :P |
| LFA01AP202_SpeedRef | Int | %QW312 | AP202 speed reference, PZD2 out, 20000 = 100 %  - write as :P |
| AlwaysTRUE | Bool | %M0.0 | Helper Bit for TRUE constant |
| AlwaysFALSE | Bool | %M0.1 | Helper Bit for FALSE constant |

---

## 3. Zuordnung nach Bereich

### 3.1 AS-i (LFA01-ASi, EB 0 … 1 / AB 1) – Auf/Zu-Ventile

| Ventil | Bezeichnung laut Kommentar | LS_Open | LS_Closed | Cmd | AS-i-Slave laut Kommentar |
|---|---|---|---|---|---|
| AA101 | line selection valve | I0.0 | I0.1 | Q1.4 | LS: Slave 1 DI-1/2 – **Cmd: Slave 2 DO-1** |
| AA102 | valve | I0.2 | I0.3 | Q1.5 | LS: Slave 1 DI-3/4 – **Cmd: Slave 2 DO-2** |
| AA104 | valve | I1.4 | I1.5 | Q1.6 | Slave 2 DI-1/2, DO-3 |
| AA106 | valve | I1.6 | I1.7 | Q1.7 | Slave 2 DI-3/4, DO-4 („corrected 10.11.2025“) |
| AA107 | water to drain | I1.0 | I1.1 | Q1.0 | Slave 3 DI-1/2, DO-1 |

→ Bei AA101 / AA102 liegen Endlagen und Befehl laut Kommentar auf **verschiedenen AS-i-Slaves** (siehe `Unklar.md` U-73).

### 3.2 Integrierte DI (EB 124)

| Variable | Adresse | Bedeutung |
|---|---|---|
| LFA01CL101_High | I124.0 | Wasserbehälter BB001 Hochstand-Schalter (1 = Schalter OK) |

### 3.3 AI 8x12BIT (Slot 4, EW 256 … 270) – alle „read as :P“

| Kanal | Adresse | Variable | Messung | Bereich | Messart (HW) |
|---|---|---|---|---|---|
| 0 | IW256 | LFA01CF203_Raw | Durchfluss nach den Pumpen | 0 … 5 l/s | 4-Draht |
| 1 | IW258 | LFA01CL201_Raw | Füllstand Behälter BB001 | 0 … 100 % | 4-Draht |
| 2 | IW260 | LFA01CP201_Raw | Druck nach den Pumpen | 0 … 6 bar | 2-Draht |
| 3 | IW262 | LFA01CT201_Raw | Temperatur Behälter BB001 | 0 … 60 °C | 2-Draht |
| 4 | IW264 | LFA01CT202_Raw | Temperatur | 0 … 60 °C | 2-Draht |
| 5 | IW266 | LFA01_Spare_AI | Reserve | – | 2-Draht |
| 6 | IW268 | LFA01CT204_Raw | Temperatur | 0 … 60 °C | 4-Draht |
| 7 | IW270 | LFA01CT203_Raw | Temperatur | 0 … **30** °C | 4-Draht |

Damit ist `Unklar.md` U-13 (welche Messstelle an welchem Kanal) beantwortet.

### 3.4 PROFIBUS-Slaves – alle „read/write as :P“

| Gerät | Variablen |
|---|---|
| AA201 / AA202 / AA203 (ND9000) | RB_Value (Real), RB_Status, PosD_Value, PosD_Status (Eingänge); SP_Value (Real), SP_Status (Ausgänge, **must be 16#80**) |
| CP202 | LFA01CP202_Value ID293 (Real, „pressure, PA AI block 1“), LFA01CP202_Status IB297 |
| CP203 | LFA01CP203_Value ID303 (Real, „pressure, PA AI block 1“), LFA01CP203_Status IB307 |
| CF204 | LFA01CF204_Value ID313 (Real, „flow, controlled variable of the loop“), LFA01CF204_Status IB317 |
| AP201 / AP202 | StatusWord (PZD1 in), SpeedAct (PZD2 in), CtrlWord (PZD1 out), SpeedRef (PZD2 out, **20000 = 100 %**) |

Für CP202 / CP203 ist nur **AI: OUT_1** (Druck) als Variable angelegt; AI: OUT_2 und die DAO_EH-Ausgänge haben keine Variablen. Für CF204 ist nur **AI_1** (Durchfluss) angelegt.

### 3.5 Merker

| Variable | Adresse | Bedeutung |
|---|---|---|
| AlwaysTRUE | M0.0 | Helper Bit for TRUE constant (gesetzt in OB1 NW1) |
| AlwaysFALSE | M0.1 | Helper Bit for FALSE constant (rückgesetzt in OB1 NW2) – wird nicht mehr als Sperre verwendet |

---

## 4. Bemerkungen

- Symbolnamen: **LFA01** = Anlagenkennung, danach Betriebsmittelkennzeichen (AA = Armatur, AP = Pumpe, CF = Durchfluss, CL = Füllstand, CP = Druck, CT = Temperatur), danach Signal.
- Es gibt **keine** Variablen für AI 5/AO 2, Count und Positioning der CPU, und nur eine für die integrierte DI (I124.0) – keine für DO 124/125.
- Die Messstellen CF203, CL201, CP201, CT201 … CT204 werden in DB1 abgelegt – siehe `DB1_Measurements.md`.

---

## 5. Quelle

- `Program-Modules(Print)_2026_10_09/03_PLCTags_Show_all_Tags.xlsx` (vorher `…_2026_09_26`)
