# 13 – FB5 „Sequence“ erklärt (Ablaufkette / Schrittkette)

> Teil der Bausteinreihe in `_Program_Explanation` (Einstieg: `Program_Overview.md`).
> Grundlage: TIA-Druck `Program-Modules(Print)_2026_10_09` (FBs.pdf, FB5 Zeile 0001 – 0273, inkl. Zeile 0174 `cmdRoute … <= 75`, U-128). Doku `FB5_Sequence.md`, `HMI_Screen3_Sequence.md`.
> Zeilennummern = TIA-Editor.

---

## 1. Aufgabe in einem Satz

FB5 ist die **Ablaufsteuerung**: Auf START schaltet er alle Geräte auf Automatik, öffnet den Förderweg, startet AP201 und AP202, lässt den Regler den Durchfluss CF204 auf den Sollwert bringen, **hält** ihn eine Zeit lang und fährt danach alles **in der richtigen Reihenfolge** wieder herunter – mit Zeitüberwachung und Fehlercode in jedem Schritt.

FB5 schaltet **nichts direkt** an der Hardware. Er gibt nur **Befehle** an die Gerätebausteine (FB1, FB2, FB3, FB4) über DB2 / DB13 – die führen sie in Automatik aus.

```
              FB5 Sequence  (Wer? Was? Wann?)
                    │  SeqOpen / SeqSP / SeqStart / HmiAuto / FlowControl.Auto + SP
                    ▼
     FB1 ×5      FB2 ×3       FB3 ×2        FB4
   Auf/Zu-V.   Stellventile   Pumpen      Regler
                    │
                    ▼  Rückmeldungen Opened/Closed/Running/Fault/InTolerance
              FB5 entscheidet über den nächsten Schritt
```

---

## 2. Aufruf

`OB1` Network 4 – jeden Zyklus, ohne Bedingung, **nach** FC6 (Freigaben) und **vor** den Gerätebausteinen (NW5 – 14). Instanz-DB **DB14 „Sequence_DB“**.

Warum vor den Geräten? Die Befehle, die FB5 in diesem Zyklus setzt (z. B. `HmiAuto`, `SeqOpen`), werden von FB1/FB2/FB3 **im selben Zyklus** ausgeführt.

OB100 Network 3 setzt bei jedem Anlauf `"Sequence_DB".Step := 0` → nach STOP → RUN steht die Kette immer in Ruhe.

---

## 3. Block Interface

**Kein Input, kein Output, kein InOut.** FB5 greift **global** auf DB2 „Devices“ und DB13 „FlowControl_CF204“ zu. Alles, was er sich merkt oder was das HMI einstellt, sind **Statics** in DB14.

| Gruppe | Static | Default | Wozu |
|---|---|---|---|
| **HMI-Tasten** | `HmiStart`, `HmiStop`, `HmiReset` | false | START / STOP / ACKNOWLEDGE (Bild Sequence), Impuls – am Ende gelöscht |
| **HMI-Einstellung** | `LoopMode` | false | ON = nach Schritt 90 wieder von vorn (bis STOP) |
| | `FlowSP` | 50.0 | Durchflusssollwert in % für den Regler |
| | `HoldTime` | T#15S | wie lange der Durchfluss gehalten wird |
| **Zustand** | `Step` | 0 | aktueller Schritt (Anzeige + Textliste SequenceSteps) |
| | `StepPrev`, `StepStart` | – | für die Zeitmessung „seit wann in diesem Schritt“ |
| | `StepTime` | – | Zeit im aktuellen Schritt (Anzeige „Time in step“) |
| | `Active` | – | Kette läuft (Step ≠ 0) |
| | `StopReq` | – | STOP wurde gedrückt → keine Wiederholung im LoopMode |
| | `Fault`, `FaultCode` | – | Störung + Code (Textliste SequenceFaults) |
| **Parameter** | `SpeedAP201` | 60.0 | feste Drehzahl AP201 in % |
| | `TimeoutValves` / `TimeoutPumps` / `TimeoutSettle` | 30 s / 20 s / 120 s | max. Wartezeiten |
| | `RouteAA101 … RouteAA107` | nur **AA102 = true** | welche Auf/Zu-Ventile zum Förderweg gehören |
| | `RouteSP_AA201/202/203` | **100 / 0 / 100** % | Stellung der Stellventile im Förderweg |
| **Hilfsbits** | `LoopAutoOld` | – | Flankenmerker Regler-AUTO (Betrieb ohne Sequenz) |
| | `DispRunning`, `DispStopped` | – | Statustexte RUNNING / STOPPED im Bild Sequence |
| **Temp** | `now`, `allAuto`, `routeOpen`, `allClosed`, `devFault`, `cmdRoute`, `cmdAP201`, `cmdAP202` | – | jeden Zyklus neu berechnet |

