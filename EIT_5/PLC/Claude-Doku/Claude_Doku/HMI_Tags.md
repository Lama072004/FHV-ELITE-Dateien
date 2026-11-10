# HMI_Tags – HMI-Variablen (Default tag table)

> **Grundlage:** Excel-Export `Program-Modules(Print)_2026_09_26/08_HMI Show all Tags.xlsx` und `05_HMI_Print_all.pdf` (Stand 26.09.2026).
> Offene Punkte zusätzlich in `Unklar.md`.

---

## 1. Übersicht

| Punkt | Wert |
|---|---|
| Variablentabelle | Default tag table – **156** Variablen (Export 26.09.2026; vorher 146, +10 siehe unten) |
| Verbindung | bei allen: **HMI_Connection_1** (PLC_1, MPI) |
| Zugriff | bei allen: **<absolute access>** (S7-300, keine symbolische Adressierung) |
| Erfassungszyklus | bei allen **1 s** |
| Erfassungsmodus | *Cyclic in operation*, außer **HmiAlarms_Word1 … Word3 = Cyclic continuous** (nötig als Trigger für Bitmeldungen) |
| Lineare Skalierung | bei allen deaktiviert |
| Grenzwerte, Logging, Multiplexing, GMP | nicht verwendet |
| Kommentar | jeweils = Quellkommentar aus dem PLC-DB |

**Datentypen:** 111 × Bool, 37 × Real, 3 × Time, 3 × Word, 2 × Int.

**Namensschema** (Runtime settings → Tag settings): PLC-Variablenpfad mit „_“ statt „.“, z. B. `Devices.AP201.HmiStart` → `Devices_AP201_HmiStart`.

**Adressprüfung:** Alle 156 absoluten Adressen wurden gegen den Aufbau der PLC-DBs (DB1, DB2, DB13, DB14, DB15, DB16 – siehe jeweilige Doku) geprüft → **keine Abweichung**. Name und PLC-Variable passen bei allen Variablen zusammen.

| Quelle | Anzahl |
|---|---|
| DB2 "Devices" | 117 |
| DB1 "Measurements" | 11 |
| DB13 "FlowControl_CF204" | 11 |
| DB14 "Sequence_DB" | 13 |
| DB16 "HmiAlarms" | 3 |
| DB15 "FlowAverage_CF204" | 1 |

Von DB1 sind nur die **Value**-Werte (und CL101_High) angebunden – keine Grenzwerte, Alarme oder Messbereiche.

---

### Neu 26.09.2026 (10 Variablen)

| Name | Typ | Adresse | Zyklus | Verwendung |
|---|---|---|---|---|
| Devices_AA107_HmiAuto | Bool | %DB2.DBX8.4 | 1s | pop_AA107 btn_Auto (U-106) |
| Devices_AA107_HmiMan | Bool | %DB2.DBX8.5 | 1s | pop_AA107 btn_Manual |
| Devices_AA107_HmiOpen | Bool | %DB2.DBX8.6 | 1s | pop_AA107 btn_Open |
| Devices_AA107_HmiClose | Bool | %DB2.DBX8.7 | 1s | pop_AA107 btn_Close |
| Devices_AP201_ShowReady | Bool | %DB2.DBX128.7 | 1s | pop_AP201 tf_Ready (U-109) |
| Devices_AP201_ShowStopped | Bool | %DB2.DBX129.0 | 1s | pop_AP201 tf_Stopped |
| Devices_AP202_ShowReady | Bool | %DB2.DBX158.7 | 1s | pop_AP202 tf_Ready |
| Devices_AP202_ShowStopped | Bool | %DB2.DBX159.0 | 1s | pop_AP202 tf_Stopped |
| Sequence_DB_DispRunning | Bool | %DB14.DBX56.1 | 1s | Sequence tf_Running |
| Sequence_DB_DispStopped | Bool | %DB14.DBX56.2 | 1s | Sequence tf_Stopped |

Alle: HMI_Connection_1, Absolute access, Acquisition mode „Cyclic in operation“, Adressen gegen DB2/DB14 (DBs.pdf 26.09.2026) geprüft → passend.

