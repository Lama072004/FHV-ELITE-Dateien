# OB1_Main – Zyklisches Hauptprogramm

> **Grundlage:** TIA-Druck `Program-Modules(Print)_2026_10_09/01_Program Blocks/OBs.pdf` (Stand 09.10.2026), Seite 5 – 9.
> **Änderung 09.10.2026:** Die Freigabe **M0.2 „CommissioningRelease“ ist entfernt** (Kontakt vor NW3 … NW14 gelöscht, PLC-Variable gelöscht) → alle Bausteine laufen **immer**.
> Änderungen gegenüber 25.09.2026: M0.2 heißt **„CommissioningRelease“** (Freigabe-Bit, **Schließer**), altes NW3 (Setzen von M0.2) **gelöscht**, Kommentar „In production …“ entfernt → 14 Netzwerke.
> Offene Punkte zusätzlich in `Unklar.md`.

---

## 1. Kopf

| Punkt | Wert |
|---|---|
| Baustein | OB1 |
| Name | Main |
| Typ | Organisationsbaustein – zyklisches Programm |
| Sprache | KOP (LAD) |
| Block title | "Main Program Sweep (Cycle)" |
| Bausteinkommentar | – (leer) |
| Anzahl Netzwerke | **14** |
| Nummerierung | Manual |
| Author / Family / User-defined ID | – (leer) |
| Version | 0.1 |

---

## 2. Zweck

OB1 enthält:

1. die Hilfsmerker **AlwaysTRUE** (M0.0) und **AlwaysFALSE** (M0.1),
2. den Aufruf der **Verriegelungen** (FC6) und der **Ablaufsteuerung** (FB5),
3. die Aufrufe aller **Geräte-Bausteine**: 5 × Auf/Zu-Ventil (FB1), 3 × Stellventil (FB2), 2 × Pumpenantrieb (FB3).

Alle Bausteinaufrufe (NW3 … NW14) hängen seit 09.10.2026 **direkt an der Stromschiene** – sie laufen in jedem Zyklus (bis 08.10.2026: Schließer auf M0.2 „CommissioningRelease“).
Die zeitkritischen Teile (Messwerte, Regelung, Mittelwert, Alarme) laufen in OB35 (`OB35_CYC_INT5.md`) – ebenfalls ohne Bedingung.

---

## 3. Schnittstelle

Input / Output / InOut: bei OBs nicht vorhanden. **Temp** (Startinformation, 20 Byte):

| Name | Datentyp | Offset | Kommentar |
|---|---|---|---|
| OB1_EV_CLASS | Byte | 0.0 | Bits 0-3 = 1 (Coming event), Bits 4-7 = 1 (Event class 1) |
| OB1_SCAN_1 | Byte | 1.0 | 1 (Cold restart scan 1 of OB 1), 3 (Scan 2-n of OB 1) |
| OB1_PRIORITY | Byte | 2.0 | Priority of OB Execution |
| OB1_OB_NUMBR | Byte | 3.0 | 1 (Organization block 1, OB1) |
| OB1_RESERVED_1 | Byte | 4.0 | Reserved for system |
| OB1_RESERVED_2 | Byte | 5.0 | Reserved for system |
| OB1_PREV_CYCLE | Int | 6.0 | Cycle time of previous OB1 scan (milliseconds) |
| OB1_MIN_CYCLE | Int | 8.0 | Minimum cycle time of OB1 (milliseconds) |
| OB1_MAX_CYCLE | Int | 10.0 | Maximum cycle time of OB1 (milliseconds) |
| OB1_DATE_TIME | Date_And_Time | 12.0 | Date and time OB1 started |

Constant: leer. Die Temp-Variablen werden im Programm **nicht** verwendet.

---

## 4. Übersicht der Netzwerke

| NW | Titel / Kommentar | Inhalt | EN |
|---|---|---|---|
| 1 | Helper Bit for TRUE constant | S M0.0 "AlwaysTRUE" | immer |
| 2 | Helper Bit for FALSE constant | R M0.1 "AlwaysFALSE" | immer |
| 3 | – | FC6 Interlocks | immer |
| 4 | – | FB5 Sequence / DB14 | immer |
| 5 … 9 | – | FB1 ValveOnOff ×5 (DB3 … DB7) | immer |
| 10 … 12 | – | FB2 ValveCtrl ×3 (DB8 … DB10) | immer |
| 13 … 14 | – | FB3 Drive ×2 (DB11, DB12) | immer |
---

## 5. Code

### Network 1 – Helper Bit for TRUE constant

```
     %M0.0                                   %M0.0
  "AlwaysTRUE"                            "AlwaysTRUE"
 ────┤ ├────┬─────────────────────────────────( S )──
     %M0.0  │
  "AlwaysTRUE"
 ────┤/├────┘
```

`M0.0 ODER NICHT M0.0` ist immer wahr → **M0.0 wird in jedem Zyklus gesetzt**.

### Network 2 – Helper Bit for FALSE constant

```
     %M0.0                                   %M0.1
  "AlwaysTRUE"                            "AlwaysFALSE"
 ────┤ ├────┬─────────────────────────────────( R )──
     %M0.0  │
  "AlwaysTRUE"
 ────┤/├────┘
```

