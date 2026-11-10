# OB35_CYC_INT5 – Weckalarm 100 ms

> **Grundlage:** TIA-Druck `Program-Modules(Print)_2026_10_09/01_Program Blocks/OBs.pdf` (Stand 09.10.2026), Seite 3. **Seit 09.10.2026 ohne Freigabe M0.2** – alle vier Netzwerke laufen immer (vorher Schließer M0.2 „CommissioningRelease“).
> Was auf den Screenshots nicht zu sehen ist, ist mit **[fehlt]** markiert. Offene Punkte zusätzlich in `Unklar.md`.

---

## 1. Kopf

| Punkt | Wert |
|---|---|
| Baustein | OB35 |
| Name | CYC_INT5 |
| Typ | Organisationsbaustein – Weckalarm (zyklisch) |
| Takt / Priorität | **100 ms** / 12 (aus CPU-Eigenschaften, `HW_PLC_1_Konfiguration.md` 7.4) |
| Sprache | KOP (LAD) |
| Block title | "Cyclic Interrupt" |
| Bausteinkommentar | Cyclic Interrupt for constistent measuring for PID *(Schreibweise wie im Original)* |
| Anzahl Netzwerke | 4 |
| Nummerierung | Manual |
| Author / Family / User-defined ID | – (leer) |
| Version | 0.1 |

---

## 2. Zweck

Laut Kommentar: gleichmäßige (konsistente) Messwerterfassung für den PID-Regler.
OB35 enthält das **Einlesen der Messwerte**, die **Durchflussregelung CF204**, die **Mittelwertbildung CF204** und die **Alarmbildung** – alles im festen 100-ms-Takt.

---

## 3. Schnittstelle

Input / Output / InOut: bei OBs nicht vorhanden. **Temp** (Startinformation des Betriebssystems, 20 Byte):

| Name | Datentyp | Offset | Kommentar |
|---|---|---|---|
| OB35_EV_CLASS | Byte | 0.0 | Bits 0-3 = 1 (Coming event), Bits 4-7 = 1 (Event class 1) |
| OB35_STRT_INF | Byte | 1.0 | 16#36 (OB 35 has started) |
| OB35_PRIORITY | Byte | 2.0 | Priority of OB Execution |
| OB35_OB_NUMBR | Byte | 3.0 | 35 (Organization block 35, OB35) |
| OB35_RESERVED_1 | Byte | 4.0 | Reserved for system |
| OB35_RESERVED_2 | Byte | 5.0 | Reserved for system |
| OB35_PHASE_OFFSET | Word | 6.0 | Phase offset (msec) |
| OB35_RESERVED_3 | Int | 8.0 | Reserved for system |
| OB35_EXC_FREQ | Int | 10.0 | Frequency of execution (msec) |
| OB35_DATE_TIME | Date_And_Time | 12.0 | Date and time OB35 started |

Constant: leer. Die Temp-Variablen werden im Programm **nicht** verwendet.
---

## 4. Code

### Network 1 – Messwerte einlesen

```
 ─────────────────────────[ %FC5 "ReadMeasurements" ]
                   EN               ENO ──
```

| Element | Operand | Symbol |
|---|---|---|
| EN | Stromschiene | immer |
| Aufruf | %FC5 | "ReadMeasurements" (keine Parameter) |

### Network 2 – Durchflussregelung CF204

```
                    %DB13 "FlowControl_CF204"
                    %FB4  "FlowControl"
 ──────────────────[EN                    ENO]──
 "Measurements".CF204.Value   ── PV        Out ── "Devices".AP202.SeqSpeed
 "Devices".AP202.Running      ── Release   InTolerance ── (nicht beschaltet)
 "Devices".AP202.SpeedRefPct  ── TrackValue
```

| Parameter | Richtung | Operand | Symbol |
|---|---|---|---|
| EN | – | Stromschiene | immer |
| PV | In | %DB1.DBD226 | "Measurements".CF204.Value |
| Release | In | %DB2.DBX158.1 | "Devices".AP202.Running |
| TrackValue | In | %DB2.DBD138 | "Devices".AP202.SpeedRefPct |
| Out | Out | %DB2.DBD154 | "Devices".AP202.SeqSpeed |
| InTolerance | Out | – | nicht beschaltet (grau „false“ angezeigt) |
| Instanz-DB | – | %DB13 | "FlowControl_CF204" |

