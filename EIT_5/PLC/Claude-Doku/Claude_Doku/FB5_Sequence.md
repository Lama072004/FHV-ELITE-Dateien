# FB5_Sequence – Schrittkette Umwälzbetrieb

> **Grundlage:** TIA-Druck `Program-Modules(Print)_2026_09_26/01_Program Blocks/FBs.pdf` und `DBs.pdf` (Stand 26.09.2026).
> **Code-Stand 09.10.2026:** TIA-Druck `Program-Modules(Print)_2026_10_09` – 273 statt 265 Zeilen: Kommentare ergänzt („WHAT TO DO in the STEPs“, „operator Auto request in Control View“, „HMI Texts“ …), Zeile 0174 `cmdRoute … <= 75` (U-128) jetzt im Druck bestätigt, Zeile 0245 auf eine Zeile zusammengezogen → Zeilennummern ab 0040 um 2 … 9 verschoben – keine Funktionsänderung.
> Was im Ausdruck nicht zu sehen ist, ist mit **[fehlt]** markiert. Offene Punkte zusätzlich in `Unklar.md`.

---

## 1. Kopf

| Punkt | Wert |
|---|---|
| Baustein | FB5 |
| Name | Sequence |
| Typ | FB |
| Sprache | **SCL** |
| Nummerierung | Automatic |
| Title / Author / Comment / Family | – (leer) |
| Version | 0.1 |
| Instanz | DB14 "Sequence_DB" |
| Aufruf | OB1 Network 4, immer, ohne Parameter |

---

## 2. Zweck

Laut Code-Kommentar:

> Sequence: circulate water tank → pumps → tank and hold the flow CF204 at FlowSP for HoldTime, then shut down.

Die Schrittkette schaltet alle Geräte in Automatik, öffnet den Förderweg, startet AP201 und AP202, übergibt den Durchflussregler (FB4) in Automatik, hält den Durchfluss für die Haltezeit im Toleranzband und fährt die Anlage danach geordnet herunter. Optional im Dauerbetrieb (LoopMode).

---

## 3. Schnittstelle

Input / Output / InOut: **leer**. Die Bedienung erfolgt über statische Variablen im Instanz-DB14 (HMI).

Bei allen Static-Elementen: *Accessible / Writable from HMI/OPC UA/Web API* = True, *Visible in HMI engineering* = True, *Setpoint* = False.

### 3.1 Static

| Name | Datentyp | Offset | Default | Kommentar |
|---|---|---|---|---|
| HmiStart | Bool | 0.0 | false | Bediener: Start |
| HmiStop | Bool | 0.1 | false | Bediener: Stopp |
| HmiReset | Bool | 0.2 | false | Bediener: Fehler quittieren |
| LoopMode | Bool | 0.3 | false | TRUE = wiederholen bis Stopp |
| Step | Int | 2.0 | 0 | aktueller Schritt |
| StepPrev | Int | 4.0 | 0 | – |
| StepStart | Time | 6.0 | T#0MS | – |
| StepTime | Time | 10.0 | T#0MS | Zeit im aktuellen Schritt |
| Active | Bool | 14.0 | false | Schrittkette läuft |
| StopReq | Bool | 14.1 | false | – |
| Fault | Bool | 14.2 | false | – |
| FaultCode | Int | 16.0 | 0 | Schritt, in dem der Fehler auftrat |
| FlowSP | Real | 18.0 | **50.0** | Durchflusssollwert in % |
| HoldTime | Time | 22.0 | **T#15S** | – |
| SpeedAP201 | Real | 26.0 | **60.0** | feste Drehzahl AP201 in % |
| TimeoutValves | Time | 30.0 | **T#30S** | – |
| TimeoutPumps | Time | 34.0 | **T#20S** | – |
| TimeoutSettle | Time | 38.0 | **T#120S** | – |
| RouteAA101 | Bool | 42.0 | false | Ventil gehört zum Förderweg |
| RouteAA102 | Bool | 42.1 | **true** | – |
| RouteAA104 | Bool | 42.2 | false | – |
| RouteAA106 | Bool | 42.3 | false | – |
| RouteAA107 | Bool | 42.4 | false | – |
| RouteSP_AA201 | Real | 44.0 | **100.0** | Stellung im Förderweg in % |
| RouteSP_AA202 | Real | 48.0 | **0.0** | – |
| RouteSP_AA203 | Real | 52.0 | **100.0** | – |
| LoopAutoOld | Bool | 56.0 | false | Flankenmerker Regler-Auto (FB4.Auto) |
| DispRunning | Bool | 56.1 | false | HMI: „SEQUENCE RUNNING“ (Active UND kein Fehler) |
| DispStopped | Bool | 56.2 | false | HMI: „SEQUENCE STOPPED“ (nicht Active UND kein Fehler) |

