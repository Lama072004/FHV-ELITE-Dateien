# FB2_ValveCtrl – Stellventil Metso/Neles ND9000P

> **Grundlage:** TIA-Druck `Program-Modules(Print)_2026_09_26/01_Program Blocks/FBs.pdf` und `DBs.pdf` (Stand 26.09.2026).
> **Code-Stand 09.10.2026:** TIA-Druck `Program-Modules(Print)_2026_10_09` – Bitmasken binär geschrieben (`WORD#2#…`/`BYTE#2#…`, T-39) – keine Funktionsänderung.
> Was im Ausdruck nicht zu sehen ist, ist mit **[fehlt]** markiert. Offene Punkte zusätzlich in `Unklar.md`.

---

## 1. Kopf

| Punkt | Wert |
|---|---|
| Baustein | FB2 |
| Name | ValveCtrl |
| Typ | FB |
| Sprache | **SCL** |
| Nummerierung | Automatic |
| Title / Author / Comment / Family | – (leer) |
| Version | 0.1 |
| Instanzen | DB8 "ValveCtrl_AA201", DB9 "ValveCtrl_AA202", DB10 "ValveCtrl_AA203" |
| Aufruf | OB1 NW10 (AA201), NW11 (AA202), NW12 (AA203) – ohne Bedingung (seit 09.10.2026) |

---

## 2. Zweck

Laut Code-Kommentar:

> Control valve ND9000P on PROFIBUS PA. The setpoint status byte must be 16#80, otherwise the positioner ignores the setpoint completely – see the ND9000P manual.

Ansteuerung eines Stellventils mit Stellungsregler ND9000P: Betriebsart Auto/Hand, Stellungssollwert (Sequenz oder Bediener), Begrenzung, Verriegelung, Statusbyte, Regelabweichung, Fehler aus dem Readback-Status.

---

## 3. Schnittstelle

Input/Output: *Accessible / Writable from HMI/OPC UA/Web API* = True, *Visible in HMI engineering* = True, *Setpoint* = False. InOut `V`: alle False.

| Bereich | Name | Datentyp | Offset | Default | Kommentar |
|---|---|---|---|---|---|
| Input | Readback | Real | 0.0 | 0.0 | Iststellung vom ND9000P |
| Input | RB_Status | Byte | 4.0 | 16#0 | Statusbyte des Readback |
| Input | PosD | Byte | 5.0 | 16#0 | diskrete Stellung |
| Input | PosD_Status | Byte | 6.0 | 16#0 | Statusbyte dazu |
| Input | SeqSP | Real | 8.0 | 0.0 | Sollwert von Sequenz oder Regler, 0..100 % |
| Input | SeqAutoReq | Bool | 12.0 | false | – |
| Input | SeqManReq | Bool | 12.1 | false | – |
| Input | Interlock | Bool | 12.2 | false | TRUE = Stellen erlaubt |
| Output | SP | Real | 14.0 | 0.0 | Sollwert zum Gerät |
| Output | SP_Status | Byte | 18.0 | 16#0 | Statusbyte zum Gerät |
| InOut | V | "typValveCtrl" | 20.0 | – | Gerätedaten im DB Devices (Aufbau siehe `UDT4_typValveCtrl.md`) |
| Static | DevLimit | Real | 26.0 | 5.0 | zulässige Abweichung Soll/Ist in % |
| Static | DevDelay | Time | 30.0 | T#30S | Verzögerung bis Abweichungsfehler |
| Static | DevStart | Time | 34.0 | T#0MS | Startzeitpunkt der Abweichung |
| Static | DevTiming | Bool | 38.0 | false | Abweichung läuft |
| Static | DevFault | Bool | 38.1 | false | Abweichungsfehler |
| Temp | now | Time | 0.0 | – | TIME_TCK |
| Temp | rbBad | Bool | 4.0 | – | Readback-Status nicht GOOD |
| Constant | – | – | – | – | leer |

---

## 4. Code (SCL, Zeile 1 – 79, Stand 09.10.2026)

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

## 5. Funktionsbeschreibung

