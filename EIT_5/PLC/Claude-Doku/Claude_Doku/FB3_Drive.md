# FB3_Drive – Pumpenantrieb ABB ACS880 mit FPBA-01

> **Grundlage:** TIA-Druck `Program-Modules(Print)_2026_09_26/01_Program Blocks/FBs.pdf` (Stand 26.09.2026).
> **Code-Stand 09.10.2026:** TIA-Druck `Program-Modules(Print)_2026_10_09` – Bitmasken für Steuer- und Zustandswort binär (`WORD#2#…`, T-39), Kommentare ergänzt (Zeile 0099, 0106 – 0108) – keine Funktionsänderung.
> Was im Ausdruck nicht zu sehen ist, ist mit **[fehlt]** markiert. Offene Punkte zusätzlich in `Unklar.md`.

---

## 1. Kopf

| Punkt | Wert |
|---|---|
| Baustein | FB3 |
| Name | Drive |
| Typ | FB |
| Sprache | **SCL** |
| Nummerierung | Automatic |
| Title / Author / Comment / Family | – (leer) |
| Version | 0.1 |
| Instanzen | DB11 "Drive_AP201", DB12 "Drive_AP202" (siehe Abschnitt 9) |
| Aufruf | OB1 Network 13 (AP201), Network 14 (AP202), immer |

---

## 2. Zweck

Ansteuerung eines Frequenzumrichters **ABB ACS880 mit PROFIBUS-Adapter FPBA-01** (PPO-04, ABB-Drives-Profil):

- Betriebsart Automatik / Hand,
- Start/Stopp und Drehzahlsollwert (Sequenz/Regler oder Bediener),
- Verriegelung,
- Steuerwort und Drehzahlsollwert bilden, Statuswort auswerten,
- Störungsquittierung.

Alle Gerätedaten stehen zusätzlich in der InOut-Struktur `D` (typDrive in DB2 "Devices") für die HMI.

---

## 3. Schnittstelle

Bei allen Input/Output-Parametern: *Accessible / Writable from HMI/OPC UA/Web API* = True, *Visible in HMI engineering* = True, *Setpoint* = False. Beim InOut `D` alle = False.

| Bereich | Name | Datentyp | Offset | Default | Kommentar |
|---|---|---|---|---|---|
| Input | StatusWord | Word | 0.0 | 16#0 | PPO-04 PZD1 vom Antrieb |
| Input | SpeedAct | Int | 2.0 | 0 | PPO-04 PZD2 vom Antrieb |
| Input | SeqStart | Bool | 4.0 | false | Startanforderung der Sequenz |
| Input | SeqSpeed | Real | 6.0 | 0.0 | Drehzahlsollwert der Sequenz, 0..100 % |
| Input | SeqAutoReq | Bool | 10.0 | false | – |
| Input | SeqManReq | Bool | 10.1 | false | – |
| Input | Interlock | Bool | 10.2 | false | TRUE = Laufen erlaubt |
| Input | FaultReset | Bool | 10.3 | false | Störungsquittierung |
| Output | CtrlWord | Word | 12.0 | 16#0 | PPO-04 PZD1 zum Antrieb |
| Output | SpeedRef | Int | 14.0 | 0 | PPO-04 PZD2 zum Antrieb |
| InOut | D | "typDrive" | 16.0 | – | Gerätedaten im DB Devices (Aufbau siehe `UDT5_typDrive.md`) |
| Static | ManRun | Bool | 22.0 | false | gespeicherter Handstart (neu 05.10.2026) |
| Static | ResetActive | Bool | 22.1 | false | Quittierbit aktiv (neu 05.10.2026) |
| Static | ResetStart | Time | 24.0 | T#0MS | Startzeit der Quittierung (neu 05.10.2026) |
| Temp | run | Bool | 0.0 | – | Laufanforderung (intern) |
| Temp | now | Time | – | – | Systemzeit (neu 05.10.2026) |
| Constant | – | – | – | – | leer |

Die Parameterkommentare sind **deutsch**, die UDT-Kommentare englisch.

---

## 4. Code (SCL, Zeile 1 – 129, Stand 09.10.2026)

