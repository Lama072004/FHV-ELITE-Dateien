# 03 – FC3 „ProcessAI_PA“ erklärt

> Teil der Bausteinreihe in `_Program_Explanation` (Einstieg: `Program_Overview.md`).
> Grundlage: TIA-Druck `Program-Modules(Print)_2026_10_09/01_Program Blocks/FCs.pdf`, ProcessAI_PA [FC3]. Zeilennummern = TIA-Editor.

---

## 1. Aufgabe in einem Satz

FC3 ist das **Gegenstück zu FC2 für die PROFIBUS-PA-Messungen** (CF204, CP202, CP203). Er übernimmt den fertigen Messwert, bewertet das **Statusbyte** des Geräts und bildet die vier Grenzwertalarme mit Hysterese.

Name: **Process** (verarbeiten) **AI** (Analog Input) **_PA** (von einem PROFIBUS-PA-Gerät).

## 2. Wo und wie oft wird FC3 aufgerufen?

```
OB35 (alle 100 ms) → FC5 ReadMeasurements → FC3 (3×)
```

| FC5 Zeile | Value | Status | M |
|---|---|---|---|
| 0018 | `"LFA01CF204_Value":P` (%ID313) | `"LFA01CF204_Status":P` (%IB317) | `"Measurements".CF204` |
| 0019 | `"LFA01CP202_Value":P` (%ID293) | `"LFA01CP202_Status":P` (%IB297) | `"Measurements".CP202` |
| 0020 | `"LFA01CP203_Value":P` (%ID303) | `"LFA01CP203_Status":P` (%IB307) | `"Measurements".CP203` |

Ein PA-Messwert belegt **5 Byte** im Eingangsbereich: 4 Byte Wert + 1 Byte Status, direkt hintereinander (z. B. CF204: Byte 313 … 316 = Wert, 317 = Status).

---

## 3. Unterschied zu FC2 auf einen Blick

| | FC2 (verdrahtet) | FC3 (PROFIBUS PA) |
|---|---|---|
| Was ankommt | Rohwert 0 … 27648 (Int) | fertiger Messwert in l/min bzw. bar (Real) + Statusbyte |
| Skalieren | ja, über FC1 | **nein**, der Bereich ist im Gerät eingestellt |
| Fehlererkennung | über den Strom (NAMUR NE43) | über das **Statusbyte**, das das Gerät selbst schickt |
| Hysterese | 1 % des Messbereichs | 1 % der Spanne **LL … HH** (ein Messbereich ist im Programm nicht bekannt) |
| Datentyp | typAI (mit Raw, RangeMin/Max) | typAI_PA (mit Status, Good, ohne Bereich) |
| Grenzwertalarme | identisch | identisch |

---

## 4. Block Interface

```
Input
    Value         Real          Messwert vom PA-Gerät (IEEE-754)
    Status        Byte          Statusbyte vom PA-Gerät
Output            –
InOut
    M             "typAI_PA"    kompletter Datensatz der Messstelle in DB1
Temp
    quality       Byte          Qualitätsbits aus dem Status (Offset 0.0)
    hyst          Real          Hysterese (Offset 2.0)
Constant          –
Return
    ProcessAI_PA  Void          kein Rückgabewert
```

### Input – `Value` (Real)

Der Messwert kommt **schon fertig in physikalischer Einheit** vom Gerät, als 32-Bit-Gleitkommazahl nach **IEEE-754**. Das ist genau das Format des S7-Datentyps **Real**. Deshalb kann die SPS die 4 Byte direkt als Real lesen (`%ID313:P`), ohne Umrechnung.

### Input – `Status` (Byte)

Mit jedem Wert schickt das PA-Gerät ein Statusbyte. Darin sagt es selbst, ob der Wert gut ist. Die obersten zwei Bits sind die **Qualität** (siehe 5.2).

### InOut – `M` vom Typ `"typAI_PA"` (UDT2)

Gleiches Prinzip wie bei FC2: Zeiger auf den Datensatz in DB1, FC3 liest und schreibt dort direkt.

