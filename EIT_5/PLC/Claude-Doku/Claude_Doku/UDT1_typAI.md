# UDT1_typAI – PLC-Datentyp "typAI"

> **Grundlage:** `Program-Modules(Print)_2026_09_25/04_PLC data types/PLC data types.pdf`, Seite 1.
> Was im Ausdruck nicht zu sehen ist, ist mit **[fehlt]** markiert. Offene Punkte zusätzlich in `Unklar.md`.

---

## 1. Kopf

| Punkt | Wert |
|---|---|
| Name | typAI |
| Nummer | 1 |
| Typ | UDT (PLC-Datentyp) |
| Title / Author / Family / Version | – (leer) |
| Kommentar (Kopf der Quelldatei) | siehe unten |

**Kommentar im UDT (wörtlich zusammengefasst):**

```
LFA01 Pumping module - part 1: PLC data types, measurement DB, scaling blocks

Target : CPU 314C-2 DP (S7-300), TIA Portal V16
Import : PLC_1 > External source files > Add new external file
         then right-click the file > Generate blocks from source

IMPORTANT
External sources for the S7-300 are read with the classic S7-SCL parser.
Local variables are written WITHOUT the "#" prefix here.
Once the blocks are generated, TIA shows them in the editor with the usual
"#" notation - that is only a display convention.
---------------------------------------------
PLC data types
---------------------------------------------
```

→ Die Bausteine wurden aus einer **externen SCL-Quelle** generiert. Bestätigt **TIA Portal V16**.

---

## 2. Aufbau

In allen Elementen: *Writable from HMI/OPC UA/Web API* = True, *Visible in HMI engineering* = True, *Setpoint* = False.

| Name | Datentyp | Offset | Default | Kommentar |
|---|---|---|---|---|
| Raw | Int | 0.0 | 0 | raw value from SM 331, 0..27648 for 4..20 mA |
| Value | Real | 2.0 | 0.0 | scaled value in engineering units |
| RangeMin | Real | 6.0 | 0.0 | engineering value at 4 mA |
| RangeMax | Real | 10.0 | 0.0 | engineering value at 20 mA |
| LimitHH | Real | 14.0 | 0.0 |  |
| LimitH | Real | 18.0 | 0.0 |  |
| LimitL | Real | 22.0 | 0.0 |  |
| LimitLL | Real | 26.0 | 0.0 |  |
| AlarmHH | Bool | 30.0 | false |  |
| AlarmH | Bool | 30.1 | false |  |
| AlarmL | Bool | 30.2 | false |  |
| AlarmLL | Bool | 30.3 | false |  |
| Fault | Bool | 30.4 | false | wire break or value out of the valid range |

---

## 3. Verwendung

Messwerte der **lokalen Analogeingänge** (AI 8x12BIT, 4 … 20 mA). Elemente in DB1 "Measurements" – siehe `DB1_Measurements.md`. Verarbeitung durch FC2 "ProcessAI" (siehe `FC2_ProcessAI.md`).

---

## 4. Bemerkungen

- Kommentar seit 26.09.2026 auf **CPU 314C-2 DP** korrigiert (U-71 erledigt).
- Länge: 32 Byte (0.0 … 30.4, auf gerade Adresse aufgefüllt).

---

## 5. Quelle

- `Program-Modules(Print)_2026_09_25/04_PLC data types/PLC data types.pdf`
