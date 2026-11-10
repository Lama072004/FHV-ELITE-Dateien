# UDT4_typValveCtrl – PLC-Datentyp "typValveCtrl"

> **Grundlage:** `Program-Modules(Print)_2026_09_25/04_PLC data types/PLC data types.pdf`, Seite 4.
> Was im Ausdruck nicht zu sehen ist, ist mit **[fehlt]** markiert. Offene Punkte zusätzlich in `Unklar.md`.

---

## 1. Kopf

| Punkt | Wert |
|---|---|
| Name | typValveCtrl |
| Nummer | 4 |
| Typ | UDT (PLC-Datentyp) |
| Title / Author / Family / Version | – (leer) |

---

## 2. Aufbau

In allen Elementen: *Writable from HMI/OPC UA/Web API* = True, *Visible in HMI engineering* = True, *Setpoint* = False.

| Name | Datentyp | Offset | Default | Kommentar |
|---|---|---|---|---|
| SP | Real | 0.0 | 0.0 | position setpoint 0..100 %, written to the device |
| SP_Status | Byte | 4.0 | 16#0 | must be 16#80 (GOOD) or the ND9000P ignores the setpoint |
| Readback | Real | 6.0 | 0.0 | actual position 0..100 % |
| RB_Status | Byte | 10.0 | 16#0 |  |
| PosD | Byte | 11.0 | 16#0 | discrete position / limit information |
| PosD_Status | Byte | 12.0 | 16#0 |  |
| AutoMode | Bool | 13.0 | false |  |
| HmiAuto | Bool | 13.1 | false |  |
| HmiMan | Bool | 13.2 | false |  |
| HmiSP | Real | 14.0 | 0.0 | operator setpoint (manual mode only) |
| SeqSP | Real | 18.0 | 0.0 | setpoint from sequence or controller |
| Interlock | Bool | 22.0 | false |  |
| Deviation | Real | 24.0 | 0.0 | SP - Readback |
| Fault | Bool | 28.0 | false |  |
| ManualMode | Bool | 28.1 | false | inverted AutoMode, for HMI faceplate visibility |
| InterlockMissing | Bool | 28.2 | false | inverted Interlock, TRUE = positioning blocked, for HMI |

---

## 3. Verwendung

Stellventile AA201, AA202, AA203 in DB2 "Devices". Wird an FB2 "ValveCtrl" als InOut `V` übergeben.

---

## 4. Bemerkungen

- Länge: **30 Byte** – passt zu DB2 (AA201 ab 10, AA202 ab 40, AA203 ab 70); `SeqSP` bei +18 bestätigt die Adressen aus OB1.
- Wichtig: **SP_Status muss 16#80 sein**, sonst ignoriert der ND9000P den Sollwert (auch im Variablenkommentar der Ausgänge QB260/265/270).

---

## 5. Quelle

- `Program-Modules(Print)_2026_09_25/04_PLC data types/PLC data types.pdf`
