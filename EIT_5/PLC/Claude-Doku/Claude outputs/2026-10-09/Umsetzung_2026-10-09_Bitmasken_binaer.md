# Umsetzung 09.10.2026 – Bitmasken binär schreiben

> Ziel: Überall, wo mit Bitmasken gearbeitet wird, steht die Konstante **binär** (`WORD#2#…` / `BYTE#2#…`) statt hex. Werte und Funktion bleiben **identisch** (maschinell gegengeprüft), Zeilennummern bleiben gleich.

## Was geändert wird – und was nicht

| Baustein | geändert | bleibt hex | warum |
|---|---|---|---|
| FC3 | Status-Maske `1100_0000`, Vergleich GOOD `1000_0000`, BAD `0000_0000` | – | |
| FC7 | 3 × Wort löschen, 37 × OR-Maske | – | |
| FB2 | Status-Maske, Vergleich GOOD, SP_Status GOOD | – | |
| FB3 | Reset-Bit 7, Statusbits 0/2/3, Vergleich auf 0 | `16#047F`, `16#047E` | ganze Steuerwörter, keine Masken – hex wie in der ABB-Doku |
| FC8 | – | `16#39`, `16#38` | Ereignisklassen (Codes), keine Masken |

## Anleitung (am Anlagen-Rechner, aktuelles Projekt)

Für **jeden** der vier Bausteine:

1. Baustein in TIA öffnen (Program blocks → Doppelklick).
2. In den Code-Bereich klicken → **Strg+A** → **Entf**.
3. Code unten kopieren → **Strg+V**.
4. Interface **nicht** ändern – es bleibt wie es ist.

Danach:

5. Rechtsklick **PLC_1 → Compile → Software (only changes)** – muss ohne Fehler durchlaufen.
6. **Go online → Download** (nur geänderte Bausteine, kein STOP nötig) → **Go offline**.
7. Test: HMI-Werte und Meldungen wie vorher (z. B. Meldungen 11/12/24/34 im Stillstand, CF204/CP202/CP203 ohne „status bad“).

**Falls TIA `WORD#2#…` / `BYTE#2#…` nicht annimmt:** im Baustein **Strg+H** (Suchen/Ersetzen): `WORD#` durch nichts ersetzen, ebenso `BYTE#` → übrig bleibt `2#0000_…`, das nimmt TIA immer an (Typ ergibt sich aus der Variablen).

---

## FC3 „ProcessAI_PA“

Geändert: Zeile 11, 12, 14

```scl
// Same job for a PROFIBUS PA measurement. The device already delivers
// the value as an IEEE-754 float in engineering units, so there is
// nothing to scale - only the status byte has to be evaluated.
// Needs the temp variables quality (Byte) and hyst (Real).

#M.Value := #Value;
#M.Status := #Status;

// PA profile: quality in the two most significant bits
// 2#00 = BAD 2#01 = UNCERTAIN 2#10 = GOOD
#quality := #Status AND BYTE#2#1100_0000;
#M.Good := #quality = BYTE#2#1000_0000;
// only BAD is a fault - UNCERTAIN values are still used
#M.Fault := #quality = BYTE#2#0000_0000;

// hysteresis 1 % of the span between the LL and HH limit
#hyst := ABS(#M.LimitHH - #M.LimitLL) * 0.01;

#M.AlarmHH := NOT #M.Fault AND ((#M.Value >= #M.LimitHH)
OR (#M.AlarmHH AND #M.Value > #M.LimitHH - #hyst));
#M.AlarmH := NOT #M.Fault AND ((#M.Value >= #M.LimitH)
OR (#M.AlarmH AND #M.Value > #M.LimitH - #hyst));
#M.AlarmL := NOT #M.Fault AND ((#M.Value <= #M.LimitL)
OR (#M.AlarmL AND #M.Value < #M.LimitL + #hyst));
#M.AlarmLL := NOT #M.Fault AND ((#M.Value <= #M.LimitLL)
OR (#M.AlarmLL AND #M.Value < #M.LimitLL + #hyst));
```