**Warum keine Inputs/Outputs?** Eine Ablaufkette ist **projektspezifisch** (es gibt sie genau einmal) – sie kennt alle Geräte beim Namen. Parameter würden nichts verallgemeinern (gleicher Gedanke wie bei FC6/FC7). Die Einstellwerte sind Statics, damit das HMI sie direkt in DB14 schreiben kann und sie remanent bleiben.

**Förderweg** (aus den Route-Defaults): Tank → AA004 → AA007 → **AP201** → AA010 → **AA102** → AA013 → **AP202** → AA014 → AA016 → **AA201 (100 %)** → **AA203 (100 %)** → AA003 → Tank. AA202 (0 %) und AA101/104/106/107 bleiben zu.

---

## 4. Die Schritte

| Schritt | Text | Befehle aktiv | weiter, wenn … | Timeout → |
|---|---|---|---|---|
| **0** | Idle | – | START und kein Fault | – |
| **10** | Devices to auto | HmiAuto an alle 10 Geräte | alle in Automatik | 5 s → Fault 10, **Schritt 0** |
| **20** | Open route | Weg | Weg offen (Auf/Zu-Ventile) | 30 s → Fault 20, **Schritt 80** |
| **30** | Start AP201 | Weg + AP201 | AP201 läuft | 20 s → Fault 30, **Schritt 70** |
| **40** | Start AP202 | Weg + AP201 + AP202 + Regler AUTO | AP202 läuft | 20 s → Fault 40, **Schritt 70** |
| **50** | Wait for tolerance | wie 40 | Durchfluss im Toleranzband | 120 s → Fault 50, **Schritt 70** |
| **60** | Hold | wie 40 | `HoldTime` (15 s) abgelaufen → 70; Band verlassen → **zurück 50** | – |
| **70** | Stop AP202 | Weg + AP201 | AP202 steht | 20 s → Fault 70, Schritt 75 |
| **75** | Stop AP201 | Weg | AP201 steht | 20 s → Fault 75, Schritt 80 |
| **80** | Close route | – | alle Auf/Zu-Ventile zu | 30 s → Fault 80, **Schritt 0** |
| **90** | Finished | – | LoopMode & kein STOP & kein Fault → **20**, sonst **0** | – |

**Abschaltreihenfolge** 70 → 75 → 80: erst AP202 aus (er darf laut FC6 nur laufen, wenn AP201 läuft), dann AP201, dann erst den Weg schließen – keine Pumpe läuft gegen geschlossene Ventile (seit 05.10.2026: Weg bleibt bis 75 offen, B1/U-128).

**Fehler führen nie direkt in Schritt 0,** sondern (ab Schritt 20) immer in die geordnete Abschaltung 70 / 80 – die Anlage wird sauber heruntergefahren.

---

## 5. Programminhalt

### 5.1 Zeile 0015 – 0016: Schrittzeit

```scl
#now := TIME_TCK();
#StepTime := #now - #StepStart;     // wie lange schon im aktuellen Schritt
```
`StepStart` wird ganz unten (5.8) gesetzt, sobald sich der Schritt ändert. Prinzip wie die Stoppuhr in FB1/FB2.

### 5.2 Zeile 0019 – 0038: Zusammenfassungen (Temps)

