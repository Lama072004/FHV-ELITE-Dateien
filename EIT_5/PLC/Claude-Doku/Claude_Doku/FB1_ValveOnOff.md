# FB1_ValveOnOff – Auf/Zu-Ventil am AS-i-Bus

> **Grundlage:** `Program-Modules(Print)_2026_09_25/01_Program Blocks/FBs.pdf`, Seite 16 – 18; Instanz-DBs aus `DBs.pdf`.
> **Code-Stand 09.10.2026:** TIA-Druck `Program-Modules(Print)_2026_10_09` – nur Formatierung/Kommentare, eine Anweisung auf eine Zeile zusammengezogen (Zeile 0053) – keine Funktionsänderung.
> Was im Ausdruck nicht zu sehen ist, ist mit **[fehlt]** markiert. Offene Punkte zusätzlich in `Unklar.md`.

---

## 1. Kopf

| Punkt | Wert |
|---|---|
| Baustein | FB1 |
| Name | ValveOnOff |
| Typ | FB |
| Sprache | **SCL** |
| Nummerierung | Automatic |
| Title / Author / Comment / Family | – (leer) |
| Version | 0.1 |
| Instanzen | DB3 AA101, DB4 AA102, DB5 AA104, DB6 AA106, DB7 AA107 |
| Aufruf | OB1 NW5 … NW9, ohne Bedingung (EN an der Stromschiene; M0.2 seit 09.10.2026 entfernt) |

---

## 2. Zweck

Laut Code-Kommentar:

> On/off valve on the ASi bus. Auto mode: the sequence commands. Manual mode: the operator. The interlock always wins over both. Travel supervision: FaultTimeout if the commanded end position is not reached within TravelTime, or if both limit switches are active at the same time.

---

## 3. Schnittstelle

Input/Output/Static: *Accessible / Writable from HMI/OPC UA/Web API* = True, *Visible in HMI engineering* = True, *Setpoint* = False. InOut `V`: alle False.

| Bereich | Name | Datentyp | Offset | Default | Kommentar |
|---|---|---|---|---|---|
| Input | LS_Open | Bool | 0.0 | false | Endlage auf, vom ASi |
| Input | LS_Closed | Bool | 0.1 | false | Endlage zu, vom ASi |
| Input | SeqOpen | Bool | 0.2 | false | Öffnen-Anforderung der Sequenz |
| Input | SeqAutoReq | Bool | 0.3 | false | Sequenz schaltet auf Automatik |
| Input | SeqManReq | Bool | 0.4 | false | Sequenz schaltet auf Hand |
| Input | Interlock | Bool | 0.5 | false | TRUE = Öffnen erlaubt |
| Output | CmdOpen | Bool | 2.0 | false | Ausgang zum ASi-Slave |
| InOut | V | "typValveOnOff" | 4.0 | – | Gerätedaten im DB Devices (Aufbau siehe `UDT3_typValveOnOff.md`) |
| Static | TravelTime | Time | 10.0 | **T#15S** | maximale Stellzeit |
| Static | MoveStart | Time | 14.0 | T#0MS | Zeitpunkt Bewegungsbeginn |
| Static | TravelPrev | Bool | 18.0 | false | – |
| Static | CmdPrev | Bool | 18.1 | false | – |
| Temp | now | Time | 0.0 | – | – |
| Temp | travelling | Bool | 4.0 | – | – |
| Constant | – | – | – | – | leer |

---

## 4. Code (SCL, Zeile 1 – 87, Stand 09.10.2026)