---

## 2. Alle Variablen

### Measurements

| HMI-Variable | Datentyp | Adresse | Erfassung | verwendet in |
|---|---|---|---|---|
| Measurements_CT202_Value | Real | %DB1.DBD130 | 1s | Scr1 Overview |
| Measurements_CT203_Value | Real | %DB1.DBD162 | 1s | Scr1 Overview |
| Measurements_CT204_Value | Real | %DB1.DBD194 | 1s | Scr1 Overview |
| Measurements_CF203_Value | Real | %DB1.DBD2 | 1s | Scr1 Overview |
| Measurements_CF204_Value | Real | %DB1.DBD226 | 1s | Scr1 Overview, Scr2 Control |
| Measurements_CP202_Value | Real | %DB1.DBD250 | 1s | Scr1 Overview |
| Measurements_CP203_Value | Real | %DB1.DBD274 | 1s | Scr1 Overview |
| Measurements_CL201_Value | Real | %DB1.DBD34 | 1s | Scr1 Overview |
| Measurements_CP201_Value | Real | %DB1.DBD66 | 1s | Scr1 Overview |
| Measurements_CT201_Value | Real | %DB1.DBD98 | 1s | Scr1 Overview |
| Measurements_CL101_High | Bool | %DB1.DBX224.0 | 1s | Scr1 Overview |

### FlowControl_CF204

| HMI-Variable | Datentyp | Adresse | Erfassung | verwendet in |
|---|---|---|---|---|
| FlowControl_CF204_Out | Real | %DB13.DBD10 | 1s | Scr2 Control |
| FlowControl_CF204_SP | Real | %DB13.DBD18 | 1s | Scr2 Control |
| FlowControl_CF204_PV_Range | Real | %DB13.DBD22 | 1s | Scr2 Control |
| FlowControl_CF204_Gain | Real | %DB13.DBD26 | 1s | Scr2 Control |
| FlowControl_CF204_Ti | Time | %DB13.DBD30 | 1s | Scr2 Control |
| FlowControl_CF204_Tolerance | Real | %DB13.DBD34 | 1s | Scr2 Control |
| FlowControl_CF204_PV_Pct | Real | %DB13.DBD38 | 1s | Scr2 Control |
| FlowControl_CF204_Error | Real | %DB13.DBD42 | 1s | Scr2 Control |
| FlowControl_CF204_InTolerance | Bool | %DB13.DBX14.0 | 1s | Scr2 Control |
| FlowControl_CF204_Auto | Bool | %DB13.DBX16.0 | 1s | Scr2 Control |
| FlowControl_CF204_Release | Bool | %DB13.DBX4.0 | 1s | Scr2 Control |

### FlowAverage_CF204

| HMI-Variable | Datentyp | Adresse | Erfassung | verwendet in |
|---|---|---|---|---|
| FlowAverage_CF204_Average | Real | %DB15.DBD6 | 1s | Scr2 Control |

### Sequence_DB

| HMI-Variable | Datentyp | Adresse | Erfassung | verwendet in |
|---|---|---|---|---|
| Sequence_DB_StepTime | Time | %DB14.DBD10 | 1s | Scr3 Sequence |
| Sequence_DB_FlowSP | Real | %DB14.DBD18 | 1s | Scr3 Sequence |
| Sequence_DB_HoldTime | Time | %DB14.DBD22 | 1s | Scr3 Sequence |
| Sequence_DB_FaultCode | Int | %DB14.DBW16 | 1s | Scr3 Sequence |
| Sequence_DB_Step | Int | %DB14.DBW2 | 1s | Scr3 Sequence |
| Sequence_DB_HmiStart | Bool | %DB14.DBX0.0 | 1s | Scr3 Sequence |
| Sequence_DB_HmiStop | Bool | %DB14.DBX0.1 | 1s | Scr3 Sequence |
| Sequence_DB_HmiReset | Bool | %DB14.DBX0.2 | 1s | Scr3 Sequence |
| Sequence_DB_LoopMode | Bool | %DB14.DBX0.3 | 1s | Scr3 Sequence |
| Sequence_DB_Active | Bool | %DB14.DBX14.0 | 1s | Scr3 Sequence |
| Sequence_DB_Fault | Bool | %DB14.DBX14.2 | 1s | Scr3 Sequence |

