# 07 – FC7 „BuildAlarms“ erklärt

> Teil der Bausteinreihe in `_Program_Explanation` (Einstieg: `Program_Overview.md`).
> Grundlage: TIA-Druck `Program-Modules(Print)_2026_10_09/01_Program Blocks/FCs.pdf`, BuildAlarms [FC7]; HMI-Meldungen (`HMI_Alarms.md`). Zeilennummern = TIA-Editor.

---

## 1. Aufgabe in einem Satz

FC7 sammelt alle Fehler- und Grenzwertbits aus DB1 und DB2 und packt sie in **drei Alarmwörter in DB16**, aus denen WinCC seine 37 Bitmeldungen bildet.

Name: **Build** (zusammenbauen) **Alarms** (Meldungen).

## 2. Wo und wie oft wird FC7 aufgerufen?

```
OB35 (alle 100 ms) → Network 4 → FC7   [ohne Bedingung]
```

FC7 läuft als **letzter** Baustein im OB35 – nach FC5 (Messwerte), FB4 und FB6. Die Messwert-Alarme sind also immer die aus **diesem** Takt; die Gerätebits (DB2) stammen aus dem letzten OB1-Zyklus.

---

## 3. Block Interface

```
Input / Output / InOut / Temp / Constant   –
Return   BuildAlarms   Void
```

**Komplett leer – warum?** FC7 ist wie FC4 / FC5 / FC6 **projektspezifisch**: Er kennt jede Quelle beim Namen (`"Devices".AA101.FaultTimeout`, `"Measurements".CL201.AlarmLL` …) und schreibt direkt in `"HmiAlarms".Word1 … Word3`. Parameter würden nichts verallgemeinern.

---

## 4. Warum drei Wörter, warum „erst 0, dann OR“

(ausführlich im Chat 01.10.2026 erklärt – hier die Kurzfassung)

- Eine WinCC-**Bitmeldung** braucht als Auslöser **ein Wort + eine Bitnummer**. 37 Meldungen → 3 Wörter à 16 Bit (Word1: Geräte, Word2: verdrahtete Messungen, Word3: PA-Messungen + Bus).
- 3 HMI-Variablen statt 37 → weniger PowerTags, weniger Kommunikation.
- Muster je Wort:

```scl
"HmiAlarms".Word1 := WORD#2#0000_0000_0000_0000;       // 1. alles löschen
IF "Devices".AA101.FaultTimeout THEN                   // 2. für jede Quelle:
  "HmiAlarms".Word1 := "HmiAlarms".Word1 OR WORD#2#0000_0000_0000_0001; // Bit per Maske setzen,
END_IF;                                                //    andere Bits bleiben
```

  In C: `Word1 = 0; if (AA101.FaultTimeout) Word1 |= 0x0001;`
  Seit 09.10.2026 stehen die Masken im Code **binär** (`WORD#2#…`, T-39); die Tabelle unten nennt sie weiter hexadezimal – der Wert ist derselbe.

- **Erst löschen**, weil OR Bits nur setzen kann. So ist das Wort alle 100 ms ein genaues Abbild: Fehler da → Bit 1, Fehler weg → Bit 0 → Meldung geht.
- **OR mit Maske**, weil eine Zuweisung das ganze Wort überschreiben würde.
- Die S7-300 kennt in SCL keinen direkten Bitzugriff auf ein Wort (`Word1.%X0` gibt es erst bei S7-1200/1500).

---

## 5. Programminhalt – Bitbelegung

### Word1 – Geräte (Zeilen 0009 – 0049)

| Zeile | Maske | Bit | Quelle | Meldung | Klasse |
|---|---|---|---|---|---|
| 0011 | 16#0001 | 0 | AA101.FaultTimeout | 1 AA101 travel time exceeded | Error |
| 0014 | 16#0002 | 1 | AA102.FaultTimeout | 2 | Error |
| 0017 | 16#0004 | 2 | AA104.FaultTimeout | 3 | Error |
| 0020 | 16#0008 | 3 | AA106.FaultTimeout | 4 | Error |
| 0023 | 16#0010 | 4 | AA107.FaultTimeout | 5 | Error |
| 0026 | 16#0020 | 5 | AA201.Fault | 6 AA201 valve fault (feedback / deviation) | Error |
| 0029 | 16#0040 | 6 | AA202.Fault | 7 | Error |
| 0032 | 16#0080 | 7 | AA203.Fault | 8 | Error |
| 0035 | 16#0100 | 8 | AP201.Fault | 9 AP201 drive fault | Error |
| 0038 | 16#0200 | 9 | AP202.Fault | 10 | Error |
| 0041 | 16#0400 | 10 | AP201.InterlockMissing | 11 AP201 start blocked by interlock | Warning |
| 0044 | 16#0800 | 11 | AP202.InterlockMissing | 12 | Warning |
| 0047 | 16#1000 | 12 | Sequence_DB.Fault | 13 Sequence aborted with fault | Error |
| – | – | 13 … 15 | frei | – | – |