### Network 3 – Mittelwert CF204

```
                    %DB15 "FlowAverage_CF204"
                    %FB6  "FlowAverage"
 ──────────────────[EN                    ENO]──
 "Measurements".CF204.Value ── Value    Average ── (nicht beschaltet)
 "Measurements".CF204.Good  ── Valid
```

| Parameter | Richtung | Operand | Symbol |
|---|---|---|---|
| EN | – | Stromschiene | immer |
| Value | In | %DB1.DBD226 | "Measurements".CF204.Value |
| Valid | In | %DB1.DBX231.0 | "Measurements".CF204.Good |
| Average | Out | – | nicht beschaltet (grau „0.0“ angezeigt) |
| Instanz-DB | – | %DB15 | "FlowAverage_CF204" |

### Network 4 – Alarme bilden

```
 ──────────────[ %FC7 "BuildAlarms" ]
      EN         ENO ──
```

| Element | Operand | Symbol |
|---|---|---|
| EN | Stromschiene | immer |
| Aufruf | %FC7 | "BuildAlarms" (keine Parameter) |

---

## 5. Funktionsbeschreibung

Alle 100 ms:

> **Alle vier Netzwerke laufen immer** (Freigabe M0.2 seit 09.10.2026 entfernt, siehe `OB1_Main.md` 6.1).

1. **FC5 ReadMeasurements** – liest alle Messwerte ein.
2. **FB4 FlowControl** (DB13) – regelt mit dem Durchfluss **CF204** als Istwert (PV). Freigabe, wenn Pumpe **AP202** läuft. Der Reglerausgang geht auf **AP202.SeqSpeed**. Solange Regler nicht in Auto oder keine Freigabe ist, folgt der Reglerausgang dem Wert **AP202.SpeedRefPct** (TrackValue) – stoßfreie Umschaltung (bestätigt, siehe `FB4_FlowControl.md`).
3. **FB6 FlowAverage** (DB15) – Mittelwert des Durchflusses CF204, nur mit gültigem Wert (CF204.Good). Das Ergebnis `Average` wird hier nicht verschaltet, liegt aber im Instanz-DB15.
4. **FC7 BuildAlarms** – Alarmbildung.

---

## 6. Aufrufe

| Richtung | Baustein |
|---|---|
| Ruft auf | FC5 ReadMeasurements, FB4 FlowControl / DB13, FB6 FlowAverage / DB15, FC7 BuildAlarms |
| Wird aufgerufen von | Betriebssystem, alle 100 ms |

---

## 7. Verwendete Variablen

| Operand | Symbol | Typ *(aus Operand)* | Zugriff |
|---|---|---|---|
| %DB1.DBD226 | "Measurements".CF204.Value | Real (DWord) | lesen |
| %DB1.DBX231.0 | "Measurements".CF204.Good | Bool | lesen |
| %DB2.DBD138 | "Devices".AP202.SpeedRefPct | Real (DWord) | lesen |
| %DB2.DBX158.1 | "Devices".AP202.Running | Bool | lesen |
| %DB2.DBD154 | "Devices".AP202.SeqSpeed | Real (DWord) | schreiben |

Datentypen bestätigt durch `DB1_Measurements.md` / `DB2_Devices.md`.

---

## 8. Bemerkungen / offene Punkte

- Freigabe M0.2 seit 09.10.2026 entfernt – alle Netzwerke laufen immer.
- **U-61:** Die Durchflussregelung CF204 wirkt nur auf **AP202** (nicht AP201).
- **U-62:** `InTolerance` (FB4) und `Average` (FB6) sind nicht beschaltet.
- **U-64:** FC7 BuildAlarms läuft in OB35 (100 ms) und nicht in OB1.

---

## 9. Quelle

- 2 Screenshots CYC_INT5 [OB35] (Network 1–2 und Network 2–4)
- OBs.pdf 09.10.2026, Seite 3
- TIA-Druck `OB35_CYC_INT5.pdf` (Eigenschaften, Temp-Schnittstelle, Netzwerke – mit den Screenshots abgeglichen, keine Abweichung im Code)