### HmiAlarms

| HMI-Variable | Datentyp | Adresse | Erfassung | verwendet in |
|---|---|---|---|---|
| HmiAlarms_Word1 | Word | %DB16.DBW0 | 1s **cyclic continuous** | Alarme |
| HmiAlarms_Word2 | Word | %DB16.DBW2 | 1s **cyclic continuous** | Alarme |
| HmiAlarms_Word3 | Word | %DB16.DBW4 | 1s **cyclic continuous** | Alarme |

### Devices.AA101

| HMI-Variable | Datentyp | Adresse | Erfassung | verwendet in |
|---|---|---|---|---|
| Devices_AA101_AutoMode | Bool | %DB2.DBX0.3 | 1s | Scr1 Overview, Scr3 Sequence, pop_AA101 |
| Devices_AA101_HmiAuto | Bool | %DB2.DBX0.4 | 1s | pop_AA101 |
| Devices_AA101_HmiMan | Bool | %DB2.DBX0.5 | 1s | pop_AA101 |
| Devices_AA101_HmiOpen | Bool | %DB2.DBX0.6 | 1s | pop_AA101 |
| Devices_AA101_HmiClose | Bool | %DB2.DBX0.7 | 1s | pop_AA101 |
| Devices_AA101_Opened | Bool | %DB2.DBX1.2 | 1s | Scr1 Overview, pop_AA101 |
| Devices_AA101_Closed | Bool | %DB2.DBX1.3 | 1s | pop_AA101 |
| Devices_AA101_Moving | Bool | %DB2.DBX1.4 | 1s | pop_AA101 |
| Devices_AA101_FaultTimeout | Bool | %DB2.DBX1.5 | 1s | Scr1 Overview, pop_AA101 |
| Devices_AA101_ManualMode | Bool | %DB2.DBX1.6 | 1s | pop_AA101 |
| Devices_AA101_InterlockMissing | Bool | %DB2.DBX1.7 | 1s | pop_AA101 |

### Devices.AA102

| HMI-Variable | Datentyp | Adresse | Erfassung | verwendet in |
|---|---|---|---|---|
| Devices_AA102_AutoMode | Bool | %DB2.DBX2.3 | 1s | Scr1 Overview, Scr3 Sequence, pop_AA102 |
| Devices_AA102_HmiAuto | Bool | %DB2.DBX2.4 | 1s | pop_AA102, pop_AA107 |
| Devices_AA102_HmiMan | Bool | %DB2.DBX2.5 | 1s | pop_AA102, pop_AA107 |
| Devices_AA102_HmiOpen | Bool | %DB2.DBX2.6 | 1s | pop_AA102, pop_AA107 |
| Devices_AA102_HmiClose | Bool | %DB2.DBX2.7 | 1s | pop_AA102, pop_AA107 |
| Devices_AA102_Opened | Bool | %DB2.DBX3.2 | 1s | Scr1 Overview, pop_AA102 |
| Devices_AA102_Closed | Bool | %DB2.DBX3.3 | 1s | pop_AA102 |
| Devices_AA102_Moving | Bool | %DB2.DBX3.4 | 1s | pop_AA102 |
| Devices_AA102_FaultTimeout | Bool | %DB2.DBX3.5 | 1s | Scr1 Overview, pop_AA102 |
| Devices_AA102_ManualMode | Bool | %DB2.DBX3.6 | 1s | pop_AA102 |
| Devices_AA102_InterlockMissing | Bool | %DB2.DBX3.7 | 1s | pop_AA102 |

### Devices.AA104

