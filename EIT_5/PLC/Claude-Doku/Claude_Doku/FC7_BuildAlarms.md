# FC7_BuildAlarms – Alarmwörter für die HMI bilden

> **Grundlage:** TIA-Druck `Program-Modules(Print)_2026_09_26/01_Program Blocks/FCs.pdf` (Stand 26.09.2026).
> **Code-Stand 09.10.2026:** TIA-Druck `Program-Modules(Print)_2026_10_09` – Alarmmasken binär (`WORD#2#…`, T-39) – keine Funktionsänderung.
> Was im Ausdruck nicht zu sehen ist, ist mit **[fehlt]** markiert. Offene Punkte zusätzlich in `Unklar.md`.

---

## 1. Kopf

| Punkt | Wert |
|---|---|
| Baustein | FC7 |
| Name | BuildAlarms |
| Typ | FC |
| Sprache | **SCL** |
| Nummerierung | Automatic |
| Title / Author / Comment / Family | – (leer) |
| Version | 0.1 |
| Aufruf | OB35 Network 4 (alle 100 ms), ohne Parameter |

---

## 2. Zweck

Laut Code-Kommentar:

> Packs the individual fault bits into three words, because WinCC discrete alarms need a word plus a bit number as their trigger. Bit assignment is documented in the project notes – do not renumber without updating the alarm table in the HMI.

FC7 sammelt die einzelnen Fehler-/Alarmbits aus DB2 "Devices", DB1 "Measurements" und DB14 "Sequence_DB" und packt sie in **drei Alarmwörter** in DB16 "HmiAlarms". Diese Wörter sind die Trigger für die **Bitmeldungen (Discrete alarms)** in WinCC.

---

## 3. Schnittstelle

| Bereich | Inhalt |
|---|---|
| Input / Output / InOut / Temp / Constant | leer |
| Return | BuildAlarms : Void |

Der Baustein arbeitet nur mit globalen Daten.

---

## 4. Code (SCL, Zeile 1 – 130, Stand 09.10.2026)

Aufbau jedes Alarmworts: erst auf `WORD#2#0000_0000_0000_0000` löschen, dann je Bit
`IF <Bedingung> THEN "HmiAlarms".WordX := "HmiAlarms".WordX OR WORD#2#<Maske binär>; END_IF;`
(Seit 09.10.2026 binär geschrieben, T-39 – bis dahin `W#16#…`. Der Wert ist gleich; die Tabellen unten nennen die Maske weiter hexadezimal.)

