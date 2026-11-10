# 11 – FB3 „Drive“ erklärt (Pumpen AP201 / AP202, ABB ACS880)

> Teil der Bausteinreihe in `_Program_Explanation` (Einstieg: `Program_Overview.md`).
> Grundlage: TIA-Druck `Program-Modules(Print)_2026_10_09` (FBs.pdf, FB3 Zeile 1 – 129; Stand 05.10.2026 + Bitmasken binär 09.10.2026), Doku `FB3_Drive.md`, `UDT5_typDrive.md`. Inbetriebnahme 08.10.2026: AP201 Handstart ✔, AP202 Fault 5091 STO.
> Zeilennummern wie in `Program_Overview.md` (TIA-Editor); kleine Abweichungen durch Leerzeilen möglich.

---

## 1. Aufgabe in einem Satz

FB3 ist der **Treiber für einen Frequenzumrichter ABB ACS880** mit PROFIBUS-Adapter FPBA-01: Er bildet aus Betriebsart, Startbefehl, Freigabe und Quittierung das **Steuerwort** und den **Drehzahlsollwert**, schickt beides zyklisch an den Antrieb und wertet das **Statuswort** und die **Istdrehzahl** aus.

---

## 2. Wie der Antrieb mit der SPS spricht (PPO-4, ABB-Drives-Profil)

Pro Antrieb werden zyklisch **Prozessdaten-Wörter (PZD)** ausgetauscht:

| Richtung | Wort | Inhalt | AP201 | AP202 |
|---|---|---|---|---|
| SPS → Antrieb | PZD1 | **Steuerwort** (CtrlWord) | %QW298:P | %QW310:P |
| SPS → Antrieb | PZD2 | **Drehzahlsollwert** (SpeedRef), 20000 = 100 % | %QW300:P | %QW312:P |
| Antrieb → SPS | PZD1 | **Statuswort** (StatusWord) | %IW345:P | %IW357:P |
| Antrieb → SPS | PZD2 | **Istdrehzahl** (SpeedAct), 20000 = 100 % | %IW347:P | %IW359:P |

**Steuerwort – was die Bits bedeuten (ABB Drives):**

| Wert | Bits | Bedeutung |
|---|---|---|
| **16#047E** = 2#0000_0100_0111_1110 | Bit 0 (OFF1) = **0** | **Stopp** mit Rampe, Antrieb bleibt betriebsbereit |
| **16#047F** = 2#0000_0100_0111_1111 | Bit 0 (OFF1) = **1** | **Lauf** |
| + 16#0080 | Bit 7 | **Störung quittieren** (Flanke) |
| (Bits 1–6, 10) | immer 1 | OFF2/OFF3 nicht aktiv, Betrieb freigegeben, Rampen frei, Fernsteuerung |

Der einzige Unterschied zwischen Lauf und Stopp ist **Bit 0**. **16#047E = 1150 dezimal** ist auch der **Failsafe-Wert** in der Hardwarekonfiguration: Fällt der Bus aus, nimmt der Antrieb „Stopp“ an.

**Statuswort – ausgewertete Bits:**

| Bit | Maske | Name | Element in DB2 |
|---|---|---|---|
| 0 | 16#0001 | RDY_ON – eingeschaltet/bereit | `D.Ready` |
| 2 | 16#0004 | RDY_REF – **läuft** (folgt dem Sollwert) | `D.Running` |
| 3 | 16#0008 | TRIPPED – **Störung** | `D.Fault` |

---

## 3. Aufruf

`OB1` Network 13 (AP201, DB11) und Network 14 (AP202, DB12), jeden Zyklus, ohne Bedingung, **nach** FC6 (Freigabe), FB5 (Sequenz) und FB1/FB2 (Ventile).

| Parameter | AP201 | AP202 |
|---|---|---|
| StatusWord / SpeedAct | %IW345:P / %IW347:P | %IW357:P / %IW359:P |
| SeqStart | "Devices".AP201.SeqStart (← FB5) | "Devices".AP202.SeqStart (← FB5) |
| SeqSpeed | "Devices".AP201.SeqSpeed (← FB5) | "Devices".AP202.SeqSpeed (← **FB4 Regler**, OB35) |
| Interlock | "Devices".AP201.Interlock (← **FC6**) | "Devices".AP202.Interlock (← **FC6**) |
| FaultReset | "Devices".AP201.HmiReset (HMI-Taste) | "Devices".AP202.HmiReset |
| D (InOut) | "Devices".AP201 | "Devices".AP202 |
| CtrlWord / SpeedRef | %QW298:P / %QW300:P | %QW310:P / %QW312:P |

