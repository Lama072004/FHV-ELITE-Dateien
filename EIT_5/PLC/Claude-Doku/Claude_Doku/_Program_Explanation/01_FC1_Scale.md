# 01 – FC1 „Scale“ erklärt

> Teil der Bausteinreihe in `_Program_Explanation` (Einstieg: `Program_Overview.md`).
> Grundlage: TIA-Druck `Program-Modules(Print)_2026_10_09/01_Program Blocks/FCs.pdf`, Scale [FC1]. Zeilennummern = TIA-Editor.

---

## 1. Aufgabe in einem Satz

FC1 rechnet den **Rohwert einer Analogeingangskarte** (eine Zahl 0 … 27648) in den **physikalischen Messwert** um (l/s, %, bar, °C).

## 2. Wo und wie oft wird FC1 aufgerufen?

```
OB35 (alle 100 ms) → FC5 ReadMeasurements → FC2 ProcessAI (7×) → FC1 Scale (Zeile 0011 in FC2)
```

| Aufrufer | Zeile | Aufruf |
|---|---|---|
| FC2 „ProcessAI“ | 0011–0013 | `#M.Value := "Scale"(Raw := #Raw, RangeMin := #M.RangeMin, RangeMax := #M.RangeMax);` |

→ FC1 läuft **7 × alle 100 ms = 70 × pro Sekunde**, einmal für jede verdrahtete Messstelle (CF203, CL201, CP201, CT201 … CT204). Die PA-Messungen (CF204, CP202, CP203) brauchen FC1 nicht, sie kommen schon fertig skaliert.

---

## 3. Block Interface

```
Input
    Raw        Int     Rohwert der Analogkarte
    RangeMin   Real    Messwert bei 4 mA
    RangeMax   Real    Messwert bei 20 mA
Output         –
InOut          –
Temp
    r          Real    Rohwert als Gleitkommazahl (Offset 0.0)
Constant       –
Return
    Scale      Real    Ergebnis = skalierter Messwert
```

### Input – was der Baustein zum Rechnen braucht

| Name | Typ | Warum dieser Typ | Woher der Wert kommt |
|---|---|---|---|
| **Raw** | Int | Die Analogkarte liefert pro Kanal ein 16-Bit-Wort **mit Vorzeichen** (−32768 … 32767). 4 mA = 0, 20 mA = 27648, Unterlauf ist negativ, Überlauf bis 32511. | FC2 gibt seinen Input `Raw` weiter = `%IW256 … %IW270:P` (direkt von der Karte) |
| **RangeMin** | Real | Messwert bei 4 mA, braucht Nachkommastellen | `"Measurements".xxx.RangeMin` (geschrieben von FC4 im OB100) |
| **RangeMax** | Real | Messwert bei 20 mA | `"Measurements".xxx.RangeMax` (FC4) |

Durch die Inputs ist FC1 **allgemein**. Er weiß nicht, welche Messstelle er gerade rechnet. Derselbe Code passt für Durchfluss 0 … 5 l/s und Temperatur 0 … 60 °C.

### Output – leer

FC1 hat genau **ein** Ergebnis. Dafür nimmt man den Rückgabewert (Return) statt eines Outputs. Ein Output wäre auch möglich, dann sähe der Aufruf aber umständlicher aus:

```scl
"Scale"(Raw := …, RangeMin := …, RangeMax := …, Out => #M.Value);   // mit Output
#M.Value := "Scale"(Raw := …, RangeMin := …, RangeMax := …);          // mit Return (so ist es)
```

### InOut – leer

Ein InOut braucht man, wenn der Baustein Daten des Aufrufers **lesen und verändern** soll (wie FC2 mit `M` = ganze Messstelle). FC1 verändert nichts beim Aufrufer, er rechnet nur → kein InOut.

### Temp – `r` (Real)

- **Wozu:** Zwischenspeicher für den Rohwert **als Gleitkommazahl**. Er wird in Zeile 0004 umgewandelt, in 0007–0013 begrenzt und in 0015 verrechnet.
- **Warum Temp und nicht Static:** Der Wert wird nur **während dieses einen Aufrufs** gebraucht. Beim nächsten Aufruf wird er sofort neu berechnet. Ein FC hat ohnehin keine Statics.
- **Wichtig:** Temps haben beim Aufruf **keinen definierten Inhalt** (zufälliger Rest vom Stack). Deshalb wird `r` in Zeile 0004 **zuerst beschrieben** und erst dann benutzt. Die „0.0“ im Druck ist der **Offset** (Speicherplatz 0 im Temp-Bereich), kein Startwert.
- **Warum nicht direkt `Raw` begrenzen:** Inputs eines FC sollte man nicht beschreiben. Und `Raw` ist Int, gerechnet wird aber in Real.

### Constant – leer

Hier könnte man feste Zahlen mit Namen ablegen, zum Beispiel `NOMINAL : Real := 27648.0`. Dann stünde im Code `#r / #NOMINAL` statt der „magischen Zahl“ 27648.0 an zwei Stellen. Funktional ändert das nichts, es wäre nur besser lesbar. Im Projekt nicht genutzt.

### Return – `Scale` (Real)

- Der **Funktionswert**. Er heißt in TIA automatisch so wie der Baustein. Man weist ihn im Code zu wie eine Variable (`#Scale := …`, Zeile 0015).
- Der Aufrufer kann den FC dadurch **wie eine Rechenformel** in einen Ausdruck schreiben (`#M.Value := "Scale"(…)`).
- Typ Real, weil das Ergebnis Nachkommastellen hat (2,5 l/s).
- Wichtig: Der Return-Wert muss in **jedem** Durchlauf zugewiesen werden, sonst liefert der FC Zufall. Bei FC1 ist das so, weil Zeile 0015 immer ausgeführt wird.