```scl
#allAuto := "Devices".AA101.AutoMode AND … AND "Devices".AP202.AutoMode;   // alle 10 Geräte in Auto

#routeOpen := ((#RouteAA101 AND "Devices".AA101.Opened) OR (NOT #RouteAA101 AND "Devices".AA101.Closed))
          AND … (gleich für AA102, AA104, AA106, AA107);

#allClosed := "Devices".AA101.Closed AND … AND "Devices".AA107.Closed;

#devFault := "Devices".AP201.Fault OR "Devices".AP202.Fault
          OR "Devices".AA201.Fault OR "Devices".AA202.Fault OR "Devices".AA203.Fault;
```
`routeOpen` pro Ventil: **gehört es zum Weg → muss offen sein, sonst → muss zu sein.** Ein Ventil im Zwischenzustand (Moving) erfüllt keins von beidem. Die Stellventile prüft `routeOpen` nicht – deren Stellung sichert FC6 über `Readback > 5 %` (sonst keine Pumpenfreigabe → Schritt 30 läuft in den Timeout).

Diese Werte werden **einmal oben** berechnet und dann in mehreren Schritten benutzt – das hält die Schritte kurz.

### 5.3 Zeile 0043 – 0046: STOP vom Bediener

```scl
IF #HmiStop AND #Step >= 10 AND #Step <= 60 THEN
  #StopReq := TRUE;     // merkt: „Bediener wollte stoppen“ → keine Wiederholung
  #Step := 70;          // geordnet herunterfahren
END_IF;
```
Ab Schritt 70 wird STOP ignoriert – die Kette fährt dann ohnehin schon herunter.

### 5.4 Zeile 0051 – 0063: Überwachung während des Laufs

```scl
IF #Step >= 20 AND #Step <= 60 THEN
  IF NOT #allAuto OR #devFault THEN      // Gerät von Hand umgeschaltet oder gestört
    #Fault := TRUE;
    #FaultCode := 100 + #Step;           // 120, 130, 140, 150, 160
    #Step := 70;
  END_IF;
END_IF;

IF (#Step = 50 OR #Step = 60) AND NOT ("Devices".AP201.Running AND "Devices".AP202.Running) THEN
  #Fault := TRUE;
  #FaultCode := 200 + #Step;             // 250, 260: eine Pumpe ist ausgefallen
  #Step := 70;
END_IF;
```
Diese Prüfungen stehen **vor** dem CASE und gelten damit für **mehrere Schritte** gleichzeitig. Der FaultCode verrät, **in welchem Schritt** es passiert ist (100 + Schritt). Beispiel: Ein Bediener schaltet AA201 während Schritt 50 auf MANUAL → Fault **150** „device fault / mode change in step 50“.

### 5.5 Zeile 0066 – 0165: die Schritte (CASE)

```scl
CASE #Step OF
  0:  IF #HmiReset THEN #Fault := FALSE; #FaultCode := 0; END_IF;    // quittieren nur in Ruhe
      IF #HmiStart AND NOT #Fault THEN #StopReq := FALSE; #Step := 10; END_IF;

  10: IF #allAuto THEN #Step := 20;
      ELSIF #StepTime > T#5S THEN #Fault := TRUE; #FaultCode := 10; #Step := 0; END_IF;

  20: IF #routeOpen THEN #Step := 30;
      ELSIF #StepTime > #TimeoutValves THEN … #FaultCode := 20; #Step := 80; END_IF;

  30: IF "Devices".AP201.Running THEN #Step := 40;
      ELSIF #StepTime > #TimeoutPumps THEN … #FaultCode := 30; #Step := 70; END_IF;

  40: IF "Devices".AP202.Running THEN #Step := 50;
      ELSIF #StepTime > #TimeoutPumps THEN … #FaultCode := 40; #Step := 70; END_IF;

  50: IF "FlowControl_CF204".InTolerance THEN #Step := 60;
      ELSIF #StepTime > #TimeoutSettle THEN … #FaultCode := 50; #Step := 70; END_IF;

  60: IF NOT "FlowControl_CF204".InTolerance THEN #Step := 50;     // Band verlassen
      ELSIF #StepTime >= #HoldTime THEN #Step := 70; END_IF;       // gehalten

  70: IF NOT "Devices".AP202.Running THEN #Step := 75;
      ELSIF #StepTime > #TimeoutPumps THEN … #FaultCode := 70; #Step := 75; END_IF;

  75: IF NOT "Devices".AP201.Running THEN #Step := 80;
      ELSIF #StepTime > #TimeoutPumps THEN … #FaultCode := 75; #Step := 80; END_IF;

  80: IF #allClosed THEN #Step := 90;
      ELSIF #StepTime > #TimeoutValves THEN … #FaultCode := 80; #Step := 0; END_IF;

  90: IF #LoopMode AND NOT #StopReq AND NOT #Fault THEN #Step := 20; ELSE #Step := 0; END_IF;

  ELSE #Step := 0;          // ungültiger Schritt (z. B. von Hand verstellt) → Ruhe
END_CASE;
```