Besonderheit: Anders als bei FB1/FB2 kommen `SeqStart`, `SeqSpeed`, `Interlock`, `FaultReset` **aus derselben Struktur `D`**, in die FB3 auch schreibt. Die Spiegelung schreibt sie auf sich selbst zurück – harmlos.

---

## 4. Block Interface

| Bereich | Name | Typ | Wozu |
|---|---|---|---|
| Input | `StatusWord` | Word | PZD1 vom Antrieb |
| Input | `SpeedAct` | Int | PZD2 vom Antrieb, 20000 = 100 % |
| Input | `SeqStart` | Bool | Startanforderung der Sequenz |
| Input | `SeqSpeed` | Real | Drehzahlsollwert 0 … 100 % (Sequenz bzw. Regler) |
| Input | `SeqAutoReq`, `SeqManReq` | Bool | vorgesehen, nicht beschaltet |
| Input | `Interlock` | Bool | Freigabe aus FC6 – ohne Freigabe kein Lauf |
| Input | `FaultReset` | Bool | Quittierung (HMI RESET FAULT) |
| Output | `CtrlWord` | Word | PZD1 zum Antrieb |
| Output | `SpeedRef` | Int | PZD2 zum Antrieb |
| InOut | `D` (`typDrive`) | UDT | Gerätedaten in DB2 (HMI, FC6, FB4, FB5, FC7) |
| Static | `ManRun` | Bool | **gespeicherter Handstart** (seit 05.10.2026) |
| Static | `ResetActive` | Bool | Quittierbit wird gerade gehalten |
| Static | `ResetStart` | Time | Startzeit der Quittierung |
| Temp | `run` | Bool | Laufanforderung dieses Zyklus |
| Temp | `now` | Time | `TIME_TCK()` |

**Warum `ManRun` als Static?** Die HMI-Taste START ist nur **einen Zyklus** lang 1. Der Antrieb braucht aber mehrere Buszyklen, bis er „läuft“ meldet. Der Startbefehl muss also **gespeichert** werden – sonst geht die Pumpe nach einem Zyklus wieder aus (Befund B2 im Review 05.10.2026, bei der Inbetriebnahme 08.10.2026 mit AP201 bestätigt behoben).

**Warum `ResetActive` / `ResetStart`?** Die HMI-Taste RESET ist ebenfalls nur einen Zyklus lang 1 (wenige ms). Zwischen zwei Buszyklen könnte sie verloren gehen. Deshalb wird Bit 7 **1 s gehalten**.

---

## 5. Programminhalt

### 5.1 Zeile 0022 – 0029: Zeit holen, spiegeln

```scl
#now := TIME_TCK();
#D.StatusWord := #StatusWord;
#D.SpeedAct := #SpeedAct;
#D.SeqStart := #SeqStart;
#D.SeqSpeed := #SeqSpeed;
#D.Interlock := #Interlock;
```

### 5.2 Zeile 0032 – 0037: Betriebsart

Wie FB1/FB2: `HmiAuto` setzt, `HmiMan` löscht `D.AutoMode`, Hand gewinnt.

### 5.3 Zeile 0042 – 0057: gespeicherter Handstart `ManRun`

```scl
IF #D.AutoMode THEN
  #ManRun := #SeqStart;              // Auto: folgt der Sequenz → stoßfreie Umschaltung
ELSE
  IF #D.HmiStart THEN #ManRun := TRUE;  END_IF;   // START
  IF #D.HmiStop  THEN #ManRun := FALSE; END_IF;   // STOP gewinnt
END_IF;

IF #D.Fault OR NOT #Interlock THEN   // Störung oder Freigabe weg
  #ManRun := FALSE;                  // → Startbefehl verwerfen
END_IF;
```

