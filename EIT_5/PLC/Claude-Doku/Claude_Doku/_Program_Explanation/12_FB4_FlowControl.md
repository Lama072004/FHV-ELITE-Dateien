# 12 – FB4 „FlowControl“ erklärt (Durchflussregler CF204 → Drehzahl AP202)

> Teil der Bausteinreihe in `_Program_Explanation` (Einstieg: `Program_Overview.md`).
> Grundlage: TIA-Druck `Program-Modules(Print)_2026_10_09/01_Program Blocks/FBs.pdf` (FB4 Zeile 1 – 41, FB5 Zeile 0213 – 0255), Doku `FB4_FlowControl.md`, Siemens-Systembaustein FB41 CONT_C. Inbetriebnahme 08.10.2026: Bild Control angezeigt (Mode M, SP 50 %, PV 0 %, Error 50 %, Out 0 %).
> Zeilennummern = TIA-Editor.

---

## 1. Aufgabe in einem Satz

FB4 ist der **Durchflussregler**: Er vergleicht den gemessenen Durchfluss **CF204** mit dem Sollwert und rechnet daraus die **Drehzahl der Pumpe AP202** aus – so, dass der Durchfluss auf dem Sollwert bleibt.

Der eigentliche Regelalgorithmus ist nicht selbst programmiert, sondern der Siemens-Standardbaustein **FB41 „CONT_C“** (kontinuierlicher PID-Regler). FB4 ist eine **Hülle** darum: Er rechnet den Istwert in % um, versorgt CONT_C mit Parametern und meldet, ob der Durchfluss im Toleranzband liegt.

---

## 2. Regelkreis

```
            Sollwert SP (%)                         Störungen (Druck, Ventile …)
                 │                                             │
                 ▼                                             ▼
   ┌──────► ( − ) ─► Regelabweichung ─► CONT_C (PI) ─► Out ─► FB3 AP202 ─► Pumpe ─► Durchfluss
   │                                                   (Drehzahl %)                      │
   │                                                                                     │
   └──── PV_Pct (%) ◄── PV / PV_Range × 100 ◄── CF204.Value (l/min) ◄── Messung CF204 ◄──┘
```

| Begriff | hier | Einheit |
|---|---|---|
| Regelgröße (Istwert, PV) | Durchfluss CF204 | l/min → % |
| Führungsgröße (Sollwert, SP) | `SP` | % vom Messbereich |
| Stellgröße (LMN, Out) | Drehzahl AP202 | % |
| Regelabweichung (ER, Error) | SP − PV | % |

---

## 3. Aufruf

`OB35` Network 2 – **alle 100 ms**, ohne Bedingung, Reihenfolge in OB35: FC5 (Messwerte) → **FB4** → FB6 (Mittelwert) → FC7 (Alarme).

| Parameter | Operand | Herkunft |
|---|---|---|
| PV | "Measurements".CF204.Value (DB1.DBD226) | FC5/FC3, gerade eben im selben OB35-Takt gelesen |
| Release | "Devices".AP202.Running (DB2.DBX158.1) | FB3 (Statuswort Bit 2) |
| TrackValue | "Devices".AP202.SpeedRefPct (DB2.DBD138) | FB3 – aktueller Drehzahlsollwert |
| Out | → "Devices".AP202.SeqSpeed (DB2.DBD154) | wird von FB3 im **OB1** gelesen (Automatik) |
| InTolerance | nicht beschaltet – FB5 liest `"FlowControl_CF204".InTolerance` direkt | |

Instanz-DB: **DB13 „FlowControl_CF204“** (enthält auch die komplette CONT_C-Instanz `PID`).

**Warum OB35 und nicht OB1?** Ein Regler braucht eine **konstante Abtastzeit** – der I-Anteil rechnet „Abweichung × Zeit“. OB1 läuft unregelmäßig (Zykluszeit schwankt), OB35 exakt alle 100 ms. Deshalb steht im Code `CYCLE := T#100MS` – das **muss** zur OB35-Zeit passen (Kommentar Zeile 0004).

---

## 4. Block Interface

| Bereich | Name | Typ | Default | Wozu |
|---|---|---|---|---|
| Input | `PV` | Real | – | Istwert CF204 in l/min |
| Input | `Release` | Bool | – | AP202 läuft → Regler darf regeln |
| Input | `TrackValue` | Real | – | aktuelle Drehzahl in % – Regler folgt ihr im Handbetrieb (stoßfrei) |
| Output | `Out` | Real | – | Stellgröße = Drehzahlsollwert AP202 in % |
| Output | `InTolerance` | Bool | – | Istwert im Band ±Tolerance um den Sollwert |
| Static | `Auto` | Bool | false | Regler AUTO/MAN – gesetzt vom Bild Control (AUTO/MANUAL) oder von FB5 |
| Static | `SP` | Real | **50.0** | Sollwert in % – Bild Control bzw. FB5 (`FlowSP`) |
| Static | `PV_Range` | Real | **100.0** | Messbereichsendwert CF204 in l/min (U-85) |
| Static | `Gain` | Real | **1.0** | Verstärkung Kp |
| Static | `Ti` | Time | **T#10S** | Nachstellzeit (HMI zeigt 10000 ms) |
| Static | `Tolerance` | Real | **2.0** | Toleranzband in % |
| Static | `PV_Pct` | Real | – | Istwert in % (Anzeige, Trend) |
| Static | `Error` | Real | – | Regelabweichung in % (Anzeige) |
| Static | `PID` | **CONT_C** | – | **Multiinstanz** des Siemens-Reglers FB41 |

