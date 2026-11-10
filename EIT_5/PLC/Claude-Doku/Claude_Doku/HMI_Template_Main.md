# HMI_Template_Main – Bildvorlage und Bildverwaltung

> **Grundlage:** `Program-Modules(Print)_2026_09_25/HMI_Doku.pdf`, Seite 52 – 56 (Template_Main) und 143 – 152 (Slide-in screens, Global screen, Permanent area).

![Template_Main](HMI_Bilder/Template_Main.png)

---

## 1. Template_Main

Vorlage für alle vier Bilder (Overview, Control, Sequence, Alarms). Hintergrund 217, 217, 217.

| Objekt | Typ | Position / Größe | Funktion |
|---|---|---|---|
| Template_Rectangle_1 | Rechteck | 0, 0 / 1920 × 80 | Kopfzeile |
| Template_Text field_1 | Textfeld | 20, 20 | „LFA01 Pumping Module“ |
| Template_Date/time field_1 | Datum/Uhrzeit | 1700, 25 / 212 × 31 | Ausgabe Systemzeit |
| Template_Button_1 | Taste „Overview“ | 500, 15 / 200 × 50 | Click → ActivateScreen **Overview** |
| Template_Button_2 | Taste „Control“ | 720, 15 / 200 × 50 | Click → ActivateScreen **Control** |
| Template_Button_3 | Taste „Sequence“ | 940, 15 / 200 × 50 | Click → ActivateScreen **Sequence** |
| Template_Button_4 | Taste „Alarms“ | 1160, 15 / 200 × 50 | Click → ActivateScreen **Alarms** |

In der Hardcopy der Bilder ist die Kopfzeile nur bis ca. x = 1330 zu sehen (Taste „Alarms“ abgeschnitten); das liegt an der Hardcopy-Darstellung *(Interpretation)*.

---

## 2. Weitere Bildverwaltung

| Element | Inhalt |
|---|---|
| Global screen | leer (keine Objekte) |
| Permanent area | Höhe 0, leer |
| Slide-in screen top / bottom | 1920 × 360, **deaktiviert** |
| Slide-in screen left / right | 639 × 1080, **deaktiviert** |
| Pop-up screens | 10 Stück, siehe `HMI_Popups.md` |

---

## 3. Quelle

- HMI_Doku.pdf, Seite 52 – 56, 143 – 152
