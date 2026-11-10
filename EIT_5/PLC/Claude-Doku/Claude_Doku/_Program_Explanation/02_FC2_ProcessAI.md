# 02 – FC2 „ProcessAI“ erklärt

> Teil der Bausteinreihe in `_Program_Explanation` (Einstieg: `Program_Overview.md`).
> Grundlage: TIA-Druck `Program-Modules(Print)_2026_10_09/01_Program Blocks/FCs.pdf`, ProcessAI [FC2]. Zeilennummern = TIA-Editor.

---

## 1. Aufgabe in einem Satz

FC2 macht aus dem Rohwert **einer** verdrahteten Messstelle einen **kompletten Messwert-Datensatz**: Rohwert merken, Sensorfehler erkennen, skalieren (über FC1) und die vier Grenzwertalarme mit Hysterese bilden. Alles wird direkt in den Bereich dieser Messstelle in **DB1** geschrieben.

## 2. Wo und wie oft wird FC2 aufgerufen?

```
OB35 (alle 100 ms) → FC5 ReadMeasurements → FC2 (7×) → FC1
```

| FC5 Zeile | Raw | M |
|---|---|---|
| 0009 | `"LFA01CF203_Raw":P` (%IW256) | `"Measurements".CF203` |
| 0010 | `"LFA01CL201_Raw":P` (%IW258) | `"Measurements".CL201` |
| 0011 | `"LFA01CP201_Raw":P` (%IW260) | `"Measurements".CP201` |
| 0012 | `"LFA01CT201_Raw":P` (%IW262) | `"Measurements".CT201` |
| 0013 | `"LFA01CT202_Raw":P` (%IW264) | `"Measurements".CT202` |
| 0014 | `"LFA01CT203_Raw":P` (%IW270) | `"Measurements".CT203` – auskommentiert, Fühler nicht angeschlossen (T-36) |
| 0015 | `"LFA01CT204_Raw":P` (%IW268) | `"Measurements".CT204` |

Ein Code, sieben Aufrufe, jedes Mal mit einer anderen Messstelle (FC5-Zeilennummern Stand 09.10.2026, jeder Aufruf auf einer Zeile).

---

## 3. Block Interface

```
Input
    Raw        Int        Rohwert direkt von der Analogkarte
Output         –
InOut
    M          "typAI"    der komplette Datensatz der Messstelle in DB1
Temp
    hyst       Real       Hysterese (Offset 0.0)
Constant       –
Return
    ProcessAI  Void       kein Rückgabewert
```

### Input – `Raw` (Int)

Der Rohwert kommt **direkt von der Peripherie** (`:P`, weil die Adressen ≥ 256 außerhalb des Prozessabbilds liegen). Int, wie bei FC1 erklärt: 16 Bit mit Vorzeichen, 4 mA = 0, 20 mA = 27648.

### InOut – `M` vom Typ `"typAI"` (UDT1)

Das ist der wichtigste Parameter. `M` ist **kein Einzelwert, sondern eine ganze Struktur**:

| Element | Typ | Offset | FC2 … | Wer setzt es sonst |
|---|---|---|---|---|
| Raw | Int | 0.0 | **schreibt** (0005) | – |
| Value | Real | 2.0 | **schreibt** (0011) | – |
| RangeMin | Real | 6.0 | **liest** (0012, 0017) | FC4 |
| RangeMax | Real | 10.0 | **liest** (0013, 0017) | FC4 |
| LimitHH / H / L / LL | Real | 14.0 … 26.0 | **liest** (0020–0026) | FC4 |
| AlarmHH / H / L / LL | Bool | 30.0 … 30.3 | **liest und schreibt** (0020–0026, Selbsthaltung) | – |
| Fault | Bool | 30.4 | **schreibt** (0009), **liest** (0020–0026) | – |