---

## FC7 „BuildAlarms“

Geändert: Zeile 9, 52, 104 (Wort löschen) und alle 37 OR-Masken

```scl
// ---------------------------------------------------------------
// Packs the individual fault bits into three words, because WinCC
// discrete alarms need a word plus a bit number as their trigger.
// Bit assignment is documented in the project notes - do not
// renumber without updating the alarm table in the HMI.
// ---------------------------------------------------------------

// ---- word 1: device faults -------------------------------------
"HmiAlarms".Word1 := WORD#2#0000_0000_0000_0000;

IF "Devices".AA101.FaultTimeout THEN
  "HmiAlarms".Word1 := "HmiAlarms".Word1 OR WORD#2#0000_0000_0000_0001;
END_IF;
IF "Devices".AA102.FaultTimeout THEN
  "HmiAlarms".Word1 := "HmiAlarms".Word1 OR WORD#2#0000_0000_0000_0010;
END_IF;
IF "Devices".AA104.FaultTimeout THEN
  "HmiAlarms".Word1 := "HmiAlarms".Word1 OR WORD#2#0000_0000_0000_0100;
END_IF;
IF "Devices".AA106.FaultTimeout THEN
  "HmiAlarms".Word1 := "HmiAlarms".Word1 OR WORD#2#0000_0000_0000_1000;
END_IF;
IF "Devices".AA107.FaultTimeout THEN
  "HmiAlarms".Word1 := "HmiAlarms".Word1 OR WORD#2#0000_0000_0001_0000;
END_IF;
IF "Devices".AA201.Fault THEN
  "HmiAlarms".Word1 := "HmiAlarms".Word1 OR WORD#2#0000_0000_0010_0000;
END_IF;
IF "Devices".AA202.Fault THEN
  "HmiAlarms".Word1 := "HmiAlarms".Word1 OR WORD#2#0000_0000_0100_0000;
END_IF;
IF "Devices".AA203.Fault THEN
  "HmiAlarms".Word1 := "HmiAlarms".Word1 OR WORD#2#0000_0000_1000_0000;
END_IF;
IF "Devices".AP201.Fault THEN
  "HmiAlarms".Word1 := "HmiAlarms".Word1 OR WORD#2#0000_0001_0000_0000;
END_IF;
IF "Devices".AP202.Fault THEN
  "HmiAlarms".Word1 := "HmiAlarms".Word1 OR WORD#2#0000_0010_0000_0000;
END_IF;
IF "Devices".AP201.InterlockMissing THEN
  "HmiAlarms".Word1 := "HmiAlarms".Word1 OR WORD#2#0000_0100_0000_0000;
END_IF;
IF "Devices".AP202.InterlockMissing THEN
  "HmiAlarms".Word1 := "HmiAlarms".Word1 OR WORD#2#0000_1000_0000_0000;
END_IF;
IF "Sequence_DB".Fault THEN
  "HmiAlarms".Word1 := "HmiAlarms".Word1 OR WORD#2#0001_0000_0000_0000;
END_IF;

// ---- word 2: hardwired measurements -----------------------------
"HmiAlarms".Word2 := WORD#2#0000_0000_0000_0000;

IF "Measurements".CF203.Fault THEN
  "HmiAlarms".Word2 := "HmiAlarms".Word2 OR WORD#2#0000_0000_0000_0001;
END_IF;
IF "Measurements".CL201.Fault THEN
  "HmiAlarms".Word2 := "HmiAlarms".Word2 OR WORD#2#0000_0000_0000_0010;
END_IF;
IF "Measurements".CP201.Fault THEN
  "HmiAlarms".Word2 := "HmiAlarms".Word2 OR WORD#2#0000_0000_0000_0100;
END_IF;
IF "Measurements".CT201.Fault THEN
  "HmiAlarms".Word2 := "HmiAlarms".Word2 OR WORD#2#0000_0000_0000_1000;
END_IF;
IF "Measurements".CT202.Fault THEN
  "HmiAlarms".Word2 := "HmiAlarms".Word2 OR WORD#2#0000_0000_0001_0000;
END_IF;
IF "Measurements".CT203.Fault THEN
  "HmiAlarms".Word2 := "HmiAlarms".Word2 OR WORD#2#0000_0000_0010_0000;
END_IF;
IF "Measurements".CT204.Fault THEN
  "HmiAlarms".Word2 := "HmiAlarms".Word2 OR WORD#2#0000_0000_0100_0000;
END_IF;
IF "Measurements".CL201.AlarmLL THEN
  "HmiAlarms".Word2 := "HmiAlarms".Word2 OR WORD#2#0000_0000_1000_0000;
END_IF;
IF "Measurements".CL201.AlarmHH THEN
  "HmiAlarms".Word2 := "HmiAlarms".Word2 OR WORD#2#0000_0001_0000_0000;
END_IF;
IF "Measurements".CP201.AlarmHH THEN
  "HmiAlarms".Word2 := "HmiAlarms".Word2 OR WORD#2#0000_0010_0000_0000;
END_IF;
IF "Measurements".CF203.AlarmLL THEN
  "HmiAlarms".Word2 := "HmiAlarms".Word2 OR WORD#2#0000_0100_0000_0000;
END_IF;
IF "Measurements".CT201.AlarmHH THEN
  "HmiAlarms".Word2 := "HmiAlarms".Word2 OR WORD#2#0000_1000_0000_0000;
END_IF;
IF "Measurements".CT202.AlarmHH THEN
  "HmiAlarms".Word2 := "HmiAlarms".Word2 OR WORD#2#0001_0000_0000_0000;
END_IF;
IF "Measurements".CT203.AlarmHH THEN
  "HmiAlarms".Word2 := "HmiAlarms".Word2 OR WORD#2#0010_0000_0000_0000;
END_IF;
IF "Measurements".CT204.AlarmHH THEN
  "HmiAlarms".Word2 := "HmiAlarms".Word2 OR WORD#2#0100_0000_0000_0000;
END_IF;
IF NOT "Measurements".CL101_High THEN
  "HmiAlarms".Word2 := "HmiAlarms".Word2 OR WORD#2#1000_0000_0000_0000;
END_IF;

// ---- word 3: PROFIBUS PA devices --------------------------------
"HmiAlarms".Word3 := WORD#2#0000_0000_0000_0000;

IF "Measurements".CF204.Fault THEN
  "HmiAlarms".Word3 := "HmiAlarms".Word3 OR WORD#2#0000_0000_0000_0001;
END_IF;
IF "Measurements".CP202.Fault THEN
  "HmiAlarms".Word3 := "HmiAlarms".Word3 OR WORD#2#0000_0000_0000_0010;
END_IF;
IF "Measurements".CP203.Fault THEN
  "HmiAlarms".Word3 := "HmiAlarms".Word3 OR WORD#2#0000_0000_0000_0100;
END_IF;
IF "Measurements".CF204.AlarmHH THEN
  "HmiAlarms".Word3 := "HmiAlarms".Word3 OR WORD#2#0000_0000_0000_1000;
END_IF;
IF "Measurements".CF204.AlarmLL THEN
  "HmiAlarms".Word3 := "HmiAlarms".Word3 OR WORD#2#0000_0000_0001_0000;
END_IF;
IF "Measurements".CP202.AlarmHH THEN
  "HmiAlarms".Word3 := "HmiAlarms".Word3 OR WORD#2#0000_0000_0010_0000;
END_IF;
IF "Measurements".CP203.AlarmHH THEN
  "HmiAlarms".Word3 := "HmiAlarms".Word3 OR WORD#2#0000_0000_0100_0000;
END_IF;

IF "HmiAlarms".DpFailCount > 0 THEN
  "HmiAlarms".Word3 := "HmiAlarms".Word3 OR WORD#2#0000_0000_1000_0000;
END_IF;
```