| HMI-Variable | Datentyp | Adresse | Erfassung | verwendet in |
|---|---|---|---|---|
| Devices_AA104_AutoMode | Bool | %DB2.DBX4.3 | 1s | Scr1 Overview, Scr3 Sequence, pop_AA104 |
| Devices_AA104_HmiAuto | Bool | %DB2.DBX4.4 | 1s | pop_AA104 |
| Devices_AA104_HmiMan | Bool | %DB2.DBX4.5 | 1s | pop_AA104 |
| Devices_AA104_HmiOpen | Bool | %DB2.DBX4.6 | 1s | pop_AA104 |
| Devices_AA104_HmiClose | Bool | %DB2.DBX4.7 | 1s | pop_AA104 |
| Devices_AA104_Opened | Bool | %DB2.DBX5.2 | 1s | Scr1 Overview, pop_AA104 |
| Devices_AA104_Closed | Bool | %DB2.DBX5.3 | 1s | pop_AA104 |
| Devices_AA104_Moving | Bool | %DB2.DBX5.4 | 1s | pop_AA104 |
| Devices_AA104_FaultTimeout | Bool | %DB2.DBX5.5 | 1s | Scr1 Overview, pop_AA104 |
| Devices_AA104_ManualMode | Bool | %DB2.DBX5.6 | 1s | pop_AA104 |
| Devices_AA104_InterlockMissing | Bool | %DB2.DBX5.7 | 1s | pop_AA104 |

### Devices.AA106

| HMI-Variable | Datentyp | Adresse | Erfassung | verwendet in |
|---|---|---|---|---|
| Devices_AA106_AutoMode | Bool | %DB2.DBX6.3 | 1s | Scr1 Overview, Scr3 Sequence, pop_AA106 |
| Devices_AA106_HmiAuto | Bool | %DB2.DBX6.4 | 1s | pop_AA106 |
| Devices_AA106_HmiMan | Bool | %DB2.DBX6.5 | 1s | pop_AA106 |
| Devices_AA106_HmiOpen | Bool | %DB2.DBX6.6 | 1s | pop_AA106 |
| Devices_AA106_HmiClose | Bool | %DB2.DBX6.7 | 1s | pop_AA106 |
| Devices_AA106_Opened | Bool | %DB2.DBX7.2 | 1s | Scr1 Overview, pop_AA106 |
| Devices_AA106_Closed | Bool | %DB2.DBX7.3 | 1s | pop_AA106 |
| Devices_AA106_Moving | Bool | %DB2.DBX7.4 | 1s | pop_AA106 |
| Devices_AA106_FaultTimeout | Bool | %DB2.DBX7.5 | 1s | Scr1 Overview, pop_AA106 |
| Devices_AA106_ManualMode | Bool | %DB2.DBX7.6 | 1s | pop_AA106 |
| Devices_AA106_InterlockMissing | Bool | %DB2.DBX7.7 | 1s | pop_AA106 |

### Devices.AA107

| HMI-Variable | Datentyp | Adresse | Erfassung | verwendet in |
|---|---|---|---|---|
| Devices_AA107_AutoMode | Bool | %DB2.DBX8.3 | 1s | Scr1 Overview, Scr3 Sequence, pop_AA107 |
| Devices_AA107_Opened | Bool | %DB2.DBX9.2 | 1s | Scr1 Overview, pop_AA107 |
| Devices_AA107_Closed | Bool | %DB2.DBX9.3 | 1s | pop_AA107 |
| Devices_AA107_Moving | Bool | %DB2.DBX9.4 | 1s | pop_AA107 |
| Devices_AA107_FaultTimeout | Bool | %DB2.DBX9.5 | 1s | Scr1 Overview, pop_AA107 |
| Devices_AA107_ManualMode | Bool | %DB2.DBX9.6 | 1s | pop_AA107 |
| Devices_AA107_InterlockMissing | Bool | %DB2.DBX9.7 | 1s | pop_AA107 |

### Devices.AA201