**Warum InOut und nicht Input + Output?**
- FC2 muss Werte **lesen** (Bereich, Grenzwerte, alter Alarmzustand) **und schreiben** (Value, Fault, Alarme), und zwar in **derselben** Struktur.
- Ein Input kann man im Baustein nicht zurückschreiben, ein Output ist nur zum Herausgeben gedacht. **InOut = lesen und schreiben.**
- Bei einer Struktur übergibt die S7-300 bei InOut **keine Kopie, sondern einen Zeiger** auf den Bereich in DB1. FC2 arbeitet also direkt in `"Measurements".CL201`. Was FC2 schreibt, steht sofort dort.

**Warum ein UDT?**
- Alle 7 Messstellen haben **dieselbe Struktur** → ein Typ, einmal definiert.
- Der Aufruf bleibt kurz: **ein** Parameter statt 14 einzelner (Raw, Value, RangeMin, … Fault).
- Erweitert man typAI um ein Element, haben es sofort alle Messstellen. Das HMI kann die Elemente gleich benennen (`Measurements_CL201_Value`).

**Wo ist das „Gedächtnis“?** Die Alarme haben eine Selbsthaltung (siehe 4.5). Sie brauchen den Alarmzustand vom letzten Aufruf. Den liest FC2 aus `M`, also aus **DB1**. Das Gedächtnis liegt damit im globalen DB, deshalb reicht ein FC und es braucht keinen FB mit 7 Instanz-DBs.

> Kosmetik: Der Kommentar von `M` im Interface zeigt den ganzen Dateikopf der SCL-Quelle („LFA01 Pumping module – part 1 …“). Das ist beim Generieren aus der Quelle hängen geblieben, funktional egal. Er kann bei Bedarf durch „measurement record in DB1“ ersetzt werden.

### Output – leer

Alle Ergebnisse gehen in `M`. Ein extra Output wäre doppelt.

### Temp – `hyst` (Real)

Hysterese in Messwert-Einheiten. Wird in Zeile 0017 berechnet und in 0020–0026 viermal gebraucht. Temp, weil sie nur während des Aufrufs nötig ist. Sie wird vor der ersten Verwendung beschrieben (Temps sind beim Aufruf undefiniert).

### Constant – leer

Kandidaten wären die NAMUR-Schwellen `29376` und `-691` sowie der Faktor `0.01`. Funktional egal, mit Namen nur besser lesbar.

### Return – `Void`

„Kein Rückgabewert“. Im Gegensatz zu FC1 hat FC2 nicht **ein** Ergebnis, sondern viele (Value, Fault, 4 Alarme), und die stehen alle in `M`. Deshalb wird FC2 als **Anweisung** aufgerufen (`"ProcessAI"(Raw := …, M := …);`) und nicht in einer Zuweisung.

---

## 4. Programminhalt Zeile für Zeile

```scl
0001 // One block for every hardwired measurement: scaling, wire break
0002 // detection and limit monitoring, written into the shared DB.
0003 // Needs the temp variable hyst (Real) in the interface.
0004
0005 #M.Raw := #Raw;
0006
0007 // NAMUR NE43: below 3.6 mA (raw -691) or above 21 mA (raw 29376)
0008 // = sensor fault / wire break
0009 #M.Fault := (#Raw >= 29376) OR (#Raw <= -691);
0010
0011 #M.Value := "Scale"(Raw := #Raw,
0012           RangeMin := #M.RangeMin,
0013           RangeMax := #M.RangeMax);
0014
0015 // hysteresis 1 % of the measuring range - an alarm only goes away
0016 // when the value has moved back by the hysteresis
0017 #hyst := ABS(#M.RangeMax - #M.RangeMin) * 0.01;
0018
0019
0020 #M.AlarmHH := NOT #M.Fault AND ((#M.Value >= #M.LimitHH) OR (#M.AlarmHH AND #M.Value > #M.LimitHH - #hyst));
0021
0022 #M.AlarmH := NOT #M.Fault AND ((#M.Value >= #M.LimitH) OR (#M.AlarmH AND #M.Value > #M.LimitH - #hyst));
0023
0024 #M.AlarmL := NOT #M.Fault AND ((#M.Value <= #M.LimitL) OR (#M.AlarmL AND #M.Value < #M.LimitL + #hyst));
0025
0026 #M.AlarmLL := NOT #M.Fault AND ((#M.Value <= #M.LimitLL) OR (#M.AlarmLL AND #M.Value < #M.LimitLL + #hyst));
0027
```