```scl
// ---------------------------------------------------------------
// Packs the individual fault bits into three words, because WinCC
// discrete alarms need a word plus a bit number as their trigger.
// Bit assignment is documented in the project notes - do not
// renumber without updating the alarm table in the HMI.
// ---------------------------------------------------------------

// ---- word 1: device faults -------------------------------------
"HmiAlarms".Word1 := WORD#2#0000_0000_0000_0000;

IF "Devices".AA101.FaultTimeout THEN
  "HmiAlarms".Word1 := "HmiAlarms".Word1 OR WORD#2#0000_0000_0000_0001;
END_IF;
IF "Devices".AA102.FaultTimeout THEN
  "HmiAlarms".Word1 := "HmiAlarms".Word1 OR WORD#2#0000_0000_0000_0010;
END_IF;
IF "Devices".AA104.FaultTimeout THEN
  "HmiAlarms".Word1 := "HmiAlarms".Word1 OR WORD#2#0000_0000_0000_0100;
END_IF;
IF "Devices".AA106.FaultTimeout THEN
  "HmiAlarms".Word1 := "HmiAlarms".Word1 OR WORD#2#0000_0000_0000_1000;
END_IF;
IF "Devices".AA107.FaultTimeout THEN
  "HmiAlarms".Word1 := "HmiAlarms".Word1 OR WORD#2#0000_0000_0001_0000;
END_IF;
IF "Devices".AA201.Fault THEN
  "HmiAlarms".Word1 := "HmiAlarms".Word1 OR WORD#2#0000_0000_0010_0000;
END_IF;
IF "Devices".AA202.Fault THEN
  "HmiAlarms".Word1 := "HmiAlarms".Word1 OR WORD#2#0000_0000_0100_0000;
END_IF;
IF "Devices".AA203.Fault THEN
  "HmiAlarms".Word1 := "HmiAlarms".Word1 OR WORD#2#0000_0000_1000_0000;
END_IF;
IF "Devices".AP201.Fault THEN
  "HmiAlarms".Word1 := "HmiAlarms".Word1 OR WORD#2#0000_0001_0000_0000;
END_IF;
IF "Devices".AP202.Fault THEN
  "HmiAlarms".Word1 := "HmiAlarms".Word1 OR WORD#2#0000_0010_0000_0000;
END_IF;
IF "Devices".AP201.InterlockMissing THEN
  "HmiAlarms".Word1 := "HmiAlarms".Word1 OR WORD#2#0000_0100_0000_0000;
END_IF;
IF "Devices".AP202.InterlockMissing THEN
  "HmiAlarms".Word1 := "HmiAlarms".Word1 OR WORD#2#0000_1000_0000_0000;
END_IF;
IF "Sequence_DB".Fault THEN
  "HmiAlarms".Word1 := "HmiAlarms".Word1 OR WORD#2#0001_0000_0000_0000;
END_IF;

// ---- word 2: hardwired measurements -----------------------------
"HmiAlarms".Word2 := WORD#2#0000_0000_0000_0000;

IF "Measurements".CF203.Fault THEN
  "HmiAlarms".Word2 := "HmiAlarms".Word2 OR WORD#2#0000_0000_0000_0001;
END_IF;
IF "Measurements".CL201.Fault THEN
  "HmiAlarms".Word2 := "HmiAlarms".Word2 OR WORD#2#0000_0000_0000_0010;
END_IF;
IF "Measurements".CP201.Fault THEN
  "HmiAlarms".Word2 := "HmiAlarms".Word2 OR WORD#2#0000_0000_0000_0100;
END_IF;
IF "Measurements".CT201.Fault THEN
  "HmiAlarms".Word2 := "HmiAlarms".Word2 OR WORD#2#0000_0000_0000_1000;
END_IF;
IF "Measurements".CT202.Fault THEN
  "HmiAlarms".Word2 := "HmiAlarms".Word2 OR WORD#2#0000_0000_0001_0000;
END_IF;
IF "Measurements".CT203.Fault THEN
  "HmiAlarms".Word2 := "HmiAlarms".Word2 OR WORD#2#0000_0000_0010_0000;
END_IF;
IF "Measurements".CT204.Fault THEN
  "HmiAlarms".Word2 := "HmiAlarms".Word2 OR WORD#2#0000_0000_0100_0000;
END_IF;
IF "Measurements".CL201.AlarmLL THEN
  "HmiAlarms".Word2 := "HmiAlarms".Word2 OR WORD#2#0000_0000_1000_0000;
END_IF;
IF "Measurements".CL201.AlarmHH THEN
  "HmiAlarms".Word2 := "HmiAlarms".Word2 OR WORD#2#0000_0001_0000_0000;
END_IF;
IF "Measurements".CP201.AlarmHH THEN
  "HmiAlarms".Word2 := "HmiAlarms".Word2 OR WORD#2#0000_0010_0000_0000;
END_IF;
IF "Measurements".CF203.AlarmLL THEN
  "HmiAlarms".Word2 := "HmiAlarms".Word2 OR WORD#2#0000_0100_0000_0000;
END_IF;
IF "Measurements".CT201.AlarmHH THEN
  "HmiAlarms".Word2 := "HmiAlarms".Word2 OR WORD#2#0000_1000_0000_0000;
END_IF;
IF "Measurements".CT202.AlarmHH THEN
  "HmiAlarms".Word2 := "HmiAlarms".Word2 OR WORD#2#0001_0000_0000_0000;
END_IF;
IF "Measurements".CT203.AlarmHH THEN
  "HmiAlarms".Word2 := "HmiAlarms".Word2 OR WORD#2#0010_0000_0000_0000;
END_IF;
IF "Measurements".CT204.AlarmHH THEN
  "HmiAlarms".Word2 := "HmiAlarms".Word2 OR WORD#2#0100_0000_0000_0000;
END_IF;
IF NOT "Measurements".CL101_High THEN
  "HmiAlarms".Word2 := "HmiAlarms".Word2 OR WORD#2#1000_0000_0000_0000;
END_IF;

// ---- word 3: PROFIBUS PA devices --------------------------------
"HmiAlarms".Word3 := WORD#2#0000_0000_0000_0000;

IF "Measurements".CF204.Fault THEN
  "HmiAlarms".Word3 := "HmiAlarms".Word3 OR WORD#2#0000_0000_0000_0001;
END_IF;
IF "Measurements".CP202.Fault THEN
  "HmiAlarms".Word3 := "HmiAlarms".Word3 OR WORD#2#0000_0000_0000_0010;
END_IF;
IF "Measurements".CP203.Fault THEN
  "HmiAlarms".Word3 := "HmiAlarms".Word3 OR WORD#2#0000_0000_0000_0100;
END_IF;
IF "Measurements".CF204.AlarmHH THEN
  "HmiAlarms".Word3 := "HmiAlarms".Word3 OR WORD#2#0000_0000_0000_1000;
END_IF;
IF "Measurements".CF204.AlarmLL THEN
  "HmiAlarms".Word3 := "HmiAlarms".Word3 OR WORD#2#0000_0000_0001_0000;
END_IF;
IF "Measurements".CP202.AlarmHH THEN
  "HmiAlarms".Word3 := "HmiAlarms".Word3 OR WORD#2#0000_0000_0010_0000;
END_IF;
IF "Measurements".CP203.AlarmHH THEN
  "HmiAlarms".Word3 := "HmiAlarms".Word3 OR WORD#2#0000_0000_0100_0000;
END_IF;

IF "HmiAlarms".DpFailCount > 0 THEN
  "HmiAlarms".Word3 := "HmiAlarms".Word3 OR WORD#2#0000_0000_1000_0000;
END_IF;
```