### 3.2 Temp

| Name | Datentyp | Offset |
|---|---|---|
| now | Time | 0.0 |
| allAuto | Bool | 4.0 |
| routeOpen | Bool | 4.1 |
| allClosed | Bool | 4.2 |
| devFault | Bool | 4.3 |
| cmdRoute | Bool | 4.4 |
| cmdAP201 | Bool | 4.5 |
| cmdAP202 | Bool | 4.6 |

---

## 4. Code (SCL, Zeile 1 – 273, Stand 09.10.2026)

```scl
// ---------------------------------------------------------------
// Sequence: circulate water tank -> pumps -> tank and hold the
// flow CF204 at FlowSP for HoldTime, then shut down.
//   0 idle            10 devices to auto   20 open route
//  30 start AP201     40 start AP202       50 wait for tolerance
//  60 hold            70 stop AP202        75 stop AP201
//  80 close route     90 finished
//
// Outside the sequence: flow loop AUTO on the Control screen also
// puts AP202 into automatic and runs it (AP201 must be running).
// Needs the static variables LoopAutoOld, DispRunning, DispStopped
// (all Bool) at the end of the interface.
// ----------------------------------------------------------------

#now := TIME_TCK();
#StepTime := #now - #StepStart;

// ---- feedback summaries -----------------------------------------
#allAuto := "Devices".AA101.AutoMode AND "Devices".AA102.AutoMode
AND "Devices".AA104.AutoMode AND "Devices".AA106.AutoMode
AND "Devices".AA107.AutoMode AND "Devices".AA201.AutoMode
AND "Devices".AA202.AutoMode AND "Devices".AA203.AutoMode
AND "Devices".AP201.AutoMode AND "Devices".AP202.AutoMode;

// route valves open, all other on/off valves closed
#routeOpen := ((#RouteAA101 AND "Devices".AA101.Opened) OR (NOT #RouteAA101 AND "Devices".AA101.Closed)) // AA101
AND ((#RouteAA102 AND "Devices".AA102.Opened) OR (NOT #RouteAA102 AND "Devices".AA102.Closed)) // AA102
AND ((#RouteAA104 AND "Devices".AA104.Opened) OR (NOT #RouteAA104 AND "Devices".AA104.Closed)) // AA104
AND ((#RouteAA106 AND "Devices".AA106.Opened) OR (NOT #RouteAA106 AND "Devices".AA106.Closed)) // AA106
AND ((#RouteAA107 AND "Devices".AA107.Opened) OR (NOT #RouteAA107 AND "Devices".AA107.Closed)); // AA107

#allClosed := "Devices".AA101.Closed AND "Devices".AA102.Closed
AND "Devices".AA104.Closed AND "Devices".AA106.Closed
AND "Devices".AA107.Closed;

#devFault := "Devices".AP201.Fault OR "Devices".AP202.Fault
OR "Devices".AA201.Fault OR "Devices".AA202.Fault
OR "Devices".AA203.Fault;



// ---- operator stop: shut down from any running step -------------
IF #HmiStop AND #Step >= 10 AND #Step <= 60 THEN
    #StopReq := TRUE;
    #Step := 70;
END_IF;

// ---- supervision while running ----------------------------------
// FaultCode 100 + step = device fault / mode change in that step
// FaultCode 200 + step = a pump stopped during flow control
IF #Step >= 20 AND #Step <= 60 THEN
    IF NOT #allAuto OR #devFault THEN // operator switched device to Manual or a device Fault is detected
        #Fault := TRUE;
        #FaultCode := 100 + #Step;
        #Step := 70;
    END_IF;
END_IF;

IF (#Step = 50 OR #Step = 60) AND NOT ("Devices".AP201.Running AND "Devices".AP202.Running) THEN
    #Fault := TRUE;
    #FaultCode := 200 + #Step;
    #Step := 70;
END_IF;

// ---- step transitions -------------------------------------------
CASE #Step OF
    0: // idle
        IF #HmiReset THEN
            #Fault := FALSE;
            #FaultCode := 0;
        END_IF;
        IF #HmiStart AND NOT #Fault THEN
            #StopReq := FALSE;
            #Step := 10;
        END_IF;

    10: // all devices to automatic
        IF #allAuto THEN
            #Step := 20;
        ELSIF #StepTime > T#5S THEN
            #Fault := TRUE;
            #FaultCode := 10;
            #Step := 0;
        END_IF;

    20: // open the route
        IF #routeOpen THEN
            #Step := 30;
        ELSIF #StepTime > #TimeoutValves THEN
            #Fault := TRUE;
            #FaultCode := 20;
            #Step := 80;
        END_IF;

    30: // start AP201
        IF "Devices".AP201.Running THEN
            #Step := 40;
        ELSIF #StepTime > #TimeoutPumps THEN
            #Fault := TRUE;
            #FaultCode := 30;
            #Step := 70;
        END_IF;

    40: // start AP202, flow loop to automatic
        IF "Devices".AP202.Running THEN
            #Step := 50;
        ELSIF #StepTime > #TimeoutPumps THEN
            #Fault := TRUE;
            #FaultCode := 40;
            #Step := 70;
        END_IF;

    50: // wait until the flow is inside the tolerance band
        IF "FlowControl_CF204".InTolerance THEN
            #Step := 60;
        ELSIF #StepTime > #TimeoutSettle THEN
            #Fault := TRUE;
            #FaultCode := 50;
            #Step := 70;
        END_IF;

    60: // hold - leaving the band restarts the hold time
        IF NOT "FlowControl_CF204".InTolerance THEN
            #Step := 50;
        ELSIF #StepTime >= #HoldTime THEN
            #Step := 70;
        END_IF;

    70: // stop AP202 first - AP201 must run while AP202 runs
        IF NOT "Devices".AP202.Running THEN
            #Step := 75;
        ELSIF #StepTime > #TimeoutPumps THEN
            #Fault := TRUE;
            #FaultCode := 70;
            #Step := 75;
        END_IF;

    75: // stop AP201
        IF NOT "Devices".AP201.Running THEN
            #Step := 80;
        ELSIF #StepTime > #TimeoutPumps THEN
            #Fault := TRUE;
            #FaultCode := 75;
            #Step := 80;
        END_IF;

    80: // close the route
        IF #allClosed THEN
            #Step := 90;
        ELSIF #StepTime > #TimeoutValves THEN
            #Fault := TRUE;
            #FaultCode := 80;
            #Step := 0;
        END_IF;

    90: // finished
        IF #LoopMode AND NOT #StopReq AND NOT #Fault THEN
            #Step := 20;
        ELSE
            #Step := 0;
        END_IF;

    ELSE
        #Step := 0;
END_CASE;





// ---- WHAT TO DO in the STEPs ----------------------------------

// ---- commands derived from the active step ----------------------
#cmdRoute := #Step >= 20 AND #Step <= 75; // route stays open(Valves) until both pumps have stopped
#cmdAP201 := #Step >= 30 AND #Step <= 70; // AP201 should run
#cmdAP202 := #Step >= 40 AND #Step <= 60; // AP202 should run

// step 10: request automatic mode from every device
// (the device FBs treat HmiAuto as a one-cycle pulse)
IF #Step = 10 THEN
    "Devices".AA101.HmiAuto := TRUE;
    "Devices".AA102.HmiAuto := TRUE;
    "Devices".AA104.HmiAuto := TRUE;
    "Devices".AA106.HmiAuto := TRUE;
    "Devices".AA107.HmiAuto := TRUE;
    "Devices".AA201.HmiAuto := TRUE;
    "Devices".AA202.HmiAuto := TRUE;
    "Devices".AA203.HmiAuto := TRUE;
    "Devices".AP201.HmiAuto := TRUE;
    "Devices".AP202.HmiAuto := TRUE;
END_IF;

// on/off valves
"Devices".AA101.SeqOpen := #cmdRoute AND #RouteAA101;
"Devices".AA102.SeqOpen := #cmdRoute AND #RouteAA102;
"Devices".AA104.SeqOpen := #cmdRoute AND #RouteAA104;
"Devices".AA106.SeqOpen := #cmdRoute AND #RouteAA106;
"Devices".AA107.SeqOpen := #cmdRoute AND #RouteAA107;

// control valves
IF #cmdRoute THEN
    "Devices".AA201.SeqSP := #RouteSP_AA201;
    "Devices".AA202.SeqSP := #RouteSP_AA202;
    "Devices".AA203.SeqSP := #RouteSP_AA203;
ELSE
    "Devices".AA201.SeqSP := 0.0;
    "Devices".AA202.SeqSP := 0.0;
    "Devices".AA203.SeqSP := 0.0;
END_IF;



// ---- Operator switched to Auto --------------------------------
IF NOT #Active THEN // sequence loop is not running? -> step=0

// operator Auto request in Control View
// rising edge loop AUTO: request automatic mode from AP202 -> AP202 currently switching to Auto
    IF "FlowControl_CF204".Auto AND NOT #LoopAutoOld THEN
        "Devices".AP202.HmiAuto := TRUE;
    END_IF;

// operator Manual request in Control View
// falling edge loop AUTO: AP202 to manual, keep the present speed -> AP202 currently switching to Manual
    IF NOT "FlowControl_CF204".Auto AND #LoopAutoOld THEN
        "Devices".AP202.HmiSpeed := "Devices".AP202.SpeedRefPct;
        "Devices".AP202.HmiMan := TRUE;
    END_IF;

// operator Manual request in Overview View -> AP202 Popup
// AP202 left automatic -> loop to MAN
    IF #LoopAutoOld AND NOT "Devices".AP202.AutoMode THEN
        "FlowControl_CF204".Auto := FALSE;
    END_IF;

    // while the loop is in AUTO keep the manual speed tracking,
    // so a later switch to manual is bumpless
    IF "FlowControl_CF204".Auto THEN
        "Devices".AP202.HmiSpeed := "Devices".AP202.SpeedRefPct;
    END_IF;
END_IF;

// pumps - AP202 speed comes from the flow controller in OB35 -> forwarding Pump commands
"Devices".AP201.SeqStart := #cmdAP201;
"Devices".AP201.SeqSpeed := #SpeedAP201;
"Devices".AP202.SeqStart := #cmdAP202 OR (NOT #Active AND "FlowControl_CF204".Auto AND "Devices".AP201.Running);

// flow loop - only while the sequence is running, otherwise the
// operator keeps control over the loop from the Control screen
IF #Active THEN
    "FlowControl_CF204".Auto := #cmdAP202;
    "FlowControl_CF204".SP := #FlowSP;
END_IF;

// edge memory for the loop AUTO bit (updated every cycle)
#LoopAutoOld := "FlowControl_CF204".Auto;

// ---- step bookkeeping -> restart time calculation for new step? ----
IF #Step <> #StepPrev THEN
    #StepStart := #now;
    #StepPrev := #Step;
END_IF;

#Active := #Step <> 0;

// HMI Texts
#DispRunning := #Active AND NOT #Fault;
#DispStopped := NOT #Active AND NOT #Fault;

// ---- reset the HMI pushbuttons ----------------------------------
#HmiStart := FALSE;
#HmiStop := FALSE;
#HmiReset := FALSE;
```

