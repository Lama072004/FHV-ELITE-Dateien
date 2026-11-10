# FB6_FlowAverage – Gleitender Mittelwert Durchfluss CF204

> **Grundlage:** `Program-Modules(Print)_2026_09_25/01_Program Blocks/FBs.pdf`, Seite 4 – 6; Instanz-DB aus `DBs.pdf`.
> **Code-Stand 09.10.2026:** TIA-Druck `Program-Modules(Print)_2026_10_09` – unverändert (nur Formatierung).
> Was im Ausdruck nicht zu sehen ist, ist mit **[fehlt]** markiert. Offene Punkte zusätzlich in `Unklar.md`.

---

## 1. Kopf

| Punkt | Wert |
|---|---|
| Baustein | FB6 |
| Name | FlowAverage |
| Typ | FB |
| Sprache | **SCL** |
| Nummerierung | Automatic |
| Title / Author / Comment / Family | – (leer) |
| Version | 0.1 |
| Instanz | DB15 "FlowAverage_CF204" |
| Aufruf | OB35 Network 3 (100 ms), immer |

---

## 2. Zweck

Laut Code-Kommentar:

> Ring buffer with the 100 latest values of the flow loop CF204. Called from OB35 (100 ms) → the buffer covers the last 10 s. The oldest value is overwritten; the average is recalculated over all stored values every call.

---

## 3. Schnittstelle

Bei allen Elementen: *Accessible / Writable from HMI/OPC UA/Web API* = True, *Visible in HMI engineering* = True.

| Bereich | Name | Datentyp | Offset | Default | Setpoint | Kommentar |
|---|---|---|---|---|---|---|
| Input | Value | Real | 0.0 | 0.0 | False | Messwert CF204 |
| Input | Valid | Bool | 4.0 | false | False | nur gültige Werte speichern |
| Output | Average | Real | 6.0 | 0.0 | False | Mittelwert der gespeicherten Werte |
| InOut | – | – | – | – | – | leer |
| Static | Buffer | Array[0..99] of Real | 10.0 … 406.0 | je 0.0 | False | die 100 letzten Werte |
| Static | Index | Int | 410.0 | 0 | False | nächste Schreibposition |
| Static | Count | Int | 412.0 | 0 | **True** | Anzahl belegter Plätze (0…100) |
| Temp | i | Int | 0.0 | – | – | Schleifenzähler |
| Temp | sum | Real | 2.0 | – | – | Summe |
| Constant | – | – | – | – | – | leer |

Instanzgröße: 414 Byte (0 … 413).

---

## 4. Code (SCL, Zeile 1 – 30, Stand 09.10.2026)

```scl
// ---------------------------------------------------------------
// Ring buffer with the 100 latest values of the flow loop CF204.
// Called from OB35 (100 ms) -> the buffer covers the last 10 s.
// The oldest value is overwritten; the average is recalculated
// over all stored values every call.
// ---------------------------------------------------------------

// ---- store the new value (only if the measurement is valid) ----
IF #Valid THEN
  #Buffer[#Index] := #Value; // indirect addressing via index
  #Index := #Index + 1;
  IF #Index > 99 THEN
    #Index := 0; // wrap around
  END_IF;
  IF #Count < 100 THEN
    #Count := #Count + 1;
  END_IF;
END_IF;

// ---- average over all stored values ----------------------------
#sum := 0.0;
FOR #i := 0 TO #Count - 1 DO
  #sum := #sum + #Buffer[#i];
END_FOR;

IF #Count > 0 THEN
  #Average := #sum / INT_TO_REAL(#Count);
ELSE
  #Average := 0.0;
END_IF;
```

---

## 5. Funktionsbeschreibung

- **Speichern:** Nur bei `Valid` (= "Measurements".CF204.Good) wird der Wert an `Buffer[Index]` geschrieben; `Index` läuft 0 … 99 im Kreis, `Count` steigt bis 100.
- **Mittelwert:** Summe über `Buffer[0 … Count−1]` / Count. Solange der Puffer noch nicht voll ist, zählen nur die bisher geschriebenen Werte.
- Bei ungültigem Messwert wird nichts gespeichert, der Mittelwert bleibt über die vorhandenen Werte bestehen → „letzte 10 s“ gilt nur, wenn alle Werte gültig sind *(Interpretation)*.
- Nach Neustart bleiben Buffer/Index/Count erhalten, wenn DB15 remanent ist → siehe Instanz-DB.

---

## 6. Beschaltung (aus OB35 NW3)

| Parameter | Operand |
|---|---|
| Value | %DB1.DBD226 "Measurements".CF204.Value |
| Valid | %DB1.DBX231.0 "Measurements".CF204.Good |
| Average | **nicht beschaltet** – Wert steht in DB15.Average (DBD6) |

---

## 7. Aufrufe

| Richtung | Baustein |
|---|---|
| Ruft auf | – |
| Wird aufgerufen von | OB35 Network 3 |

---

## 8. Bemerkungen / offene Punkte

- **U-62:** `Average` wird nicht verschaltet – wird er nur von der HMI aus DB15 gelesen?
- **U-84:** `Count` hat als einziges Element *Setpoint* = True (Absicht?).
- FB6 und FC5 laufen ohne Bedingung alle 100 ms (OB35, seit 09.10.2026 ohne M0.2).
- Wird `Index` (z. B. von der HMI, *Writable* = True) auf einen Wert außerhalb 0 … 99 gesetzt, entsteht ein Bereichsfehler → OB121 (leer) *(Hinweis)*.

---

## 9. Instanz-DB

Quelle: DBs.pdf, Seite 7 – 8.

| Punkt | Wert |
|---|---|
| DB | DB15 "FlowAverage_CF204" |
| Nummerierung / Version | Automatic / 0.1 |
| Startwerte | = Default-Werte von FB6 (alle 0) |
| Retain | alle **True** → Puffer, Index und Count bleiben über Neustart erhalten |

Wichtige Adressen: Average DBD6, Buffer DBD10 … DBD406, Index DBW410, Count DBW412.

---

## Quelle

- FBs.pdf S. 4 – 6; DBs.pdf S. 7 – 8

---

## HMI

`Average` wird im Bild **Control** als „Average (100 val.)“ in l/min angezeigt.