> **Stand 05.10.2026** (Code aus `Claude outputs/2026-10-05/FB3_Drive_neu.scl`, laut Martin eingefügt) – Druck ausstehend (T-34).

```scl
// ----------------------------------------------------------------
// ACS880 with FPBA-01, PPO-04, ABB Drives profile.
//
// Control word: 16#047F = run, 16#047E = stop (OFF1 ramp stop),
// bit 7 = fault reset (held for 1 s so the drive surely sees it).
// Reference: +-20000 corresponds to +-100 % of the speed
// scaling set in the drive parameters.
// Status word: bit 0 RDY_ON, bit 2 RDY_REF (operating),
// bit 3 TRIPPED.
// Manual mode: START / STOP from the HMI are stored in ManRun,
// because the drive needs some bus cycles to report "running".
// A drive fault or a missing interlock cancels the stored start.
// ShowReady / ShowStopped: exclusive status texts for the pop-up
// (RUNNING / READY / STOPPED on the same position).
// Needs static: ManRun (Bool), ResetActive (Bool), ResetStart (Time)
// and temp: now (Time).
//
// Drive node 20 was read out on site: PPO4, profile ABB DRIVES,
// 1.5 Mbit/s. Node 19 still has to be checked.
// ----------------------------------------------------------------

#now := TIME_TCK();

// ---- mirror the device feedback into the DB -------------------
#D.StatusWord := #StatusWord;
#D.SpeedAct := #SpeedAct;
#D.SeqStart := #SeqStart;
#D.SeqSpeed := #SeqSpeed;
#D.Interlock := #Interlock;

// ---- mode selection ------------------------------------------
IF #D.HmiAuto OR #SeqAutoReq THEN
  #D.AutoMode := TRUE;
END_IF;
IF #D.HmiMan OR #SeqManReq THEN
  #D.AutoMode := FALSE;
END_IF;

// ---- stored manual run command --------------------------------
// in automatic mode it follows the sequence command, so a switch
// to manual keeps the pump in its present state (bumpless)
IF #D.AutoMode THEN
  #ManRun := #SeqStart;
ELSE
  IF #D.HmiStart THEN
    #ManRun := TRUE;
  END_IF;
  IF #D.HmiStop THEN
    #ManRun := FALSE;
  END_IF;
END_IF;

// a drive fault or a missing interlock cancels the stored command,
// so the pump never restarts by itself (fault = previous cycle)
IF #D.Fault OR NOT #Interlock THEN
  #ManRun := FALSE;
END_IF;

// ---- run request and speed setpoint ---------------------------
IF #D.AutoMode THEN
  #run := #SeqStart;
  #D.SpeedRefPct := #SeqSpeed;
ELSE
  #run := #ManRun;
  #D.SpeedRefPct := #D.HmiSpeed;
END_IF;

// ---- interlock overrides everything ---------------------------
IF NOT #Interlock THEN
  #run := FALSE;
END_IF;

// ---- limit the setpoint ---------------------------------------
IF #D.SpeedRefPct < 0.0 THEN
  #D.SpeedRefPct := 0.0;
END_IF;
IF #D.SpeedRefPct > 100.0 THEN
  #D.SpeedRefPct := 100.0;
END_IF;

// ---- fault reset: hold bit 7 for 1 s --------------------------
IF #FaultReset AND NOT #ResetActive THEN
  #ResetActive := TRUE;
  #ResetStart := #now;
END_IF;
// (second condition: system time restarted or wrapped around)
IF #ResetActive AND ((#now - #ResetStart >= T#1S) OR (#now < #ResetStart)) THEN
  #ResetActive := FALSE;
END_IF;

// ---- build the control word -----------------------------------
IF #run THEN
  #D.CtrlWord := W#16#047F;
ELSE
  #D.CtrlWord := W#16#047E;
END_IF;

IF #ResetActive THEN
  #D.CtrlWord := #D.CtrlWord OR WORD#2#0000_0000_1000_0000; // set Bit 7 to 1
END_IF;

// ---- reference, 100 % = 20000 ---------------------------------
#D.SpeedRef := REAL_TO_INT(#D.SpeedRefPct * 200.0);

// ---- evaluate the status word ---------------------------------
#D.Ready := (#StatusWord AND WORD#2#0000_0000_0000_0001) <> WORD#2#0000_0000_0000_0000; // Status Bit: Ready is 1
#D.Running := (#StatusWord AND WORD#2#0000_0000_0000_0100) <> WORD#2#0000_0000_0000_0000; // Status Bit: Running is 1
#D.Fault := (#StatusWord AND WORD#2#0000_0000_0000_1000) <> WORD#2#0000_0000_0000_0000; // Status Bit: Fault is 1

// only one status text visible at a time on the HMI
#D.ShowReady := #D.Ready AND NOT #D.Running;
#D.ShowStopped := NOT #D.Ready AND NOT #D.Running;

#D.SpeedActPct := INT_TO_REAL(#SpeedAct) / 200.0;

// ---- inverted signals for the HMI -----------------------------
#D.ManualMode := NOT #D.AutoMode;
#D.InterlockMissing := NOT #Interlock;

// ---- outputs --------------------------------------------------
#CtrlWord := #D.CtrlWord;
#SpeedRef := #D.SpeedRef;

// ---- reset the HMI pushbuttons --------------------------------
#D.HmiAuto := FALSE;
#D.HmiMan := FALSE;
#D.HmiStart := FALSE;
#D.HmiStop := FALSE;
#D.HmiReset := FALSE;
```

