# 15 – Globale Datenbausteine erklärt (DB1, DB2, DB16 + UDTs)

> Teil der Bausteinreihe in `_Program_Explanation` (Einstieg: `Program_Overview.md`).
> Grundlage: TIA-Druck DBs.pdf / PLC data types.pdf (26.09.2026; im Druck 09.10.2026 unverändert), Doku `DB1_Measurements.md`, `DB2_Devices.md`, `DB16_HmiAlarms.md`, `UDT1 … UDT5`.

---

## 1. Globaler DB vs. Instanz-DB

| | **Globaler DB** | **Instanz-DB** |
|---|---|---|
| Gehört zu | niemandem – „gemeinsamer Speicher“ | genau **einem FB-Aufruf** |
| Aufbau festgelegt durch | den DB selbst (frei angelegt) | das Interface des FB |
| Zugriff | **jeder** Baustein und das HMI über `"DB-Name".Element` | gedacht für den FB selbst (von außen lesbar) |
| Im Projekt | **DB1, DB2, DB16** | DB3 … DB15 (FB1 ×5, FB2 ×3, FB3 ×2, FB4, FB5, FB6) |

Die globalen DBs sind die **Drehscheibe** des Programms: Jeder Baustein legt dort ab, was andere brauchen – und das HMI liest und schreibt fast nur dort.

```
           FC5/FC2/FC3 ──schreibt──► DB1 Measurements ──liest──► FC6, FB4, FB6, FC7, HMI
FB1/FB2/FB3 (InOut) ◄──lesen/schreiben──► DB2 Devices ◄──── FB5, FC6, FB4, FC7, HMI
                          FC7, FC8 ──schreibt──► DB16 HmiAlarms ──liest──► HMI (Meldungen)
```

**Warum nicht alles in die Instanz-DBs?** Dann müsste z. B. FC6 wissen, dass „AA102 offen“ in DB4 an Offset X steht, die Sequenz müsste DB3 … DB12 kennen, das HMI 13 verschiedene DBs. Mit den globalen DBs gibt es **eine Stelle pro Gerät/Messwert** mit **immer gleichem Aufbau** (UDT).

---

## 2. UDTs – die Schablonen

Ein **UDT** (PLC-Datentyp) ist eine **Struktur-Vorlage** – wie `struct` in C. Sie wird einmal definiert und dann für jede Messstelle / jedes Gerät gleich verwendet.

| UDT | Verwendung | Größe | Inhalt (gekürzt) |
|---|---|---|---|
| **typAI** | 7 × verdrahtete Messung in DB1 | 32 Byte | Raw, Value, RangeMin/Max, LimitHH/H/L/LL, AlarmHH/H/L/LL, Fault |
| **typAI_PA** | 3 × PA-Messung in DB1 | 24 Byte | Value, Status, Good, LimitHH … LL, AlarmHH … LL, Fault |
| **typValveOnOff** | 5 × Auf/Zu-Ventil in DB2 | 2 Byte | 16 Bool: CmdOpen, LS_Open/Closed, AutoMode, HmiAuto/Man/Open/Close, SeqOpen, Interlock, Opened, Closed, Moving, FaultTimeout, ManualMode, InterlockMissing |
| **typValveCtrl** | 3 × Stellventil in DB2 | 30 Byte | SP, SP_Status, Readback, RB_Status, PosD, AutoMode, HmiAuto/Man, HmiSP, SeqSP, Interlock, Deviation, Fault … |
| **typDrive** | 2 × Antrieb in DB2 | 30 Byte | CtrlWord, SpeedRef, StatusWord, SpeedAct, SpeedRefPct/ActPct, AutoMode, Hmi…, HmiSpeed, SeqStart, SeqSpeed, Interlock, Running, Ready, Fault, ShowReady/Stopped … |

**Vorteile:**
- Ein FB bekommt die ganze Struktur über **einen** InOut-Parameter (`V` / `D` / `M`) – statt 20 Einzelparameter.
- Alle Geräte einer Art haben **denselben Aufbau** → HMI-Pop-ups sind Kopien, nur der DB-Bereich wechselt.
- Ändert man den UDT, ändern sich **alle** Verwendungen mit.

**C-Vergleich:**
```c
typedef struct { bool CmdOpen, LS_Open, LS_Closed, AutoMode, … ; } typValveOnOff;
struct { typValveOnOff AA101, AA102, AA104, AA106, AA107;
         typValveCtrl  AA201, AA202, AA203;
         typDrive      AP201, AP202; } Devices;          // = DB2
```

---

## 3. DB1 „Measurements“ – alle Messwerte (298 Byte)

| Element | Typ | Offset | Quelle | geschrieben von |
|---|---|---|---|---|
| CF203 | typAI | 0 | IW256 (Kanal 0) | FC2 |
| CL201 | typAI | 32 | IW258 (Kanal 1) | FC2 |
| CP201 | typAI | 64 | IW260 (Kanal 2) | FC2 |
| CT201 | typAI | 96 | IW262 (Kanal 3) | FC2 |
| CT202 | typAI | 128 | IW264 (Kanal 4) | FC2 |
| CT203 | typAI | 160 | IW270 (Kanal 7) | FC2 – **zurzeit aus** (T-36, FC5) |
| CT204 | typAI | 192 | IW268 (Kanal 6) | FC2 |
| CL101_High | Bool | 224.0 | I124.0 | FC5 direkt |
| CF204 | typAI_PA | 226 | PA ID313/IB317 | FC3 |
| CP202 | typAI_PA | 250 | PA ID293/IB297 | FC3 |
| CP203 | typAI_PA | 274 | PA ID303/IB307 | FC3 |

