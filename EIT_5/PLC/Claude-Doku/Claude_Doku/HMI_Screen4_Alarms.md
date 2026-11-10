# HMI_Screen4_Alarms – Meldebild

> **Grundlage:** `Program-Modules(Print)_2026_09_25/HMI_Doku.pdf`, Seite 6 – 7 (inkl. Hardcopy).

![Alarms](HMI_Bilder/Screen4_Alarms.png)

---

## 1. Kopf

| Punkt | Wert |
|---|---|
| Name | Alarms |
| Bildnummer | 4 |
| Vorlage | Template_Main |
| Hintergrundfarbe | 182, 182, 182 |

---

## 2. Meldeanzeige alarmView

| Parameter | Wert |
|---|---|
| Typ | Alarm view (Display type Advanced) |
| Position / Größe | 40, 140 / 1840 × 820 |
| Meldeklassen | Errors, Warnings, System |
| Quelle | Alarms – **Pending alarms** und **Unacknowledged alarms** (kein Alarm log) |
| Spalten | Alarm number, Time, Alarm status, Alarm text, Date, Alarm class |
| Sortierung | nach Zeit, absteigend |
| Symbolleiste | Buttons: „Info text“ und **Acknowledge** aktiv, Loop-In-Alarm aus |
| Scrollen | vertikal und horizontal |
| Lines per alarm / Visible alarms | 1 / 1 |

---

## 3. Bemerkungen

- Anzeige nur der **aktuellen** Meldungen, keine Historie (kein Meldearchiv, siehe `HMI_Alarms.md`).
- Meldetexte und Trigger: siehe `HMI_Alarms.md`.

---

## 4. Quelle

- HMI_Doku.pdf, Seite 6 – 7
