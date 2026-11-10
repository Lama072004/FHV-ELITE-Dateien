# LFA01 — Geräte-FBs und der Geräte-DB

Reihenfolge: erst den DB `Devices` anlegen, dann die drei FBs, dann die Aufrufe in OB1.

---

## 1 — Globaler DB `Devices`

**Add new block → Data block → Global DB**, Name `Devices`.
Danach in der Tabelle diese Variablen anlegen:

| Name | Datentyp |
|---|---|
| AA101 | "typValveOnOff" |
| AA102 | "typValveOnOff" |
| AA104 | "typValveOnOff" |
| AA106 | "typValveOnOff" |
| AA107 | "typValveOnOff" |
| AA201 | "typValveCtrl" |
| AA202 | "typValveCtrl" |
| AA203 | "typValveCtrl" |
| AP201 | "typDrive" |
| AP202 | "typDrive" |

Das ist die einzige Schnittstelle, die das Bedienbild später anfassen muss.

---

## 2 — FB `ValveOnOff`

**Add new block → Function block**, Name `ValveOnOff`, Language **SCL**.

**Schnittstelle**

| Abschnitt | Name | Datentyp | Kommentar |
|---|---|---|---|
| Input | LS_Open | Bool | Endlage auf, vom ASi |
| Input | LS_Closed | Bool | Endlage zu, vom ASi |
| Input | SeqOpen | Bool | Öffnen-Anforderung der Sequenz |
| Input | SeqAutoReq | Bool | Sequenz schaltet auf Automatik |
| Input | SeqManReq | Bool | Sequenz schaltet auf Hand |
| Input | Interlock | Bool | TRUE = Öffnen erlaubt |
| Output | CmdOpen | Bool | Ausgang zum ASi-Slave |
| InOut | V | "typValveOnOff" | Gerätedaten im DB Devices |

**Code**

```
// ---------------------------------------------------------------
// On/off valve on the ASi bus.
// Auto mode: the sequence commands. Manual mode: the operator.
// The interlock always wins over both.
// ---------------------------------------------------------------

// ---- mirror the hardware signals into the DB for the HMI ------
#V.LS_Open   := #LS_Open;
#V.LS_Closed := #LS_Closed;
#V.SeqOpen   := #SeqOpen;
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

// ---- output ---------------------------------------------------
#CmdOpen := #V.CmdOpen;

// ---- reset the HMI pushbuttons --------------------------------
// the panel sets them, the program clears them again
#V.HmiAuto  := FALSE;
#V.HmiMan   := FALSE;
#V.HmiOpen  := FALSE;
#V.HmiClose := FALSE;
```

---

## 3 — FB `ValveCtrl`

**Add new block → Function block**, Name `ValveCtrl`, Language **SCL**.

**Schnittstelle**

| Abschnitt | Name | Datentyp | Kommentar |
|---|---|---|---|
| Input | Readback | Real | Iststellung vom ND9000P |
| Input | RB_Status | Byte | Statusbyte des Readback |
| Input | PosD | Byte | diskrete Stellung |
| Input | PosD_Status | Byte | Statusbyte dazu |
| Input | SeqSP | Real | Sollwert von Sequenz oder Regler, 0..100 % |
| Input | SeqAutoReq | Bool | |
| Input | SeqManReq | Bool | |
| Input | Interlock | Bool | TRUE = Stellen erlaubt |
| Output | SP | Real | Sollwert zum Gerät |
| Output | SP_Status | Byte | Statusbyte zum Gerät |
| InOut | V | "typValveCtrl" | Gerätedaten im DB Devices |

**Code**

```
// ---------------------------------------------------------------
// Control valve ND9000P on PROFIBUS PA.
// The setpoint status byte must be 16#80, otherwise the positioner
// ignores the setpoint completely - see the ND9000P manual.
// ---------------------------------------------------------------

// ---- mirror the device feedback into the DB -------------------
#V.Readback    := #Readback;
#V.RB_Status   := #RB_Status;
#V.PosD        := #PosD;
#V.PosD_Status := #PosD_Status;
#V.SeqSP       := #SeqSP;
#V.Interlock   := #Interlock;

// quality of the readback, PA profile: 2#10xxxxxx = GOOD
#V.Fault := (#RB_Status AND B#16#C0) <> B#16#80;

// ---- mode selection -------------------------------------------
IF #V.HmiAuto OR #SeqAutoReq THEN
    #V.AutoMode := TRUE;
END_IF;
IF #V.HmiMan OR #SeqManReq THEN
    #V.AutoMode := FALSE;
END_IF;

// ---- setpoint --------------------------------------------------
IF #V.AutoMode THEN
    #V.SP := #SeqSP;
ELSE
    #V.SP := #V.HmiSP;
END_IF;

// ---- limit to the valid travel ---------------------------------
IF #V.SP < 0.0 THEN
    #V.SP := 0.0;
END_IF;
IF #V.SP > 100.0 THEN
    #V.SP := 100.0;
END_IF;

// ---- interlock drives the valve closed -------------------------
IF NOT #Interlock THEN
    #V.SP := 0.0;
END_IF;

#V.SP_Status := B#16#80;
#V.Deviation := #V.SP - #V.Readback;

// ---- outputs ---------------------------------------------------
#SP        := #V.SP;
#SP_Status := #V.SP_Status;

// ---- reset the HMI pushbuttons ---------------------------------
#V.HmiAuto := FALSE;
#V.HmiMan  := FALSE;
```

---

## 4 — FB `Drive`

**Add new block → Function block**, Name `Drive`, Language **SCL**.

**Schnittstelle**