---

## 4. Programminhalt Zeile für Zeile

```scl
0001 // Converts a raw SM 331 value into engineering units.
0002 // 4..20 mA gives 0..27648 over the nominal range.
0003
0004 #r := INT_TO_REAL(#Raw);
0005
0006 // clamp so that an under- or overrange value never produces nonsense
0007 IF #r < 0.0 THEN
0008   #r := 0.0;
0009 END_IF;
0010
0011 IF #r > 27648.0 THEN
0012   #r := 27648.0;
0013 END_IF;
0014
0015 #Scale := #RangeMin + (#RangeMax - #RangeMin) * #r / 27648.0;
```

### Zeile 0001–0002 – Kommentar

SM 331 = Analogeingabebaugruppe (bei uns AI 8×12 bit). Nennbereich 4 … 20 mA entspricht 0 … 27648. Die Zahl 27648 ist bei Siemens fest: Sie lässt Platz für Über- und Unterlauf innerhalb eines 16-Bit-Integers.

| Strom | Rohwert | Bereich |
|---|---|---|
| < ca. 1,2 mA | −4864 bzw. 32767 bei Drahtbruch (je nach Einstellung) | Unterlauf / Fehler |
| 1,2 … 4 mA | −4864 … 0 | Untersteuerung |
| **4 … 20 mA** | **0 … 27648** | **Nennbereich** |
| 20 … 22,8 mA | 27649 … 32511 | Übersteuerung |

### Zeile 0004 – `INT_TO_REAL`

Wandelt die ganze Zahl in eine Gleitkommazahl. **Warum das nötig ist:** In der Formel wird multipliziert und geteilt. Mit Int ginge das schief:

- Beispiel: Rohwert 13824 bei CF203, Bereich 5 l/s. In Int: `13824 × 5 = 69120` → **Überlauf**, Int geht nur bis 32767.
- Selbst ohne Überlauf: Eine Int-Division schneidet die Nachkommastellen ab (`5 / 2 = 2`). Aus 2,5 l/s würde 2.

### Zeile 0006–0013 – Begrenzen („clamp“)

| Zeile | Fall | Wirkung |
|---|---|---|
| 0007–0009 | `r < 0` (Strom unter 4 mA) | auf 0 setzen → Ergebnis = RangeMin |
| 0011–0013 | `r > 27648` (Strom über 20 mA) | auf 27648 setzen → Ergebnis = RangeMax |

**Warum:** Ohne Begrenzung würde ein Strom von 3,8 mA (Rohwert ≈ −346) einen **negativen Durchfluss** ergeben (−0,06 l/s) und 21 mA (Rohwert 29376) einen Füllstand von **106 %**. Physikalisch ist das Unsinn, und es stört Bargraphen und Grenzwerte.

Das Begrenzen ist **keine Fehlererkennung**. Ob das Signal kaputt ist (Drahtbruch, < 3,6 mA oder > 21 mA nach NAMUR NE43), prüft **FC2 in Zeile 0009 vorher** und setzt dort `Fault`. FC1 sorgt nur dafür, dass der angezeigte Wert im Messbereich bleibt.

### Zeile 0015 – die Umrechnung (Geradengleichung)

```
Scale = RangeMin + (RangeMax − RangeMin) × r / 27648
```

Das ist eine **Gerade durch zwei Punkte**:
- Punkt 1: r = 0 → Scale = RangeMin (4 mA)
- Punkt 2: r = 27648 → Scale = RangeMax (20 mA)

`r / 27648` ist der **Anteil** am Messbereich (0 … 1), `(RangeMax − RangeMin)` die **Spanne**, `RangeMin` der **Startwert**.

| Messstelle | Bereich | Rohwert | Rechnung | Ergebnis |
|---|---|---|---|---|
| CF203 | 0 … 5 l/s | 13824 (12 mA) | 0 + 5 × 13824 / 27648 | **2,5 l/s** |
| CL201 | 0 … 100 % | 6912 (8 mA) | 0 + 100 × 6912 / 27648 | **25 %** |
| CT201 | 0 … 60 °C | 27648 (20 mA) | 0 + 60 × 1 | **60 °C** |
| CT201 | 0 … 60 °C | −346 (3,8 mA) | r → 0 (Zeile 0008) | **0 °C** |
| Beispiel mit RangeMin ≠ 0 | −20 … 80 °C | 13824 | −20 + 100 × 0,5 | **30 °C** |

Wenn RangeMin = RangeMax = 0 (DB1 vor FC4): `0 + 0 × … = 0` → jeder Messwert 0 (siehe `Program_Overview.md` 3.1).

---

## 5. Gut zu wissen

- **Warum ein FC:** FC1 muss sich nichts merken. Gleiche Eingabe → gleiches Ergebnis (siehe Frage FC vs. FB).
- **Siemens-Standard:** In der S7-300-Bibliothek gibt es **FC105 „SCALE“**, der dasselbe macht (zusätzlich mit Parameter BIPOLAR und Fehlercode). Im Projekt wurde ein eigener, kürzerer FC1 verwendet: übersichtlich, ohne Fehlercode, weil die Fehlererkennung in FC2 sitzt.
- **Umgekehrte Bereiche** gehen auch (RangeMin > RangeMax). Die Formel bleibt richtig.
- FC1 hat **keine globalen Zugriffe**. Er arbeitet nur mit seinen Parametern und ist damit in jedem Projekt wiederverwendbar.