Der Code besteht nur aus diesem Muster; alle Bedingungen und Masken stehen zusätzlich in den folgenden Tabellen.

### 4.1 Word1 – device faults (`"HmiAlarms".Word1`, %DB16.DBW0)

| Maske | Wort-Bit | Bedingung | Adresse |
|---|---|---|---|
| 16#0001 | 0 | "Devices".AA101.FaultTimeout | %DB2.DBX1.5 |
| 16#0002 | 1 | "Devices".AA102.FaultTimeout | %DB2.DBX3.5 |
| 16#0004 | 2 | "Devices".AA104.FaultTimeout | %DB2.DBX5.5 |
| 16#0008 | 3 | "Devices".AA106.FaultTimeout | %DB2.DBX7.5 |
| 16#0010 | 4 | "Devices".AA107.FaultTimeout | %DB2.DBX9.5 |
| 16#0020 | 5 | "Devices".AA201.Fault | %DB2.DBX38.0 |
| 16#0040 | 6 | "Devices".AA202.Fault | %DB2.DBX68.0 |
| 16#0080 | 7 | "Devices".AA203.Fault | %DB2.DBX98.0 |
| 16#0100 | 8 | "Devices".AP201.Fault | %DB2.DBX128.3 |
| 16#0200 | 9 | "Devices".AP202.Fault | %DB2.DBX158.3 |
| 16#0400 | 10 | "Devices".AP201.InterlockMissing | %DB2.DBX128.5 |
| 16#0800 | 11 | "Devices".AP202.InterlockMissing | %DB2.DBX158.5 |
| 16#1000 | 12 | "Sequence_DB".Fault | %DB14.DBX14.2 |
| 16#2000 … 16#8000 | 13 – 15 | frei | – |

### 4.2 Word2 – hardwired measurements (`"HmiAlarms".Word2`, %DB16.DBW2)

| Maske | Wort-Bit | Bedingung | Adresse |
|---|---|---|---|
| 16#0001 | 0 | "Measurements".CF203.Fault | %DB1.DBX30.4 |
| 16#0002 | 1 | "Measurements".CL201.Fault | %DB1.DBX62.4 |
| 16#0004 | 2 | "Measurements".CP201.Fault | %DB1.DBX94.4 |
| 16#0008 | 3 | "Measurements".CT201.Fault | %DB1.DBX126.4 |
| 16#0010 | 4 | "Measurements".CT202.Fault | %DB1.DBX158.4 |
| 16#0020 | 5 | "Measurements".CT203.Fault | %DB1.DBX190.4 |
| 16#0040 | 6 | "Measurements".CT204.Fault | %DB1.DBX222.4 |
| 16#0080 | 7 | "Measurements".CL201.AlarmLL | %DB1.DBX62.3 |
| 16#0100 | 8 | "Measurements".CL201.AlarmHH | %DB1.DBX62.0 |
| 16#0200 | 9 | "Measurements".CP201.AlarmHH | %DB1.DBX94.0 |
| 16#0400 | 10 | "Measurements".CF203.AlarmLL | %DB1.DBX30.3 |
| 16#0800 | 11 | "Measurements".CT201.AlarmHH | %DB1.DBX126.0 |
| 16#1000 | 12 | "Measurements".CT202.AlarmHH | %DB1.DBX158.0 |
| 16#2000 | 13 | "Measurements".CT203.AlarmHH | %DB1.DBX190.0 |
| 16#4000 | 14 | "Measurements".CT204.AlarmHH | %DB1.DBX222.0 |
| 16#8000 | 15 | **NOT** "Measurements".CL101_High (Schalter meldet Hochstand/Fehler) | %DB1.DBX224.0 |