| Fall | Wirkung |
|---|---|
| Hand, START | `ManRun` = 1, bleibt 1 |
| Hand, STOP | `ManRun` = 0 |
| Auto → Hand umschalten | `ManRun` hatte in Auto schon den Wert von `SeqStart` → Pumpe läuft im bisherigen Zustand weiter (**stoßfrei**) |
| Störung oder Freigabe weg | `ManRun` = 0 → nach Quittierung bzw. wiederkehrender Freigabe läuft die Pumpe **nicht von selbst** wieder an (Sicherheit) |
| Neustart der CPU | OB100 NW4/5 löscht `ManRun` (DB ist remanent) |

`D.Fault` stammt hier noch **aus dem letzten Zyklus** (wird erst in 5.8 neu ausgewertet) – um einen Zyklus verzögert, praktisch ohne Bedeutung.

### 5.4 Zeile 0060 – 0066: Laufanforderung und Sollwert

```scl
IF #D.AutoMode THEN
  #run := #SeqStart;
  #D.SpeedRefPct := #SeqSpeed;     // AP202: vom Regler FB4
ELSE
  #run := #ManRun;
  #D.SpeedRefPct := #D.HmiSpeed;   // E/A-Feld „Manual speed“
END_IF;
```

### 5.5 Zeile 0069 – 0079: Verriegelung, Begrenzung

```scl
IF NOT #Interlock THEN #run := FALSE; END_IF;     // Freigabe aus FC6 gewinnt immer
IF #D.SpeedRefPct < 0.0   THEN #D.SpeedRefPct := 0.0;   END_IF;
IF #D.SpeedRefPct > 100.0 THEN #D.SpeedRefPct := 100.0; END_IF;
```
Die Freigabe kommt aus FC6: AP201 nur mit Füllstand OK und offenem Förderweg (AA102/AA104 + Readback AA201/AA202/AA203 > 5 %), AP202 zusätzlich nur, wenn AP201 läuft.

### 5.6 Zeile 0082 – 0089: Quittierung – Bit 7 für 1 s halten

```scl
IF #FaultReset AND NOT #ResetActive THEN   // Taste gedrückt, noch nicht aktiv
  #ResetActive := TRUE;
  #ResetStart := #now;                     // Stoppuhr starten
END_IF;
IF #ResetActive AND ((#now - #ResetStart >= T#1S) OR (#now < #ResetStart)) THEN
  #ResetActive := FALSE;                   // nach 1 s wieder weg
END_IF;
```
Zweite Bedingung `#now < #ResetStart`: `TIME_TCK` läuft nach ca. 24,8 Tagen über bzw. beginnt nach einem Neustart bei 0 – dann wäre `now − ResetStart` negativ und das Bit bliebe hängen. So wird es trotzdem beendet.

### 5.7 Zeile 0092 – 0103: Steuerwort und Drehzahlsollwert

```scl
IF #run THEN #D.CtrlWord := W#16#047F;     // Lauf
ELSE         #D.CtrlWord := W#16#047E;     // Stopp (Rampe)
END_IF;
IF #ResetActive THEN
  #D.CtrlWord := #D.CtrlWord OR WORD#2#0000_0000_1000_0000; // + Bit 7 Quittieren
END_IF;

#D.SpeedRef := REAL_TO_INT(#D.SpeedRefPct * 200.0);   // 100 % → 20000
```
Beispiel: 30 % Hand → 30 × 200 = **6000** → Antrieb dreht mit 30 % der in den Antriebsparametern eingestellten Bezugsdrehzahl.
Quittieren im Stillstand: 16#047E OR 16#0080 = **16#04FE** für 1 s, danach wieder 16#047E.

### 5.8 Zeile 0106 – 0114: Statuswort auswerten

```scl
#D.Ready   := (#StatusWord AND WORD#2#0000_0000_0000_0001) <> WORD#2#0000_0000_0000_0000; // Bit 0
#D.Running := (#StatusWord AND WORD#2#0000_0000_0000_0100) <> WORD#2#0000_0000_0000_0000; // Bit 2
#D.Fault   := (#StatusWord AND WORD#2#0000_0000_0000_1000) <> WORD#2#0000_0000_0000_0000; // Bit 3

#D.ShowReady   := #D.Ready AND NOT #D.Running;            // Text READY
#D.ShowStopped := NOT #D.Ready AND NOT #D.Running;        // Text STOPPED

#D.SpeedActPct := INT_TO_REAL(#SpeedAct) / 200.0;         // 20000 → 100 %
```
Bitmaske wie in FC3/FB2, nur mit **Word** statt Byte. `ShowReady` / `ShowStopped` sorgen dafür, dass im Pop-up immer **genau einer** der Texte RUNNING / READY / STOPPED sichtbar ist (RDY_ON ist auch im Lauf gesetzt).