| Element | Typ | Offset | FC3 … | Wer setzt es sonst |
|---|---|---|---|---|
| Value | Real | 0.0 | **schreibt** (0006) | – |
| Status | Byte | 4.0 | **schreibt** (0007) | – |
| Good | Bool | 5.0 | **schreibt** (0012) | – |
| LimitHH / H / L / LL | Real | 6.0 … 18.0 | **liest** (0017, 0019–0025) | FC4 |
| AlarmHH / H / L / LL | Bool | 22.0 … 22.3 | **liest und schreibt** (Selbsthaltung) | – |
| Fault | Bool | 22.4 | **schreibt** (0014), **liest** (0019–0025) | – |

**Warum ein eigener UDT und nicht typAI?** Ein PA-Wert hat keinen Rohwert und keinen Messbereich, dafür aber Status und Good. Mit typAI gäbe es leere Felder (Raw, RangeMin, RangeMax) und Status/Good fehlten.

### Temp – `quality` (Byte) und `hyst` (Real)

- `quality`: die zwei Qualitätsbits, herausgeschnitten aus dem Status. Wird zweimal gebraucht (0012, 0014), deshalb einmal berechnet und zwischengespeichert.
- `hyst`: Hysterese wie in FC2.
- Beide nur während des Aufrufs nötig → Temp. Beide werden vor der ersten Verwendung beschrieben.

### Output / Constant – leer, Return – `Void`