| HMI-Variable | Datentyp | Adresse | Erfassung | verwendet in |
|---|---|---|---|---|
| Devices_AA201_SP | Real | %DB2.DBD10 | 1s | pop_AA201 |
| Devices_AA201_Readback | Real | %DB2.DBD16 | 1s | Scr1 Overview, pop_AA201 |
| Devices_AA201_HmiSP | Real | %DB2.DBD24 | 1s | pop_AA201 |
| Devices_AA201_Deviation | Real | %DB2.DBD34 | 1s | pop_AA201 |
| Devices_AA201_AutoMode | Bool | %DB2.DBX23.0 | 1s | Scr1 Overview, Scr3 Sequence, pop_AA201 |
| Devices_AA201_HmiAuto | Bool | %DB2.DBX23.1 | 1s | pop_AA201 |
| Devices_AA201_HmiMan | Bool | %DB2.DBX23.2 | 1s | pop_AA201 |
| Devices_AA201_Fault | Bool | %DB2.DBX38.0 | 1s | Scr1 Overview, pop_AA201 |
| Devices_AA201_ManualMode | Bool | %DB2.DBX38.1 | 1s | pop_AA201 |
| Devices_AA201_InterlockMissing | Bool | %DB2.DBX38.2 | 1s | pop_AA201 |

### Devices.AA202

| HMI-Variable | Datentyp | Adresse | Erfassung | verwendet in |
|---|---|---|---|---|
| Devices_AA202_SP | Real | %DB2.DBD40 | 1s | pop_AA202 |
| Devices_AA202_Readback | Real | %DB2.DBD46 | 1s | Scr1 Overview, pop_AA202 |
| Devices_AA202_HmiSP | Real | %DB2.DBD54 | 1s | pop_AA202 |
| Devices_AA202_Deviation | Real | %DB2.DBD64 | 1s | pop_AA202 |
| Devices_AA202_AutoMode | Bool | %DB2.DBX53.0 | 1s | Scr1 Overview, Scr3 Sequence, pop_AA202 |
| Devices_AA202_HmiAuto | Bool | %DB2.DBX53.1 | 1s | pop_AA202 |
| Devices_AA202_HmiMan | Bool | %DB2.DBX53.2 | 1s | pop_AA202 |
| Devices_AA202_Fault | Bool | %DB2.DBX68.0 | 1s | Scr1 Overview, pop_AA202 |
| Devices_AA202_ManualMode | Bool | %DB2.DBX68.1 | 1s | pop_AA202 |
| Devices_AA202_InterlockMissing | Bool | %DB2.DBX68.2 | 1s | pop_AA202 |

### Devices.AA203

| HMI-Variable | Datentyp | Adresse | Erfassung | verwendet in |
|---|---|---|---|---|
| Devices_AA203_SP | Real | %DB2.DBD70 | 1s | pop_AA203 |
| Devices_AA203_Readback | Real | %DB2.DBD76 | 1s | Scr1 Overview, pop_AA203 |
| Devices_AA203_HmiSP | Real | %DB2.DBD84 | 1s | pop_AA203 |
| Devices_AA203_Deviation | Real | %DB2.DBD94 | 1s | pop_AA203 |
| Devices_AA203_AutoMode | Bool | %DB2.DBX83.0 | 1s | Scr1 Overview, Scr3 Sequence, pop_AA203 |
| Devices_AA203_HmiAuto | Bool | %DB2.DBX83.1 | 1s | pop_AA203 |
| Devices_AA203_HmiMan | Bool | %DB2.DBX83.2 | 1s | pop_AA203 |
| Devices_AA203_Fault | Bool | %DB2.DBX98.0 | 1s | Scr1 Overview, pop_AA203 |
| Devices_AA203_ManualMode | Bool | %DB2.DBX98.1 | 1s | pop_AA203 |
| Devices_AA203_InterlockMissing | Bool | %DB2.DBX98.2 | 1s | pop_AA203 |

### Devices.AP201

