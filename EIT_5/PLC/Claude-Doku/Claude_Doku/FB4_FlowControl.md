# FB4_FlowControl – Durchflussregelung CF204 → Drehzahl AP202

> **Grundlage:** `Program-Modules(Print)_2026_09_25/01_Program Blocks/FBs.pdf`, Seite 7 – 8; FB41 aus `02_System Blocks - Program resources/FB41_CONT_C.pdf`; Instanz-DB aus `DBs.pdf`.
> **Code-Stand 09.10.2026:** TIA-Druck `Program-Modules(Print)_2026_10_09` – Kopfkommentar PV/SP/LMN und Kommentare ergänzt (Zeile 0005 – 0007, 0019 – 0021, 0040) → Zeilennummern ab 0010 um 3 bzw. 4 verschoben – keine Funktionsänderung.
> Was im Ausdruck nicht zu sehen ist, ist mit **[fehlt]** markiert. Offene Punkte zusätzlich in `Unklar.md`.

---

## 1. Kopf

| Punkt | Wert |
|---|---|
| Baustein | FB4 |
| Name | FlowControl |
| Typ | FB |
| Sprache | **SCL** |
| Nummerierung | Automatic |
| Title / Author / Comment / Family | – (leer) |
| Version | 0.1 |
| Instanz | DB13 "FlowControl_CF204" |
| Multiinstanz | `PID` : CONT_C (FB41) |
| Aufruf | OB35 Network 2 (100 ms), immer |

---

## 2. Zweck

Laut Code-Kommentar:

> Flow control loop LFA01CF204 → speed of pump LFA01AP202. CONT_C used as a PI controller, D part switched off. Must be called from OB35 – CYCLE has to match the OB35 time.

Regelt den Durchfluss **CF204** (l/min) über die Drehzahl der Pumpe **AP202**. Zusätzlich meldet er, ob der Istwert im Toleranzband um den Sollwert liegt.

---

## 3. Schnittstelle

Bei allen Elementen: *Accessible / Writable from HMI/OPC UA/Web API* = True, *Visible in HMI engineering* = True, *Setpoint* = False.

| Bereich | Name | Datentyp | Offset | Default | Kommentar |
|---|---|---|---|---|---|
| Input | PV | Real | 0.0 | 0.0 | Istwert CF204 in l/min |
| Input | Release | Bool | 4.0 | false | TRUE = AP202 läuft, Regler darf arbeiten |
| Input | TrackValue | Real | 6.0 | 0.0 | aktuelle Drehzahl in %, für stoßfreies Umschalten |
| Output | Out | Real | 10.0 | 0.0 | Stellgröße = Drehzahlsollwert AP202 in % |
| Output | InTolerance | Bool | 14.0 | false | Istwert innerhalb ±Tolerance um den Sollwert |
| InOut | – | – | – | – | leer |
| Static | Auto | Bool | 16.0 | false | Regler in Automatik (vom HMI / der Sequenz) |
| Static | SP | Real | 18.0 | **50.0** | Sollwert in % |
| Static | PV_Range | Real | 22.0 | **100.0** | Messbereichsendwert CF204 in l/min |
| Static | Gain | Real | 26.0 | **1.0** | Proportionalbeiwert |
| Static | Ti | Time | 30.0 | **T#10S** | Nachstellzeit |
| Static | Tolerance | Real | 34.0 | **2.0** | Toleranzband in % |
| Static | PV_Pct | Real | 38.0 | 0.0 | Istwert in % |
| Static | Error | Real | 42.0 | 0.0 | Regelabweichung in % |
| Static | PID | CONT_C | 46.0 … 170.2 | – | der eigentliche Regler (Multiinstanz FB41) |
| Temp / Constant | – | – | – | – | leer |