| Abschnitt | Name | Datentyp | Kommentar |
|---|---|---|---|
| Input | StatusWord | Word | PPO-03 PZD1 vom Antrieb |
| Input | SpeedAct | Int | PPO-03 PZD2 vom Antrieb |
| Input | SeqStart | Bool | Startanforderung der Sequenz |
| Input | SeqSpeed | Real | Drehzahlsollwert der Sequenz, 0..100 % |
| Input | SeqAutoReq | Bool | |
| Input | SeqManReq | Bool | |
| Input | Interlock | Bool | TRUE = Laufen erlaubt |
| Input | FaultReset | Bool | Störungsquittierung |
| Output | CtrlWord | Word | PPO-03 PZD1 zum Antrieb |
| Output | SpeedRef | Int | PPO-03 PZD2 zum Antrieb |
| InOut | D | "typDrive" | Gerätedaten im DB Devices |
| Temp | run | Bool | |

**Code**

```
// ---------------------------------------------------------------
// ACS880 with FPBA-01, PPO-03, ABB Drives profile.
//
// Control word:  16#047F = run, 16#047E = stop (OFF1 ramp stop),
//                bit 7 = fault reset.
// Reference:     +-20000 corresponds to +-100 % of the speed
//                scaling set in the drive parameters.
// Status word:   bit 0 RDY_ON, bit 2 RDY_REF (operating),
//                bit 3 TRIPPED.
//
// Check these against the ACS880 firmware manual before the first
// commissioning - the profile can be switched in the drive.
// ---------------------------------------------------------------

// ---- mirror the device feedback into the DB -------------------
#D.StatusWord := #StatusWord;
#D.SpeedAct   := #SpeedAct;
#D.SeqStart   := #SeqStart;
#D.SeqSpeed   := #SeqSpeed;
#D.Interlock  := #Interlock;

// ---- mode selection -------------------------------------------
IF #D.HmiAuto OR #SeqAutoReq THEN
    #D.AutoMode := TRUE;
END_IF;
IF #D.HmiMan OR #SeqManReq THEN
    #D.AutoMode := FALSE;
END_IF;

// ---- run request and speed setpoint ---------------------------
IF #D.AutoMode THEN
    #run           := #SeqStart;
    #D.SpeedRefPct := #SeqSpeed;
ELSE
    #run := #D.Running;          // keep the present state
    IF #D.HmiStart THEN
        #run := TRUE;
    END_IF;
    IF #D.HmiStop THEN
        #run := FALSE;
    END_IF;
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

// ---- build the control word -----------------------------------
IF #run THEN
    #D.CtrlWord := W#16#047F;
ELSE
    #D.CtrlWord := W#16#047E;
END_IF;

IF #FaultReset THEN
    #D.CtrlWord := #D.CtrlWord OR W#16#0080;
END_IF;

// ---- reference, 100 % = 20000 ---------------------------------
#D.SpeedRef := REAL_TO_INT(#D.SpeedRefPct * 200.0);

// ---- evaluate the status word ---------------------------------
#D.Ready   := (#StatusWord AND W#16#0001) <> W#16#0000;
#D.Running := (#StatusWord AND W#16#0004) <> W#16#0000;
#D.Fault   := (#StatusWord AND W#16#0008) <> W#16#0000;

#D.SpeedActPct := INT_TO_REAL(#SpeedAct) / 200.0;

// ---- outputs ---------------------------------------------------
#CtrlWord := #D.CtrlWord;
#SpeedRef := #D.SpeedRef;

// ---- reset the HMI pushbuttons ---------------------------------
#D.HmiAuto  := FALSE;
#D.HmiMan   := FALSE;
#D.HmiStart := FALSE;
#D.HmiStop  := FALSE;
```

---

## 5 — Aufrufe in OB1

OB1 ist in KOP. Jeden FB aus dem Projektbaum in ein eigenes Netzwerk ziehen — TIA
fragt dabei nach dem Instanz-DB, den Namen jeweils sprechend vergeben
(`ValveOnOff_AA101`, `Drive_AP201` und so weiter).

Dann die Parameter beschalten. Beispiel AA101:

| Parameter | Belegung |
|---|---|
| LS_Open | `"LFA01AA101_LS_Open"` |
| LS_Closed | `"LFA01AA101_LS_Closed"` |
| SeqOpen | vorerst leer lassen |
| SeqAutoReq | vorerst leer |
| SeqManReq | vorerst leer |
| Interlock | vorerst eine Konstante TRUE, bis der Verriegelungsbaustein steht |
| CmdOpen | `"LFA01AA101_Cmd"` |
| V | `"Devices".AA101` |

Genauso für AA102, AA104, AA106, AA107 mit den jeweiligen Tags.

Für AA201 (die Adressen von AA202 und AA203 fehlen noch):

| Parameter | Belegung |
|---|---|
| Readback | `"LFA01AA201_RB_Value":P` |
| RB_Status | `"LFA01AA201_RB_Status":P` |
| PosD | `"LFA01AA201_PosD_Value":P` |
| PosD_Status | `"LFA01AA201_PosD_Status":P` |
| SeqSP | vorerst leer |
| Interlock | vorerst TRUE |
| SP | `"LFA01AA201_SP_Value":P` |
| SP_Status | `"LFA01AA201_SP_Status":P` |
| V | `"Devices".AA201` |

Die Antriebe AP201 und AP202 bekommen ihre Tags, sobald die Adressen aus der
*Overview of addresses* vorliegen.

---

## Was bewusst noch fehlt

Die Laufzeitüberwachung der Auf/Zu-Ventile (`FaultTimeout` in der UDT) ist noch
nicht implementiert. Die braucht einen IEC-Timer, und den ergänzen wir, wenn die
Grundfunktion an der Anlage nachweislich läuft — vorher lässt sich die
Verfahrzeit ohnehin nicht sinnvoll einstellen.