### 4.3 Word3 – PROFIBUS PA devices (`"HmiAlarms".Word3`, %DB16.DBW4)

| Maske | Wort-Bit | Bedingung | Adresse |
|---|---|---|---|
| 16#0001 | 0 | "Measurements".CF204.Fault | %DB1.DBX248.4 |
| 16#0002 | 1 | "Measurements".CP202.Fault | %DB1.DBX272.4 |
| 16#0004 | 2 | "Measurements".CP203.Fault | %DB1.DBX296.4 |
| 16#0008 | 3 | "Measurements".CF204.AlarmHH | %DB1.DBX248.0 |
| 16#0010 | 4 | "Measurements".CF204.AlarmLL | %DB1.DBX248.3 |
| 16#0020 | 5 | "Measurements".CP202.AlarmHH | %DB1.DBX272.0 |
| 16#0040 | 6 | "Measurements".CP203.AlarmHH | %DB1.DBX296.0 |
| 16#0080 | 7 | "HmiAlarms".DpFailCount > 0 (PROFIBUS-Teilnehmer ausgefallen, siehe OB86/FC8) | %DB16.DBW6 |
| 16#0100 … 16#8000 | 8 – 15 | frei | – |

---

## 5. Funktionsbeschreibung

- Alle drei Wörter werden in **jedem Aufruf neu gebildet** (zuerst 0, dann Bits per ODER setzen). Ein Alarmbit ist also genau so lange 1, wie die Ursache ansteht – quittiert wird in WinCC.
- **Wort-Bit** in den Tabellen = Bitnummer im WORD (16#0001 = Bit 0). In WinCC mit S7-300 liegt wegen der Byte-Reihenfolge Bit 0 des Worts im **höherwertigen Byte-Offset** (DBX1.0). Wie die HMI die Bits nummeriert, wird bei der HMI-Doku geprüft *(Hinweis)*.
- Es werden nur **Fault**- und **HH/LL**-Alarme gemeldet, keine **H/L**-Warnungen.
- **CL101_High** = TRUE bedeutet „Schalter OK“ (Kursvorgabe). Seit 26.09.2026 setzt FC7 das Alarmbit bei **FALSE** → Meldung 29 „CL101 high level reached / switch fault“ (U-74 erledigt).

---

## 6. Verwendete globale Daten

| Quelle | Elemente |
|---|---|
| DB2 "Devices" | AA101/102/104/106/107.FaultTimeout, AA201/202/203.Fault, AP201/202.Fault, AP201/202.InterlockMissing |
| DB14 "Sequence_DB" | Fault (%DB14.DBX14.2) |
| DB1 "Measurements" | Fault / AlarmHH / AlarmLL von CF203, CL201, CP201, CT201 … CT204, CF204, CP202, CP203; CL101_High |
| DB16 "HmiAlarms" (schreiben) | Word1 (DBW0, „device faults“), Word2 (DBW2, „measurement alarms“), Word3 (DBW4, „PROFIBUS PA devices“) |
| DB16 "HmiAlarms" (lesen) | DpFailCount (DBW6) |

Kommentar im Ausdruck zu "Measurements".CL101_High: *„tank high level switch, TRUE = switch OK PROFIBUS PA“* (Zusatz „PROFIBUS PA“ wie im Original).

---

## 7. Aufrufe

| Richtung | Baustein |
|---|---|
| Ruft auf | – |
| Wird aufgerufen von | OB35 Network 4 |

---

## 8. Bemerkungen / offene Punkte

- **U-64:** FC7 läuft in OB35 (100 ms) statt in OB1.
- **U-75:** Die im Code erwähnten „project notes“ mit der Bitbelegung liegen nicht vor.
- Word1 Bit 0 … 4 (Auf/Zu-Ventile) und Bit 5, 6 (AA201, AA202) kommen aus FB1 / FB2; diese laufen – wie FC7 selbst – seit 09.10.2026 ohne Bedingung.

---

## 9. Quelle

- FCs.pdf, Seite 1 – 3

---

## HMI

Die 36 Bitmeldungen der HMI (`HMI_Alarms.md`) entsprechen 1:1 der Bitbelegung oben (Byte-Reihenfolge korrekt berücksichtigt).