→ **M0.1 wird in jedem Zyklus rückgesetzt.** M0.1 wird im Programm nicht mehr als Sperre verwendet.

### Network 3 – Verriegelungen / Network 4 – Ablaufsteuerung

```
                               %FC6 "Interlocks"
 ─────────────────────────[EN              ENO]──

                               %DB14 "Sequence_DB" / %FB5 "Sequence"
 ─────────────────────────[EN              ENO]──
```

### Network 5 … 9 – Auf/Zu-Ventile (FB1 "ValveOnOff")


```
                              %DB3 "ValveOnOff_AA101"
                              %FB1 "ValveOnOff"
 ─────────────────────────[EN                        ENO]──
 "LFA01AA101_LS_Open"     ── LS_Open      CmdOpen ── "LFA01AA101_Cmd"
 "LFA01AA101_LS_Closed"   ── LS_Closed
 "Devices".AA101.SeqOpen  ── SeqOpen
 false                    ── SeqAutoReq
 false                    ── SeqManReq
 "AlwaysTRUE"             ── Interlock
 "Devices".AA101          ── V   (InOut)
```

| Ventil | Instanz-DB | LS_Open | LS_Closed | SeqOpen | Interlock | V (InOut) | CmdOpen |
|---|---|---|---|---|---|---|---|
| AA101 | DB3 ValveOnOff_AA101 | %I0.0 | %I0.1 | %DB2.DBX1.0 | %M0.0 "AlwaysTRUE" | P#DB2.DBX0.0 "Devices".AA101 | %Q1.4 |
| AA102 | DB4 ValveOnOff_AA102 | %I0.2 | %I0.3 | %DB2.DBX3.0 | %M0.0 | P#DB2.DBX2.0 "Devices".AA102 | %Q1.5 |
| AA104 | DB5 ValveOnOff_AA104 | %I1.4 | %I1.5 | %DB2.DBX5.0 | %M0.0 | P#DB2.DBX4.0 "Devices".AA104 | %Q1.6 |
| AA106 | DB6 ValveOnOff_AA106 | %I1.6 | %I1.7 | %DB2.DBX7.0 | %M0.0 | P#DB2.DBX6.0 "Devices".AA106 | %Q1.7 |
| AA107 | DB7 ValveOnOff_AA107 | %I1.0 | %I1.1 | %DB2.DBX9.0 | %M0.0 | P#DB2.DBX8.0 "Devices".AA107 | %Q1.0 |

`SeqAutoReq` / `SeqManReq` jeweils nicht beschaltet (false).

### Network 10 … 12 – Stellventile (FB2 "ValveCtrl")

| Parameter | AA201 | AA202 | AA203 |
|---|---|---|---|
| Instanz-DB | DB8 ValveCtrl_AA201 | DB9 ValveCtrl_AA202 | DB10 ValveCtrl_AA203 |
| **EN** | Stromschiene | Stromschiene | Stromschiene |
| Readback | %ID272:P | %ID279:P | %ID286:P |
| RB_Status | %IB276:P | %IB283:P | %IB290:P |
| PosD | %IB277:P | %IB284:P | %IB291:P |
| PosD_Status | %IB278:P | %IB285:P | %IB292:P |
| SeqSP | %DB2.DBD28 | %DB2.DBD58 | %DB2.DBD88 |
| SeqAutoReq / SeqManReq | false | false | false |
| Interlock | %M0.0 "AlwaysTRUE" | %M0.0 | %M0.0 |
| V (InOut) | P#DB2.DBX10.0 "Devices".AA201 | P#DB2.DBX40.0 "Devices".AA202 | P#DB2.DBX70.0 "Devices".AA203 |
| SP | %QD256:P | %QD261:P | %QD266:P |
| SP_Status | %QB260:P | %QB265:P | %QB270:P |

AA203 wird wie AA201/AA202 aufgerufen (U-66 erledigt).

### Network 13 … 14 – Pumpenantriebe (FB3 "Drive")

| Parameter | AP201 | AP202 |
|---|---|---|
| Instanz-DB | DB11 Drive_AP201 | DB12 Drive_AP202 |
| **EN** | Stromschiene | Stromschiene |
| StatusWord | %IW345:P | %IW357:P |
| SpeedAct | %IW347:P | %IW359:P |
| SeqStart | %DB2.DBX122.0 | %DB2.DBX152.0 |
| SeqSpeed | %DB2.DBD124 | %DB2.DBD154 |
| SeqAutoReq / SeqManReq | false | false |
| Interlock | %DB2.DBX128.0 "Devices".AP201.Interlock | %DB2.DBX158.0 "Devices".AP202.Interlock |
| FaultReset | %DB2.DBX128.6 "Devices".AP201.HmiReset | %DB2.DBX158.6 "Devices".AP202.HmiReset |
| D (InOut) | P#DB2.DBX100.0 "Devices".AP201 | P#DB2.DBX130.0 "Devices".AP202 |
| CtrlWord | %QW298:P | %QW310:P |
| SpeedRef | %QW300:P | %QW312:P |

