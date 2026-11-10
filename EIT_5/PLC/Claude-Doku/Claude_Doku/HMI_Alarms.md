# HMI_Alarms – Meldungen der HMI

> **Grundlage:** `Program-Modules(Print)_2026_09_26/05_HMI_Print_all.pdf` (Stand 26.09.2026).
> Offene Punkte zusätzlich in `Unklar.md`.

---

## 1. Übersicht

| Meldungsart | Anzahl | Bemerkung |
|---|---|---|
| Bitmeldungen (Discrete alarms) | **37** | Trigger = 3 Alarmwörter aus DB16 "HmiAlarms" (gebildet von FC7) |
| Analogmeldungen | 0 | leer |
| Controller alarms | 0 | leer |
| System events | – | nur Standard (Abschnitt leer) |
| Alarm groups | 16 Standard-Gruppen (Alarm_group_1 … 16) | keiner Meldung zugeordnet |
| Alarm logs | – | keine (Historical data leer) |

---

## 2. Bitmeldungen

Bei **allen** Bitmeldungen: Alarm group = <No alarm group>, Info Text leer, Acknowledgment tag / PLC acknowledgment = <No tag>, Reporting = Disabled.

| ID | Meldetext | Klasse | Trigger | Bit | Trigger-Adresse | Ursache in der SPS (FC7) |
|---|---|---|---|---|---|---|
| 1 | AA101 travel time exceeded | Errors | HmiAlarms_Word1 | 0 | %DB16.DBX1.0 | Devices.AA101.FaultTimeout |
| 2 | AA102 travel time exceeded | Errors | HmiAlarms_Word1 | 1 | %DB16.DBX1.1 | Devices.AA102.FaultTimeout |
| 3 | AA104 travel time exceeded | Errors | HmiAlarms_Word1 | 2 | %DB16.DBX1.2 | Devices.AA104.FaultTimeout |
| 4 | AA106 travel time exceeded | Errors | HmiAlarms_Word1 | 3 | %DB16.DBX1.3 | Devices.AA106.FaultTimeout |
| 5 | AA107 travel time exceeded | Errors | HmiAlarms_Word1 | 4 | %DB16.DBX1.4 | Devices.AA107.FaultTimeout |
| 6 | AA201 valve fault (feedback / deviation) | Errors | HmiAlarms_Word1 | 5 | %DB16.DBX1.5 | Devices.AA201.Fault |
| 7 | AA202 valve fault (feedback / deviation) | Errors | HmiAlarms_Word1 | 6 | %DB16.DBX1.6 | Devices.AA202.Fault |
| 8 | AA203 valve fault (feedback / deviation) | Errors | HmiAlarms_Word1 | 7 | %DB16.DBX1.7 | Devices.AA203.Fault |
| 9 | AP201 drive fault | Errors | HmiAlarms_Word1 | 8 | %DB16.DBX0.0 | Devices.AP201.Fault |
| 10 | AP202 drive fault | Errors | HmiAlarms_Word1 | 9 | %DB16.DBX0.1 | Devices.AP202.Fault |
| 11 | AP201 start blocked by interlock | Warnings | HmiAlarms_Word1 | 10 | %DB16.DBX0.2 | Devices.AP201.InterlockMissing |
| 12 | AP202 start blocked by interlock | Warnings | HmiAlarms_Word1 | 11 | %DB16.DBX0.3 | Devices.AP202.InterlockMissing |
| 13 | Sequence aborted with fault | Errors | HmiAlarms_Word1 | 12 | %DB16.DBX0.4 | Sequence_DB.Fault |
| 14 | CF203 flow transmitter wire break | Errors | HmiAlarms_Word2 | 0 | %DB16.DBX3.0 | CF203.Fault |
| 15 | CL201 level transmitter wire break | Errors | HmiAlarms_Word2 | 1 | %DB16.DBX3.1 | CL201.Fault |
| 16 | CP201 pressure transmitter wire break | Errors | HmiAlarms_Word2 | 2 | %DB16.DBX3.2 | CP201.Fault |
| 17 | CT201 temperature transmitter wire break | Errors | HmiAlarms_Word2 | 3 | %DB16.DBX3.3 | CT201.Fault |
| 18 | CT202 temperature transmitter wire break | Errors | HmiAlarms_Word2 | 4 | %DB16.DBX3.4 | CT202.Fault |
| 19 | CT203 temperature transmitter wire break | Errors | HmiAlarms_Word2 | 5 | %DB16.DBX3.5 | CT203.Fault |
| 20 | CT204 temperature transmitter wire break | Errors | HmiAlarms_Word2 | 6 | %DB16.DBX3.6 | CT204.Fault |
| 21 | Tank BB001 level very low - dry running risk | Errors | HmiAlarms_Word2 | 7 | %DB16.DBX3.7 | CL201.AlarmLL |
| 22 | Tank BB001 level very high | Warnings | HmiAlarms_Word2 | 8 | %DB16.DBX2.0 | CL201.AlarmHH |
| 23 | CP201 pressure very high | Errors | HmiAlarms_Word2 | 9 | %DB16.DBX2.1 | CP201.AlarmHH |
| 24 | CF203 flow very low | Warnings | HmiAlarms_Word2 | 10 | %DB16.DBX2.2 | CF203.AlarmLL |
| 25 | CT201 temperature very high | Warnings | HmiAlarms_Word2 | 11 | %DB16.DBX2.3 | CT201.AlarmHH |
| 26 | CT202 temperature very high | Warnings | HmiAlarms_Word2 | 12 | %DB16.DBX2.4 | CT202.AlarmHH |
| 27 | CT203 temperature very high | Warnings | HmiAlarms_Word2 | 13 | %DB16.DBX2.5 | CT203.AlarmHH |
| 28 | CT204 temperature very high | Warnings | HmiAlarms_Word2 | 14 | %DB16.DBX2.6 | CT204.AlarmHH |
| 29 | CL101 high level reached / switch fault | Warnings | HmiAlarms_Word2 | 15 | %DB16.DBX2.7 | NOT CL101_High (seit 26.09.2026) |
| 30 | CF204 measurement status bad | Errors | HmiAlarms_Word3 | 0 | %DB16.DBX5.0 | CF204.Fault |
| 31 | CP202 measurement status bad | Errors | HmiAlarms_Word3 | 1 | %DB16.DBX5.1 | CP202.Fault |
| 32 | CP203 measurement status bad | Errors | HmiAlarms_Word3 | 2 | %DB16.DBX5.2 | CP203.Fault |
| 33 | CF204 flow very high | Warnings | HmiAlarms_Word3 | 3 | %DB16.DBX5.3 | CF204.AlarmHH |
| 34 | CF204 flow very low | Warnings | HmiAlarms_Word3 | 4 | %DB16.DBX5.4 | CF204.AlarmLL |
| 35 | CP202 pressure very high | Warnings | HmiAlarms_Word3 | 5 | %DB16.DBX5.5 | CP202.AlarmHH |
| 36 | CP203 pressure very high | Warnings | HmiAlarms_Word3 | 6 | %DB16.DBX5.6 | CP203.AlarmHH |
| 37 | PROFIBUS station failure (see diagnostic buffer) | Errors | HmiAlarms_Word3 | 7 | %DB16.DBX5.7 | DpFailCount > 0 (OB86 → FC8, neu 26.09.2026) |

