# FC8_DpStationDiag – Zähler ausgefallener PROFIBUS-Teilnehmer

> **Grundlage:** TIA-Druck `Program-Modules(Print)_2026_09_26/01_Program Blocks/FCs.pdf` (DpStationDiag [FC8]), neu 26.09.2026 (U-63).
> **Code-Stand 09.10.2026:** TIA-Druck `Program-Modules(Print)_2026_10_09` – unverändert.

---

## 1. Kopf

| Punkt | Wert |
|---|---|
| Baustein | FC8 |
| Name | DpStationDiag |
| Sprache | SCL |
| Nummerierung | Automatic |
| Aufruf | OB86 Network 1 (bei jedem Stationsausfall / jeder Wiederkehr) |

---

## 2. Schnittstelle

| Bereich | Name | Datentyp | Kommentar |
|---|---|---|---|
| Input | EvClass | Byte | OB86_EV_CLASS: 16#39 = kommend, 16#38 = gehend |
| Output / InOut / Temp / Constant | – | – | leer |
| Return | DpStationDiag | Void | – |

---

## 3. Code (SCL, Zeile 1 – 18, Stand 09.10.2026)

```scl
// ----------------------------------------------------------------
// FC8 "DpStationDiag" - called from OB86 (rack / station failure).
// Counts the failed PROFIBUS stations in "HmiAlarms".DpFailCount.
// EvClass 16#39 = incoming event (station failed) -> +1
// EvClass 16#38 = outgoing event (station returned) -> -1
// FC7 raises alarm 37 while the counter is > 0.
// OB100 sets the counter to 0 at every start.
// Interface: Input EvClass (Byte)
// ----------------------------------------------------------------

IF #EvClass = B#16#39 THEN
  "HmiAlarms".DpFailCount := "HmiAlarms".DpFailCount + 1;
ELSIF #EvClass = B#16#38 THEN
  IF "HmiAlarms".DpFailCount > 0 THEN
    "HmiAlarms".DpFailCount := "HmiAlarms".DpFailCount - 1;
  END_IF;
END_IF;
```

---

## 4. Funktionsbeschreibung

| Ereignis | Wirkung |
|---|---|
| 16#39 – Station ausgefallen | `"HmiAlarms".DpFailCount` + 1 |
| 16#38 – Station wieder da | `DpFailCount` − 1 (nicht unter 0) |

- FC7 setzt bei `DpFailCount > 0` Word3 Bit 7 → HMI-Meldung **37** „PROFIBUS station failure (see diagnostic buffer)“, Klasse Errors.
- OB100 Network 2 setzt `DpFailCount` beim Anlauf auf 0.
- Welcher Teilnehmer ausgefallen ist, steht im Diagnosepuffer (OB86_MDL_ADDR wird nicht ausgewertet).
- Läuft bei jedem OB86-Ereignis; die Meldung 37 bildet **FC7** im nächsten OB35 (alle 100 ms).

---

## 5. Verwendete globale Daten

| Operand | Zugriff |
|---|---|
| "HmiAlarms".DpFailCount (%DB16.DBW6, Int) | lesen / schreiben |

---

## 6. Quelle

- FCs.pdf (26.09.2026), DpStationDiag [FC8]