### 4.1 Zeile 0005 – Rohwert merken

Der Rohwert wird zusätzlich in DB1 abgelegt. Er wird im Programm nicht weiter gebraucht, ist aber zur **Diagnose** nützlich: In der Beobachtungstabelle sieht man sofort, ob die Karte überhaupt etwas liefert (z. B. −32768 = Unterlauf).

### 4.2 Zeile 0009 – Sensorfehler nach NAMUR NE43

NAMUR NE43 ist eine Empfehlung, wie ein 4–20-mA-Messumformer einen eigenen Fehler meldet: Er treibt den Strom bewusst **unter 3,6 mA** oder **über 21 mA**. Alles dazwischen gilt als gültiger Messwert (auch leicht unter 4 / über 20 mA).

Umrechnung (1 mA = 27648 / 16 = **1728** Rohwert-Einheiten, 4 mA = 0):

| Strom | Rechnung | Rohwert | Zeile 0009 |
|---|---|---|---|
| 21,0 mA | (21 − 4) × 1728 | **29376** | `Raw >= 29376` → Fault |
| 3,6 mA | (3,6 − 4) × 1728 | **−691** | `Raw <= -691` → Fault |
| Drahtbruch (0 mA) | Unterlauf der Karte | −32768 | ≤ −691 → Fault |

`(…) OR (…)` ergibt TRUE, wenn eine der beiden Bedingungen stimmt → `M.Fault` ist **in jedem Aufruf frisch berechnet**: Fehler weg → Fault sofort wieder FALSE.

`Fault` wird weiterverwendet:
- in FC2 selbst: Alarme sperren (0020–0026),
- in **FC6**: `CL201.Fault` → Pumpen gesperrt (sicherer Zustand bei kaputtem Füllstandssensor),
- in **FC7**: Meldungen 14 … 20 „… wire break“.

### 4.3 Zeile 0011–0013 – Skalieren mit FC1

FC1 bekommt den Rohwert und den Bereich aus `M`, der Rückgabewert landet in `M.Value` (siehe `01_FC1_Scale.md`). Der Wert wird **auch bei Fault** berechnet (begrenzt auf RangeMin … RangeMax). Das HMI zeigt dann z. B. 0, die Meldung „wire break“ sagt aber, dass er nicht stimmt.

### 4.4 Zeile 0017 – Hysterese

`hyst = |RangeMax − RangeMin| × 1 %`

| Messstelle | Bereich | hyst |
|---|---|---|
| CF203 | 0 … 5 l/s | 0,05 l/s |
| CL201 | 0 … 100 % | 1 % |
| CP201 | 0 … 6 bar | 0,06 bar |
| CT201 | 0 … 60 °C | 0,6 °C |

`ABS(…)`: Betrag, damit die Hysterese auch bei einem umgekehrten Bereich (RangeMin > RangeMax) positiv ist.

### 4.5 Zeile 0020–0026 – Grenzwertalarme mit Selbsthaltung

Alle vier Zeilen haben dasselbe Muster, hier am Beispiel **AlarmLL**:

```
AlarmLL := NOT Fault  AND  ( Value <= LimitLL                         ← Einschalten
                             OR (AlarmLL AND Value < LimitLL + hyst) ) ← Halten
```