**Prüfung gegen FC7:** Die Bitnummern stimmen mit der Belegung in `FC7_BuildAlarms.md` 4.1 – 4.3 **vollständig überein**. Die Trigger-Adressen berücksichtigen die S7-Byte-Reihenfolge korrekt (Wort-Bit 0 … 7 = DBX1.0 … 1.7, Wort-Bit 8 … 15 = DBX0.0 … 0.7). Damit ist `Unklar.md` U-75 (fehlende „project notes“) für die Bitbelegung erledigt – die HMI-Alarmtabelle ist die Referenz.

**Klassen:** Errors = **24** Meldungen (Ventil-/Antriebsfehler, Sequenzfehler, Drahtbruch, PA-Status bad, CL201 LL Trockenlauf, CP201 HH, PROFIBUS-Stationsausfall), Warnings = **13** (Verriegelung AP201/AP202, CL201 HH, CF203 LL, CT201 … CT204 HH, CL101, CF204 HH/LL, CP202/CP203 HH).

---

## 3. Meldeklassen

| Klasse | Anzeige | ID | Quittierung | Farbe „Kommend“ |
|---|---|---|---|---|
| Errors | ! | 1 | **mit Quittierung** (single-mode) | Hintergrund rot |
| Warnings | – (leer) | 2 | ohne Quittierung | – |
| System | $ | 3 | ohne Quittierung | – |
| Diagnosis events | S7 | 4 | ohne Quittierung | – |
| Acknowledgement | A | 33 | mit Quittierung | rot |
| No Acknowledgement | NA | 34 | ohne Quittierung | – |

Statustexte: I = Kommend, O = Gehend, A = Quittiert. Kein Meldearchiv (Alarm log = <No log>) → **Meldungen gehen beim Neustart der Runtime verloren**.

---

## 4. Runtime-Einstellungen Meldungen (Auszug)

| Parameter | Wert |
|---|---|
| Buffer overflow | 10 % |
| Reporting | Enabled |
| Acknowledgment group text | QGR |
| S7-Diagnosemeldungen | Disabled |
| Verbindung für Controller alarms | HMI_Connection_1, Display classes 0-16 |
| System event duration | 2 s |

---

## 5. Meldeanzeige (Bild Alarms)

Siehe `HMI_Screen4_Alarms.md`.

---

## 6. Bemerkungen / offene Punkte

- U-74 erledigt (26.09.2026): Meldung 29 kommt jetzt bei CL101_High = FALSE (Schalter meldet Hochstand oder Fehler), passend zur grünen/roten Anzeige im Bild Overview.
- **U-102:** Kein Meldearchiv – keine Meldehistorie nach Runtime-Neustart.
- Warnungen werden nicht quittiert, Fehler müssen quittiert werden.
- Wort-Bits 13 … 15 in Word1 und 7 … 15 in Word3 sind frei.

---

## 7. Quelle

- HMI_Doku.pdf, Seite 4, 6 – 7, 202 – 215
