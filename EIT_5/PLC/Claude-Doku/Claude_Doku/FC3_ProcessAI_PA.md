# FC3_ProcessAI_PA – Verarbeitung eines PROFIBUS-PA-Messwerts

> **Grundlage:** TIA-Druck `Program-Modules(Print)_2026_09_26/01_Program Blocks/FCs.pdf` (Stand 26.09.2026).
> **Code-Stand 09.10.2026:** TIA-Druck `Program-Modules(Print)_2026_10_09` – Qualitätsmaske binär (`BYTE#2#…`, T-39), Grenzwertalarme auf eine Zeile zusammengezogen (Zeile 0019 – 0025) – keine Funktionsänderung.
> Was im Ausdruck nicht zu sehen ist, ist mit **[fehlt]** markiert. Offene Punkte zusätzlich in `Unklar.md`.

---

## 1. Kopf

| Punkt | Wert |
|---|---|
| Baustein | FC3 |
| Name | ProcessAI_PA |
| Typ | FC |
| Sprache | **SCL** |
| Nummerierung | Automatic |
| Title / Author / Family | – (leer) |
| Version | 0.1 |

**Bausteinkommentar:**

> FC ProcessAI_PA – Same job for a PROFIBUS PA measurement. The device already delivers the value as an IEEE-754 float in engineering units, so there is nothing to scale – only the status byte has to be evaluated.

---

## 2. Zweck

Gegenstück zu FC2 für die **PA-Geräte** (CP202, CP203 Cerabar, CF204 FEX300/500): Wert und Statusbyte übernehmen, Statusqualität auswerten, Grenzwerte überwachen. Keine Skalierung.

---

## 3. Schnittstelle

| Bereich | Name | Datentyp | Kommentar |
|---|---|---|---|
| Input | Value | Real | Messwert vom PA-Gerät (IEEE-754) |
| Input | Status | Byte | PA-Statusbyte |
| Output | – | – | leer |
| InOut | M | "typAI_PA" | Messstelle in DB1 (Aufbau siehe `UDT2_typAI_PA.md`) |
| Temp | quality | Byte | Qualitätsbits des Statusbytes (Status AND 16#C0) |
| Temp | hyst | Real | Hysterese (1 % der Spanne LL … HH) |
| Constant | – | – | leer |
| Return | ProcessAI_PA | Void | – |

---

## 4. Code (SCL, Zeile 1 – 26, Stand 09.10.2026)

```scl
// Same job for a PROFIBUS PA measurement. The device already delivers
// the value as an IEEE-754 float in engineering units, so there is
// nothing to scale - only the status byte has to be evaluated.
// Needs the temp variables quality (Byte) and hyst (Real).

#M.Value := #Value;
#M.Status := #Status;

// PA profile: quality in the two most significant bits
// 2#00 = BAD 2#01 = UNCERTAIN 2#10 = GOOD
#quality := #Status AND BYTE#2#1100_0000; // -> relevant Bits for quality (Bitmasking)
#M.Good := #quality = BYTE#2#1000_0000;
// only BAD is a fault - UNCERTAIN values are still used
#M.Fault := #quality = BYTE#2#0000_0000;

// hysteresis 1 % of the span between the LL and HH limit
#hyst := ABS(#M.LimitHH - #M.LimitLL) * 0.01;

#M.AlarmHH := NOT #M.Fault AND ((#M.Value >= #M.LimitHH) OR (#M.AlarmHH AND #M.Value > #M.LimitHH - #hyst));

#M.AlarmH := NOT #M.Fault AND ((#M.Value >= #M.LimitH) OR (#M.AlarmH AND #M.Value > #M.LimitH - #hyst));

#M.AlarmL := NOT #M.Fault AND ((#M.Value <= #M.LimitL) OR (#M.AlarmL AND #M.Value < #M.LimitL + #hyst));

#M.AlarmLL := NOT #M.Fault AND ((#M.Value <= #M.LimitLL) OR (#M.AlarmLL AND #M.Value < #M.LimitLL + #hyst));
```

---

## 5. Funktionsbeschreibung

| Schritt | Beschreibung |
|---|---|
| Übernahme | `M.Value` / `M.Status` = Eingänge |
| Qualität | `quality` = Status AND 16#C0: 16#00 = **BAD**, 16#40 = **UNCERTAIN**, 16#80 = **GOOD** |
| Good | `M.Good` = TRUE nur bei GOOD |
| Fault | `M.Fault` = TRUE **nur bei BAD** – UNCERTAIN gilt als verwendbarer Wert (U-80 erledigt) |
| Hysterese | `hyst` = 1 % von \|LimitHH − LimitLL\| (typAI_PA hat keinen Messbereich) |
| Grenzwerte | wie FC2: Alarm kommt bei Grenzwert, geht erst um `hyst` zurück; unterdrückt bei Fault |

- Condensed Status ist bei allen PA-Geräten eingeschaltet (`HW_Netzwerk.md` 9.2); GOOD ist dort ebenfalls 2#10xxxxxx.
- `M.Good` ist bei UNCERTAIN FALSE → FB6 FlowAverage speichert dann keine CF204-Werte (Valid = Good).

---

## 6. Aufrufe

| Richtung | Baustein |
|---|---|
| Ruft auf | – |
| Wird aufgerufen von | FC5 "ReadMeasurements" |

---

## 7. Bemerkungen / offene Punkte

- FC5 und damit FC3 laufen ohne Bedingung alle 100 ms (seit 09.10.2026 ohne M0.2).

---

## 8. Quelle

- FCs.pdf, Seite 9