**Warum stehen die Einstellwerte als Static und nicht als Input?** Sie werden **nicht von OB35** übergeben, sondern direkt im Instanz-DB13 geändert – vom HMI (Bild Control: Setpoint, Gain, Ti, Tolerance, PV range) oder von FB5. Als Static behalten sie ihren Wert (remanent) und sind von außen über `"FlowControl_CF204".SP` usw. erreichbar.

**Multiinstanz:** `PID` ist ein FB **innerhalb** des FB. Er bekommt keinen eigenen Instanz-DB, sondern seine Daten liegen in DB13 ab Offset 46. Vorteil: ein Regler = ein DB, alles zusammen.

---

## 5. Programminhalt

### 5.1 Zeile 0011 – 0015: Istwert in Prozent

```scl
IF #PV_Range > 0.0 THEN
  #PV_Pct := #PV / #PV_Range * 100.0;   // z. B. 37 l/min / 100 l/min × 100 = 37 %
ELSE
  #PV_Pct := 0.0;                       // Schutz vor Division durch 0
END_IF;
```
Warum Prozent? Sollwert, Istwert und Stellgröße liegen damit alle im Bereich 0 … 100 %. `Gain` = 1.0 heißt dann anschaulich: **1 % Durchflussabweichung → 1 % Drehzahländerung** (P-Anteil).

Die IF-Abfrage verhindert eine Division durch 0, falls jemand im HMI `PV range` = 0 einträgt (bei Real gäbe das „unendlich“ und der Regler würde unsinnig reagieren).

### 5.2 Zeile 0022 – 0035: der Regler CONT_C

```scl
#PID(COM_RST := FALSE,                       // kein Neustart des Reglers
     MAN_ON  := NOT (#Auto AND #Release),    // Hand, solange nicht AUTO oder Pumpe steht
     PVPER_ON := FALSE,                      // Istwert kommt als Real (PV_IN), nicht als Peripheriewort
     P_SEL := TRUE,                          // P-Anteil ein
     I_SEL := TRUE,                          // I-Anteil ein
     D_SEL := FALSE,                         // D-Anteil aus  → PI-Regler
     CYCLE := T#100MS,                       // Abtastzeit = OB35-Takt
     SP_INT := #SP,                          // Sollwert %
     PV_IN  := #PV_Pct,                      // Istwert %
     MAN    := #TrackValue,                  // Handwert = aktuelle Drehzahl
     GAIN   := #Gain,                        // Kp
     TI     := #Ti,                          // Nachstellzeit
     LMN_HLM := 100.0,                       // Stellgröße max. 100 %
     LMN_LLM := 0.0);                        // Stellgröße min. 0 %
```

**Was CONT_C rechnet (vereinfacht, PI):**

```
ER  = SP_INT − PV_IN                                  Regelabweichung
P   = GAIN × ER                                       sofortige Reaktion
I   = I + GAIN × ER × CYCLE / TI                      wächst, solange eine Abweichung besteht
LMN = P + I, begrenzt auf LMN_LLM … LMN_HLM           Stellgröße
```

| Anteil | Wirkung | hier |
|---|---|---|
| **P** | reagiert sofort, proportional zur Abweichung – bleibt aber allein immer mit einer Restabweichung stehen | Gain 1.0 |
| **I** | summiert die Abweichung über die Zeit → regelt die Abweichung **auf 0** aus | Ti 10 s |
| **D** | reagiert auf die Änderungsgeschwindigkeit – bei Durchfluss (verrauschtes Signal) meist störend | **aus** |

**Ti anschaulich:** Bei konstanter Abweichung hat der I-Anteil nach Ti (10 s) **genau so viel** zur Stellgröße beigetragen wie der P-Anteil. Beispiel: Abweichung 10 % → P = 10 %, I wächst um 1 %/s → nach 10 s ebenfalls 10 %.

**MAN_ON – Hand/Automatik des Reglers:**

| Auto | Release (AP202 läuft) | MAN_ON | Regler |
|---|---|---|---|
| 0 | egal | TRUE | **Hand**: LMN = MAN = aktuelle Drehzahl |
| 1 | 0 | TRUE | **Hand** (Pumpe steht noch) |
| 1 | 1 | FALSE | **Automatik**: regelt |

Im Handbetrieb **folgt** CONT_C dem Handwert (`MAN = TrackValue`) und stellt seinen I-Anteil intern so nach, dass beim Umschalten auf Automatik die Stellgröße **ohne Sprung** weiterläuft (stoßfrei). Und solange die Pumpe steht, kann der I-Anteil nicht „aufladen“ (**kein Windup**) – sonst würde die Pumpe beim Start mit Vollgas loslaufen.