| HMI-Variable | Datentyp | Adresse | Erfassung | verwendet in |
|---|---|---|---|---|
| Devices_AP201_SpeedRefPct | Real | %DB2.DBD108 | 1s | pop_AP201 |
| Devices_AP201_SpeedActPct | Real | %DB2.DBD112 | 1s | Scr1 Overview, pop_AP201 |
| Devices_AP201_HmiSpeed | Real | %DB2.DBD118 | 1s | pop_AP201 |
| Devices_AP201_AutoMode | Bool | %DB2.DBX116.0 | 1s | Scr1 Overview, Scr3 Sequence, pop_AP201 |
| Devices_AP201_HmiAuto | Bool | %DB2.DBX116.1 | 1s | pop_AP201 |
| Devices_AP201_HmiMan | Bool | %DB2.DBX116.2 | 1s | pop_AP201 |
| Devices_AP201_HmiStart | Bool | %DB2.DBX116.3 | 1s | pop_AP201 |
| Devices_AP201_HmiStop | Bool | %DB2.DBX116.4 | 1s | pop_AP201 |
| Devices_AP201_Running | Bool | %DB2.DBX128.1 | 1s | Scr1 Overview, pop_AP201 |
| Devices_AP201_Ready | Bool | %DB2.DBX128.2 | 1s | pop_AP201 |
| Devices_AP201_Fault | Bool | %DB2.DBX128.3 | 1s | Scr1 Overview, pop_AP201 |
| Devices_AP201_ManualMode | Bool | %DB2.DBX128.4 | 1s | pop_AP201 |
| Devices_AP201_InterlockMissing | Bool | %DB2.DBX128.5 | 1s | pop_AP201 |
| Devices_AP201_HmiReset | Bool | %DB2.DBX128.6 | 1s | pop_AP201 |

### Devices.AP202

| HMI-Variable | Datentyp | Adresse | Erfassung | verwendet in |
|---|---|---|---|---|
| Devices_AP202_SpeedRefPct | Real | %DB2.DBD138 | 1s | pop_AP202 |
| Devices_AP202_SpeedActPct | Real | %DB2.DBD142 | 1s | Scr1 Overview, Scr2 Control, pop_AP202 |
| Devices_AP202_HmiSpeed | Real | %DB2.DBD148 | 1s | pop_AP202 |
| Devices_AP202_AutoMode | Bool | %DB2.DBX146.0 | 1s | Scr1 Overview, Scr3 Sequence, pop_AP202 |
| Devices_AP202_HmiAuto | Bool | %DB2.DBX146.1 | 1s | pop_AP202 |
| Devices_AP202_HmiMan | Bool | %DB2.DBX146.2 | 1s | pop_AP202 |
| Devices_AP202_HmiStart | Bool | %DB2.DBX146.3 | 1s | pop_AP202 |
| Devices_AP202_HmiStop | Bool | %DB2.DBX146.4 | 1s | pop_AP202 |
| Devices_AP202_Running | Bool | %DB2.DBX158.1 | 1s | Scr1 Overview, pop_AP202 |
| Devices_AP202_Ready | Bool | %DB2.DBX158.2 | 1s | pop_AP202 |
| Devices_AP202_Fault | Bool | %DB2.DBX158.3 | 1s | Scr1 Overview, pop_AP202 |
| Devices_AP202_ManualMode | Bool | %DB2.DBX158.4 | 1s | pop_AP202 |
| Devices_AP202_InterlockMissing | Bool | %DB2.DBX158.5 | 1s | pop_AP202 |
| Devices_AP202_HmiReset | Bool | %DB2.DBX158.6 | 1s | pop_AP202 |

---

## 3. Bemerkungen / offene Punkte

- Alle 156 Variablen werden verwendet (Bilder, Pop-ups oder Meldungen). Die Messwerte CF203, CP201 … CP203, CT201 … CT204 hängen an den E/A-Feldern im Bild Overview (bestätigt durch `Overview_ungrouped.pdf`).

---

## 4. Quelle

- HMI_Doku.pdf, Seite 153 – 200
- `09_HMI Screens/Overview_ungrouped.pdf` (Verwendung im Bild Overview)
- `08_HMI Tags/HMITags.xlsx` (Export, 146 Variablen; Blatt „Multiplexing“ leer) – identisch mit dem Druck
