# HMI_Screen2_Control – Durchflussregelung CF204

> **Grundlage:** `Program-Modules(Print)_2026_09_25/HMI_Doku.pdf`, Seite 8 – 24 (inkl. Hardcopy).
> Offene Punkte zusätzlich in `Unklar.md`.

![Control](HMI_Bilder/Screen2_Control.png)

---

## 1. Kopf

| Punkt | Wert |
|---|---|
| Name | Control |
| Bildnummer | 2 |
| Vorlage | Template_Main |
| Hintergrundfarbe | 182, 182, 182 |

---

## 2. Zweck

Bedien- und Beobachtungsbild für den Durchflussregler **FB4 FlowControl / DB13** (CF204 → Drehzahl AP202) inkl. Mittelwert (FB6 / DB15) und Trend.

---

## 3. Objekte

### 3.1 Anzeigen „Flow control CF204“

| Beschriftung | Objekt | Format | Modus | Variable (HMI) | PLC |
|---|---|---|---|---|---|
| Flow (PV): … l/min | io_PV | 999.9 | Ausgabe | Measurements_CF204_Value | DB1.DBD226 |
| Flow (PV): … % | io_PVpct | 999.9 | Ausgabe | FlowControl_CF204_PV_Pct | DB13.DBD38 |
| Setpoint: … % | io_SP | 999.9 | Ausgabe | FlowControl_CF204_SP | DB13.DBD18 |
| Control error: … % | io_Err | 999.9 | Ausgabe | FlowControl_CF204_Error | DB13.DBD42 |
| Controller output: … % | io_Out | 999.9 | Ausgabe | FlowControl_CF204_Out | DB13.DBD10 |
| Average (100 val.): … l/min | io_Avg | 999.9 | Ausgabe | FlowAverage_CF204_Average | DB15.DBD6 |
| AP202 speed: … % | io_Pump | 999.9 | Ausgabe | Devices_AP202_SpeedActPct | DB2.DBD142 |
| CONTROLLER RELEASED | tf_Released | – | sichtbar bei Release = 1 | FlowControl_CF204_Release | DB13.DBX4.0 |
| IN TOLERANCE | tf_InTol | – | sichtbar bei InTolerance = 1 | FlowControl_CF204_InTolerance | DB13.DBX14.0 |

### 3.2 „Controller settings“

| Beschriftung | Objekt | Format | Modus | Variable | PLC |
|---|---|---|---|---|---|
| Mode: | symIO_Mode | Textliste AutoMan (M/A) | Ausgabe | FlowControl_CF204_Auto | DB13.DBX16.0 |
| Setpoint [%]: | io_SPin | 999.9 | **Ein/Ausgabe** | FlowControl_CF204_SP | DB13.DBD18 |
| Gain Kp: | io_Kp | 999.9 | **Ein/Ausgabe** | FlowControl_CF204_Gain | DB13.DBD26 |
| Integral time Ti [ms]: | io_Ti | 99999 | **Ein/Ausgabe** | FlowControl_CF204_Ti (Time) | DB13.DBD30 |
| Tolerance [%]: | io_Tol | 999.9 | **Ein/Ausgabe** | FlowControl_CF204_Tolerance | DB13.DBD34 |
| PV range max [l/min]: | io_Range | 999.9 | **Ein/Ausgabe** | FlowControl_CF204_PV_Range | DB13.DBD22 |
| AUTO | btn_Auto | Taste | Click → **SetBit** FlowControl_CF204_Auto | | DB13.DBX16.0 |
| MANUAL | btn_Manual | Taste | Click → **ResetBit** FlowControl_CF204_Auto | | DB13.DBX16.0 |

> **Seit 26.09.2026 (FB5, U-119):** Die steigende Flanke von AUTO setzt AP202 zusätzlich in Automatik. Außerhalb der Sequenz läuft AP202 in Auto, solange der Regler AUTO ist und AP201 läuft – die Drehzahl kommt dann vom Regler FB4.

### 3.3 Trend „Flow PV and setpoint [%]“ (trend_Flow)

| Parameter | Wert |
|---|---|
| Position / Größe | 620, 190 / 1240 × 620 |
| Zeitachse | Zeit, Bereich 300 s, 100 Punkte |
| Y-Achse links | 0 … 100, Hilfslinie bei 50 |
| Y-Achse rechts | 0 … 100 |
| Symbolleiste | aus |
| Kurve „Flow PV“ | FlowControl_CF204_PV_Pct, Echtzeit zyklisch, 1 s, 300 Werte, blau |
| Kurve „Setpoint“ | FlowControl_CF204_SP, Echtzeit zyklisch, 1 s, 300 Werte, rot |

---

## 4. Funktion

- Der Bediener schaltet den Regler direkt in **Auto** (SetBit) oder **Hand** (ResetBit) und kann Sollwert, Kp, Ti, Toleranz und Messbereichsendwert ändern.
- Laut FB5 werden `Auto` und `SP` **von der Schrittkette überschrieben**, solange sie aktiv ist (FB5: „otherwise the operator keeps control over the loop from the Control screen“). Eingaben hier wirken also nur bei ruhender Kette.
- Ti wird in **ms** eingegeben (Time-Variable, Format 99999 → max. 99 999 ms ≈ 100 s).

---

## 5. Bemerkungen / offene Punkte

- Zwei Beschriftungen „Flow (PV):“ – gleicher Messwert, einmal in l/min, einmal in % (Einheitentext dahinter). Kein Fehler (U-104 erledigt).
- **U-85:** PV_Range ist hier änderbar (Standard 100 l/min).
- Die Änderungen sind in DB13 remanent, werden aber beim **Laden des DB** auf die Startwerte zurückgesetzt *(Hinweis)*.

---

## 6. Quelle

- HMI_Doku.pdf, Seite 8 – 24
