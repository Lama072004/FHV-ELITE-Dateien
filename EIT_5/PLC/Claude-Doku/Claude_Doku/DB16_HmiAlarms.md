# DB16_HmiAlarms – Alarmwörter für WinCC

> **Grundlage:** `Program-Modules(Print)_2026_09_25/01_Program Blocks/DBs.pdf`, Seite 11.
> Offene Punkte zusätzlich in `Unklar.md`.

---

## 1. Kopf

| Punkt | Wert |
|---|---|
| Baustein | DB16 |
| Name | HmiAlarms |
| Typ | Globaler DB |
| Nummerierung | Automatic |
| Title / Author / Comment / Family | – (leer) |
| Version | 0.1 |
| Länge | 8 Byte |

---

## 2. Aufbau (Static)

Bei **allen** Elementen: *Retain* = True, *Accessible from HMI/OPC UA/Web API* = True, *Writable* = True, *Visible in HMI engineering* = True. *Setpoint* = False.

| Name | Datentyp | Offset | Startwert | Kommentar |
|---|---|---|---|---|
| Word1 | Word | 0.0 | 16#0 | device faults |
| Word2 | Word | 2.0 | 16#0 | measurement alarms |
| Word3 | Word | 4.0 | 16#0 | PROFIBUS PA devices (Bit 7: PROFIBUS-Stationsausfall) |
| DpFailCount | Int | 6.0 | 0 | Anzahl ausgefallener PROFIBUS-Teilnehmer – geschrieben von FC8 (OB86), auf 0 in OB100 NW2; neu 26.09.2026 |

---

## 3. Verwendung

- Geschrieben von **FC7 BuildAlarms** (OB35, 100 ms) – Bitbelegung siehe `FC7_BuildAlarms.md` 4.1 – 4.3.
- Gelesen von der HMI als Trigger für die Bitmeldungen (Discrete alarms) → Doku HMI folgt.

---

## 4. Quelle

- DBs.pdf, Seite 11

---

## HMI

HMI-Variablen HmiAlarms_Word1 … Word3, Erfassung 1 s **cyclic continuous**, Trigger für 37 Bitmeldungen – siehe `HMI_Alarms.md`.
