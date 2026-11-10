# LFA01 — Bausteine im TIA-Editor anlegen

Die UDTs (`typAI`, `typAI_PA`, `typValveOnOff`, `typValveCtrl`, `typDrive`) und der
globale DB `Measurements` sind bereits über die externe Quelle erzeugt und bleiben
unverändert. Die externe Quelldatei kann gelöscht werden.

Für jeden Baustein unten:

1. **Program blocks → Add new block → Function**
2. Name eintragen, **Language: SCL**, OK
3. Oben in der Schnittstellentabelle die Parameter anlegen (Tabelle „Schnittstelle")
4. Den Code unten in den Editorbereich kopieren

---

## 1 — FC `Scale`

**Rückgabewert:** in der Zeile `Return` den Datentyp auf `Real` setzen.

**Schnittstelle**

| Abschnitt | Name | Datentyp |
|---|---|---|
| Input | Raw | Int |
| Input | RangeMin | Real |
| Input | RangeMax | Real |
| Temp | r | Real |

**Code**

```
// Converts a raw SM 331 value into engineering units.
// 4..20 mA gives 0..27648 over the nominal range.

#r := INT_TO_REAL(#Raw);

// clamp so that an under- or overrange value never produces nonsense
IF #r < 0.0 THEN
    #r := 0.0;
END_IF;

IF #r > 27648.0 THEN
    #r := 27648.0;
END_IF;

#Scale := #RangeMin + (#RangeMax - #RangeMin) * #r / 27648.0;
```

---

## 2 — FC `ProcessAI`

**Rückgabewert:** `Void`

**Schnittstelle**

| Abschnitt | Name | Datentyp |
|---|---|---|
| Input | Raw | Int |
| InOut | M | "typAI" |

Beim Datentyp `"typAI"` einfach `typAI` tippen, TIA schlägt den UDT vor.

**Code**

```
// One block for every hardwired measurement: scaling, wire break
// detection and limit monitoring, written into the shared DB.

#M.Raw := #Raw;

// 32767 = open circuit / overflow, strongly negative = below 3.6 mA
#M.Fault := (#Raw >= 32512) OR (#Raw <= -4608);

#M.Value := "Scale"(Raw      := #Raw,
                    RangeMin := #M.RangeMin,
                    RangeMax := #M.RangeMax);

#M.AlarmHH := (#M.Value >= #M.LimitHH) AND NOT #M.Fault;
#M.AlarmH  := (#M.Value >= #M.LimitH)  AND NOT #M.Fault;
#M.AlarmL  := (#M.Value <= #M.LimitL)  AND NOT #M.Fault;
#M.AlarmLL := (#M.Value <= #M.LimitLL) AND NOT #M.Fault;
```

---

## 3 — FC `ProcessAI_PA`

**Rückgabewert:** `Void`

**Schnittstelle**

| Abschnitt | Name | Datentyp |
|---|---|---|
| Input | Value | Real |
| Input | Status | Byte |
| InOut | M | "typAI_PA" |

**Code**

```
// Same job for a PROFIBUS PA measurement. The device already delivers
// the value as an IEEE-754 float in engineering units, so there is
// nothing to scale - only the status byte has to be evaluated.

#M.Value  := #Value;
#M.Status := #Status;

// PA profile: quality is coded in the two most significant bits,
// 2#10xxxxxx = GOOD
#M.Good  := (#Status AND B#16#C0) = B#16#80;
#M.Fault := NOT #M.Good;

#M.AlarmHH := (#M.Value >= #M.LimitHH) AND #M.Good;
#M.AlarmH  := (#M.Value >= #M.LimitH)  AND #M.Good;
#M.AlarmL  := (#M.Value <= #M.LimitL)  AND #M.Good;
#M.AlarmLL := (#M.Value <= #M.LimitLL) AND #M.Good;
```

---

## 4 — FC `InitMeasurements`

**Rückgabewert:** `Void`, keine Parameter. Wird einmalig aus OB100 aufgerufen.

Die Grenzwerte sind Vorschläge. `CL201.LimitLL` ist der Trockenlaufschutz —
den bitte am realen Tank prüfen.

**Code**

```
// ---- flow after the pumps, 0..5 l/s ----
"Measurements".CF203.RangeMin := 0.0;
"Measurements".CF203.RangeMax := 5.0;
"Measurements".CF203.LimitHH  := 4.8;
"Measurements".CF203.LimitH   := 4.5;
"Measurements".CF203.LimitL   := 0.2;
"Measurements".CF203.LimitLL  := 0.05;

// ---- tank BB001 level, 0..100 % ----
"Measurements".CL201.RangeMin := 0.0;
"Measurements".CL201.RangeMax := 100.0;
"Measurements".CL201.LimitHH  := 95.0;
"Measurements".CL201.LimitH   := 85.0;
"Measurements".CL201.LimitL   := 20.0;
"Measurements".CL201.LimitLL  := 10.0;   // dry running protection

// ---- pressure after the pumps, 0..6 bar ----
"Measurements".CP201.RangeMin := 0.0;
"Measurements".CP201.RangeMax := 6.0;
"Measurements".CP201.LimitHH  := 5.5;
"Measurements".CP201.LimitH   := 5.0;
"Measurements".CP201.LimitL   := 0.3;
"Measurements".CP201.LimitLL  := 0.1;

// ---- temperatures ----
"Measurements".CT201.RangeMin := 0.0;
"Measurements".CT201.RangeMax := 60.0;
"Measurements".CT201.LimitHH  := 55.0;
"Measurements".CT201.LimitH   := 50.0;
"Measurements".CT201.LimitL   := 5.0;
"Measurements".CT201.LimitLL  := 2.0;

"Measurements".CT202.RangeMin := 0.0;
"Measurements".CT202.RangeMax := 60.0;
"Measurements".CT202.LimitHH  := 55.0;
"Measurements".CT202.LimitH   := 50.0;
"Measurements".CT202.LimitL   := 5.0;
"Measurements".CT202.LimitLL  := 2.0;

"Measurements".CT203.RangeMin := 0.0;
"Measurements".CT203.RangeMax := 30.0;
"Measurements".CT203.LimitHH  := 28.0;
"Measurements".CT203.LimitH   := 25.0;
"Measurements".CT203.LimitL   := 3.0;
"Measurements".CT203.LimitLL  := 1.0;

"Measurements".CT204.RangeMin := 0.0;
"Measurements".CT204.RangeMax := 60.0;
"Measurements".CT204.LimitHH  := 55.0;
"Measurements".CT204.LimitH   := 50.0;
"Measurements".CT204.LimitL   := 5.0;
"Measurements".CT204.LimitLL  := 2.0;

// ---- PROFIBUS PA measurements ----
// CF204 is the controlled variable of the flow loop, unit l/min
"Measurements".CF204.LimitHH := 55.0;
"Measurements".CF204.LimitH  := 50.0;
"Measurements".CF204.LimitL  := 2.0;
"Measurements".CF204.LimitLL := 0.5;

"Measurements".CP202.LimitHH := 5.5;
"Measurements".CP202.LimitH  := 5.0;
"Measurements".CP202.LimitL  := 0.3;
"Measurements".CP202.LimitLL := 0.1;

"Measurements".CP203.LimitHH := 5.5;
"Measurements".CP203.LimitH  := 5.0;
"Measurements".CP203.LimitL  := 0.3;
"Measurements".CP203.LimitLL := 0.1;
```

---

## 5 — FC `ReadMeasurements`

**Rückgabewert:** `Void`, keine Parameter. Wird zyklisch aus OB35 aufgerufen.

**Code**

```
// Reads the peripheral area and hands every channel to the common
// processing block.

// binary input on the CPU onboard DI - inside the process image
"Measurements".CL101_High := "LFA01CL101_High";

// SM 331 AI 8x12Bit, slot 4, addresses 256..271
// above 127 -> outside the process image -> direct peripheral access
"ProcessAI"(Raw := "LFA01CF203_Raw":P, M := "Measurements".CF203);
"ProcessAI"(Raw := "LFA01CL201_Raw":P, M := "Measurements".CL201);
"ProcessAI"(Raw := "LFA01CP201_Raw":P, M := "Measurements".CP201);
"ProcessAI"(Raw := "LFA01CT201_Raw":P, M := "Measurements".CT201);
"ProcessAI"(Raw := "LFA01CT202_Raw":P, M := "Measurements".CT202);
"ProcessAI"(Raw := "LFA01CT203_Raw":P, M := "Measurements".CT203);
"ProcessAI"(Raw := "LFA01CT204_Raw":P, M := "Measurements".CT204);

// PROFIBUS PA measurements follow as soon as the addresses of
// CF204, CP202 and CP203 are known:
//
// "ProcessAI_PA"(Value  := "LFA01CF204_Value":P,
//                Status := "LFA01CF204_Status":P,
//                M      := "Measurements".CF204);
```

---

## Reihenfolge

`Scale` zuerst anlegen, dann `ProcessAI` (ruft `Scale` auf), dann der Rest.
Sonst meldet der Editor einen unbekannten Baustein.

## Aufrufe

- **OB100 (Startup):** `"InitMeasurements"();`
- **OB35 (Cyclic interrupt 100 ms):** `"ReadMeasurements"();`

Beide OBs über *Add new block → Organization block* anlegen.
Zusätzlich leere **OB82, OB85, OB86, OB121, OB122** anlegen — ohne die geht die
CPU bei jedem Bus- oder Peripheriefehler in STOP.