---

## 5. Schritte

| Schritt | Bedeutung | Weiter, wenn … | Fehler / Timeout → FaultCode, nächster Schritt |
|---|---|---|---|
| 0 | idle | HmiStart **und** kein Fault → 10 (HmiReset löscht Fault) | – |
| 10 | alle Geräte in Automatik (HmiAuto-Puls an alle 10 Geräte) | allAuto → 20 | > **5 s** → 10, **Schritt 0** |
| 20 | Förderweg öffnen | routeOpen → 30 | > TimeoutValves (30 s) → 20, Schritt 80 |
| 30 | AP201 starten | AP201.Running → 40 | > TimeoutPumps (20 s) → 30, Schritt 70 |
| 40 | AP202 starten, Regler in Automatik | AP202.Running → 50 | > TimeoutPumps → 40, Schritt 70 |
| 50 | warten bis Durchfluss im Toleranzband | FlowControl_CF204.InTolerance → 60 | > TimeoutSettle (120 s) → 50, Schritt 70 |
| 60 | halten | StepTime ≥ HoldTime (15 s) → 70; Band verlassen → 50 | – |
| 70 | AP202 stoppen (AP201 muss laufen, solange AP202 läuft) | NOT AP202.Running → 75 | > TimeoutPumps → 70, Schritt 75 |
| 75 | AP201 stoppen | NOT AP201.Running → 80 | > TimeoutPumps → 75, Schritt 80 |
| 80 | Förderweg schließen | allClosed → 90 | > TimeoutValves → 80, **Schritt 0** |
| 90 | fertig | LoopMode und kein StopReq und kein Fault → **20**, sonst → 0 | – |
| sonst | ungültiger Schritt | → 0 | – |

