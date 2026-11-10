# UDT5_typDrive – PLC-Datentyp "typDrive"

> **Grundlage:** `Program-Modules(Print)_2026_09_25/04_PLC data types/PLC data types.pdf`, Seite 3.
> Was im Ausdruck nicht zu sehen ist, ist mit **[fehlt]** markiert. Offene Punkte zusätzlich in `Unklar.md`.

---

## 1. Kopf

| Punkt | Wert |
|---|---|
| Name | typDrive |
| Nummer | 5 |
| Typ | UDT (PLC-Datentyp) |
| Title / Author / Family / Version | – (leer) |

---

## 2. Aufbau

In allen Elementen: *Writable from HMI/OPC UA/Web API* = True, *Visible in HMI engineering* = True, *Setpoint* = False.

| Name | Datentyp | Offset | Default | Kommentar |
|---|---|---|---|---|
| CtrlWord | Word | 0.0 | 16#0 | PPO-04 PZD1 out |
| SpeedRef | Int | 2.0 | 0 | PPO-04 PZD2 out |
| StatusWord | Word | 4.0 | 16#0 | PPO-04 PZD1 in |
| SpeedAct | Int | 6.0 | 0 | PPO-04 PZD2 in |
| SpeedRefPct | Real | 8.0 | 0.0 | 0..100 % |
| SpeedActPct | Real | 12.0 | 0.0 | 0..100 % |
| AutoMode | Bool | 16.0 | false |  |
| HmiAuto | Bool | 16.1 | false |  |
| HmiMan | Bool | 16.2 | false |  |
| HmiStart | Bool | 16.3 | false |  |
| HmiStop | Bool | 16.4 | false |  |
| HmiSpeed | Real | 18.0 | 0.0 | operator speed setpoint in % (manual mode only) |
| SeqStart | Bool | 22.0 | false |  |
| SeqSpeed | Real | 24.0 | 0.0 | speed setpoint from sequence or controller |
| Interlock | Bool | 28.0 | false | TRUE = running is allowed |
| Running | Bool | 28.1 | false |  |
| Ready | Bool | 28.2 | false |  |
| Fault | Bool | 28.3 | false |  |
| ManualMode | Bool | 28.4 | false | inverted AutoMode, for HMI faceplate visibility |
| InterlockMissing | Bool | 28.5 | false | inverted Interlock, TRUE = start blocked, for HMI |
| HmiReset | Bool | 28.6 | false | fault acknowledge from the HMI, cleared by the block |
| ShowReady | Bool | 28.7 | false | to be able to place Message Texts over the other in … (Ready UND NICHT Running, für Pop-up) |
| ShowStopped | Bool | 29.0 | false | to be able to place Message Texts over the other in … (NICHT Ready UND NICHT Running) |

---

## 3. Verwendung

Pumpenantriebe AP201, AP202 in DB2 "Devices". Wird an FB3 "Drive" als InOut `D` übergeben.

---

## 4. Bemerkungen

- Länge: **30 Byte** – passt zu DB2 (AP201 ab 100, AP202 ab 130); SpeedRefPct +8, SeqStart +22, SeqSpeed +24, Interlock +28.0, Running +28.1, HmiReset +28.6 bestätigen die Adressen aus OB1 / OB35. ShowReady (28.7) und ShowStopped (29.0) liegen im bisher ungenutzten Rest → Länge unverändert 30 Byte.
- Kommentare seit 26.09.2026 auf **PPO-04** korrigiert (U-72 erledigt).

---

## 5. Quelle

- `Program-Modules(Print)_2026_09_25/04_PLC data types/PLC data types.pdf`
