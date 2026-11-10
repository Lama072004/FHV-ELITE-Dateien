# 14 – FB6 „FlowAverage“ erklärt (gleitender Mittelwert CF204)

> Teil der Bausteinreihe in `_Program_Explanation` (Einstieg: `Program_Overview.md`).
> Grundlage: TIA-Druck `Program-Modules(Print)_2026_10_09/01_Program Blocks/FBs.pdf` (FB6 Zeile 1 – 30), Doku `FB6_FlowAverage.md`.
> Zeilennummern = TIA-Editor.

---

## 1. Aufgabe in einem Satz

FB6 merkt sich die **letzten 100 Messwerte** des Durchflusses CF204 und berechnet daraus den **Mittelwert** – bei 100 ms Takt also den Durchschnitt der **letzten 10 Sekunden**. Angezeigt wird er im Bild Control als **„Average (100 val.)“**.

Wozu? Der Momentanwert eines Durchflusses schwankt (Messrauschen, Pumpe). Der Mittelwert ist **ruhiger** und zeigt, ob der Durchfluss im Schnitt passt.

---

## 2. Aufruf

`OB35` Network 3 – **alle 100 ms**, ohne Bedingung, nach FC5 (Messwerte) und FB4 (Regler).

| Parameter | Operand |
|---|---|
| Value | "Measurements".CF204.Value (DB1.DBD226) – Durchfluss l/min |
| Valid | "Measurements".CF204.Good (DB1.DBX231.0) – PA-Status GOOD (aus FC3) |
| Average | **nicht beschaltet** – das HMI liest direkt `"FlowAverage_CF204".Average` (DB15.DBD6) |

Instanz-DB: **DB15 „FlowAverage_CF204“**, alle Elemente remanent.

**Warum OB35?** 100 Werte × 100 ms = genau 10 s. Im OB1 (unregelmäßige Zykluszeit) wäre unklar, welchen Zeitraum der Mittelwert abdeckt.

---

## 3. Block Interface

| Bereich | Name | Typ | Wozu |
|---|---|---|---|
| Input | `Value` | Real | neuer Messwert |
| Input | `Valid` | Bool | nur gültige Werte (Status GOOD) werden gespeichert |
| Output | `Average` | Real | Mittelwert |
| Static | `Buffer` | **Array[0..99] of Real** | die 100 letzten Werte (400 Byte) |
| Static | `Index` | Int | Platz, auf den der **nächste** Wert geschrieben wird (0 … 99) |
| Static | `Count` | Int | wie viele Plätze schon belegt sind (0 … 100) |
| Temp | `i` | Int | Schleifenzähler |
| Temp | `sum` | Real | Zwischensumme |

**Warum Static?** Die 100 Werte müssen von Aufruf zu Aufruf **erhalten bleiben** – das geht nur im Instanz-DB eines FB. Ein FC hätte kein Gedächtnis.

---

## 4. Das Prinzip: Ringpuffer

Ein Array mit 100 Plätzen, in das reihum geschrieben wird. Ist man bei Platz 99 angekommen, geht es bei 0 weiter – der **älteste** Wert wird überschrieben.

```
Platz:    0     1     2    …    97    98    99
        [48.2][49.0][50.1] … [47.9][48.5][49.3]
                      ▲
                    Index = 2  → hier kommt der nächste Wert hin
                                 (der Wert, der hier steht, ist der älteste)
```

Man muss nie Werte „verschieben“ – nur der Zeiger `Index` wandert im Kreis. Das ist schnell und einfach.

---

## 5. Programminhalt

### 5.1 Zeile 0009 – 0018: neuen Wert speichern

```scl
IF #Valid THEN                         // nur gültige Messwerte
  #Buffer[#Index] := #Value;           // Wert an den aktuellen Platz schreiben
  #Index := #Index + 1;                // Zeiger einen Platz weiter
  IF #Index > 99 THEN
    #Index := 0;                       // nach 99 wieder bei 0 anfangen (Ring)
  END_IF;
  IF #Count < 100 THEN
    #Count := #Count + 1;              // zählt bis 100, dann bleibt er stehen
  END_IF;
END_IF;
```

| Zeile | Was |
|---|---|
| 0009 | Ungültiger Wert (Status nicht GOOD, z. B. Gerät ausgefallen) → wird **nicht** gespeichert, damit er den Mittelwert nicht verfälscht |
| 0010 | `#Buffer[#Index]` = **indirekte Adressierung**: Welcher Platz beschrieben wird, steht in der Variable `Index` |
| 0011 – 0014 | Zeiger weiter, am Ende zurück auf 0 |
| 0015 – 0017 | `Count` zeigt, wie viele Plätze gültig sind – wichtig in den ersten 10 s, solange der Puffer noch nicht voll ist |

