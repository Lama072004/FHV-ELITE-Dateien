# HMI_Screen1_Overview – Anlagenbild (Startbild)

> **Grundlage:** `Program-Modules(Print)_2026_09_26/05_HMI_Print_all.pdf` und **`09_HMI_Screens_Overview ungrouped.pdf`** (Gruppen aufgelöst, alle Objekte), Stand 26.09.2026; HMI-Druck 09.10.2026 ohne Symboldetails des Overview; Runtime-Screenshot `_HMI_Screenshots/Screen_Overview.png` (Runtime ohne PLC-Verbindung → Werte „####“, Symbole ohne Status).
> Das Bild wurde am 26.09.2026 neu angeordnet (Stellventil AA201 senkrecht, Handventile ergänzt) und danach AA107 als Ablassventil in einen eigenen Abgang verschoben (Screenshot `Screen_Overview.png` 26.09.2026 17:18, **kein neuer Druck** – Koordinaten von AA107 und der neuen Linien ca. aus dem Screenshot). Offene Punkte zusätzlich in `Unklar.md`.

![Overview](HMI_Bilder/Screen1_Overview.png)

---

## 1. Kopf

| Punkt | Wert |
|---|---|
| Name | Overview |
| Bildnummer | 1 |
| Vorlage | Template_Main (Kopfzeile mit Navigation, siehe `HMI_Template_Main.md`) |
| Startbild | **ja** (Runtime settings → Start screen = Overview) |
| Auflösung | 1920 × 1080 |
| Objekte | 124: 16 Linien, 4 Polygone (Strömungspfeile), 1 Rechteck, 1 Balken, 1 Kreis, 58 Textfelder, 15 E/A-Felder, 10 symbolische E/A-Felder, **17 Bibliothekssymbole** (10 Geräte + 7 Handventile), 1 Funktionstaste (Softkey_F3, global) |

---

## 2. Aufbau (Rohrleitungen)

| Leitung | Koordinaten | Verlauf |
|---|---|---|
| Tankauslauf | Line_4 (x 1690, y 670 → 760), Line_3 (y 760, x 1530 → 1690), Line_2 (x 1530, y 760 → 350) | Behälter BB001 → **AA004** → hoch zur oberen Leitung |
| Obere Leitung | Line_1 (y 350, x 50 → 1530) | von rechts: Abzweig AA101 (x 1410) → **AA007** → **AP201** → **AA010** → Abzweig AA102 (x 950) → **AA104** → **AA202** → Abzweig AA201 (x 400) → Abzweig Rücklauf (x 230) → **AA106** → „out“ |
| Abzweig AA101 | Line_5 (x 1410, y 350 → 800) | **AA101** (senkrecht) |
| Abzweig AA102 | Line_6 (x 950, y 350 → 800) | **AA102** (senkrecht) |
| Untere Leitung | Line_7 (y 800, x 400 → 1410) | von rechts: AA101/AA102 → **AA013** → **AP202** → **AA014** → x 400 |
| Senkrechte x 400 | Line_8 (y 350 → 800), Line_13 | untere Leitung → **AA016** → Abgriff CT204 (Line_14) → **AA201** → obere Leitung |
| Rücklauf | Line_9 (x 230, y 350 → 1000), Line_10 (y 1000, x 230 → 1740), Line_11 (x 1740, y 1000 → 670) | **AA203** → „return to tank“ → **AA003** → Behälter |
| Ablass (neu) | ca. y 600, x 230 → 75, dann x 75, y 600 → 1000 (offenes Ende) | Abzweig vor AA203 → **AA107** → Abwasser (wie R&I: Leitung 203 teilt sich in AA203 Rücklauf und AA107 Ablass) |
| Messstellen-Abgriffe | Line_12 (x 360: CF204/CT202/CP202), Line_16 (x 677: CT203), Line_15 (x 1398: CF203/CP201), Line_14 (CT204), Line_13 (CP203) | – |
| Strömungspfeile | Polygon_1 (280, 338), Polygon_2 (1085, 338), Polygon_3 (586, 788), Polygon_4 (1250, 988) | – |

Förderweg der Sequenz: Tank → AA004 → AA007 → AP201 → AA010 → AA102 → AA013 → AP202 → AA014 → AA016 → AA201 → AA203 → AA003 → Tank. AA107 (Ablass) bleibt geschlossen (U-122 erledigt).

---

## 3. Gerätesymbole (Motor-/Stellventile, Pumpen)

Alle 10 Geräte haben: **Symbol** (klickbar), **Mode-Feld** „M/A“ (Textliste AutoMan, Ausgabe), **„!“** (rot, nur bei Störung) und **Name**.

| Gerät | Objekt (X, Y, Größe, Drehung) | Farbe über Tag (grau → grün) | Click → Pop-up (X, Y) | „!“ sichtbar bei |
|---|---|---|---|---|
| AA101 | Symbol library_4 (1385, 525, 50 × 50, 90°) | Devices_AA101_Opened 0 / 1 | pop_AA101 (1000, 600) | Devices_AA101_FaultTimeout |
| AA102 | Symbol library_3 (926, 525, 50 × 50, 90°) | Devices_AA102_Opened | pop_AA102 (1000, 600) | Devices_AA102_FaultTimeout |
| AA104 | Symbol library_1 (770, 325, 50 × 50, 0°) | Devices_AA104_Opened | pop_AA104 (1000, 600) | Devices_AA104_FaultTimeout |
| AA106 | Symbol library_2 (120, 325, 50 × 50, 0°) | Devices_AA106_Opened | pop_AA106 (1000, 600) | Devices_AA106_FaultTimeout |
| AA107 | Symbol library_5 (ca. 52, 725, 50 × 50, 90°) – verschoben 26.09.2026 | Devices_AA107_Opened | pop_AA107 (1000, 600) | Devices_AA107_FaultTimeout |
| AA201 | Symbol library_8 (376, 490, 50 × 50, 90°) | Devices_AA201_Readback **0 … 0 / 1 … 100** | pop_AA201 (1000, 600) | Devices_AA201_Fault |
| AA202 | Symbol library_9 (490, 325, 50 × 50, 0°) | Devices_AA202_Readback 0 … 0 / 1 … 100 | pop_AA202 (1000, 600) | Devices_AA202_Fault |
| AA203 | Symbol library_10 (206, 725, 50 × 50, 90°) | Devices_AA203_Readback 0 … 0 / 1 … 100 | pop_AA203 (1000, 600) | Devices_AA203_Fault |
| AP201 | Symbol library_6 (1150, 340, 80 × 80, gespiegelt) | Devices_AP201_Running | pop_AP201 (1000, 600) | Devices_AP201_Fault |
| AP202 | Symbol library_7 (641, 790, 80 × 80, gespiegelt) | Devices_AP202_Running | pop_AP202 (1000, 600) | Devices_AP202_Fault |

- **Farben:** Wert im Bereich 0 → grau (150, 150, 150); 1 bzw. 1 … 100 → grün (0, 200, 0).
- **T-37 (08.10.2026):** Die Farbanimation der 10 Gerätesymbole wirkt jetzt auf die **Vordergrundfarbe** (vorher Pumpen schwarz, Ventile nicht grün). Screenshot 09.10.2026 (`Program-Modules(Print)_2026_10_09/_HMI_Screenshots/Screens`): Pumpen statisch grau ✔ – Grün bei offen/Running zur Laufzeit noch prüfen.
- **Pop-up:** Ereignis *Click* → ShowPopupScreen, Display mode Toggle. **Alle Pop-ups öffnen jetzt bei (1000, 600)** – bei allen Größen innerhalb 1920 × 1080 (größtes: AP20x 420 × 400 → bis 1420 / 1000).
- Die Stellventil-Farbbereiche sind **0 … 0 / 1 … 100** (U-112). Readback zwischen 0 und 1 % oder unter 0 zeigt die statische Farbe grau (= passt, Ventil praktisch zu); über 100 % (z. B. 100,3) ebenfalls grau → Obergrenze 110 empfohlen.

---

## 4. Handventile (neu 26.09.2026, U-118)

Statische Bibliothekssymbole (ohne Animation, ohne Ereignis), 40 × 40, Vordergrund 150/150/150, Beschriftung „AAxxx (manual)“.

| Ventil | Objekt (X, Y, Drehung) | Beschriftung | Lage |
|---|---|---|---|
| AA004 | Symbol library_11 (1605, 735, 0°) | Text field_51 (1579, 775) | Tankauslauf |
| AA007 | Symbol library_12 (1320, 324, 0°) | Text field_53 (1295, 370) | vor AP201 |
| AA010 | Symbol library_13 (1000, 324, 0°) | Text field_54 (975, 370) | nach AP201 |
| AA013 | Symbol library_14 (840, 773, 0°) | Text field_55 (815, 820) | vor AP202 |
| AA014 | Symbol library_15 (460, 773, 0°) | Text field_56 (435, 820) | nach AP202 |
| AA016 | Symbol library_16 (387, 676, 270°) | Text field_57 (431, 667) | vor AA201 |
| AA003 | Symbol library_17 (1728, 719, 270°) | Text field_58 (1776, 710) | Rücklauf in den Tank |

Offene/geschlossene Stellung für die Sequenz: Hinweistext im Bild Sequence (siehe `HMI_Screen3_Sequence.md`).

---

## 5. Messwertanzeigen (alle nur Ausgabe)

| Beschriftung | Objekt (X, Y) | Einheit | Variable |
|---|---|---|---|
| CF204 | I/O field_3 (320, 190) | 1/min | Measurements_CF204_Value |
| CT202 | I/O field_2 (320, 225) | °C | Measurements_CT202_Value |
| CP202 | I/O field_4 (320, 260) | bar | Measurements_CP202_Value |
| CT203 | I/O field_5 (640, 260) | °C | Measurements_CT203_Value |
| CF203 | I/O field_6 (1360, 225) | 1/s | Measurements_CF203_Value |
| CP201 | I/O field_7 (1360, 260) | bar | Measurements_CP201_Value |
| CL201 | I/O field_10 (1660, 170) | % | Measurements_CL201_Value |
| CT201 | I/O field_11 (1660, 205) | °C | Measurements_CT201_Value |
| CT204 | I/O field_9 (614, 629) | °C | Measurements_CT204_Value |
| CP203 | I/O field_8 (363, 900) | bar | Measurements_CP203_Value |
| n AP201 | I/O field_12 (1150, 455) | % | Devices_AP201_SpeedActPct |
| n AP202 | I/O field_13 (661, 900) | % | Devices_AP202_SpeedActPct |
| AA201 | I/O field_14 (371, 550) | % | Devices_AA201_Readback |
| AA202 | I/O field_1 (485, 405) | % | Devices_AA202_Readback |
| AA203 | I/O field_15 (201, 785) | % | Devices_AA203_Readback |

Einheiten wie im Bild geschrieben („1/min“, „1/s“ – gemeint l/min, l/s).

---

## 6. Weitere Objekte

| Objekt | Funktion |
|---|---|
| Rectangle_1 (1580, 250, 220 × 420) | Behälter BB001 |
| Bar_1 (1610, 275, 160 × 360) | Füllstand Measurements_CL201_Value 0 … 100 |
| Circle_1 (1590, 130) | Measurements_CL101_High: 0 → **rot**, 1 → **grün** (1 = Schalter OK, passt zu FC7/Meldung 29 seit 26.09.2026) |
| Textfelder | BB001, CL101 high level, out, return to tank, Gerätenamen, Einheiten, n |

---

## 7. Bedienung

- Navigation über die Vorlage (Overview / Control / Sequence / Alarms).
- Klick auf ein Gerätesymbol öffnet dessen Pop-up (siehe `HMI_Popups.md`); zweiter Klick schließt es.
- Handventile sind nur Anzeige (Stellung vor Ort durch den Bediener).

---

## 8. Bemerkungen / offene Punkte

- **U-112:** Farbbereiche der Stellventil-Symbole 0 … 0 / 1 … 100. WinCC nimmt hier nur ganze Zahlen; Werte außerhalb aller Bereiche zeigen die statische Farbe (grau). Empfehlung: nur die Obergrenze auf 110 setzen.
- **U-118:** Hinweistext zu den Handventilen im Bild Sequence am 26.09.2026 angelegt (siehe `HMI_Screen3_Sequence.md`).

---

## 9. Quelle

- `05_HMI_Print_all.pdf` (26.09.2026), Bild Overview
- `09_HMI_Screens_Overview ungrouped.pdf` (26.09.2026)
- `_HMI_Screenshots/Screen_Overview.png`
