# HMI_Textlisten_Benutzer – Textlisten, Benutzerverwaltung und weitere Einstellungen

> **Grundlage:** `Program-Modules(Print)_2026_09_26/05_HMI_Print_all.pdf` (Stand 26.09.2026), geprüft gegen `Program-Modules(Print)_2026_10_09/05_HMI_Print_all.pdf`: Textlisten SequenceSteps / SequenceFaults vollständig (U-123, T-24 bestätigt).
> Offene Punkte zusätzlich in `Unklar.md`.

---

## 1. Textlisten

| Textliste | Bereich | Werte | verwendet in |
|---|---|---|---|
| **AutoMan** | Bit (0, 1) | 0 = „M“, 1 = „A“ | Mode-Felder in Control, Sequence, allen Pop-ups |
| **OnOff** | Wert/Bereich | 0 = „OFF“, 1 = „ON“ | Sequence: Loop mode |
| **SequenceSteps** | Wert/Bereich | siehe unten | Sequence: Schritttext |
| **SequenceFaults** | Wert/Bereich | siehe unten | Sequence: Fehlertext |

### SequenceSteps (= Schritte FB5)

| Wert | Text |
|---|---|
| 0 | Idle |
| 10 | Devices to automatic |
| 20 | Opening route |
| 30 | Starting pump AP201 |
| 40 | Starting pump AP202 |
| 50 | Waiting for flow in tolerance |
| 60 | Holding flow |
| 70 | Stopping pump AP202 |
| 75 | Stopping pump AP201 |
| 80 | Closing route |
| 90 | Finished |

### SequenceFaults (= FaultCode FB5)

| Wert | Text |
|---|---|
| 0 | No fault |
| 10 | Devices did not switch to automatic |
| 20 | Route did not open in time |
| 30 | Pump AP201 did not start |
| 40 | Pump AP202 did not start |
| 50 | Flow did not reach the tolerance band |
| 70 | Pump AP202 did not stop |
| 75 | Pump AP201 did not stop |
| 80 | Route did not close in time |
| 120 | Device fault / mode change (route opening) |
| 130 | Device fault / mode change (starting AP201) |
| 140 | Device fault / mode change (starting AP202) |
| 150 | Device fault / mode change (waiting for flow) |
| 160 | Device fault / mode change (holding flow) |
| 250 | Pump stopped while waiting for flow |
| 260 | Pump stopped while holding flow |

Die Werte passen zu den Schritten und FaultCodes in `FB5_Sequence.md` (Stand 26.09.2026, 60 entfällt). Die Texte 130 … 160 wurden am 26.09.2026 nach dem Druck korrigiert (U-123, Angabe Martin – kein neuer Druck).
Grafiklisten: keine.

---

## 2. Benutzerverwaltung

### 2.1 Benutzer

| Benutzer | Nummer | Gruppe | Automatische Abmeldung |
|---|---|---|---|
| Administrator | 1 | Administrator group | aktiv, 5 min |

### 2.2 Gruppen

| Gruppe | Nummer | Rechte |
|---|---|---|
| Administrator group | 1 | User administration, Monitor, Operate |
| Users | 2 | Operate |

### 2.3 Rechte

| Recht | Nummer |
|---|---|
| User administration | 1 |
| Monitor | 2 |
| Operate | 3 |

Bei allen gedruckten Bedienobjekten ist **keine Berechtigung** eingetragen (*Authorization* leer, *Allow operator control* = Enabled) → **alles ist ohne Anmeldung bedienbar** (U-110).

Runtime-Einstellungen Benutzerverwaltung: max. 3 Fehlversuche, Mindestpasswortlänge 3, keine Passwortalterung, SIMATIC Logon aus.

---

## 3. Weitere Abschnitte

| Abschnitt | Inhalt |
|---|---|
| Recipes | leer |
| Historical data – Datalogs / AlarmLogs | leer (keine Archive) |
| Scripts – VB scripts | keine |
| Scheduled tasks | keine |
| Reports | keine |
| Analog alarms / Controller alarms | keine |
| Cycles | Standardzyklen: 100 ms, 500 ms, 1 s, 2 s, 5 s, 10 s, 1 min, 5 min, 10 min, 1 h |

---

## 4. Quelle

- HMI_Doku.pdf, Seite 216 – 228