```scl
// ---------------------------------------------------------------
// On/off valve on the ASi bus.
// Auto mode: the sequence commands. Manual mode: the operator.
// The interlock always wins over both.
// Travel supervision: FaultTimeout if the commanded end position
// is not reached within TravelTime, or if both limit switches
// are active at the same time.
// ---------------------------------------------------------------

// ---- mirror the hardware signals into the DB2 for the HMI -----
#V.LS_Open := #LS_Open;
#V.LS_Closed := #LS_Closed;
#V.SeqOpen := #SeqOpen;
#V.Interlock := #Interlock;

// ---- mode selection, SR behaviour with manual dominant --------
// manual is checked last on purpose: if both arrive in the same
// cycle the operator wins, which is the safe direction
IF #V.HmiAuto OR #SeqAutoReq THEN
  #V.AutoMode := TRUE;
END_IF;
IF #V.HmiMan OR #SeqManReq THEN
  #V.AutoMode := FALSE;
END_IF;

// ---- command --------------------------------------------------
IF #V.AutoMode THEN
  #V.CmdOpen := #SeqOpen;
ELSE
  IF #V.HmiOpen THEN
    #V.CmdOpen := TRUE;
  END_IF;
  IF #V.HmiClose THEN
    #V.CmdOpen := FALSE;
  END_IF;
END_IF;

// ---- interlock overrides everything ---------------------------
IF NOT #Interlock THEN
  #V.CmdOpen := FALSE;
END_IF;

// ---- feedback evaluation --------------------------------------
#V.Opened := #LS_Open AND NOT #LS_Closed;
#V.Closed := #LS_Closed AND NOT #LS_Open;
#V.Moving := NOT #V.Opened AND NOT #V.Closed;

// ---- travel time supervision ----------------------------------
#now := TIME_TCK();

// the valve is on its way as long as the commanded end position
// has not been reached
#travelling := (#V.CmdOpen AND NOT #V.Opened) OR (NOT #V.CmdOpen AND NOT #V.Closed);


// restart the time when a movement begins or the command changes
IF (#travelling AND NOT #TravelPrev) OR (#V.CmdOpen <> #CmdPrev) THEN
  #MoveStart := #now;
END_IF;
#TravelPrev := #travelling;
#CmdPrev := #V.CmdOpen;

IF #travelling THEN
  IF (#now - #MoveStart) > #TravelTime THEN
    #V.FaultTimeout := TRUE;
  END_IF;
ELSE
  #V.FaultTimeout := FALSE; // commanded end position reached
END_IF;

// both limit switches active at the same time = sensor fault
IF #LS_Open AND #LS_Closed THEN
  #V.FaultTimeout := TRUE;
END_IF;

// ---- inverted signals for the HMI faceplate --------------------
#V.ManualMode := NOT #V.AutoMode;
#V.InterlockMissing := NOT #Interlock;

// ---- output ---------------------------------------------------
#CmdOpen := #V.CmdOpen;

// ---- reset the HMI pushbuttons --------------------------------
#V.HmiAuto := FALSE;
#V.HmiMan := FALSE;
#V.HmiOpen := FALSE;
#V.HmiClose := FALSE;
```

---

## 5. Funktionsbeschreibung

| Funktion | Beschreibung |
|---|---|
| Spiegelung | LS_Open, LS_Closed, SeqOpen, Interlock → `V` (für die HMI) |
| Betriebsart | SR-Verhalten, **Hand dominant**: HmiAuto / SeqAutoReq → Auto, HmiMan / SeqManReq → Hand |
| Befehl Auto | `V.CmdOpen` = `SeqOpen` (von FB5) |
| Befehl Hand | HmiOpen → auf (gespeichert), HmiClose → zu |
| Verriegelung | Interlock = FALSE → **zu** (in OB1 immer "AlwaysTRUE") |
| Rückmeldung | Opened = nur LS_Open; Closed = nur LS_Closed; Moving = keines von beiden (auch bei beiden aktiv) |
| Laufzeitüberwachung | `travelling` = befohlene Endlage noch nicht erreicht; Zeit startet bei Bewegungsbeginn oder Befehlswechsel; nach **TravelTime (15 s)** → `V.FaultTimeout` |
| Sensorfehler | beide Endlagen gleichzeitig → `V.FaultTimeout` |
| Rücksetzen | `FaultTimeout` wird **automatisch** gelöscht, sobald die befohlene Endlage erreicht ist (keine Quittierung) |
| HMI | ManualMode, InterlockMissing; HmiAuto/HmiMan/HmiOpen/HmiClose werden am Ende zurückgesetzt (Tastfunktion) |