### 5.3 Zeile 0037: Stellgröße ausgeben

```scl
#Out := #PID.LMN;
```
`#PID.LMN` = Ausgang **LMN** der Multiinstanz. OB35 legt `Out` auf `"Devices".AP202.SeqSpeed` → FB3 nimmt diesen Wert im **Automatikbetrieb** als Drehzahlsollwert.

### 5.4 Zeile 0040 – 0041: Toleranzband

```scl
#Error := #SP - #PV_Pct;                     // Anzeige im Bild Control
#InTolerance := ABS(#Error) <= #Tolerance;   // |SP − PV| ≤ 2 %
```
`InTolerance` nutzt die **Sequenz (FB5)**: Schritt 50 wartet, bis der Durchfluss im Band ist; Schritt 60 (Halten) springt zurück auf 50, wenn er das Band verlässt.

C: `InTolerance = fabsf(SP - PV_Pct) <= Tolerance;`

---

## 6. Wer schaltet den Regler AUTO / MAN? (FB5 Zeile 0213 – 0255)

| Situation | Wer setzt `Auto` / `SP` | Folge |
|---|---|---|
| **Sequenz läuft** (`Active`) | FB5: `Auto := cmdAP202` (Schritt 40 … 60), `SP := FlowSP` | Regler AUTO ab Schritt 40, Sollwert aus Bild Sequence |
| **Ohne Sequenz**, Bild Control **AUTO** | Bediener (SetBit `Auto`) | FB5 setzt AP202 auf Automatik und startet ihn, sobald AP201 läuft |
| Bild Control **MANUAL** | Bediener (ResetBit `Auto`) | FB5 setzt AP202 auf Hand mit der aktuellen Drehzahl (stoßfrei) |
| AP202 im Pop-up auf MANUAL | – | FB5 nimmt den Regler auf MAN zurück |

---

## 7. Ablauf beim Start (Sequenz Schritt 40 → 50)

1. Schritt 40: `Auto` = 1, AP202 startet mit Drehzahl = `Out` – der Regler ist noch in Hand (`Release` = 0) und folgt `TrackValue` → typisch **0 %**.
2. AP202 meldet Running (Bit 2) → `Release` = 1 → `MAN_ON` = 0 → Regler regelt, **stoßfrei ab 0 %**.
3. Abweichung z. B. 50 % (SP 50, PV 0): Der I-Anteil erhöht die Drehzahl um GAIN × ER / Ti = 1 × 50 / 10 s = **5 %/s**, mit steigendem Durchfluss langsamer.
4. Sobald |SP − PV| ≤ 2 % → `InTolerance` → Schritt 60 (Halten, `HoldTime`).

Die Anfahrzeit hängt also stark von **Gain** und **Ti** ab – das ist das „Regler einstellen“ bei der nächsten Inbetriebnahme. Faustregeln: schwingt der Durchfluss → Gain kleiner oder Ti größer; zu träge → Gain größer oder Ti kleiner (immer nur einen Wert ändern, im Trend „Flow PV and setpoint“ beobachten).

---

## 8. Gut zu wissen

- **CYCLE = OB35-Zeit:** Wird OB35 auf z. B. 200 ms umgestellt, muss `CYCLE` angepasst werden – sonst rechnet der I-Anteil doppelt so schnell / langsam wie gedacht.
- **PV_Range (U-85):** 100 l/min ist ein Standardwert. Stimmt er nicht mit dem echten Messbereich von CF204 überein, sind Prozentwerte und `FlowSP` verschoben (50 % ≠ halber Messbereich).
- **CF204 ohne Fault-Prüfung:** FB4 nimmt `CF204.Value` auch bei Status BAD. Abgefangen über FB5 (Timeout Schritt 50, Pumpenüberwachung 250/260) – Hinweis aus dem Review 05.10.2026.
- **Nur PI:** D-Anteil aus, `TD`/`TM_LAG` in DB13 haben keine Wirkung.
- **Startwerte von CONT_C** (z. B. GAIN 2.0, TI 20 s, CYCLE 1 s) stehen zwar in DB13, werden aber **jeden Aufruf** durch die Werte aus dem Code überschrieben.

---

## 9. Neue SCL-Elemente in FB4

| SCL | Bedeutung | C |
|---|---|---|
| `#PID( … );` | **Aufruf** einer Multiinstanz mit benannten Parametern | `CONT_C(&PID, …)` (Struct + Funktion) |
| `COM_RST := FALSE` | Parameterübergabe **beim Aufruf** (Name := Wert) | benannte Argumente |
| `#PID.LMN` | Ausgang einer Multiinstanz **nach** dem Aufruf lesen | `PID.LMN` |
| `NOT (#Auto AND #Release)` | Klammer zuerst, dann NOT | `!(Auto && Release)` |
| `#PV / #PV_Range * 100.0` | Real-Rechnung, links nach rechts | `PV / PV_Range * 100.0f` |
| `ABS(#Error) <= #Tolerance` | Vergleich liefert Bool | `fabsf(Error) <= Tolerance` |
