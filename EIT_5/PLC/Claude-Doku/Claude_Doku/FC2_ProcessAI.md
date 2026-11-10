# FC2_ProcessAI – Verarbeitung eines verdrahteten Analogeingangs

> **Grundlage:** TIA-Druck `Program-Modules(Print)_2026_09_26/01_Program Blocks/FCs.pdf` (Stand 26.09.2026).
> **Code-Stand 09.10.2026:** TIA-Druck `Program-Modules(Print)_2026_10_09` – Grenzwertalarme jeweils auf eine Zeile zusammengezogen (Zeile 0020 – 0026) – keine Funktionsänderung.
> Was im Ausdruck nicht zu sehen ist, ist mit **[fehlt]** markiert. Offene Punkte zusätzlich in `Unklar.md`.

---

## 1. Kopf

| Punkt | Wert |
|---|---|
| Baustein | FC2 |
| Name | ProcessAI |
| Typ | FC |
| Sprache | **SCL** |
| Nummerierung | Automatic |
| Title / Author / Family | – (leer) |
| Version | 0.1 |

**Bausteinkommentar:**

> FC ProcessAI – One block for every hardwired measurement: scaling, wire break detection and limit monitoring, written into the shared DB.

---

## 2. Zweck

Ein Aufruf je **verdrahteter Messstelle** (AI 8x12BIT, 4 … 20 mA):

1. Rohwert übernehmen,
2. Drahtbruch / Bereichsüberschreitung erkennen,
3. mit FC1 "Scale" in den physikalischen Wert umrechnen,
4. Grenzwerte HH / H / L / LL überwachen.

Das Ergebnis steht in der übergebenen Struktur vom Typ `typAI` (in DB1 "Measurements").

---

## 3. Schnittstelle

| Bereich | Name | Datentyp | Kommentar |
|---|---|---|---|
| Input | Raw | Int | Rohwert der Analogbaugruppe |
| Output | – | – | leer |
| InOut | M | "typAI" | Messstelle in DB1 (Aufbau siehe `UDT1_typAI.md`) |
| Temp | hyst | Real | Hysterese (1 % des Messbereichs) |
| Constant | – | – | leer |
| Return | ProcessAI | Void | – |

Beim InOut `M` zeigt der Ausdruck als Kommentar den Kopfkommentar der UDT typAI (Hinweis auf die externe SCL-Quelle).

---

## 4. Code (SCL, Zeile 1 – 27, Stand 09.10.2026)

```scl
// One block for every hardwired measurement: scaling, wire break
// detection and limit monitoring, written into the shared DB.
// Needs the temp variable hyst (Real) in the interface.

#M.Raw := #Raw;

// NAMUR NE43: below 3.6 mA (raw -691) or above 21 mA (raw 29376)
// = sensor fault / wire break
#M.Fault := (#Raw >= 29376) OR (#Raw <= -691);

#M.Value := "Scale"(Raw := #Raw,
          RangeMin := #M.RangeMin,
          RangeMax := #M.RangeMax);

// hysteresis 1 % of the measuring range - an alarm only goes away
// when the value has moved back by the hysteresis
#hyst := ABS(#M.RangeMax - #M.RangeMin) * 0.01;


#M.AlarmHH := NOT #M.Fault AND ((#M.Value >= #M.LimitHH) OR (#M.AlarmHH AND #M.Value > #M.LimitHH - #hyst));

#M.AlarmH := NOT #M.Fault AND ((#M.Value >= #M.LimitH) OR (#M.AlarmH AND #M.Value > #M.LimitH - #hyst));

#M.AlarmL := NOT #M.Fault AND ((#M.Value <= #M.LimitL) OR (#M.AlarmL AND #M.Value < #M.LimitL + #hyst));

#M.AlarmLL := NOT #M.Fault AND ((#M.Value <= #M.LimitLL) OR (#M.AlarmLL AND #M.Value < #M.LimitLL + #hyst));
```

---

## 5. Funktionsbeschreibung

| Schritt | Beschreibung |
|---|---|
| Rohwert | `M.Raw` = Eingang `Raw` (zur Anzeige / Diagnose) |
| Fehler | `M.Fault` = TRUE bei Raw ≥ **29376** (> 21 mA) oder Raw ≤ **−691** (< 3,6 mA) – Grenzen nach **NAMUR NE43** |
| Skalierung | `M.Value` = FC1 "Scale"(Raw, RangeMin, RangeMax) – siehe `FC1_Scale.md` |
| Hysterese | `hyst` = 1 % von (RangeMax − RangeMin) |
| Grenzwerte | Alarm **kommt** bei Value ≥ Limit (HH/H) bzw. ≤ Limit (L/LL); er **geht** erst, wenn der Wert um `hyst` zurückgegangen ist (Selbsthaltung über das eigene Alarmbit) |

- Bei Fault werden alle vier Alarme unterdrückt, `Value` wird trotzdem berechnet.
- Die Drahtbruchprüfung der Baugruppe ist in der Hardware aus (U-14) → Erkennung nur über den Rohwert.
- Beispiel CL201 (0 … 100 %): LL-Alarm bei 10 % kommt bei ≤ 10 %, geht erst bei > 11 % → kein Flattern der Pumpenfreigabe in FC6.

**Umrechnung der Schwellen** (S7-Analogwert 4 … 20 mA: 0 = 4 mA, 27648 = 20 mA, 1 mA = 1728):

| Schwelle | Rohwert | entspricht |
|---|---|---|
| Überlauf | ≥ 29376 | ≥ 21,0 mA |
| Unterlauf | ≤ −691 | ≤ 3,6 mA |

U-78 und U-79 erledigt (26.09.2026).

---

## 6. Aufrufe

| Richtung | Baustein |
|---|---|
| Ruft auf | FC1 "Scale" |
| Wird aufgerufen von | FC5 "ReadMeasurements" (siehe `FC5_ReadMeasurements.md`) |

---

## 7. Bemerkungen / offene Punkte

- FC5 und damit FC2 laufen ohne Bedingung alle 100 ms (seit 09.10.2026 ohne M0.2).

---

## 8. Quelle

- FCs.pdf, Seite 7 – 8