| Funktion | Beschreibung |
|---|---|
| Rückmeldung | Readback, RB_Status, PosD, PosD_Status, SeqSP, Interlock werden in `V` gespiegelt |
| Fehler | `V.Fault` = Readback-Status **nicht GOOD** (`rbBad`) **oder** Abweichungsfehler (`DevFault`) |
| Abweichungsüberwachung | \|SP − Readback\| > DevLimit (5 %) länger als DevDelay (30 s) → `DevFault`; zurückgesetzt, sobald die Abweichung wieder ≤ 5 % ist (nicht bei rbBad) |
| Betriebsart | HmiAuto / SeqAutoReq → Auto; HmiMan / SeqManReq → Hand (Hand hat Vorrang) |
| Sollwert | Auto: `SeqSP` (von FB5); Hand: `V.HmiSP`; begrenzt auf 0 … 100 % |
| Verriegelung | Interlock = FALSE → Sollwert **0 %** (Ventil zu) |
| Statusbyte | `SP_Status` immer **16#80** (GOOD), sonst ignoriert der ND9000P den Sollwert |
| Abweichung | `V.Deviation = SP − Readback` (Anzeige im Pop-up) |
| HMI | ManualMode, InterlockMissing; HmiAuto / HmiMan werden am Ende zurückgesetzt |

- `PosD` / `PosD_Status` werden nur gespiegelt, nicht ausgewertet (Abweichung wird über Readback überwacht, U-91 erledigt).
- In OB1 ist `Interlock` = "AlwaysTRUE" → Verriegelung zurzeit nie wirksam.
- `SeqAutoReq` / `SeqManReq` sind in OB1 nicht beschaltet → Umschaltung nur über HmiAuto/HmiMan (von der HMI oder FB5 Schritt 10).

### Wirkung der Deaktivierung (AA201, AA202)

Seit 09.10.2026 läuft FB2 ohne Bedingung → `SP` und `SP_Status` (%QD256:P / %QB260:P bzw. %QD261:P / %QB265:P) werden ab dem ersten OB1-Zyklus nach dem Anlauf geschrieben (bis 08.10.2026 nur bei M0.2 = 1).

---

## 6. Beschaltung (aus OB1)

| Parameter | AA201 (DB8) | AA202 (DB9) | AA203 (DB10) |
|---|---|---|---|
| EN | Stromschiene | Stromschiene | Stromschiene |
| Readback | %ID272:P | %ID279:P | %ID286:P |
| RB_Status | %IB276:P | %IB283:P | %IB290:P |
| PosD / PosD_Status | %IB277:P / %IB278:P | %IB284:P / %IB285:P | %IB291:P / %IB292:P |
| SeqSP | "Devices".AA201.SeqSP | "Devices".AA202.SeqSP | "Devices".AA203.SeqSP |
| Interlock | "AlwaysTRUE" | "AlwaysTRUE" | "AlwaysTRUE" |
| V | "Devices".AA201 (P#DB2.DBX10.0) | "Devices".AA202 (P#DB2.DBX40.0) | "Devices".AA203 (P#DB2.DBX70.0) |
| SP / SP_Status | %QD256:P / %QB260:P | %QD261:P / %QB265:P | %QD266:P / %QB270:P |

---

## 7. Aufrufe

| Richtung | Baustein |
|---|---|
| Ruft auf | – |
| Wird aufgerufen von | OB1 NW10, NW11, NW12 |

---

## 8. Bemerkungen / offene Punkte

- Kommentar „ND9000P on **PROFIBUS PA**“ ist **richtig**: Laut Topologie DP39.1 hängen AA201 … AA203 am PA-Segment LFA01-PA1 hinter dem DP/PA-Koppler; der Koppler ist transparent und wird in TIA nicht projektiert (U-90 erledigt).
- AA203 wird wie AA201/AA202 ohne Bedingung aufgerufen (U-66 erledigt; M0.2 seit 09.10.2026 entfernt).

---

## 9. Instanz-DBs

Quelle: DBs.pdf, Seite 16 – 18.

| DB | Name | Ventil | Nummerierung | Version |
|---|---|---|---|---|
| DB8 | ValveCtrl_AA201 | AA201 | Automatic | 0.1 |
| DB9 | ValveCtrl_AA202 | AA202 | Automatic | 0.1 |
| DB10 | ValveCtrl_AA203 | AA203 | Automatic | 0.1 |

- Inhalt = Schnittstelle von FB2, Startwerte = Default-Werte (alle 0 / 16#0 / false).
- Alle Elemente **Retain = True**.

---

## Quelle

- FBs.pdf S. 14 – 15; DBs.pdf S. 16 – 18

---

## HMI

Bedienung über Pop-ups `pop_AA201 … pop_AA203` (siehe `HMI_Popups.md` 2). **Achtung:** Handsollwert `HmiSP` ist dort nur Ausgabe → im Handbetrieb nicht einstellbar (U-107).

**Instanz-DBs DB8/DB9/DB10 (26.09.2026):** zusätzlich DevLimit DBD26 (5.0), DevDelay DBD30 (T#30S), DevStart DBD34, DevTiming DBX38.0, DevFault DBX38.1 – je Ventil einstellbar.
