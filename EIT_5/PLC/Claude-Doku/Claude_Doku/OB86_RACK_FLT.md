# OB86_RACK_FLT – Stationsausfall

> **Grundlage:** TIA-Druck `Program-Modules(Print)_2026_09_26/01_Program Blocks/OBs.pdf` (Stand 26.09.2026).
> Was auf dem Screenshot nicht zu sehen ist, ist mit **[fehlt]** markiert. Offene Punkte zusätzlich in `Unklar.md`.

---

## 1. Kopf

| Punkt | Wert |
|---|---|
| Baustein | OB86 |
| Name | RACK_FLT |
| Typ | Organisationsbaustein – Baugruppenträger- / Stationsausfall (asynchroner Fehler) |
| Priorität | 26 (aus CPU-Eigenschaften, `HW_PLC_1_Konfiguration.md` 7.4) |
| Sprache | KOP (LAD) |
| Block title | "Loss Of Rack Fault" |
| Bausteinkommentar | – (leer) |
| Anzahl Netzwerke | 1 |
| Nummerierung | Manual |
| Author / Family / User-defined ID | – (leer) |
| Version | 0.1 |

---

## 2. Zweck

Wird vom Betriebssystem aufgerufen, wenn ein **DP-Slave ausfällt oder wiederkehrt** (bzw. ein Baugruppenträger ausfällt).
In diesem Projekt betrifft das die **9 DP-Slaves** an PROFIBUS_1 (LFA01-ASi, AA201 … AA203, CP202, CP203, CF204, AP201, AP202).
Da OB86 vorhanden ist, geht die CPU beim Ausfall eines Slaves **nicht in STOP**.

---

## 3. Schnittstelle

Input / Output / InOut: bei OBs nicht vorhanden. **Temp** (Startinformation des Betriebssystems, 20 Byte):

| Name | Datentyp | Offset | Kommentar |
|---|---|---|---|
| OB86_EV_CLASS | Byte | 0.0 | 16#38/39 Event class 3 |
| OB86_FLT_ID | Byte | 1.0 | 16#C1/C4/C5, Fault identification code |
| OB86_PRIORITY | Byte | 2.0 | Priority of OB Execution |
| OB86_OB_NUMBR | Byte | 3.0 | 86 (Organization block 86, OB86) |
| OB86_RESERVED_1 | Byte | 4.0 | Reserved for system |
| OB86_RESERVED_2 | Byte | 5.0 | Reserved for system |
| OB86_MDL_ADDR | Word | 6.0 | Base address of IM module in rack with fault |
| OB86_RACKS_FLTD | Array[0..31] of Bool | 8.0 … 11.7 | Racks in fault (Elemente [0] … [31], je Bool) |
| OB86_DATE_TIME | Date_And_Time | 12.0 | Date and time OB86 started |

Constant: leer. Verwendet wird nur **OB86_EV_CLASS** (16#39 = Ausfall kommt, 16#38 = Station wieder da).
---

## 4. Code

### Network 1 (ohne Titel, ohne Kommentar)

```
                         %FC8 "DpStationDiag"
 ───────────────────[EN                 ENO]──
  #OB86_EV_CLASS ── EvClass
```

EN direkt an der Stromschiene (Diagnose läuft immer).

---

## 5. Funktionsbeschreibung

OB86 verhindert den CPU-STOP bei Ausfall/Wiederkehr eines PROFIBUS-Teilnehmers und ruft **FC8 "DpStationDiag"** auf: Bei kommendem Ereignis (16#39) wird `"HmiAlarms".DpFailCount` erhöht, bei gehendem (16#38) verringert. FC7 setzt bei DpFailCount > 0 Word3 Bit 7 → HMI-Meldung **37 „PROFIBUS station failure (see diagnostic buffer)“** (Errors). OB100 setzt den Zähler beim Anlauf auf 0. Welcher Teilnehmer ausgefallen ist, zeigt der Diagnosepuffer.

---

## 6. Aufrufe

| Richtung | Baustein |
|---|---|
| Ruft auf | FC8 DpStationDiag |
| Wird aufgerufen von | Betriebssystem |

---

## 7. Bemerkungen / offene Punkte

- U-63 erledigt (26.09.2026): OB86 wertet den Stationsausfall aus; OB82, OB85, OB87, OB121, OB122 bleiben bewusst leer.

---

## 8. Quelle

- TIA-Druck `Program-Modules(Print)_2026_09_26/01_Program Blocks/OBs.pdf` (RACK_FLT [OB86])