### Word2 – verdrahtete Messungen (Zeilen 0052 – 0101)

| Zeile | Bit | Quelle | Meldung | Klasse |
|---|---|---|---|---|
| 0054 … 0072 | 0 … 6 | CF203 / CL201 / CP201 / CT201 / CT202 / CT203 / CT204 **.Fault** | 14 … 20 „… wire break“ | Error |
| 0075 | 7 | CL201.AlarmLL | 21 Tank level very low – dry running risk | Error |
| 0078 | 8 | CL201.AlarmHH | 22 Tank level very high | Warning |
| 0081 | 9 | CP201.AlarmHH | 23 CP201 pressure very high | Error |
| 0084 | 10 | CF203.AlarmLL | 24 CF203 flow very low | Warning |
| 0087 … 0096 | 11 … 14 | CT201 … CT204.AlarmHH | 25 … 28 temperature very high | Warning |
| **0099** | 15 | **NOT** CL101_High | 29 CL101 high level reached / switch fault | Warning |

Zeile 0099 ist die einzige mit **NOT**: Der Hochstandschalter liefert 1 = alles OK (Ruhestromprinzip, Kursvorgabe „1/TRUE when the switch is ok“). Die Meldung kommt bei 0 – also bei Hochstand **oder** Drahtbruch.

### Word3 – PROFIBUS PA + Bus (Zeilen 0104 – 0130)

| Zeile | Bit | Quelle | Meldung | Klasse |
|---|---|---|---|---|
| 0106 … 0112 | 0 … 2 | CF204 / CP202 / CP203 **.Fault** (Status BAD) | 30 … 32 „… measurement status bad“ | Error |
| 0115 | 3 | CF204.AlarmHH | 33 CF204 flow very high | Warning |
| 0118 | 4 | CF204.AlarmLL | 34 CF204 flow very low | Warning |
| 0121 / 0124 | 5 / 6 | CP202 / CP203.AlarmHH | 35 / 36 pressure very high | Warning |
| **0128** | 7 | `"HmiAlarms".DpFailCount > 0` | 37 PROFIBUS station failure | Error |
| – | 8 … 15 | frei | – | – |

Zeile 0128 ist die einzige Quelle, die **kein Bit**, sondern ein **Vergleich** ist: Der Zähler aus FC8 (OB86) wird zu einem Bit gemacht.

---

## 6. Die HMI-Seite

| | |
|---|---|
| HMI-Variablen | `HmiAlarms_Word1 … Word3`, Erfassungsmodus **Cyclic continuous** (auch ohne geöffnetes Bild, sonst würde keine Meldung erkannt), 1 s |
| Bitmeldung | Trigger tag = Wort, Trigger bit = Bitnummer; WinCC rechnet die Bytevertauschung selbst (Bit 0 von Word1 = %DB16.DBX**1**.0) |
| Klasse **Errors** (24 Meldungen) | rot, muss **quittiert** werden |
| Klasse **Warnings** (13 Meldungen) | ohne Quittierung |
| Anzeige | Bild Alarms (Meldeanzeige), Meldezeile in der Vorlage |

Quittieren im HMI quittiert nur die **Meldung**. Den Fehler im Gerät löscht das nicht – dafür gibt es die RESET-Tasten (Pumpe) bzw. ACKNOWLEDGE (Sequenz).

---

## 7. Gut zu wissen

- **Neue Meldung hinzufügen:** freies Bit wählen → eine IF-Zeile in FC7 mit der passenden Maske → in WinCC eine Bitmeldung mit diesem Wort und Bit. Bitnummern nie umsortieren, sonst stimmen alle Meldungen danach nicht mehr (Kommentar Zeile 0004 – 0005).
- **Nicht alle Alarmbits werden gemeldet:** z. B. die H- und L-Grenzen (ohne HH/LL) haben keine Meldung – sie sind nur berechnet (Reserve).
- **Warnungen 11 / 12** stehen im Stillstand dauernd an, weil die Pumpen dann keine Freigabe haben (U-126).