`FaultTimeout` wird in FC7 als Alarm (Word1 Bit 0 … 4) gemeldet.

---

## 6. Beschaltung (aus OB1)

| NW | Ventil | Instanz | LS_Open | LS_Closed | CmdOpen | SeqOpen | V |
|---|---|---|---|---|---|---|---|
| 5 | AA101 | DB3 | I0.0 | I0.1 | Q1.4 | "Devices".AA101.SeqOpen | P#DB2.DBX0.0 |
| 6 | AA102 | DB4 | I0.2 | I0.3 | Q1.5 | "Devices".AA102.SeqOpen | P#DB2.DBX2.0 |
| 7 | AA104 | DB5 | I1.4 | I1.5 | Q1.6 | "Devices".AA104.SeqOpen | P#DB2.DBX4.0 |
| 8 | AA106 | DB6 | I1.6 | I1.7 | Q1.7 | "Devices".AA106.SeqOpen | P#DB2.DBX6.0 |
| 9 | AA107 | DB7 | I1.0 | I1.1 | Q1.0 | "Devices".AA107.SeqOpen | P#DB2.DBX8.0 |

In allen Aufrufen: EN direkt an der Stromschiene (seit 09.10.2026), Interlock = "AlwaysTRUE", SeqAutoReq / SeqManReq nicht beschaltet.

---

## 7. Aufrufe

| Richtung | Baustein |
|---|---|
| Ruft auf | – (nur Systemfunktion TIME_TCK) |
| Wird aufgerufen von | OB1 NW5 … NW9 |

---

## 8. Bemerkungen / offene Punkte

- **U-60 / U-88:** Solange FB1 nicht läuft, bleiben `Opened`, `Closed`, `AutoMode` in DB2 auf ihrem letzten Wert → FC6 (Pumpenfreigabe) und FB5 (Schritt 10, 20, 80) können nicht arbeiten.
- **U-92:** `FaultTimeout` quittiert sich selbst, sobald die Endlage erreicht ist; auch der Sensorfehler (beide Endlagen) verschwindet, sobald ein Schalter abfällt.
- Wird FB1 nicht aufgerufen, bleiben die Ausgänge Q1.0, Q1.4 … Q1.7 auf ihrem letzten Wert (nach Neustart 0 = zu) *(Interpretation)*.

---

## 9. Instanz-DBs

Quelle: DBs.pdf, Seite 19 – 23 (DB3 ausführlich gelesen, DB4 … DB7 Kopf).

| DB | Name | Ventil | Nummerierung | Version |
|---|---|---|---|---|
| DB3 | ValveOnOff_AA101 | AA101 | Automatic | 0.1 |
| DB4 | ValveOnOff_AA102 | AA102 | Automatic | 0.1 |
| DB5 | ValveOnOff_AA104 | AA104 | Automatic | 0.1 |
| DB6 | ValveOnOff_AA106 | AA106 | Automatic | 0.1 |
| DB7 | ValveOnOff_AA107 | AA107 | Automatic | 0.1 |

- Inhalt = Schnittstelle von FB1 (Abschnitt 3), Startwerte = Default-Werte des FB (TravelTime **T#15S**).
- Alle Elemente **Retain = True**. Beim InOut `V` nur der Pointer (Accessible/Writable/Visible = False).

---

## Quelle

- FBs.pdf S. 16 – 18; DBs.pdf S. 19 – 23

---

## HMI

Bedienung über Pop-ups `pop_AA101 … pop_AA107` (siehe `HMI_Popups.md` 1). pop_AA107 ist korrigiert (25.09.2026, U-106 erledigt).