---

## 5. Funktionsbeschreibung

### 5.1 Betriebsart

| Bedingung | Wirkung |
|---|---|
| HMI „Auto“ (`D.HmiAuto`) oder `SeqAutoReq` | AutoMode := TRUE |
| HMI „Hand“ (`D.HmiMan`) oder `SeqManReq` | AutoMode := FALSE (hat Vorrang, weil später im Code) |

In OB1 sind `SeqAutoReq` / `SeqManReq` nicht beschaltet → **nur die HMI** schaltet um (beantwortet U-68 für FB3). `AutoMode` ist im DB gespeichert; Startwert false → nach dem Laden **Handbetrieb** *(Startwert siehe DB2)*.

### 5.2 Laufanforderung und Sollwert

| Betriebsart | run | Drehzahlsollwert (SpeedRefPct) |
|---|---|---|
| Automatik | = `SeqStart` (von FB5 Sequence) | = `SeqSpeed` (von FB5 bzw. bei AP202 vom Regler FB4, OB35) |
| Hand | = `ManRun` (gespeichert): HmiStart → TRUE, HmiStop → FALSE | = `D.HmiSpeed` |
| immer | **Interlock = FALSE → run = FALSE** | begrenzt auf 0 … 100 % |

**`ManRun` (seit 05.10.2026, U-82):**
- In Automatik folgt `ManRun` dem `SeqStart` → beim Umschalten auf Hand läuft die Pumpe im bisherigen Zustand weiter (stoßfrei, z. B. Regler MANUAL im Bild Control).
- Antriebsstörung (`D.Fault`, Wert vom letzten Zyklus) **oder** fehlende Freigabe löschen `ManRun` → die Pumpe läuft nach Quittierung bzw. wiederkehrender Freigabe **nicht** von selbst wieder an.
- OB100 Network 4 / 5 löschen `ManRun` bei jedem Anlauf (remanent).
- Vorher (bis 05.10.2026): `run := Running` → Startbefehl nur ein OB1-Zyklus, Handstart praktisch nicht möglich.

### 5.3 Steuerwort (PZD1 out)