### Überwachungen vor dem CASE

| Bedingung | Wirkung |
|---|---|
| HmiStop in Schritt 10 … 60 | StopReq := TRUE, Schritt 70 |
| Schritt 20 … 60 und (nicht alle Geräte in Automatik **oder** Gerätefehler AP201/AP202/AA201/AA202/AA203) | Fault, FaultCode **100 + Schritt** (120 … 160), Schritt 70 |
| Schritt 50 oder 60 und nicht (AP201 **und** AP202 laufen) | Fault, FaultCode **200 + Schritt** (250, 260), Schritt 70 |

Seit 26.09.2026 enthalten die FaultCodes der Überwachungen den Schritt (U-89 erledigt). FaultCode 60 kommt nicht mehr vor.

---

## 6. Befehle an die Geräte

| Befehl | aktiv in Schritt | Ziel |
|---|---|---|
| cmdRoute | 20 … **75** (bis 05.10.2026: 60, U-128) | AAxxx.SeqOpen := cmdRoute AND RouteAAxxx; AA20x.SeqSP := RouteSP_AA20x (sonst 0.0) |
| cmdAP201 | 30 … 70 | AP201.SeqStart; AP201.SeqSpeed := SpeedAP201 (immer, 60 %) |
| cmdAP202 | 40 … 60 | AP202.SeqStart (außerhalb der Sequenz zusätzlich bei Regler AUTO und AP201 läuft); FlowControl_CF204.Auto := cmdAP202 (nur solange Active) |
| Schritt 10 | 10 | HmiAuto := TRUE bei AA101, AA102, AA104, AA106, AA107, AA201, AA202, AA203, AP201, AP202 |
| Active | Schritt ≠ 0 | FlowControl_CF204.SP := FlowSP |

