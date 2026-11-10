# DB2_Devices – Globaler DB aller Geräte

> **Grundlage:** `Program-Modules(Print)_2026_09_25/01_Program Blocks/DBs.pdf`, Seite 1 – 4.
> Was im Ausdruck nicht zu sehen ist, ist mit **[fehlt]** markiert. Offene Punkte zusätzlich in `Unklar.md`.

---

## 1. Kopf

| Punkt | Wert |
|---|---|
| Baustein | DB2 |
| Name | Devices |
| Typ | Globaler DB |
| Nummerierung | Automatic |
| Title / Author / Comment / Family | – (leer) |
| Version | 0.1 |
| Länge | 160 Byte (0 … 159) |

---

## 2. Aufbau (Static)

Bei **allen** Elementen: *Retain* = True, *Accessible from HMI/OPC UA/Web API* = True, *Writable* = True, *Visible in HMI engineering* = True.

| Name | Datentyp | Offset | Länge | Setpoint (Struktur) | Baustein |
|---|---|---|---|---|---|
| AA101 | "typValveOnOff" | 0.0 | 2 Byte | False | FB1 / DB3 |
| AA102 | "typValveOnOff" | 2.0 | 2 Byte | **True** | FB1 / DB4 |
| AA104 | "typValveOnOff" | 4.0 | 2 Byte | **True** | FB1 / DB5 |
| AA106 | "typValveOnOff" | 6.0 | 2 Byte | [fehlt] | FB1 / DB6 |
| AA107 | "typValveOnOff" | 8.0 | 2 Byte | [fehlt] | FB1 / DB7 |
| AA201 | "typValveCtrl" | 10.0 | 30 Byte | [fehlt] | FB2 / DB8 |
| AA202 | "typValveCtrl" | 40.0 | 30 Byte | [fehlt] | FB2 / DB9 |
| AA203 | "typValveCtrl" | 70.0 | 30 Byte | [fehlt] | FB2 / DB10 |
| AP201 | "typDrive" | 100.0 | 30 Byte | [fehlt] | FB3 / DB11 |
| AP202 | "typDrive" | 130.0 | 30 Byte | **True** | FB3 / DB12 |

(Setpoint-Spalte der Strukturen nur teilweise im gedruckten Ausschnitt gelesen; Unterelemente alle False.)
Aufbau der Strukturen: `UDT3_typValveOnOff.md`, `UDT4_typValveCtrl.md`, `UDT5_typDrive.md`.

**Startwerte:** alle **false / 0 / 0.0 / 16#0** (Standardwerte der UDTs).
→ Nach dem Laden sind alle Geräte im **Handbetrieb** (AutoMode = false), alle Interlocks = false.

---

## 3. Absolute Adressen (Auswahl, aus den Querverweisen)

### 3.1 Auf/Zu-Ventile (Basis 0 / 2 / 4 / 6 / 8)

| Element | Offset rel. | AA101 | AA102 | AA104 | AA106 | AA107 |
|---|---|---|---|---|---|---|
| CmdOpen | +0.0 | DBX0.0 | DBX2.0 | DBX4.0 | DBX6.0 | DBX8.0 |
| AutoMode | +0.3 | DBX0.3 | DBX2.3 | DBX4.3 | DBX6.3 | DBX8.3 |
| HmiAuto | +0.4 | DBX0.4 | DBX2.4 | DBX4.4 | DBX6.4 | DBX8.4 |
| SeqOpen | +1.0 | DBX1.0 | DBX3.0 | DBX5.0 | DBX7.0 | DBX9.0 |
| Opened / Closed | +1.2 / +1.3 | DBX1.2 / 1.3 | DBX3.2 / 3.3 | DBX5.2 / 5.3 | DBX7.2 / 7.3 | DBX9.2 / 9.3 |
| FaultTimeout | +1.5 | DBX1.5 | DBX3.5 | DBX5.5 | DBX7.5 | DBX9.5 |

### 3.2 Stellventile (Basis 10 / 40 / 70)

| Element | Offset rel. | AA201 | AA202 | AA203 |
|---|---|---|---|---|
| SP | +0 | DBD10 | DBD40 | DBD70 |
| Readback | +6 | DBD16 | DBD46 | DBD76 |
| AutoMode / HmiAuto | +13.0 / +13.1 | DBX23.0 / 23.1 | DBX53.0 / 53.1 | DBX83.0 / 83.1 |
| HmiSP | +14 | DBD24 | DBD54 | DBD84 |
| SeqSP | +18 | DBD28 | DBD58 | DBD88 |
| Deviation | +24 | DBD34 | DBD64 | DBD94 |
| Fault | +28.0 | DBX38.0 | DBX68.0 | DBX98.0 |

### 3.3 Antriebe (Basis 100 / 130)

| Element | Offset rel. | AP201 | AP202 |
|---|---|---|---|
| CtrlWord / SpeedRef | +0 / +2 | DBW100 / 102 | DBW130 / 132 |
| StatusWord / SpeedAct | +4 / +6 | DBW104 / 106 | DBW134 / 136 |
| SpeedRefPct / SpeedActPct | +8 / +12 | DBD108 / 112 | DBD138 / 142 |
| AutoMode / HmiAuto | +16.0 / +16.1 | DBX116.0 / 116.1 | DBX146.0 / 146.1 |
| HmiSpeed | +18 | DBD118 | DBD148 |
| SeqStart / SeqSpeed | +22.0 / +24 | DBX122.0 / DBD124 | DBX152.0 / DBD154 |
| Interlock / Running / Ready / Fault | +28.0 … 28.3 | DBX128.0 … 128.3 | DBX158.0 … 158.3 |
| InterlockMissing / HmiReset | +28.5 / +28.6 | DBX128.5 / 128.6 | DBX158.5 / 158.6 |
| ShowReady / ShowStopped (neu 26.09.2026) | +28.7 / +29.0 | DBX128.7 / 129.0 | DBX158.7 / 159.0 |

Die Adressen bestätigen die Vermutung aus `OB1_Main.md` 8 (U-70 erledigt).

---

## 4. Verwendung

| Baustein | Zugriff |
|---|---|
| FB1 / FB2 / FB3 (OB1) | über InOut V / D: lesen und schreiben |
| FB5 Sequence | schreibt SeqOpen, SeqSP, SeqStart, SeqSpeed (AP201), HmiAuto; liest AutoMode, Opened, Closed, Running, Fault |
| FB4 FlowControl (OB35) | liest AP202.Running, AP202.SpeedRefPct; schreibt AP202.SeqSpeed |
| FC6 Interlocks | liest AA101/102/104.Opened, AP201.Running; schreibt AP201/202.Interlock |
| FC7 BuildAlarms | liest FaultTimeout, Fault, InterlockMissing |
| HMI | Faceplates (Hmi…-Taster, Anzeige) |

---

## 5. Bemerkungen

- Alle Elemente sind **remanent**.
- **U-84:** *Setpoint* ist nur bei einigen Strukturen True (AA102, AA104, AP202 gelesen; AA101 False) – uneinheitlich, Bedeutung offen.

---

## 6. Quelle

- DBs.pdf, Seite 1 – 4