### 5.9 Zeile 0117 – 0129: HMI-Bits, Ausgänge, Taster löschen

```scl
#D.ManualMode := NOT #D.AutoMode;          // START/STOP/Manual speed nur in Hand
#D.InterlockMissing := NOT #Interlock;     // „INTERLOCKED“, FC7 Warnung 11/12
#CtrlWord := #D.CtrlWord;                  // → %QW:P → PROFIBUS → ACS880
#SpeedRef := #D.SpeedRef;
#D.HmiAuto := FALSE;  #D.HmiMan := FALSE;
#D.HmiStart := FALSE; #D.HmiStop := FALSE; #D.HmiReset := FALSE;
```

---

## 6. Beispiele aus der Inbetriebnahme 08.10.2026

**AP201 Handstart (funktioniert):** AA102 auf, AA201/AA203 > 5 % → FC6 `Interlock` = 1 → Pop-up: Manual speed 30 %, START → `HmiStart` 1 Zyklus → `ManRun` = 1 (bleibt) → `run` = 1 → CtrlWord 16#047F, SpeedRef 6000 → nach einigen Buszyklen Statuswort Bit 2 → `Running` = 1 → RUNNING, Symbol grün. STOP → `ManRun` = 0 → 16#047E → Rampe runter.

**AP202 Fault 5091 (STO):** Statuswort Bit 3 = 1 → `D.Fault` = 1 → „DRIVE FAULT“, „!“, Meldung 10; `ManRun` wird gelöscht. RESET FAULT → 16#04FE für 1 s → der Antrieb quittiert nicht, weil die Ursache (STO-Kreis offen) noch ansteht. Das Programm hat korrekt gearbeitet.

---

## 7. Gut zu wissen

- **Running = RDY_REF (Bit 2):** Ob das Bit beim Stopp sofort oder erst am Rampenende fällt, ist antriebsabhängig (Review 05.10.2026, Online-Test offen). Fällt es sofort, sieht die Sequenz „gestoppt“, während die Pumpe noch ausläuft.
- **Sollwert ohne Lauf:** Auch bei Stopp wird `SpeedRef` ausgegeben – der Antrieb beachtet ihn erst bei 16#047F.
- **Kein Programm-Not-Aus:** Seit 09.10.2026 gibt es keine Freigabe M0.2 mehr – die Pumpen stoppen über STOP-Taste, fehlende Freigabe (FC6), Sequenz oder den Failsafe im CPU-STOP (16#047E).
- **Busausfall:** Antrieb übernimmt Failsafe 16#047E → Stopp.
- **U-83:** PROFIBUS-Parameter von AP201 (Knoten 19) laut Code-Kommentar noch nicht vor Ort geprüft – nach erfolgreichem Handbetrieb 08.10.2026 praktisch bestätigt.

---

## 8. Neue SCL-Elemente in FB3 (Rest siehe `10_FB2_ValveCtrl.md` Abschnitt 7)

| SCL | Bedeutung | C |
|---|---|---|
| `W#16#047F` | **Word**-Konstante hex (16 Bit) | `(uint16_t)0x047F` |
| `#CtrlWord OR WORD#2#0000_0000_1000_0000` | bitweises ODER auf ein Word – setzt Bit 7, Rest bleibt (binär seit 09.10.2026, T-39) | `ctrl \| 0x0080` |
| `(#StatusWord AND WORD#2#0000_0000_0000_0100) <> WORD#2#0000_0000_0000_0000` | Bit 2 gesetzt? | `(status & 0x0004) != 0` |
| `REAL_TO_INT(x)` | Real → Int (rundet) | `(int16_t)lroundf(x)` |
| `INT_TO_REAL(x)` | Int → Real | `(float)x` |
| `T#1S` | Zeitkonstante 1 s | `1000` |
| verschachteltes `IF` im `ELSE` | Hand-Zweig mit eigener Tastenlogik | `else { if … }` |