- Die Drehzahl von **AP202** kommt vom Durchflussregler FB4 (OB35), nicht von FB5.
- Solange die Kette nicht läuft (`Active` = FALSE), werden `Auto` und `SP` von FB4 **nicht** beschrieben → Bedienung des Reglers dann über das HMI-Bild „Control“ (laut Kommentar).
- **Standard-Förderweg** (Startwerte): nur **AA102** offen, AA101/104/106/107 geschlossen; AA201 = 100 %, AA202 = 0 %, AA203 = 100 %.
- Das passt zu FC6: AP201 braucht AA104 **oder** AA102 offen, AP202 braucht AA101 **oder** AA102 offen → mit AA102 sind beide frei.

### Regler-AUTO außerhalb der Sequenz (neu 26.09.2026, U-119)

Nur wenn die Kette **nicht** läuft (`Active` = FALSE):

| Ereignis | Wirkung |
|---|---|
| FB4.Auto 0 → 1 (Taste AUTO im Bild Control) | `AP202.HmiAuto` := TRUE → AP202 in Automatik |
| FB4.Auto 1 → 0 (Taste MANUAL) | `AP202.HmiSpeed` := aktuelle Drehzahl, `AP202.HmiMan` := TRUE → AP202 in Hand, stoßfrei |
| AP202 verlässt Automatik (z. B. MANUAL im Pop-up) | FB4.Auto := FALSE |
| FB4.Auto = 1 | `AP202.HmiSpeed` folgt der Drehzahl (stoßfreie Rückschaltung) |
| Startbefehl | `AP202.SeqStart := cmdAP202 OR (NOT Active AND FB4.Auto AND AP201.Running)` |

→ Im Regelbetrieb aus dem Bild Control läuft AP202 mit dem Reglerausgang, solange AP201 läuft; bleibt AP201 stehen, stoppt AP202, und läuft AP201 wieder, startet AP202 selbsttätig.

### Anzeige-Bits für das HMI (U-109)

`DispRunning` = Active UND NICHT Fault, `DispStopped` = NICHT Active UND NICHT Fault – zusammen mit `Fault` (ERROR) ist im Bild Sequence immer genau ein Statustext sichtbar.

### Zeitmessung

`StepTime = TIME_TCK() − StepStart`; `StepStart` wird bei jedem Schrittwechsel neu gesetzt.