| Zustand | CtrlWord |
|---|---|
| run = TRUE | 16#047F (Betrieb) |
| run = FALSE | 16#047E (Stopp, OFF1-Rampe) |
| zusätzlich nach FaultReset | + Bit 7 (16#0080) für **1 s** (`ResetActive` / `ResetStart`, seit 05.10.2026) |

**16#047E = 1150** → das ist genau der **PZD1-Failsafe-Wert** in der Hardware von AP201 / AP202 (`HW_Netzwerk.md` 10.3). Bei Kommunikationsausfall übernimmt der Antrieb also das Stopp-Steuerwort (beantwortet U-36 teilweise).

### 5.4 Drehzahl (PZD2)

- Sollwert: `SpeedRef = REAL_TO_INT(SpeedRefPct × 200)` → 100 % = 20000.
- Istwert: `SpeedActPct = SpeedAct / 200`.

### 5.5 Statuswort (PZD1 in)

| Bit | Maske | Signal | Element |
|---|---|---|---|
| 0 | 16#0001 | RDY_ON | D.Ready |
| 2 | 16#0004 | RDY_REF (operating) | D.Running |
| 3 | 16#0008 | TRIPPED | D.Fault |

### 5.6 HMI

- `ManualMode` = NOT AutoMode, `InterlockMissing` = NOT Interlock (für Faceplate-Sichtbarkeit).
- **Statustexte Pop-up (U-109):** `ShowReady` = Ready UND NICHT Running, `ShowStopped` = NICHT Ready UND NICHT Running → zusammen mit `Running` ist immer genau einer der Texte RUNNING / READY / STOPPED sichtbar (RDY_ON ist beim ACS880 auch im Lauf gesetzt).
- Alle HMI-Taster (HmiAuto, HmiMan, HmiStart, HmiStop, HmiReset) werden am Ende jedes Aufrufs **zurückgesetzt** → Tastfunktion.

### 5.7 Beschaltung in OB1

`SeqStart`, `SeqSpeed`, `Interlock` und `FaultReset` werden in OB1 aus **denselben Elementen der Struktur `D`** versorgt (z. B. `"Devices".AP201.SeqStart`). Die Spiegelung in Zeile 16 – 20 schreibt sie daher auf sich selbst zurück – ohne Wirkung. `FaultReset` = `D.HmiReset` → Quittierung aus der HMI.

---

## 6. Aufrufe

| Richtung | Baustein |
|---|---|
| Ruft auf | – |
| Wird aufgerufen von | OB1 NW13 (DB11 / AP201), OB1 NW14 (DB12 / AP202) |

---

## 7. Beschaltung (aus OB1)

| Parameter | AP201 (DB11) | AP202 (DB12) |
|---|---|---|
| StatusWord | %IW345:P | %IW357:P |
| SpeedAct | %IW347:P | %IW359:P |
| SeqStart | "Devices".AP201.SeqStart | "Devices".AP202.SeqStart |
| SeqSpeed | "Devices".AP201.SeqSpeed | "Devices".AP202.SeqSpeed (← FB4 FlowControl, OB35) |
| Interlock | "Devices".AP201.Interlock (← FC6) | "Devices".AP202.Interlock (← FC6) |
| FaultReset | "Devices".AP201.HmiReset | "Devices".AP202.HmiReset |
| D | "Devices".AP201 | "Devices".AP202 |
| CtrlWord | %QW298:P | %QW310:P |
| SpeedRef | %QW300:P | %QW312:P |

---

## 8. Bemerkungen / offene Punkte

- **U-83:** Code-Kommentar: *„Drive node 20 was read out on site … Node 19 still has to be checked.“* → AP201 (PROFIBUS-Adresse 19) ist noch nicht vor Ort geprüft.
- Kommentare in Schnittstelle und typDrive auf **PPO-04** korrigiert (U-72 erledigt).
- U-82 erledigt 05.10.2026 (gespeicherter Handstart `ManRun`, Quittierung 1 s).
- **U-77:** Interlock kommt aus FC6 und ist im Testbetrieb vermutlich FALSE → run = FALSE.

---

## 9. Instanz-DBs

Quelle: DBs.pdf, Seite 5 – 6.

| DB | Name | Antrieb | Nummerierung | Version |
|---|---|---|---|---|
| DB11 | Drive_AP201 | AP201 | Automatic | 0.1 |
| DB12 | Drive_AP202 | AP202 | Automatic | 0.1 |

- Inhalt = Schnittstelle von FB3 (Input, Output, InOut `D`) + Statics `ManRun` (DBX22.0), `ResetActive` (DBX22.1), `ResetStart` (DBD24) seit 05.10.2026; Startwerte = Default-Werte.
- Alle Elemente **Retain = True**.

---

## Quelle

- FBs.pdf S. 1 – 3; DBs.pdf S. 5 – 6

---

## HMI

Bedienung über Pop-ups `pop_AP201`, `pop_AP202` (siehe `HMI_Popups.md` 3). Handdrehzahl `HmiSpeed` ist seit 26.09.2026 eingebbar (U-107 erledigt).