Jeder Schritt hat dasselbe Muster: **„Ziel erreicht? → nächster Schritt. Sonst: zu lange gewartet? → Fehler + Ausweg.“**

Wichtig: In jedem Zyklus wird **genau ein** Zweig des CASE ausgeführt. Ein Schrittwechsel wirkt also erst im **nächsten** Zyklus (dann ist der neue Schritt dran).

### 5.6 Zeile 0174 – 0209: Befehle aus dem Schritt ableiten

```scl
#cmdRoute := #Step >= 20 AND #Step <= 75;   // Weg offen (seit 05.10.2026 bis 75)
#cmdAP201 := #Step >= 30 AND #Step <= 70;   // AP201 an
#cmdAP202 := #Step >= 40 AND #Step <= 60;   // AP202 an

IF #Step = 10 THEN                          // alle Geräte auf Automatik „drücken“
  "Devices".AA101.HmiAuto := TRUE;  …  "Devices".AP202.HmiAuto := TRUE;
END_IF;

"Devices".AA101.SeqOpen := #cmdRoute AND #RouteAA101;   // … für alle 5 Auf/Zu-Ventile

IF #cmdRoute THEN
  "Devices".AA201.SeqSP := #RouteSP_AA201;  // 100 %
  "Devices".AA202.SeqSP := #RouteSP_AA202;  //   0 %
  "Devices".AA203.SeqSP := #RouteSP_AA203;  // 100 %
ELSE
  … := 0.0;                                 // alle zu
END_IF;
```

**Grundidee: Befehle hängen nur vom Schritt ab** (Bereich von … bis), nicht davon, wie man in den Schritt kam. Das macht die Kette übersichtlich:

| Schritt | 0 | 10 | 20 | 30 | 40 | 50 | 60 | 70 | 75 | 80 | 90 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| cmdRoute | | | ■ | ■ | ■ | ■ | ■ | ■ | ■ | | |
| cmdAP201 | | | | ■ | ■ | ■ | ■ | ■ | | | |
| cmdAP202 | | | | | ■ | ■ | ■ | | | | |

`HmiAuto := TRUE` ist derselbe Weg wie die AUTO-Taste im Pop-up – FB5 „drückt“ die Taste für den Bediener. Die Gerätebausteine löschen das Bit nach der Auswertung wieder.

### 5.7 Zeile 0214 – 0255: Pumpen, Regler, Regler-AUTO ohne Sequenz

```scl
"Devices".AP201.SeqStart := #cmdAP201;
"Devices".AP201.SeqSpeed := #SpeedAP201;                  // fest 60 %
"Devices".AP202.SeqStart := #cmdAP202
    OR (NOT #Active AND "FlowControl_CF204".Auto AND "Devices".AP201.Running);
// AP202.SeqSpeed kommt NICHT von hier, sondern vom Regler FB4 (OB35)

IF #Active THEN
  "FlowControl_CF204".Auto := #cmdAP202;                  // Regler AUTO in 40 … 60
  "FlowControl_CF204".SP := #FlowSP;                      // Sollwert aus Bild Sequence
END_IF;
```

**Betrieb ohne Sequenz (Zeile 0214 – 0240, nur wenn `NOT #Active`):** Schaltet der Bediener im Bild **Control** den Regler auf AUTO, nimmt FB5 AP202 mit:

| Ereignis | FB5 macht |
|---|---|
| Regler AUTO (steigende Flanke) | AP202 → Automatik (`HmiAuto`) und Start, sobald AP201 läuft |
| Regler MANUAL (fallende Flanke) | AP202 → Hand, **Handdrehzahl = aktuelle Drehzahl** (stoßfrei) |
| AP202 im Pop-up auf MANUAL | Regler → MAN |
| solange Regler AUTO | `HmiSpeed` von AP202 wird nachgeführt |

