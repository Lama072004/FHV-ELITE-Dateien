# 10 – FB2 „ValveCtrl“ erklärt (Stellventile AA201 … AA203)

> Teil der Bausteinreihe in `_Program_Explanation` (Einstieg: `Program_Overview.md`).
> Grundlage: TIA-Druck `Program-Modules(Print)_2026_10_09` (FBs.pdf, DBs.pdf), Doku `FB2_ValveCtrl.md`, `UDT4_typValveCtrl.md`. Inbetriebnahme 08.10.2026 (AA202 im Handbetrieb getestet).
> Zeilennummern = Nummerierung des gedruckten Codes; im TIA-Editor können sie um wenige Zeilen abweichen (Leerzeilen).

---

## 1. Aufgabe in einem Satz

FB2 steuert **ein Stellventil mit Stellungsregler Metso/Neles ND9000P am PROFIBUS PA**: Er gibt einen **Stellungssollwert 0 … 100 %** (von der Sequenz oder vom Bediener) mit dem Statusbyte **16#80** aus, liest die **Iststellung** (Readback) zurück und meldet einen **Fehler**, wenn der Readback ungültig ist oder das Ventil seinem Sollwert zu lange nicht folgt.

Unterschied zu FB1: kein Auf/Zu-Befehl und keine Endlagen, sondern ein **analoger Sollwert** und eine **analoge Rückmeldung**.

---

## 2. Aufruf

`OB1` Network 10 … 12, jeden Zyklus, ohne Bedingung, **nach** FB5 (Sollwert der Sequenz wirkt im selben Zyklus).

| Parameter | AA201 (DB8) | AA202 (DB9) | AA203 (DB10) |
|---|---|---|---|
| Readback / RB_Status | %ID272:P / %IB276:P | %ID279:P / %IB283:P | %ID286:P / %IB290:P |
| PosD / PosD_Status | %IB277:P / %IB278:P | %IB284:P / %IB285:P | %IB291:P / %IB292:P |
| SeqSP | "Devices".AA201.SeqSP | "Devices".AA202.SeqSP | "Devices".AA203.SeqSP |
| Interlock | "AlwaysTRUE" (M0.0) | "AlwaysTRUE" | "AlwaysTRUE" |
| V (InOut) | "Devices".AA201 (DB2.DBX10.0) | "Devices".AA202 (DB2.DBX40.0) | "Devices".AA203 (DB2.DBX70.0) |
| SP / SP_Status | %QD256:P / %QB260:P | %QD261:P / %QB265:P | %QD266:P / %QB270:P |

Alle Adressen > 127 → außerhalb des Prozessabbilds → `:P`.

---

## 3. Block Interface

