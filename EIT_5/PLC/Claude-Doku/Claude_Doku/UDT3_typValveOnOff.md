# UDT3_typValveOnOff – PLC-Datentyp "typValveOnOff"

> **Grundlage:** `Program-Modules(Print)_2026_09_25/04_PLC data types/PLC data types.pdf`, Seite 5.
> Was im Ausdruck nicht zu sehen ist, ist mit **[fehlt]** markiert. Offene Punkte zusätzlich in `Unklar.md`.

---

## 1. Kopf

| Punkt | Wert |
|---|---|
| Name | typValveOnOff |
| Nummer | 3 |
| Typ | UDT (PLC-Datentyp) |
| Title / Author / Family / Version | – (leer) |

---

## 2. Aufbau

In allen Elementen: *Writable from HMI/OPC UA/Web API* = True, *Visible in HMI engineering* = True, *Setpoint* = False.

| Name | Datentyp | Offset | Default | Kommentar |
|---|---|---|---|---|
| CmdOpen | Bool | 0.0 | false | output to the ASi slave |
| LS_Open | Bool | 0.1 | false | limit switch open |
| LS_Closed | Bool | 0.2 | false | limit switch closed |
| AutoMode | Bool | 0.3 | false | TRUE = PLC commands, FALSE = operator commands |
| HmiAuto | Bool | 0.4 | false | operator pushbutton: select automatic |
| HmiMan | Bool | 0.5 | false | operator pushbutton: select manual |
| HmiOpen | Bool | 0.6 | false | operator pushbutton: open (manual mode only) |
| HmiClose | Bool | 0.7 | false | operator pushbutton: close (manual mode only) |
| SeqOpen | Bool | 1.0 | false | request from the sequence (automatic mode only) |
| Interlock | Bool | 1.1 | false | TRUE = opening is allowed |
| Opened | Bool | 1.2 | false | confirmed open |
| Closed | Bool | 1.3 | false | confirmed closed |
| Moving | Bool | 1.4 | false | travelling between the limits |
| FaultTimeout | Bool | 1.5 | false | no limit switch reached within the travel time |
| ManualMode | Bool | 1.6 | false | inverted AutoMode, for HMI faceplate visibility |
| InterlockMissing | Bool | 1.7 | false | inverted Interlock, TRUE = opening blocked, for HMI |

---

## 3. Verwendung

Auf/Zu-Ventile AA101, AA102, AA104, AA106, AA107 in DB2 "Devices". Wird an FB1 "ValveOnOff" als InOut `V` übergeben.

---

## 4. Bemerkungen

- Länge: **2 Byte** – passt zu den Adressen in DB2 (AA101 ab 0, AA102 ab 2 …).
- Das Element `Interlock` in der UDT ist ein anderes als der **Eingangsparameter** `Interlock` von FB1 (in OB1 mit "AlwaysTRUE" beschaltet) – Zusammenhang siehe `FB1_ValveOnOff.md`.

---

## 5. Quelle

- `Program-Modules(Print)_2026_09_25/04_PLC data types/PLC data types.pdf`