| Teil | Bedeutung |
|---|---|
| `Value <= LimitLL` | **Einschaltbedingung**: Wert hat die Grenze erreicht |
| `AlarmLL AND Value < LimitLL + hyst` | **Haltebedingung**: Alarm war schon da (Wert vom letzten Aufruf aus DB1) **und** der Wert ist noch nicht um die Hysterese zurück |
| `NOT Fault AND …` | bei Sensorfehler **kein** Grenzwertalarm (der Wert ist ja ungültig) |

Das ist eine **Selbsthaltung**, wie ein Schütz mit Haltekontakt: `AlarmLL` steht rechts in der eigenen Formel. Ohne die Haltebedingung würde der Alarm bei einem Wert, der um die Grenze herum zittert, in jedem Aufruf (alle 100 ms) kommen und gehen = **Flattern**.

**Beispiel CL201 (LimitLL = 10 %, hyst = 1 %):**

| Füllstand | Ein: ≤ 10 ? | Halten: Alarm alt UND < 11 ? | AlarmLL |
|---|---|---|---|
| 15 % | nein | Alarm alt = 0 | **0** |
| 10,0 % | **ja** | – | **1** → Pumpen gesperrt (FC6) |
| 10,4 % | nein | 1 UND 10,4 < 11 → ja | **1** (bleibt) |
| 10,9 % | nein | 1 UND 10,9 < 11 → ja | **1** (bleibt) |
| 11,0 % | nein | 1 UND 11,0 < 11 → nein | **0** → Pumpen wieder frei |
| 10,5 % | nein | Alarm alt = 0 | **0** (kommt erst wieder bei ≤ 10) |

Für die **oberen** Grenzen (HH, H) ist alles gespiegelt: Ein bei `Value >= Limit`, Halten solange `Value > Limit − hyst`.

| Alarm | kommt bei | geht bei | Beispiel CF203 (hyst 0,05) |
|---|---|---|---|
| HH | ≥ LimitHH | ≤ LimitHH − hyst | ≥ 4,80 / ≤ 4,75 l/s |
| H | ≥ LimitH | ≤ LimitH − hyst | ≥ 4,50 / ≤ 4,45 l/s |
| L | ≤ LimitL | ≥ LimitL + hyst | ≤ 0,20 / ≥ 0,25 l/s |
| LL | ≤ LimitLL | ≥ LimitLL + hyst | ≤ 0,05 / ≥ 0,10 l/s |

**Bei Sensorfehler:** `NOT Fault` = FALSE → alle vier Alarme sofort 0, auch die Haltung fällt ab. Ist der Fehler weg, werden die Alarme frisch bewertet.

---

## 5. Wer benutzt die Ergebnisse?

| Ergebnis in DB1 | genutzt von |
|---|---|
| Value | HMI (Anzeige, Bargraph CL201) |
| Fault | FC6 (CL201), FC7 (Meldungen „wire break“) |
| AlarmLL CL201 | FC6 (Trockenlaufschutz), FC7 |
| AlarmHH CL201, CP201, CT201 … CT204 | FC7 (Meldungen) |
| AlarmLL CF203 | FC7 (Meldung 24) |
| übrige H/L-Alarme | berechnet, derzeit nicht ausgewertet (Reserve) |

---

## 6. Gut zu wissen

- **FC und nicht FB:** Das einzige „Gedächtnis“ (alter Alarmzustand) liegt in DB1 und kommt über InOut → kein Instanz-DB nötig, alle Messwerte in **einem** gemeinsamen DB (Kursvorgabe).
- **Reihenfolge ist wichtig:** Fault (0009) wird **vor** den Alarmen berechnet, damit 0020–0026 schon den aktuellen Fehlerzustand sehen.
- **Ohne FC4** (Bereich und Grenzen = 0) wäre `Value` immer 0 und HH **und** LL gleichzeitig aktiv (0 ≥ 0 und 0 ≤ 0) → siehe `Program_Overview.md` 3.1.
- Die Hardware-Drahtbruchdiagnose der Analogkarte ist aus (U-14). Die Erkennung läuft nur über Zeile 0009.
