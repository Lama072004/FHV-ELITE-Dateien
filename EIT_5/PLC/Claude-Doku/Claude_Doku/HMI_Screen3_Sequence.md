# HMI_Screen3_Sequence – Bedienung der Schrittkette

> **Grundlage:** `Program-Modules(Print)_2026_09_26/05_HMI_Print_all.pdf` (Stand 26.09.2026), geprüft gegen `Program-Modules(Print)_2026_10_09/05_HMI_Print_all.pdf` (Hinweistext Handventile neu, sonst unverändert); Runtime-Screenshot `_HMI_Screenshots/Screen_Sequence.png`.
> Offene Punkte zusätzlich in `Unklar.md`.

![Sequence](HMI_Bilder/Screen3_Sequence.png)

---

## 1. Kopf

| Punkt | Wert |
|---|---|
| Name | Sequence |
| Bildnummer | 3 |
| Vorlage | Template_Main |
| Hintergrundfarbe | 182, 182, 182 |

---

## 2. Zweck

Bedienung und Beobachtung von **FB5 Sequence / DB14 "Sequence_DB"** (siehe `FB5_Sequence.md`).

---

## 3. Objekte

### 3.1 „Sequence control“

| Beschriftung | Objekt | Typ / Format | Variable | PLC |
|---|---|---|---|---|
| Step: | io_Step | E/A-Feld 999, Ausgabe | Sequence_DB_Step | DB14.DBW2 |
| (Schritttext) | symIO_StepText | Symb. E/A-Feld, Textliste **SequenceSteps** | Sequence_DB_Step | DB14.DBW2 |
| Error code: | io_Err | E/A-Feld 999, Ausgabe | Sequence_DB_FaultCode | DB14.DBW16 |
| (Fehlertext) | symIO_ErrText | Symb. E/A-Feld, Textliste **SequenceFaults** | Sequence_DB_FaultCode | DB14.DBW16 |
| SEQUENCE RUNNING | tf_Running | sichtbar bei DispRunning = 1 (aktiv, kein Fehler) | Sequence_DB_DispRunning | DB14.DBX56.1 |
| SEQUENCE STOPPED | tf_Stopped | sichtbar bei DispStopped = 1 (nicht aktiv, kein Fehler) | Sequence_DB_DispStopped | DB14.DBX56.2 |
| ERROR (rot) | tf_Error | sichtbar bei Fault = 1 | Sequence_DB_Fault | DB14.DBX14.2 |
| START | btn_Start | Taste, Ereignis **Click** → SetBit | Sequence_DB_HmiStart | DB14.DBX0.0 |
| STOP | btn_Stop | Taste, Ereignis **Click** → SetBit | Sequence_DB_HmiStop | DB14.DBX0.1 |
| ACKNOWLEDGE | btn_Ack | Taste, Ereignis **Click** → SetBit | Sequence_DB_HmiReset | DB14.DBX0.2 |

tf_Running, tf_Stopped und tf_Error liegen an derselben Position (40, 290). Seit 26.09.2026 ist immer genau einer sichtbar (DispRunning / DispStopped aus FB5, ERROR bei Fault).

### 3.2 „Sequence settings“

| Beschriftung | Objekt | Format | Modus | Variable | PLC |
|---|---|---|---|---|---|
| Flow setpoint [%]: | io_FlowSP | 999.9 | Ein/Ausgabe | Sequence_DB_FlowSP | DB14.DBD18 |
| Hold time [ms]: | io_Hold | 9999999 | Ein/Ausgabe | Sequence_DB_HoldTime (Time) | DB14.DBD22 |
| Loop mode: | symIO_Loop | Textliste OnOff | Ein/Ausgabe | Sequence_DB_LoopMode | DB14.DBX0.3 |
| Time in step [ms]: | io_StepTime | 9999999 | Ausgabe | Sequence_DB_StepTime (Time) | DB14.DBD10 |

### 3.3 „Devices in automatic“

Für AA101, AA102, AA104, AA106, AA107, AA201, AA202, AA203, AP201, AP202 je ein Textfeld und ein symbolisches Ausgabefeld (Textliste **AutoMan**: 0 = „M“, 1 = „A“) auf `Devices_<Gerät>_AutoMode`.

---

## 4. Funktion

- START / STOP / ACKNOWLEDGE setzen die Taster-Bits in DB14; FB5 setzt sie am Ende jedes Aufrufs zurück.
- Die Schritt- und Fehlertexte kommen aus den Textlisten (siehe `HMI_Textlisten_Benutzer.md`) und passen 1:1 zu den Schritten / FaultCodes in FB5.
- Die Übersicht „Devices in automatic“ zeigt, ob Schritt 10 (alle Geräte in Automatik) erfüllt werden kann.
- Nicht im Bild: TimeoutValves, TimeoutPumps, TimeoutSettle, SpeedAP201, Route-Einstellungen (nur über DB14 änderbar).

---

## 5. Bemerkungen / offene Punkte

- U-105 (Tasten auf Click) und U-109 (Statustexte) erledigt 26.09.2026.
- **U-118 / T-30:** Hinweistext Handventile – **im HMI-Druck 09.10.2026 bestätigt**:
  - Text field_1 (X 43 / Y 650, 405 × 28, Tahoma 20 px fett, schwarz): „Before START – manual valves (on site)“
  - Text field_2 (X 43 / Y 690, 542 × 25, Tahoma 17 px fett, **grün** 0/128/0): „OPEN: AA003, AA004, AA007, AA010, AA013, AA014, AA023“
  - Text field_3 (X 43 / Y 715, 741 × 25, Tahoma 17 px fett, **rot** 255/0/0): „CLOSE: AA001, AA008, AA009, AA011, AA012, AA017, AA018, AA019, AA024, AA025“
- Error code: Textliste SequenceFaults enthält neue Codes 120 … 160, 250, 260 (Texte 130 … 160 am 26.09.2026 vervollständigt, U-123 – im HMI-Druck 09.10.2026 bestätigt).

---

## 6. Quelle

- `Program-Modules(Print)_2026_09_26/05_HMI_Print_all.pdf` (Stand 26.09.2026), Bild Sequence
- `_HMI_Screenshots/Screen_Sequence.png`