---

## 6. Funktionsbeschreibung

### 6.1 Keine Inbetriebnahme-Freigabe mehr (seit 09.10.2026)

Bis 08.10.2026 hingen alle Aufrufe in OB1 und OB35 an **M0.2 „CommissioningRelease“** (von Hand setzen, in OB100 bei jedem Anlauf rückgesetzt = Wiederanlaufsperre). Im Druck vom 09.10.2026 ist M0.2 **komplett entfernt**: kein Kontakt in OB1/OB35, kein Rücksetzen in OB100, PLC-Variable gelöscht (58 statt 59 Variablen).

Folgen:
- Nach jedem STOP → RUN läuft das Programm **sofort** (nach OB100: FC4, DpFailCount := 0, Step := 0, ManRun := FALSE).
- Die Geräte behalten ihre remanente Betriebsart (`AutoMode`) und Handbefehle (z. B. `CmdOpen` eines Auf/Zu-Ventils, `HmiSP`) → ein vorher von Hand geöffnetes Ventil öffnet nach dem Anlauf wieder. Pumpen starten nicht von selbst (OB100 löscht `ManRun`, Sequenz steht in Schritt 0).
- Nicht mehr möglich: „Programm einfrieren“ über M0.2 = 0.

### 6.2 Reihenfolge im Zyklus

1. Hilfsmerker (NW1, NW2)
2. **FC6 Interlocks** – `"Devices".AP201/AP202.Interlock`
3. **FB5 Sequence** – `Seq…`-Vorgaben in DB2
4. Gerätebausteine FB1, FB2, FB3

### 6.3 Peripheriezugriff

- Auf/Zu-Ventile (AS-i): Prozessabbild %I / %Q.
- Stellventile (ND9000) und Antriebe (FPBA-01): direkt Peripherie `:P`.

### 6.4 Verriegelungen

- Auf/Zu- und Stellventile: `Interlock` = konstant "AlwaysTRUE" (TRUE = Freigabe).
- Antriebe: `Interlock` aus DB2 (FC6).
- `SeqAutoReq` / `SeqManReq` bei allen Geräten nicht beschaltet.

---

## 7. Zuordnung Peripherie ↔ Gerät

### 7.1 Auf/Zu-Ventile über LFA01-ASi

| Ventil | LS_Open | LS_Closed | CmdOpen |
|---|---|---|---|
| AA101 | I0.0 | I0.1 | Q1.4 |
| AA102 | I0.2 | I0.3 | Q1.5 |
| AA104 | I1.4 | I1.5 | Q1.6 |
| AA106 | I1.6 | I1.7 | Q1.7 |
| AA107 | I1.0 | I1.1 | Q1.0 |

Entspricht den Stromlaufplänen 11_ und der AS-i-Kursunterlage (siehe `Projektpruefung_Aufgabenstellung.md` 4.3).

### 7.2 Stellventile ND9000 (SP+READBACK+POS_D)

| Teil | Länge | AA201 | AA202 | AA203 |
|---|---|---|---|---|
| READBACK Wert (Real) | 4 Byte E | ID272 | ID279 | ID286 |
| READBACK Status | 1 Byte E | IB276 | IB283 | IB290 |
| POS_D Wert | 1 Byte E | IB277 | IB284 | IB291 |
| POS_D Status | 1 Byte E | IB278 | IB285 | IB292 |
| SP Wert (Real) | 4 Byte A | QD256 | QD261 | QD266 |
| SP Status | 1 Byte A | QB260 | QB265 | QB270 |

### 7.3 Antriebe FPBA-01 (PPO-4)

| PZD | Richtung | AP201 | AP202 | Symbol |
|---|---|---|---|---|
| PZD1 | Eingang | IW345 | IW357 | StatusWord |
| PZD2 | Eingang | IW347 | IW359 | SpeedAct |
| PZD1 | Ausgang | QW298 | QW310 | CtrlWord |
| PZD2 | Ausgang | QW300 | QW312 | SpeedRef |

PZD3 … PZD6 nicht verwendet (U-36, U-117).

---

## 8. Aufrufe

| Richtung | Baustein |
|---|---|
| Ruft auf | FC6; FB5 / DB14; FB1 / DB3 … DB7; FB2 / DB8 … DB10; FB3 / DB11, DB12 |
| Wird aufgerufen von | Betriebssystem (zyklisch) |

---

## 9. Bemerkungen / offene Punkte

- U-60 erledigt 26.09.2026; die damals eingeführte Freigabe M0.2 ist seit 09.10.2026 wieder entfernt (siehe 6.1). Kommentar NW6 entfernt.
- **U-67:** Ventile mit `Interlock` = AlwaysTRUE.
- **U-68:** `SeqAutoReq` / `SeqManReq` nirgends beschaltet.

---

## 10. Quelle

- TIA-Druck `Program-Modules(Print)_2026_09_26/01_Program Blocks/OBs.pdf`, Seite 5 – 10
- PLC-Variablen-Export `03_PLCTags_Show_all_Tags.xlsx` (26.09.2026)