**Wer schreibt was:**
- **FC4** (OB100, bei jedem Anlauf): RangeMin/Max und die 4 Grenzwerte jeder Messung.
- **FC2 / FC3** (über FC5, OB35 alle 100 ms): Raw, Value, Status, Good, Alarm-Bits, Fault.

**Wer liest:** FC6 (CL201 für die Pumpenfreigabe), FB4/FB6 (CF204), FC7 (Alarme → Meldungen), HMI (alle Anzeigen).

**Startwerte:** alle 0. Die echten Messbereiche und Grenzwerte kommen nur von **FC4** – deshalb läuft FC4 seit 29.09.2026 **in jedem Anlauf ohne Bedingung** (OB100 NW1, seit 09.10.2026). Ohne FC4 wäre RangeMax = 0 → FC2 würde jeden Wert auf 0 skalieren (U-93).

---

## 4. DB2 „Devices“ – alle Geräte (160 Byte)

| Element | Typ | Offset | Baustein / Instanz |
|---|---|---|---|
| AA101 / AA102 / AA104 / AA106 / AA107 | typValveOnOff | 0 / 2 / 4 / 6 / 8 | FB1 / DB3 … DB7 |
| AA201 / AA202 / AA203 | typValveCtrl | 10 / 40 / 70 | FB2 / DB8 … DB10 |
| AP201 / AP202 | typDrive | 100 / 130 | FB3 / DB11, DB12 |

Jede Gerätestruktur ist eine **Schnittstelle in drei Richtungen**:

| Richtung | Elemente (Beispiel Pumpe) | geschrieben von |
|---|---|---|
| **Bediener → Gerät** | HmiAuto, HmiMan, HmiStart, HmiStop, HmiReset, HmiSpeed | HMI (FB3 löscht die Tasten) |
| **Programm → Gerät** | SeqStart, SeqSpeed, Interlock | FB5, FB4, FC6 |
| **Gerät → alle** | AutoMode, Running, Ready, Fault, SpeedActPct, StatusWord … | FB3 |

So kennt jeder nur DB2: Die Sequenz schreibt `"Devices".AP202.SeqStart`, ohne zu wissen, wie FB3 intern arbeitet; das HMI zeigt `"Devices".AP202.Running`, ohne DB12 zu kennen.

**Startwerte:** alle false / 0 → nach dem ersten Laden sind alle Geräte in **Hand**, alle Freigaben aus.

---

## 5. DB16 „HmiAlarms“ – Meldungen (8 Byte)

| Element | Typ | Offset | Inhalt | geschrieben von |
|---|---|---|---|---|
| Word1 | Word | 0 | Gerätefehler (Meldung 1 … 13) | FC7 |
| Word2 | Word | 2 | verdrahtete Messungen (14 … 29) | FC7 |
| Word3 | Word | 4 | PA-Messungen + PROFIBUS (30 … 37) | FC7 |
| DpFailCount | Int | 6 | Anzahl ausgefallener PROFIBUS-Teilnehmer | FC8 (OB86), 0 in OB100 NW2 |

Das HMI liest **Word1 … Word3** „Cyclic continuous“ und bildet daraus die 37 Bitmeldungen (Bit = Meldung). Details: `07_FC7_BuildAlarms.md`.

Warum ein eigener DB? Die drei Wörter sind **nur für das HMI** gedacht – getrennt von den Messwerten und Gerätedaten bleibt klar, was „Meldung“ und was „Prozessdaten“ ist.

---

## 6. Eigenschaften aller drei DBs

| Eigenschaft | Wert | Bedeutung |
|---|---|---|
| **Retain** | alle Elemente **True** | Werte bleiben bei STOP → RUN und Spannungsausfall erhalten (z. B. AutoMode, HmiSP, Grenzwerte) |
| **Accessible / Writable from HMI** | True | HMI darf lesen und schreiben |
| **Optimierter Zugriff** | **nein** (S7-300 kennt nur Standard) | jedes Element hat eine feste **absolute Adresse** (z. B. `%DB2.DBX158.1` = AP202.Running) – die HMI-Variablen greifen über diese Adressen zu |

**Folge der absoluten Adressen:** Wird ein UDT oder DB geändert (Element eingefügt), **verschieben sich die Offsets** → danach **PLC und HMI neu übersetzen und laden**, sonst liest das HMI an falschen Adressen. (Darum wurden ShowReady/ShowStopped am 26.09. bewusst in den freien Rest von typDrive gelegt – Länge 30 Byte blieb gleich.)

**Ausrichtung (Alignment):** Bool-Variablen werden in Bytes gepackt (8 pro Byte); Word/Int/Real beginnen immer auf einer **geraden** Byteadresse. Deshalb ist typValveOnOff mit 16 Bool genau 2 Byte, und in typDrive gibt es kleine Lücken (z. B. nach `SeqStart` 22.0 beginnt `SeqSpeed` erst bei 24).

---

## 7. Gut zu wissen

- **Hinweis U-74:** Kommentar bei `CL101_High` endet mit „… PROFIBUS PA“ – der Zusatz ist vermutlich die Überschrift der folgenden PA-Messungen (verrutschter Kommentar), CL101 ist ein Digitaleingang (I124.0).
- **Beobachten in der Watch table:** am einfachsten über die Namen, z. B. `"Devices".AP202.StatusWord`, `"Measurements".CF204.Value`, `"HmiAlarms".Word1`.
- **Startwerte:** Wird ein DB so geladen, dass er **neu initialisiert** wird (TIA fragt danach, z. B. nach Strukturänderungen), stehen alle Werte wieder auf den Startwerten – Geräte in Hand, Grenzwerte 0 bis zum nächsten Anlauf (FC4).