Die Multiinstanz `PID` enthält alle Parameter von FB41 CONT_C (Offsets 46.0 … 170.2) mit den **Standard-Startwerten** von CONT_C (z. B. MAN_ON = true, CYCLE = T#1S, GAIN = 2.0, TI = T#20S). Diese Startwerte werden im Code bei jedem Aufruf überschrieben (siehe Abschnitt 4) – Übersicht siehe Abschnitt 6.

---

## 4. Code (SCL, Zeile 1 – 41, Stand 09.10.2026)

```scl
// ---------------------------------------------------------------
// Flow control loop LFA01CF204 -> speed of pump LFA01AP202.
// CONT_C used as a PI controller, D part switched off.
// Must be called from OB35 - CYCLE has to match the OB35 time.
// PV ... process Value
// SP ... setpoint
// LMN ... Manipulated value -> Stellgroesse
// ----------------------------------------------------------------

// ---- actual value in percent of the measuring range ------------
IF #PV_Range > 0.0 THEN
  #PV_Pct := #PV / #PV_Range * 100.0;
ELSE
  #PV_Pct := 0.0;
END_IF;



// ---- PI controller -------------------------------------------
// Manual Mode -> only forwarding values
// Auto Mode -> PI Control
#PID(COM_RST := FALSE,
   MAN_ON := NOT (#Auto AND #Release),
   PVPER_ON := FALSE,
   P_SEL := TRUE,
   I_SEL := TRUE,
   D_SEL := FALSE,
   CYCLE := T#100MS,
   SP_INT := #SP,
   PV_IN := #PV_Pct,
   MAN := #TrackValue,
   GAIN := #Gain,
   TI := #Ti,
   LMN_HLM := 100.0,
   LMN_LLM := 0.0);

#Out := #PID.LMN;

// ---- tolerance band for the sequence ---------------------------
#Error := #SP - #PV_Pct; // Regelabweichung
#InTolerance := ABS(#Error) <= #Tolerance;
```

---

## 5. Funktionsbeschreibung

| Schritt | Beschreibung |
|---|---|
| Istwert | `PV_Pct = PV / PV_Range × 100` (l/min → % vom Messbereich, Standard 100 l/min) |
| Hand/Auto | Regler in **Automatik** nur wenn `Auto` **und** `Release` (AP202 läuft); sonst Hand |
| Handbetrieb | `LMN` folgt `MAN = TrackValue` (aktueller Drehzahlsollwert AP202) → stoßfreie Umschaltung, kein Integrator-Windup |
| Regler | PI (P_SEL, I_SEL = TRUE, D_SEL = FALSE), Abtastzeit **100 ms** = OB35-Takt, Stellbereich 0 … 100 % |
| Ausgang | `Out = PID.LMN` → in OB35 auf "Devices".AP202.SeqSpeed |
| Toleranz | `Error = SP − PV_Pct`; `InTolerance` = |Error| ≤ Tolerance (Standard 2 %) |

Der Sollwert `SP` ist in **%** des Messbereichs (Standard 50 % = 50 l/min bei PV_Range 100).

### Wirkkette (OB35 / OB1)

```
CF204.Value (l/min) ─► FB4 PV ─► PID ─► Out ─► Devices.AP202.SeqSpeed ─► FB3 (AP202, Auto) ─► SpeedRefPct ─► SpeedRef (QW312)
                                  ▲                                                             │
                                  └──────────── TrackValue = Devices.AP202.SpeedRefPct ◄────────┘
Release = Devices.AP202.Running (Statuswort Bit 2)
```

---

## 6. Parameter von CONT_C (Multiinstanz `PID`)

| Parameter | Startwert in DB (CONT_C-Standard) | im Code gesetzt |
|---|---|---|
| COM_RST | false | FALSE |
| MAN_ON | true | NOT (Auto AND Release) |
| PVPER_ON | false | FALSE |
| P_SEL / I_SEL / D_SEL | true / true / false | TRUE / TRUE / FALSE |
| INT_HOLD / I_ITL_ON | false / false | – |
| CYCLE | T#1S | **T#100MS** |
| SP_INT | 0.0 | SP |
| PV_IN | 0.0 | PV_Pct |
| MAN | 0.0 | TrackValue |
| GAIN | 2.0 | Gain (Standard **1.0**) |
| TI | T#20S | Ti (Standard **T#10S**) |
| TD / TM_LAG | T#10S / T#2S | – (D aus) |
| DEADB_W | 0.0 | – |
| LMN_HLM / LMN_LLM | 100.0 / 0.0 | 100.0 / 0.0 |
| PV_FAC / PV_OFF / LMN_FAC / LMN_OFF | 1.0 / 0.0 / 1.0 / 0.0 | – |
| I_ITLVAL / DISV | 0.0 / 0.0 | – |

Ausgänge von CONT_C (in DB13 lesbar): LMN, LMN_PER, QLMN_HLM, QLMN_LLM, LMN_P, LMN_I, LMN_D, PV, ER.

### FB41 CONT_C (Systembaustein)

| Punkt | Wert |
|---|---|
| Name / Nummer | CONT_C / FB41 |
| Title | continuous PID controller |
| Author / Family / User-defined ID | SIMATIC / ICONT / CONT_C |
| Version | 1.5 |
| Sprache | SCL (Know-how-geschützter Standardbaustein) |
| Ordner | System blocks → Program resources |

---

## 7. Beschaltung (aus OB35 NW2)

| Parameter | Operand |
|---|---|
| PV | %DB1.DBD226 "Measurements".CF204.Value |
| Release | %DB2.DBX158.1 "Devices".AP202.Running |
| TrackValue | %DB2.DBD138 "Devices".AP202.SpeedRefPct |
| Out | %DB2.DBD154 "Devices".AP202.SeqSpeed |
| InTolerance | **nicht beschaltet** – Wert in DB13 (DBX14.0) |

---

## 8. Aufrufe

| Richtung | Baustein |
|---|---|
| Ruft auf | FB41 CONT_C (Multiinstanz `PID`) |
| Wird aufgerufen von | OB35 Network 2 |

---

## 9. Bemerkungen / offene Punkte

- **U-85:** `PV_Range` = 100 l/min (Standard). Messbereich des CF204 ist nicht dokumentiert; die Alarmgrenzen aus FC4 gehen bis 55 l/min.
- `InTolerance` wird in OB35 nicht verschaltet – FB5 Sequence liest es direkt aus DB13 (siehe `FB5_Sequence.md`).
- `Auto` und `SP` setzt FB5 Sequence, solange die Kette läuft; sonst der Bediener (HMI-Bild „Control“). Seit 26.09.2026 nimmt FB5 bei AUTO im Bild Control auch **AP202 in Automatik** mit und startet ihn, sobald AP201 läuft (U-119, siehe `FB5_Sequence.md`).
- **U-60:** PV (CF204.Value) wird zurzeit nicht aktualisiert (FC5 aus).

---

## 10. Instanz-DB

Quelle: DBs.pdf, Seite 9 – 10.

| Punkt | Wert |
|---|---|
| DB | DB13 "FlowControl_CF204" |
| Nummerierung / Version | Automatic / 0.1 |
| Startwerte | = Default-Werte von FB4 (SP 50.0, PV_Range 100.0, Gain 1.0, Ti T#10S, Tolerance 2.0) und CONT_C |
| Retain | alle **True** |

Wichtige Adressen: Auto DBX16.0, SP DBD18, PV_Range DBD22, Gain DBD26, Ti DBD30, Tolerance DBD34, InTolerance DBX14.0, Out DBD10.

---

## Quelle

- FBs.pdf S. 7 – 8; FB41_CONT_C.pdf; DBs.pdf S. 9 – 10

---

## HMI

Bild **Control** (`HMI_Screen2_Control.md`): Anzeige PV, PV %, SP, Error, Out, Average, AP202-Drehzahl; Eingabe SP, Gain, Ti [ms], Tolerance, PV_Range; Tasten AUTO (SetBit) / MANUAL (ResetBit) auf `Auto`; Trend PV % und SP.