Wie bei FC2: Alle Ergebnisse stehen in `M`. Konstanten wären `2#1100_0000` (16#C0), `2#1000_0000` (16#80), `2#0000_0000`, `0.01`. Seit 09.10.2026 stehen die Masken im Code **binär** (T-39).

---

## 5. Programminhalt Zeile für Zeile

```scl
0001 // Same job for a PROFIBUS PA measurement. The device already delivers
0002 // the value as an IEEE-754 float in engineering units, so there is
0003 // nothing to scale - only the status byte has to be evaluated.
0004 // Needs the temp variables quality (Byte) and hyst (Real).
0005
0006 #M.Value := #Value;
0007 #M.Status := #Status;
0008
0009 // PA profile: quality in the two most significant bits
0010 // 2#00 = BAD 2#01 = UNCERTAIN 2#10 = GOOD
0011 #quality := #Status AND BYTE#2#1100_0000; // -> relevant Bits for quality (Bitmasking)
0012 #M.Good := #quality = BYTE#2#1000_0000;
0013 // only BAD is a fault - UNCERTAIN values are still used
0014 #M.Fault := #quality = BYTE#2#0000_0000;
0015
0016 // hysteresis 1 % of the span between the LL and HH limit
0017 #hyst := ABS(#M.LimitHH - #M.LimitLL) * 0.01;
0018
0019 #M.AlarmHH := NOT #M.Fault AND ((#M.Value >= #M.LimitHH) OR (#M.AlarmHH AND #M.Value > #M.LimitHH - #hyst));
0020
0021 #M.AlarmH := NOT #M.Fault AND ((#M.Value >= #M.LimitH) OR (#M.AlarmH AND #M.Value > #M.LimitH - #hyst));
0022
0023 #M.AlarmL := NOT #M.Fault AND ((#M.Value <= #M.LimitL) OR (#M.AlarmL AND #M.Value < #M.LimitL + #hyst));
0024
0025 #M.AlarmLL := NOT #M.Fault AND ((#M.Value <= #M.LimitLL) OR (#M.AlarmLL AND #M.Value < #M.LimitLL + #hyst));
0026
```

### 5.1 Zeile 0006–0007 – Wert und Status übernehmen

Beide werden 1:1 in DB1 kopiert: der Wert für Anzeige, Regler und Mittelwert, der Status zur Diagnose (in der Beobachtungstabelle sieht man den genauen Statuscode).

### 5.2 Zeile 0011 – Qualitätsbits herausschneiden (AND-Maske)

Das Statusbyte nach PROFIBUS-PA-Profil:

```
Bit:   7   6   5   4   3   2   1   0
      [Qualität][  Unterstatus  ][Grenzen]
```

Nur die **Bits 7 und 6** sagen, wie gut der Wert ist. Die übrigen Bits sind Details (z. B. „Wartung nötig“, „Wert an Messbereichsgrenze“).

`Status AND 16#C0` – **AND mit Maske** behält nur die Bits, wo die Maske 1 hat, alle anderen werden 0:

```
16#C0           = 1100 0000
Status  16#8C   = 1000 1100   (GOOD + irgendein Unterstatus)
AND             = 1000 0000   = 16#80  → GOOD
```

Gegenstück zu FC7: Dort wird mit **OR** ein Bit **gesetzt**, hier mit **AND** werden Bits **ausgeblendet**.

### 5.3 Zeile 0012 und 0014 – Good und Fault

| Bits 7–6 | `quality` | Bedeutung | Good (0012) | Fault (0014) | Wert wird … |
|---|---|---|---|---|---|
| 00 | 16#00 | **BAD** – Gerät defekt, Sensor kaputt, keine Kommunikation | 0 | **1** | nicht für Alarme benutzt |
| 01 | 16#40 | **UNCERTAIN** – Wert unsicher (z. B. außerhalb Messbereich, Simulation) | 0 | 0 | weiter benutzt |
| 10 | 16#80 | **GOOD** | **1** | 0 | normal benutzt |
| 11 | 16#C0 | GOOD (Kaskade, ältere Profilversion) | 0 | 0 | weiter benutzt |

**Warum nur BAD = Fault?** Ein UNCERTAIN-Wert ist meist noch brauchbar (z. B. leicht über dem Messbereich). Würde man ihn als Fehler werten, gäbe es Alarme und Abschaltungen, obwohl der Prozess in Ordnung ist (geändert am 26.09.2026, U-80).

**Warum dann `Good` extra?** Für Stellen, die **nur sichere Werte** wollen: FB6 (Mittelwert) speichert nur Werte mit `CF204.Good = 1` in den Ringpuffer.

`#quality = BYTE#2#1000_0000` (= 16#80) ist ein **Vergleich**, das Ergebnis ist TRUE oder FALSE und wird direkt dem Bool zugewiesen. Kein IF nötig.

### 5.4 Zeile 0017 – Hysterese

Ein PA-Gerät liefert keinen Messbereich ans Programm. Deshalb wird als Ersatz die Spanne zwischen dem **unteren und oberen Alarmgrenzwert** genommen:

| Messstelle | LimitLL … LimitHH (FC4) | hyst |
|---|---|---|
| CF204 | 0,5 … 55 l/min | 0,545 l/min |
| CP202 | 0,1 … 5,5 bar | 0,054 bar |
| CP203 | 0,1 … 5,5 bar | 0,054 bar |

### 5.5 Zeile 0019–0025 – Grenzwertalarme

**Identisch mit FC2** (siehe `02_FC2_ProcessAI.md` 4.5): Einschalten bei Erreichen der Grenze, Selbsthaltung bis der Wert um `hyst` zurück ist, bei `Fault` alle Alarme aus.

Beispiel CF204 LL (0,5 l/min): kommt bei ≤ 0,5, geht bei ≥ 1,045 l/min.

---

## 6. Wer benutzt die Ergebnisse?

| Ergebnis in DB1 | genutzt von |
|---|---|
| CF204.Value | **FB4** (Regler-Istwert), **FB6** (Mittelwert), HMI |
| CF204.Good | **FB6** (`Valid` – nur gute Werte in den Puffer) |
| CP202 / CP203.Value | HMI |
| Fault (alle 3) | FC7 → Meldungen „… status bad“ (Word3 Bit 0 … 2) |
| CF204.AlarmHH / LL, CP202 / CP203.AlarmHH | FC7 → Meldungen (Word3 Bit 3 … 6) |

---

## 7. Gut zu wissen

- **Kein Skalieren:** Ob CF204 0 … 100 oder 0 … 150 l/min misst, steht im Gerät. Für FC3 ist das egal. Für den Regler (FB4 `PV_Range`) aber nicht → offen (U-85).
- **Regler und Fault:** FB4 nimmt `CF204.Value` **ohne** auf `Fault` zu schauen. Bei Status BAD regelt er auf einen ungültigen Wert. In der Sequenz fällt das über die Toleranz- und Pumpenüberwachung auf (Fault 50 / 250 / 260); als Verbesserung könnte FB4 bei `CF204.Fault` auf Hand gehen. *(Hinweis, keine Änderung)*
- **Teilnehmer ausgefallen:** Ist ein PA-Gerät oder der Koppler weg, schlägt der `:P`-Zugriff fehl (OB122, leer) → der gelesene Wert ist nicht verlässlich; OB86 / FC8 melden den Stationsausfall (Meldung 37). *(im Online-Test prüfen, welcher Status dann in DB1 steht)*