---

## FB2 „ValveCtrl“

Geändert: Zeile 3 (Kommentar), 23, 53

```scl
// ----------------------------------------------------------------
// Control valve ND9000P on PROFIBUS PA.
// The setpoint status byte must be 2#1000_0000 (16#80), otherwise the positioner
// ignores the setpoint completely - see the ND9000P manual.
// Fault = readback status not GOOD, or the position deviates more
// than DevLimit from the setpoint for longer than DevDelay.
// Needs static: DevLimit (Real, 5.0), DevDelay (Time, T#30S),
// DevStart (Time), DevTiming (Bool), DevFault (Bool)
// and temp: now (Time), rbBad (Bool).
// ----------------------------------------------------------------

#now := TIME_TCK();

// ---- mirror the device feedback into the DB -------------------
#V.Readback := #Readback;
#V.RB_Status := #RB_Status;
#V.PosD := #PosD;
#V.PosD_Status := #PosD_Status;
#V.SeqSP := #SeqSP;
#V.Interlock := #Interlock;

// quality of the readback, PA profile: 2#10xxxxxx = GOOD
#rbBad := (#RB_Status AND BYTE#2#1100_0000) <> BYTE#2#1000_0000;

// ---- mode selection ------------------------------------------
IF #V.HmiAuto OR #SeqAutoReq THEN
  #V.AutoMode := TRUE;
END_IF;
IF #V.HmiMan OR #SeqManReq THEN
  #V.AutoMode := FALSE;
END_IF;

// ---- setpoint ------------------------------------------------
IF #V.AutoMode THEN
  #V.SP := #SeqSP;
ELSE
  #V.SP := #V.HmiSP;
END_IF;

// ---- limit to the valid travel --------------------------------
IF #V.SP < 0.0 THEN
  #V.SP := 0.0;
END_IF;
IF #V.SP > 100.0 THEN
  #V.SP := 100.0;
END_IF;

// ---- interlock drives the valve closed ------------------------
IF NOT #Interlock THEN
  #V.SP := 0.0;
END_IF;

#V.SP_Status := BYTE#2#1000_0000;
#V.Deviation := #V.SP - #V.Readback;

// ---- deviation monitoring -------------------------------------
IF NOT #rbBad AND ABS(#V.Deviation) > #DevLimit THEN
  IF NOT #DevTiming THEN
    #DevTiming := TRUE;
    #DevStart := #now;
  END_IF;
ELSE
  #DevTiming := FALSE;
END_IF;
#DevFault := #DevTiming AND (#now - #DevStart >= #DevDelay);

#V.Fault := #rbBad OR #DevFault;

// ---- inverted signals for the HMI -----------------------------
#V.ManualMode := NOT #V.AutoMode;
#V.InterlockMissing := NOT #Interlock;

// ---- outputs --------------------------------------------------
#SP := #V.SP;
#SP_Status := #V.SP_Status;

// ---- reset the HMI pushbuttons --------------------------------
#V.HmiAuto := FALSE;
#V.HmiMan := FALSE;
```

---

## FB3 „Drive“

Geändert: Zeile 99, 106, 107, 108 (Steuerwörter 16#047F / 16#047E bleiben hex)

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
  #D.CtrlWord := #D.CtrlWord OR WORD#2#0000_0000_1000_0000;
END_IF;

// ---- reference, 100 % = 20000 ---------------------------------
#D.SpeedRef := REAL_TO_INT(#D.SpeedRefPct * 200.0);

// ---- evaluate the status word ---------------------------------
#D.Ready := (#StatusWord AND WORD#2#0000_0000_0000_0001) <> WORD#2#0000_0000_0000_0000;
#D.Running := (#StatusWord AND WORD#2#0000_0000_0000_0100) <> WORD#2#0000_0000_0000_0000;
#D.Fault := (#StatusWord AND WORD#2#0000_0000_0000_1000) <> WORD#2#0000_0000_0000_0000;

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