### 5.2 Zeile 0021 – 0030: Mittelwert berechnen

```scl
#sum := 0.0;
FOR #i := 0 TO #Count - 1 DO           // über alle belegten Plätze
  #sum := #sum + #Buffer[#i];          // aufsummieren
END_FOR;

IF #Count > 0 THEN
  #Average := #sum / INT_TO_REAL(#Count);   // Summe / Anzahl
ELSE
  #Average := 0.0;                     // noch kein Wert → 0 (keine Division durch 0)
END_IF;
```

| Zeile | Was |
|---|---|
| 0021 | Summe vor jeder Berechnung auf 0 (Temp – hat sonst einen Zufallswert) |
| 0022 – 0024 | **FOR-Schleife**: Platz 0 bis `Count − 1` addieren. Bei vollem Puffer 0 … 99 = 100 Werte |
| 0027 | `INT_TO_REAL`: `Count` ist Int, `sum` ist Real → für die Division umwandeln |
| 0026 / 0029 | Schutz vor Division durch 0 (direkt nach dem ersten Laden ist `Count` = 0) |

**Warum funktioniert `0 … Count−1` auch beim Anlaufen?** `Index` und `Count` starten beide bei 0 und wachsen gemeinsam. Solange der Puffer nicht voll ist, sind genau die Plätze 0 … Count−1 beschrieben. Ist er voll (Count = 100), sind alle Plätze gültig – egal, wo `Index` gerade steht.

---

## 6. Beispiel

Durchfluss steigt nach dem Start an, der Puffer ist anfangs leer:

| Aufruf | Value | geschrieben auf | Index danach | Count | Average |
|---|---|---|---|---|---|
| 1 | 10.0 | Buffer[0] | 1 | 1 | 10.0 / 1 = **10.0** |
| 2 | 20.0 | Buffer[1] | 2 | 2 | 30.0 / 2 = **15.0** |
| 3 | 30.0 | Buffer[2] | 3 | 3 | 60.0 / 3 = **20.0** |
| … | | | | | |
| 100 | 50.0 | Buffer[99] | **0** | 100 | Mittel aller 100 |
| 101 | 50.2 | Buffer[0] (ältester überschrieben) | 1 | 100 | Mittel der letzten 100 |

---

## 7. Gut zu wissen

- **Rechenzeit:** Jeder Aufruf addiert bis zu 100 Real-Werte – für eine 314C kein Problem (Zyklus OB35 bleibt weit unter 100 ms).
- **Ungültige Werte** verlängern den Zeitraum: Bei Status BAD wird nichts gespeichert → der Mittelwert besteht aus älteren Werten (U-Liste: „letzte 10 s“ gilt nur bei durchgehend gültigem Signal).
- **Remanent:** Nach STOP → RUN bleiben Puffer, Index und Count erhalten – der Mittelwert startet mit den alten Werten.
- **Nur Anzeige:** `Average` wird von keinem anderen Baustein benutzt (nicht vom Regler, nicht von der Sequenz) – nur vom HMI (U-62).
- **Index von außen ändern** (z. B. per HMI/Watch table auf 150) → Zugriff außerhalb des Arrays → Bereichsfehler, OB121 (leer, CPU läuft weiter).

---

## 8. Neue SCL-Elemente in FB6

| SCL | Bedeutung | C |
|---|---|---|
| `Array[0..99] of Real` | Feld mit 100 Real-Werten, Index 0 … 99 | `float Buffer[100];` |
| `#Buffer[#Index]` | Element über eine Variable ansprechen (indirekt) | `Buffer[Index]` |
| `FOR #i := 0 TO #Count - 1 DO … END_FOR;` | Zählschleife, **inklusive** Endwert | `for (i = 0; i <= Count - 1; i++) { … }` |
| `INT_TO_REAL(#Count)` | Int → Real | `(float)Count` |

**C-Gegenstück komplett:**
```c
if (Valid) {
    Buffer[Index] = Value;
    Index = Index + 1;
    if (Index > 99) Index = 0;
    if (Count < 100) Count = Count + 1;
}
sum = 0.0f;
for (i = 0; i <= Count - 1; i++) sum = sum + Buffer[i];
Average = (Count > 0) ? sum / (float)Count : 0.0f;
```
