# FC1_Scale – Rohwert in physikalischen Wert umrechnen

> **Grundlage:** `Program-Modules(Print)_2026_09_25/01_Program Blocks/FCs.pdf`, Seite 12.
> **Code-Stand 09.10.2026:** TIA-Druck `Program-Modules(Print)_2026_10_09` – unverändert.
> Was im Ausdruck nicht zu sehen ist, ist mit **[fehlt]** markiert. Offene Punkte zusätzlich in `Unklar.md`.

---

## 1. Kopf

| Punkt | Wert |
|---|---|
| Baustein | FC1 |
| Name | Scale |
| Typ | FC mit Rückgabewert |
| Sprache | **SCL** |
| Nummerierung | Automatic |
| Title / Author / Family | – (leer) |
| Version | 0.1 |

**Bausteinkommentar:**

> FC Scale – Converts a raw SM 331 value into engineering units. 4..20 mA gives 0..27648 over the nominal range.

---

## 2. Zweck

Rechnet den Rohwert einer SM 331 (0 … 27648 bei 4 … 20 mA) linear in den physikalischen Wert zwischen `RangeMin` und `RangeMax` um. Werte außerhalb des Nennbereichs werden begrenzt.

---

## 3. Schnittstelle

| Bereich | Name | Datentyp | Default | Kommentar |
|---|---|---|---|---|
| Input | Raw | Int | – | Rohwert |
| Input | RangeMin | Real | – | physikalischer Wert bei 4 mA |
| Input | RangeMax | Real | – | physikalischer Wert bei 20 mA |
| Output / InOut / Constant | – | – | – | leer |
| Temp | r | Real | 0.0 | Zwischenwert |
| Return | Scale | **Real** | – | skalierter Wert |

---

## 4. Code (SCL, Zeile 1 – 16, Stand 09.10.2026)

```scl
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

## 5. Funktionsbeschreibung

`Scale = RangeMin + (RangeMax − RangeMin) × r / 27648`, mit r auf 0 … 27648 begrenzt.

| Rohwert | Ergebnis |
|---|---|
| < 0 (unter 4 mA) | RangeMin |
| 0 … 27648 | linear RangeMin … RangeMax |
| > 27648 (über 20 mA) | RangeMax |

Beispiel CF203 (0 … 5 l/s): Rohwert 13824 → 2,5 l/s.

Die Fehlererkennung (Drahtbruch / Überlauf) macht nicht FC1, sondern FC2 vor dem Aufruf.

---

## 6. Aufrufe

| Richtung | Baustein |
|---|---|
| Ruft auf | – |
| Wird aufgerufen von | FC2 "ProcessAI" |

---

## 7. Bemerkungen / offene Punkte

- Keine offenen Punkte zu FC1 selbst.
- Die Aufrufkette FC5 → FC2 → FC1 läuft ohne Bedingung alle 100 ms (OB35, seit 09.10.2026 ohne M0.2).

---

## 8. Quelle

- FCs.pdf, Seite 12