Flanken werden mit `LoopAutoOld` erkannt (Zeile 0255: Wert für den nächsten Zyklus merken) – gleiches Prinzip wie `TravelPrev` in FB1.

### 5.8 Zeile 0258 – 0272: Buchhaltung und Abschluss

```scl
IF #Step <> #StepPrev THEN       // Schritt hat sich geändert
  #StepStart := #now;            // Stoppuhr für den neuen Schritt starten
  #StepPrev := #Step;
END_IF;

#Active := #Step <> 0;
#DispRunning := #Active AND NOT #Fault;          // Text RUNNING
#DispStopped := NOT #Active AND NOT #Fault;      // Text STOPPED  (sonst ERROR)

#HmiStart := FALSE;  #HmiStop := FALSE;  #HmiReset := FALSE;   // Tasten = Impuls
```

---

## 6. Beispiel: ein kompletter Durchlauf

| Zeit | Schritt | was man sieht |
|---|---|---|
| 0 s | 0 → 10 | START gedrückt; alle „M“ im Bild Sequence werden „A“ |
| ~0,1 s | 20 | AA102 fährt auf, AA201/AA203 → 100 % |
| ~4 s | 30 | AA102 offen; FC6 gibt AP201 frei (AA102 offen, AA201/203 > 5 %) → AP201 startet mit 60 % |
| ~6 s | 40 | AP201 läuft → AP202 startet, Regler AUTO |
| ~8 s | 50 | AP202 läuft → Regler fährt die Drehzahl hoch, Durchfluss steigt |
| ~30 s | 60 | Durchfluss im Band 48 … 52 % → Haltezeit 15 s |
| ~45 s | 70 | AP202 aus |
| ~48 s | 75 | AP201 aus |
| ~50 s | 80 | Weg schließt (AA102 zu, AA201/203 → 0 %) |
| ~54 s | 90 → 0 | fertig (oder bei LoopMode → 20) |

(Zeiten nur zur Veranschaulichung – die echten hängen von Ventilen, Rampen und Reglereinstellung ab.)

---

## 7. Gut zu wissen

- **Fault quittieren** geht nur in Schritt 0 (ACKNOWLEDGE). Solange Fault ansteht, startet START nicht.
- **Geräte von Hand umschalten während des Laufs** = Fault 1xx → geordnetes Abschalten. Gewollt: Hand und Automatik dürfen sich nicht in die Quere kommen.
- **Running = RDY_REF:** Ob das Bit beim Stopp sofort fällt, entscheidet, ob Schritt 70/75 auf den Stillstand der Pumpe warten (Online-Test offen, Review 05.10.2026).
- **Nach STOP → RUN** (OB100): Step := 0, aber `AutoMode` der Geräte bleibt gespeichert (remanent).
- **LoopMode:** Nach Schritt 90 direkt wieder 20 (nicht 10, Geräte sind ja schon in Auto).
- **Erst bei der nächsten Inbetriebnahme testbar,** wenn AP202 (STO) wieder läuft.

---

## 8. Neue SCL-Elemente in FB5

| SCL | Bedeutung | C |
|---|---|---|
| `CASE #Step OF 0: … 10: … ELSE … END_CASE;` | Verzweigung nach Zahlenwert | `switch (Step) { case 0: …; break; … default: … }` (in SCL **ohne** break – es läuft nie in den nächsten Fall) |
| `IF … ELSIF … END_IF;` | „sonst wenn“ | `else if` |
| `"FlowControl_CF204".InTolerance` | Static eines **anderen** Instanz-DBs global lesen | Zugriff auf ein fremdes Struct |
| `#Step >= 20 AND #Step <= 75` | Bereichsabfrage, Ergebnis Bool | `Step >= 20 && Step <= 75` |
| `#FaultCode := 100 + #Step;` | Int-Rechnung | `FaultCode = 100 + Step;` |
| `#Step <> #StepPrev` | Änderung erkennen (Int) | `Step != StepPrev` |