---

## 7. Globale Daten (Adressen laut Querverweis)

| Symbol | Adresse | Zugriff |
|---|---|---|
| "Devices".AAxxx.AutoMode (AA101 … AA107) | DB2.DBX0.3 / 2.3 / 4.3 / 6.3 / 8.3 | lesen |
| "Devices".AAxxx.HmiAuto (AA101 … AA107) | DB2.DBX0.4 / 2.4 / 4.4 / 6.4 / 8.4 | schreiben |
| "Devices".AAxxx.SeqOpen | DB2.DBX1.0 / 3.0 / 5.0 / 7.0 / 9.0 | schreiben |
| "Devices".AAxxx.Opened / Closed | DB2.DBX1.2 / 1.3 … 9.2 / 9.3 | lesen |
| "Devices".AA201/202/203.AutoMode | DB2.DBX23.0 / 53.0 / 83.0 | lesen |
| "Devices".AA201/202/203.HmiAuto | DB2.DBX23.1 / 53.1 / 83.1 | schreiben |
| "Devices".AA201/202/203.SeqSP | DB2.DBD28 / 58 / 88 | schreiben |
| "Devices".AA201/202/203.Fault | DB2.DBX38.0 / 68.0 / 98.0 | lesen |
| "Devices".AP201/202.AutoMode | DB2.DBX116.0 / 146.0 | lesen |
| "Devices".AP201/202.HmiAuto | DB2.DBX116.1 / 146.1 | schreiben |
| "Devices".AP201/202.SeqStart | DB2.DBX122.0 / 152.0 | schreiben |
| "Devices".AP201.SeqSpeed | DB2.DBD124 | schreiben |
| "Devices".AP201/202.Running | DB2.DBX128.1 / 158.1 | lesen |
| "Devices".AP201/202.Fault | DB2.DBX128.3 / 158.3 | lesen |
| "FlowControl_CF204".Auto | DB13.DBX16.0 | schreiben |
| "FlowControl_CF204".InTolerance | DB13.DBX14.0 | lesen |
| "FlowControl_CF204".SP | DB13.DBD18 | schreiben |

→ Damit ist U-62 für `InTolerance` beantwortet (FB5 liest es direkt aus DB13) und U-86 (`Auto` wird von FB5 bzw. der HMI gesetzt).

---

## 8. Aufrufe

| Richtung | Baustein |
|---|---|
| Ruft auf | – (nur Systemfunktion TIME_TCK) |
| Wird aufgerufen von | OB1 Network 4 |

---

## 9. Bemerkungen / offene Punkte

- **U-88:** Schritt 10 verlangt, dass **alle 10 Geräte** innerhalb 5 s in Automatik gehen – beim Online-Test prüfen (alle Gerätebausteine laufen ohne Bedingung).
- **U-87:** FlowSP = 50 % → bei PV_Range 100 l/min = 50 l/min. Das ist genau die **Warngrenze LimitH (50 l/min)** von CF204 aus FC4.
- Bei Timeout in Schritt 10 und 80 geht die Kette direkt nach 0; ein Neustart braucht vorher HmiReset (Start nur ohne Fault).

---

## 10. Instanz-DB

Quelle: DBs.pdf, Seite 15.

| Punkt | Wert |
|---|---|
| DB | DB14 "Sequence_DB" |
| Nummerierung / Version | Automatic / 0.1 |
| Startwerte | = Default-Werte von FB5 (siehe 3.1) |
| Retain | alle **True** |

Wichtige Adressen: HmiStart DBX0.0, HmiStop DBX0.1, HmiReset DBX0.2, LoopMode DBX0.3, Step DBW2, Active DBX14.0, Fault DBX14.2 (→ FC7 Word1 Bit 12), FaultCode DBW16, FlowSP DBD18, LoopAutoOld DBX56.0, DispRunning DBX56.1, DispStopped DBX56.2.

---

## Quelle

- FBs.pdf S. 9 – 13; DBs.pdf S. 15

---

## HMI

Bild **Sequence** (`HMI_Screen3_Sequence.md`): START / STOP / ACKNOWLEDGE, Schritt- und Fehlertext (Textlisten SequenceSteps / SequenceFaults), FlowSP, HoldTime, LoopMode, StepTime, AutoMode aller Geräte. Timeouts, SpeedAP201 und Route-Einstellungen sind in der HMI **nicht** bedienbar.
