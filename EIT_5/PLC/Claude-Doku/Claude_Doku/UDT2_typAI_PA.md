# UDT2_typAI_PA – PLC-Datentyp "typAI_PA"

> **Grundlage:** `Program-Modules(Print)_2026_09_25/04_PLC data types/PLC data types.pdf`, Seite 2.
> Was im Ausdruck nicht zu sehen ist, ist mit **[fehlt]** markiert. Offene Punkte zusätzlich in `Unklar.md`.

---

## 1. Kopf

| Punkt | Wert |
|---|---|
| Name | typAI_PA |
| Nummer | 2 |
| Typ | UDT (PLC-Datentyp) |
| Title / Author / Family / Version | – (leer) |

---

## 2. Aufbau

In allen Elementen: *Writable from HMI/OPC UA/Web API* = True, *Visible in HMI engineering* = True, *Setpoint* = False.

| Name | Datentyp | Offset | Default | Kommentar |
|---|---|---|---|---|
| Value | Real | 0.0 | 0.0 | IEEE-754 float straight from the PA device |
| Status | Byte | 4.0 | 16#0 | PA profile status byte |
| Good | Bool | 5.0 | false | status quality is GOOD |
| LimitHH | Real | 6.0 | 0.0 |  |
| LimitH | Real | 10.0 | 0.0 |  |
| LimitL | Real | 14.0 | 0.0 |  |
| LimitLL | Real | 18.0 | 0.0 |  |
| AlarmHH | Bool | 22.0 | false |  |
| AlarmH | Bool | 22.1 | false |  |
| AlarmL | Bool | 22.2 | false |  |
| AlarmLL | Bool | 22.3 | false |  |
| Fault | Bool | 22.4 | false |  |

---

## 3. Verwendung

Messwerte der **PROFIBUS-PA-Geräte** (CP202, CP203 Cerabar, CF204 FEX300/500): Real-Wert + Statusbyte. Elemente in DB1 "Measurements". Verarbeitung durch FC3 "ProcessAI_PA".

---

## 4. Bemerkungen

- Länge: 24 Byte (0.0 … 22.4).
- Kein Rohwert und keine Skalierung – der Wert kommt bereits als Real vom PA-Gerät.

---

## 5. Quelle

- `Program-Modules(Print)_2026_09_25/04_PLC data types/PLC data types.pdf`