| Bereich | Name | Typ | Wozu |
|---|---|---|---|
| Input | `Readback` | Real | Iststellung 0 … 100 % vom ND9000P (PA-Wert, 4 Byte IEEE-754) |
| Input | `RB_Status` | Byte | PA-Statusbyte zum Readback (GOOD = 2#10xx xxxx) |
| Input | `PosD`, `PosD_Status` | Byte | diskrete Stellung (auf/zu/zwischen) + Status – **nur gespiegelt**, nicht ausgewertet |
| Input | `SeqSP` | Real | Sollwert der Sequenz (FB5: 100 % bzw. 0 %) |
| Input | `SeqAutoReq`, `SeqManReq` | Bool | Programm schaltet Auto/Hand – vorgesehen, **nicht beschaltet** |
| Input | `Interlock` | Bool | TRUE = Stellen erlaubt; fehlt er → Sollwert 0 % (zu). Zurzeit AlwaysTRUE |
| Output | `SP` | Real | Sollwert zum Gerät |
| Output | `SP_Status` | Byte | Statusbyte zum Gerät, immer **16#80** |
| InOut | `V` (`typValveCtrl`) | UDT | Zeiger auf den Ventilbereich in DB2: HMI-Bedienung rein, Status/Fault raus |
| Static | `DevLimit` | Real 5.0 | zulässige Abweichung Soll/Ist in % |
| Static | `DevDelay` | Time T#30S | wie lange die Abweichung bestehen darf |
| Static | `DevStart` | Time | Zeitpunkt, ab dem die Abweichung zu groß ist (Stoppuhr) |
| Static | `DevTiming` | Bool | „Stoppuhr läuft“ – Flankenmerker |
| Static | `DevFault` | Bool | Abweichungsfehler |
| Temp | `now` | Time | `TIME_TCK()` dieses Zyklus |
| Temp | `rbBad` | Bool | Readback-Status nicht GOOD |

**Warum Statics?** `DevStart` und `DevTiming` müssen von Zyklus zu Zyklus erhalten bleiben – genau dafür braucht es einen FB mit Instanz-DB. `DevLimit` / `DevDelay` sind **Parameter je Ventil**, im Instanz-DB änderbar (z. B. DB9.DBD26 für AA202).

**Wichtige Elemente in DB2 (`typValveCtrl`):** `SP`, `SP_Status`, `Readback`, `RB_Status`, `AutoMode`, `HmiAuto`, `HmiMan`, **`HmiSP`** (Handsollwert aus dem E/A-Feld), `SeqSP`, `Deviation`, `Fault`, `ManualMode`, `InterlockMissing`.

---

## 4. Programminhalt

### 4.1 Zeile 0012 – 0020: Zeit holen, Rückmeldung spiegeln

```scl
#now := TIME_TCK();
#V.Readback := #Readback;        // Iststellung → HMI, FC6
#V.RB_Status := #RB_Status;
#V.PosD := #PosD;
#V.PosD_Status := #PosD_Status;
#V.SeqSP := #SeqSP;
#V.Interlock := #Interlock;
```
`V.Readback` ist der Wert, den **FC6** für die Pumpenfreigabe (`> 5.0`) und das **Overview** für Anzeige und Farbe (0 / 1 … 110) benutzen.

### 4.2 Zeile 0023: Qualität des Readbacks

```scl
#rbBad := (#RB_Status AND BYTE#2#1100_0000) <> BYTE#2#1000_0000;
```
Wie in FC3: Die oberen zwei Bits des PA-Statusbytes sind die Qualität (00 BAD, 01 UNCERTAIN, 10 GOOD). `AND 16#C0` blendet den Rest aus. Alles außer GOOD → `rbBad = TRUE`. **Strenger als FC3:** dort gilt UNCERTAIN noch als brauchbar, hier nicht.

In C: `rbBad = (rbStatus & 0xC0) != 0x80;`

### 4.3 Zeile 0026 – 0031: Betriebsart (wie FB1)

```scl
IF #V.HmiAuto OR #SeqAutoReq THEN #V.AutoMode := TRUE;  END_IF;
IF #V.HmiMan  OR #SeqManReq  THEN #V.AutoMode := FALSE; END_IF;
```
SR-Verhalten, Hand gewinnt. `HmiAuto` kommt vom Pop-up oder von FB5 Schritt 10.

### 4.4 Zeile 0034 – 0038: Sollwert wählen

```scl
IF #V.AutoMode THEN
    #V.SP := #SeqSP;       // Auto: FB5 (100 % im Förderweg, sonst 0 %)
ELSE
    #V.SP := #V.HmiSP;     // Hand: Wert aus dem E/A-Feld „Manual SP“
END_IF;
```
**Unterschied zu FB1:** In Hand braucht es **keine gespeicherte Tastenlogik** – `HmiSP` ist ein **Wert**, den das E/A-Feld direkt in DB2 schreibt und der dort stehen bleibt (remanent). Deshalb gibt es im Pop-up nur AUTO / MANUAL als Tasten.

### 4.5 Zeile 0041 – 0046: Begrenzen auf 0 … 100 %

Schutz gegen Fehleingaben (z. B. 150 % oder −10 % im E/A-Feld). Die Begrenzung wirkt auf `SP`, nicht auf `HmiSP` – im E/A-Feld bleibt die Fehleingabe sichtbar, ausgegeben werden 100 bzw. 0 %.

### 4.6 Zeile 0049 – 0051: Verriegelung

```scl
IF NOT #Interlock THEN #V.SP := 0.0; END_IF;
```
Steht **nach** der Sollwertwahl → gewinnt immer. Wirkung: Ventil fährt **zu**. Zurzeit AlwaysTRUE → ohne Wirkung.

### 4.7 Zeile 0053 – 0054: Statusbyte und Abweichung

```scl
#V.SP_Status := BYTE#2#1000_0000;     // GOOD (= 16#80)
#V.Deviation := #V.SP - #V.Readback;  // Anzeige im Pop-up
```
**Warum 16#80?** Im PA-Profil wird auch ein **Sollwert** mit Statusbyte übertragen. Der ND9000P übernimmt den Sollwert **nur bei Status GOOD** (Kommentar im Code, Handbuch ND9000P). Steht dort 16#00 (z. B. nach einem Neustart, bevor FB2 läuft), ignoriert der Stellungsregler den Sollwert.

### 4.8 Zeile 0057 – 0067: Abweichungsüberwachung und Fault

```scl
IF NOT #rbBad AND ABS(#V.Deviation) > #DevLimit THEN   // Abweichung > 5 %
    IF NOT #DevTiming THEN                              // gerade erst entstanden
        #DevTiming := TRUE;
        #DevStart := #now;                              // Stoppuhr starten
    END_IF;
ELSE
    #DevTiming := FALSE;                                // wieder im Band → Stoppuhr aus
END_IF;
#DevFault := #DevTiming AND (#now - #DevStart >= #DevDelay);   // > 30 s → Fehler

#V.Fault := #rbBad OR #DevFault;
```

| Zeile | Was |
|---|---|
| 0057 | Abweichung zählt nur bei **gültigem** Readback (bei `rbBad` ist der Wert nicht vertrauenswürdig – dann meldet `rbBad` selbst) |
| 0058 – 0061 | Stoppuhr **einmal** starten (Flanke über `DevTiming`) |
| 0063 | Abweichung wieder ≤ 5 % → zurücksetzen |
| 0065 | Fehler, wenn die Abweichung **länger als 30 s** besteht – **nicht speichernd**, geht von selbst, sobald das Ventil folgt |
| 0067 | `Fault` = Readback ungültig **oder** Abweichungsfehler → Pop-up „VALVE FAULT“, Overview „!“, FC7 Meldung 6 / 7 / 8 |

`ABS()` = Betrag (C: `fabsf()`), damit „zu weit offen“ und „zu weit zu“ gleich behandelt werden.

**Beispiel Inbetriebnahme 08.10.2026 (AA202):** Manual SP 10 %, Position 18,1 % → Deviation **−8,1 %** → |8,1| > 5 → Stoppuhr läuft. Das Ventil fährt aber Richtung 10 % → nach wenigen Sekunden < 5 % → Stoppuhr aus, **kein** Fehler. Bliebe es 30 s bei 18 % stehen → VALVE FAULT.

**Warum 30 s statt 15 s wie bei FB1?** Stellventile fahren langsam und regeln am Ende fein ein; jeder große Sollwertsprung erzeugt zunächst eine große Abweichung.

### 4.9 Zeile 0070 – 0079: HMI-Bits, Ausgänge, Taster löschen

```scl
#V.ManualMode := NOT #V.AutoMode;         // E/A-Feld „Manual SP“ nur in Hand sichtbar
#V.InterlockMissing := NOT #Interlock;    // „INTERLOCKED“
#SP := #V.SP;                             // → %QD:P → PA → ND9000P
#SP_Status := #V.SP_Status;               // → %QB:P (16#80)
#V.HmiAuto := FALSE;                      // Tastimpuls
#V.HmiMan := FALSE;
```
`HmiSP` wird **nicht** gelöscht – es ist ein Wert, kein Taster.

---

## 5. Zusammenspiel

```
FB5 (Schritt 20 … 75) ── SeqSP 100 / 0 % ──► FB2 ──► SP + 16#80 ──► PA ──► ND9000P
HMI Pop-up ── HmiSP / AUTO / MANUAL ──────► FB2
ND9000P ── Readback + Status ──► FB2 ──► DB2: Readback, Deviation, Fault
                                              │
             FC6: Readback > 5 % → Pumpenfreigabe AP201 / AP202
             FC7: Fault → Meldung 6 / 7 / 8
             HMI: Anzeige %, Farbe grau/grün, „!“
```

---

## 6. Gut zu wissen

- **Umschalten Auto → Hand ist nicht stoßfrei:** In Hand gilt sofort der zuletzt eingegebene `HmiSP` (z. B. 0 %), auch wenn die Sequenz das Ventil gerade auf 100 % hatte. Folge im Betrieb: Ventil fährt zu → FC6 nimmt die Pumpenfreigabe weg → Pumpe stoppt (sicher, aber evtl. überraschend). Abhilfe (optional): in Auto `HmiSP` nachführen (`#V.HmiSP := #V.SP;`) – dann übernimmt Hand den aktuellen Wert.
- **Kein Laufzeitfehler wie bei FB1** – stattdessen Abweichungsüberwachung (5 % / 30 s).
- **PosD** wird nur gespiegelt (U-91): Die Abweichung über den Readback ist aussagekräftiger.
- **Nach dem Anlauf:** FB2 läuft sofort (keine Freigabe M0.2 mehr) → ein Stellventil im Handbetrieb fährt gleich wieder auf seinen remanenten `HmiSP`.
- **Datenkonsistenz (U-125):** Sollwert (4 Byte) und Status (1 Byte) werden mit zwei einzelnen `:P`-Zugriffen geschrieben; bei der Inbetriebnahme ohne Auffälligkeit.

---

## 7. SCL-Sprachelemente in FB2 (mit C-Vergleich)

| SCL | Bedeutung | C |
|---|---|---|
| `// Text` | Kommentar bis Zeilenende | `// Text` |
| `#name` | **lokale** Variable des Bausteins (Input, Output, InOut, Static, Temp) | `name` (Parameter/Member) |
| `"Name"` | **globale** Variable (PLC-Tag, DB) | globale Variable |
| `#V.Readback` | Element einer Struktur (UDT) | `V->Readback` (InOut = Zeiger) |
| `:=` | Zuweisung | `=` |
| `=` / `<>` | Vergleich gleich / ungleich | `==` / `!=` |
| `<` `>` `>=` | Vergleich | gleich |
| `AND` `OR` `NOT` | bei Bool: logisch; bei Byte/Word: **bitweise** | `&&` `\|\|` `!` bzw. `&` `\|` `~` |
| `BYTE#2#1100_0000` | Byte-Konstante **binär** (seit 09.10.2026, T-39; `_` nur zur Lesbarkeit) – gleich `B#16#C0` | `0xC0` (uint8) |
| `0.0`, `100.0` | Real-Konstante (Punkt Pflicht, sonst Int) | `0.0f` |
| `T#30S`, `T#0MS` | Zeitkonstante (Datentyp Time = ms als DInt) | `30000` |
| `TIME_TCK()` | Systemzeit der CPU in ms | `millis()` |
| `ABS(x)` | Betrag | `fabsf(x)` |
| `IF … THEN … ELSE … END_IF;` | Verzweigung | `if (…) { … } else { … }` |
| `;` | Ende einer Anweisung | `;` |

**Bool-Zuweisung aus einem Vergleich:** `#rbBad := (#RB_Status AND BYTE#2#1100_0000) <> BYTE#2#1000_0000;` – das Ergebnis des Vergleichs (TRUE/FALSE) wird direkt gespeichert, kein IF nötig. C: `rbBad = (rbStatus & 0xC0) != 0x80;`

**Zeitrechnung:** `#now - #DevStart >= #DevDelay` – Time minus Time ergibt Time; das funktioniert, weil Time intern Millisekunden sind. C: `now - devStart >= 30000`.

**IF ohne ELSE = „nur setzen“:** `IF #V.HmiAuto THEN #V.AutoMode := TRUE; END_IF;` ändert `AutoMode` nur, wenn die Bedingung wahr ist – sonst bleibt der alte Wert (gespeichert in DB2). So entsteht Speicherverhalten (Flipflop) ohne S/R-Befehl.

**Reihenfolge = Priorität:** Wird dieselbe Variable mehrfach geschrieben (Sollwert → Begrenzung → Verriegelung), gilt am Ende die **letzte** Zuweisung. Darum steht die Verriegelung hinter der Sollwertwahl.
