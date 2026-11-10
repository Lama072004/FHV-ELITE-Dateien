# HMI Pumping Module LFA01 – Aufbau und Funktion

| | |
|---|---|
| Gerät | HMI_PC (SIMATIC PC Station) mit **HMI_RT_1 – WinCC RT Advanced V16.0.0.0** |
| Steuerung | PLC_1 – S7-300 CPU 314C-2 DP, Verbindung über **MPI** |
| Stand | HMI-Druck und Screenshots `Program-Modules(Print)_2026_10_09` (09.10.2026); Detailangaben (Koordinaten, Formate, Animationen) aus dem HMI-Druck vom 26.09.2026, soweit sich seither nichts geändert hat |
| Quellen | `HMI_*.md`, `HW_HMI_PC.md`, `DB16_HmiAlarms.md`, `FB1 … FB5`-Dokus, `Unklar.md`, `_Doku_Todo.md`, Screenshots `_HMI_Screenshots/Screens` und `Popup-Screens` |
| Bilder | Ordner `Bilder` (Entwurfsansichten aus TIA, Stand 09.10.2026) |

> Die Bilder sind **Entwurfsansichten** aus dem TIA Portal: Werte stehen auf 0, und Objekte, die zur Laufzeit nie gleichzeitig sichtbar sind (z. B. RUNNING / STOPPED / READY), liegen sichtbar übereinander.

---

## 0. Kurzfassung

- **4 Bilder** mit gemeinsamer Vorlage: **Overview** (Startbild, Anlagenschema), **Control** (Durchflussregler CF204), **Sequence** (Schrittkette), **Alarms** (Meldeanzeige).
- **10 Pop-ups**, eines je Gerät, in 3 Varianten (Auf/Zu-Ventil, Stellventil, Antrieb). Sie öffnen sich per Klick auf das Gerätesymbol im Overview.
- **156 Variablen**, alle **absolut** adressiert, Erfassung 1 s, eine Verbindung `HMI_Connection_1` über MPI.
- **37 Bitmeldungen** (24 Errors, 13 Warnings) aus drei Alarmwörtern in DB16.
- **Prinzip:** Die HMI entscheidet nichts. Tasten setzen nur ein Bit, die SPS wertet es aus und löscht es. Eingabefelder schreiben Werte in die Datenbausteine. Alles andere ist Anzeige.
- **Keine Benutzerverwaltung** an den Bedienobjekten, kein Meldearchiv, keine Skripte, keine Rezepte.

---

## 1. Gerät und Verbindung

### 1.1 Hardware

| Modul | Index | Typ / Artikelnummer | Version |
|---|---|---|---|
| HMI_RT_1 | 1 | WinCC RT Advanced, 6AV2 104-0xxxx-xxxx | 16.0.0.0 |
| CP 5711_1 | 2 | CP 5711, 6GK1 571-1AA00 (USB) | V7.1.1 |

```
HMI_PC (SIMATIC PC Station)
 ├─ CP 5711_1  MPI-Adresse 0 ── MPI_1 (187,5 kbit/s) ── PLC_1 X1, MPI-Adresse 2
 └─ HMI_RT_1   WinCC RT Advanced V16
```

### 1.2 Netz und Verbindung

| Parameter | Wert |
|---|---|
| Netz | MPI_1, Profil MPI, 187,5 kbit/s, höchste Adresse (HSA) 31, 1 Master |
| HMI-Schnittstelle | MPI/DP, Typ SIMATIC, Adresse **0**, Access point **S7ONLINE** |
| Only master on the bus | **aus** (seit 26.09.2026, U-111) |
| Partner | PLC_1, MPI-Schnittstelle, Adresse **2**, Rack 0, Steckplatz 2 |
| Verbindung | **HMI_Connection_1**, Treiber SIMATIC S7 300/400, Online ein, Cyclic operation ein |
| Verbindungsressourcen | 1 HMI-Verbindung (von 16 möglichen); auf der CPU je 1 Verbindung für OP- und PG-Kommunikation reserviert |
| In der Praxis (Inbetriebnahme 08.10.2026) | PC-Adapter USB, S7ONLINE → *PC Adapter.MPI.1*; die Verbindung läuft **nicht gleichzeitig** mit TIA Portal online |

**Offen (U-50):** Die Schnittstelle des CP 5711 ist als **MPI** projektiert, als *Interface parameter assignment used* steht aber **CP5711(PROFIBUS)**. Am HMI-PC muss S7ONLINE auf die MPI-Schnittstelle zeigen.

### 1.3 Runtime-Kennzahlen

| Punkt | Wert |
|---|---|
| PowerTags | **150** (26.09.2026) – mehr als 128, also ist mindestens eine 512er-Lizenz nötig; installierte Lizenz unbekannt (U-51) |
| Speicherbedarf Runtime | 202 752 |
| Letztes Übersetzen | 26.09.2026 (Build 26) |
| Date of last download | leer (U-54) |

---

## 2. Runtime-Einstellungen

| Bereich | Einstellung | Wert |
|---|---|---|
| General | Startbild | **Overview** |
| | Bildauflösung | **1920 × 1080** |
| | Vollbild | **ein** (seit 26.09.2026) |
| | Task-Umschaltung sperren | aus |
| | Stil | WinCC Dark V 1.0.1 (Default style of the project) |
| | Default template | leer |
| | Schriftgröße an Gerät anpassen, Namen laden | ein / ein |
| Services | Sm@rtServer, OPC-Server (OPC UA, Port 4870), HTTP channel, Web service SOAP, HTML pages | **alle aus** |
| | SMTP | nicht konfiguriert |
| Screens | Grenzwerte als Tooltip, Skriptkommentare | ein / ein |
| | Scrollmodus | Scroll bar |
| Keyboard | Bildschirmtastatur | aus |
| GMP | | aus |
| Alarms | Pufferüberlauf / Quittiergruppentext | 10 % / QGR |
| | Report / S7-Diagnosehilfetexte laden | ein / ein |
| | System events Anzeigedauer | 2 s |
| | S7-Diagnosemeldungen / SIMOTION | aus / aus |
| | Controller alarms | HMI_Connection_1, Display classes 0 … 16, System diagnostics ein |
| User administration | Anmeldeversuche begrenzen | ein (3) |
| | Passwort-Mindestlänge | 3, keine Sonder-/Ziffernpflicht, keine Alterung |
| | SIMATIC Logon | aus |
| Language & font | Runtime-Sprache | **English (United States)**, Tahoma 13 px |
| Tag settings | Namensbildung | „.“ → „_“, „[ ]“ → „{ }“, kein PLC-Präfix |
| Historical data | Datalogs / Alarm logs | **keine** |
| Sonstiges | Rezepte, VB-Skripte, geplante Aufträge, Berichte, Analog- und Controller-Meldungen | keine |
| Bildverwaltung | Global screen | leer |
| | Permanent area | Höhe 0 |
| | Slide-in screens (oben, unten, links, rechts) | alle deaktiviert |

---

## 3. Variablen

### 3.1 Grundsätze

| Punkt | Wert |
|---|---|
| Tabelle | *Default tag table*, **156 Variablen** |
| Verbindung | alle über HMI_Connection_1 |
| Zugriff | alle **absolut** (S7-300: Standard-DBs, keine symbolische Adressierung) |
| Erfassungszyklus | alle **1 s** |
| Erfassungsmodus | *Cyclic in operation* (nur lesen, solange ein offenes Bild die Variable braucht); **HmiAlarms_Word1 … Word3 = Cyclic continuous** (immer lesen – nötig, damit Bitmeldungen auch ohne geöffnetes Bild Alarms ausgewertet werden) |
| Datentypen | 111 Bool, 37 Real, 3 Time, 3 Word, 2 Int |
| Lineare Skalierung, Grenzwerte, Logging, Multiplexing | nicht verwendet |
| Kommentar | jeweils = Kommentar aus dem PLC-DB |
| Namensschema | PLC-Pfad mit „_“: `Devices.AP201.HmiStart` → `Devices_AP201_HmiStart` |
| Prüfung | alle 156 Adressen gegen den DB-Aufbau geprüft – keine Abweichung |

Der Erfassungszyklus gilt nur für das **Lesen**. Schreibende Aktionen (Taste, Eingabe) gehen **sofort** an die SPS.

### 3.2 Herkunft

| Datenbaustein | Variablen | Was angebunden ist |
|---|---|---|
| DB2 Devices | **117** | Zustände, Tasten, Sollwerte aller 10 Geräte |
| DB14 Sequence_DB | 13 | Tasten, Schritt, Fehler, Einstellungen der Schrittkette |
| DB1 Measurements | 11 | nur die `Value`-Werte und `CL101_High` (keine Grenzwerte, Bereiche oder Alarmbits) |
| DB13 FlowControl_CF204 | 11 | Regleranzeigen und -parameter |
| DB16 HmiAlarms | 3 | die drei Alarmwörter |
| DB15 FlowAverage_CF204 | 1 | Mittelwert der 100 Werte |

### 3.3 Wie eine Adresse entsteht

Adresse = **Offset des Geräts in DB2 + Offset des Elements im UDT**.

| Gerät | Offset in DB2 | Datentyp | Größe |
|---|---|---|---|
| AA101 / AA102 / AA104 / AA106 / AA107 | 0 / 2 / 4 / 6 / 8 | typValveOnOff | 2 Byte |
| AA201 / AA202 / AA203 | 10 / 40 / 70 | typValveCtrl | 30 Byte |
| AP201 / AP202 | 100 / 130 | typDrive | 30 Byte |

Beispiele: `Devices.AA102.HmiOpen` = 2 + 0.6 = **DB2.DBX2.6** · `Devices.AA201.Readback` = 10 + 6 = **DB2.DBD16** · `Devices.AP202.SpeedActPct` = 130 + 12 = **DB2.DBD142**.

**Wichtig:** Ändert sich der Aufbau eines DBs oder UDTs (Element eingefügt, Reihenfolge geändert), verschieben sich die Adressen und die HMI liest und schreibt ohne Fehlermeldung an falschen Stellen. Deshalb wurden Programmänderungen bisher so gemacht, dass **DB2 gleich bleibt** (z. B. FB3 am 05.10.2026: neue Variablen nur im Instanz-DB).

Die vollständige Variablenliste steht in Kapitel 14.

---

## 4. Bildstruktur und Navigation

```mermaid
flowchart TB
    TM["Template_Main – Kopfzeile mit Navigation"] --- O["Bild 1 Overview (Startbild)"]
    TM --- C["Bild 2 Control"]
    TM --- S["Bild 3 Sequence"]
    TM --- A["Bild 4 Alarms"]
    O -->|Klick auf Gerätesymbol| P["10 Pop-ups pop_AA101 … pop_AP202"]
```

### 4.1 Vorlage Template_Main

Gilt für alle vier Bilder. Hintergrund der Vorlage 217/217/217, der Bilder 182/182/182.

| Objekt | Typ | Position / Größe | Funktion |
|---|---|---|---|
| Template_Rectangle_1 | Rechteck | 0, 0 / 1920 × 80 | Kopfzeile |
| Template_Text field_1 | Textfeld | 20, 20 | „LFA01 Pumping Module“ (im Screenshot sehr kontrastarm) |
| Template_Button_1 | Taste „Overview“ | 500, 15 / 200 × 50 | Click → `ActivateScreen` Overview |
| Template_Button_2 | Taste „Control“ | 720, 15 / 200 × 50 | Click → `ActivateScreen` Control |
| Template_Button_3 | Taste „Sequence“ | 940, 15 / 200 × 50 | Click → `ActivateScreen` Sequence |
| Template_Button_4 | Taste „Alarms“ | 1160, 15 / 200 × 50 | Click → `ActivateScreen` Alarms |
| Template_Date/time field_1 | Datum/Uhrzeit | 1700, 25 / 212 × 31 | Systemzeit (Ausgabe) |

### 4.2 Bilder

| Nr | Bild | Aufgabe |
|---|---|---|
| 1 | Overview | Anlage beobachten, Geräte über Pop-ups bedienen |
| 2 | Control | Durchflussregler CF204 bedienen und einstellen, Trend |
| 3 | Sequence | Schrittkette starten, stoppen, quittieren, einstellen |
| 4 | Alarms | anstehende und unquittierte Meldungen, Quittierung |

---

## 5. Funktionsprinzipien

### 5.1 Vier Arten von Bedienelementen

| Art | Beispiele | Projektierung | Rücksetzen |
|---|---|---|---|
| **Impuls-Taste** | START, STOP, ACKNOWLEDGE; AUTO, MANUAL, OPEN, CLOSE, START, STOP, RESET FAULT in den Pop-ups | Ereignis **Click** → `SetBit` auf ein `Hmi…`-Bit | der SPS-Baustein am Ende seines Aufrufs |
| **Zustands-Taste** | AUTO / MANUAL im Bild Control | Click → `SetBit` bzw. `ResetBit` auf `FlowControl_CF204_Auto` | keines – das Bit ist die Betriebsart |
| **Eingabefeld** | Sollwerte, Haltezeit, Loop mode, Gain, Ti, Toleranz, PV range, Manual SP, Manual speed | E/A-Feld bzw. symbolisches E/A-Feld im Modus *Ein/Ausgabe* | – (Wert bleibt im remanenten DB) |
| **Navigation** | Tasten der Vorlage, Klick auf Gerätesymbol | `ActivateScreen` bzw. `ShowPopupScreen` | – |

### 5.2 Ablauf einer Impuls-Taste

```mermaid
sequenceDiagram
    participant B as Bediener
    participant H as WinCC
    participant D as DB (z. B. DB14)
    participant F as Baustein (z. B. FB5)
    B->>H: Klick auf START
    H->>D: SetBit HmiStart = 1 (sofort über MPI)
    F->>D: nächster OB1-Zyklus: liest HmiStart = 1
    F->>F: wertet aus (Schritt 0 → 10)
    F->>D: HmiStart := 0 (am Ende des Aufrufs)
    H->>D: liest Step (spätestens nach 1 s)
    H->>B: zeigt „Devices to automatic“
```

Eigenschaften:
- Jeder Klick wirkt **genau einmal**, unabhängig davon, wie lange die Maustaste gedrückt bleibt.
- Bricht die Verbindung ab, bleibt kein Bit hängen – die SPS löscht es selbst.
- Wird eine Taste gedrückt, während die CPU in **STOP** ist, bleibt das Bit stehen und wird im **ersten Zyklus nach dem Anlauf** ausgeführt.
- Bis 26.09.2026 lagen die Tasten im Bild Sequence auf dem Ereignis *Activate*; geändert auf **Click** (U-105).

Welcher Baustein welche Tasten löscht:

| Bits | Baustein |
|---|---|
| `Sequence_DB.HmiStart / HmiStop / HmiReset` | FB5 Sequence (OB1) |
| `Devices.AA1xx.HmiAuto / HmiMan / HmiOpen / HmiClose` | FB1 ValveOnOff |
| `Devices.AA2xx.HmiAuto / HmiMan` | FB2 ValveCtrl |
| `Devices.AP20x.HmiAuto / HmiMan / HmiStart / HmiStop / HmiReset` | FB3 Drive |

### 5.3 Anzeigearten

| Art | Wirkung | Beispiele |
|---|---|---|
| **E/A-Feld Ausgabe** | Zahl mit festem Format | Messwerte, Drehzahlen, Regler, Schritt |
| **Symbolisches E/A-Feld** | Zahl → Text über Textliste | M/A, Schritttext, Fehlertext, Loop mode |
| **Farbanimation** (Appearance) | Farbe abhängig vom Wert | Gerätesymbole grau/grün, CL101-Kreis rot/grün |
| **Sichtbarkeit** (Visibility) | Objekt nur bei Bit = 1 sichtbar | „!“, Störtexte, „INTERLOCKED“, Zustandstexte, Hand-Tasten |
| **Balken** | Wert als Füllhöhe 0 … 100 | Füllstand Tank, Ventilstellung, Drehzahl |
| **Trend** | Verlauf über 300 s | Durchfluss und Sollwert |
| **Meldeanzeige** | Meldeliste | Bild Alarms |

### 5.4 Hilfsbits aus der SPS

Eine Sichtbarkeit hängt in WinCC an **einer** Variablen. Wo eine Anzeige eine Verknüpfung braucht, bildet die SPS ein eigenes Bit:

| Bit | Formel in der SPS | Wofür | Baustein |
|---|---|---|---|
| `ManualMode` | `NOT AutoMode` | Hand-Tasten und Handsollwerte nur im Handbetrieb sichtbar | FB1, FB2, FB3 |
| `InterlockMissing` | `NOT Interlock` | Text „INTERLOCKED“ (und Warnungen 11/12) | FB1, FB2, FB3 |
| `ShowReady` | `Ready AND NOT Running` | Text „READY“ | FB3 |
| `ShowStopped` | `NOT Ready AND NOT Running` | Text „STOPPED“ | FB3 |
| `DispRunning` | `Active AND NOT Fault` | „SEQUENCE RUNNING“ | FB5 |
| `DispStopped` | `NOT Active AND NOT Fault` | „SEQUENCE STOPPED“ | FB5 |

Die Zustandstexte liegen jeweils **an derselben Stelle übereinander**. Mit diesen Bits ist zur Laufzeit **immer genau einer** sichtbar (U-109, seit 26.09.2026). Bei den Auf/Zu-Ventilen schließen sich `Opened`, `Closed` und `Moving` schon durch die Logik in FB1 aus (`Opened := LS_Open AND NOT LS_Closed`, `Closed := LS_Closed AND NOT LS_Open`, `Moving := NOT Opened AND NOT Closed`).

### 5.5 Farben

| Objekt | Variable | grau 150/150/150 | grün 0/200/0 |
|---|---|---|---|
| Auf/Zu-Ventil | `Devices_AA1xx_Opened` | 0 | 1 |
| Stellventil | `Devices_AA2xx_Readback` | 0 | 1 … 110 |
| Pumpe | `Devices_AP20x_Running` | 0 | 1 |
| Kreis CL101 | `Measurements_CL101_High` | 0 → **rot** | 1 → grün |

- Die Animation wirkt seit 08.10.2026 auf die **Vordergrundfarbe** (T-37). Ob die Symbole zur Laufzeit grün werden, ist noch online zu prüfen.
- WinCC nimmt in den Farbbereichen nur ganze Zahlen. Werte außerhalb aller Bereiche (z. B. Readback 0,5 % oder negativ) zeigen die statische Farbe grau. Obergrenze 110 statt 100, damit z. B. 100,3 % grün bleibt (U-112).
- CL101: 1 = Schalter in Ordnung (Ruhestromprinzip), 0 = Hochstand oder Schalterfehler (U-74).

### 5.6 Textlisten

| Textliste | Art | Werte | verwendet in |
|---|---|---|---|
| **AutoMan** | Bit | 0 = „M“, 1 = „A“ | alle Mode-Felder (Overview, Control, Sequence, Pop-ups) |
| **OnOff** | Wert | 0 = „OFF“, 1 = „ON“ | Loop mode |
| **SequenceSteps** | Wert | siehe unten | Schritttext |
| **SequenceFaults** | Wert | siehe unten | Fehlertext |

**SequenceSteps**

| Wert | Text | Wert | Text |
|---|---|---|---|
| 0 | Idle | 50 | Waiting for flow in tolerance |
| 10 | Devices to automatic | 60 | Holding flow |
| 20 | Opening route | 70 | Stopping pump AP202 |
| 30 | Starting pump AP201 | 75 | Stopping pump AP201 |
| 40 | Starting pump AP202 | 80 | Closing route |
| | | 90 | Finished |

**SequenceFaults**

| Wert | Text |
|---|---|
| 0 | No fault |
| 10 | Devices did not switch to automatic |
| 20 | Route did not open in time |
| 30 | Pump AP201 did not start |
| 40 | Pump AP202 did not start |
| 50 | Flow did not reach the tolerance band |
| 70 | Pump AP202 did not stop |
| 75 | Pump AP201 did not stop |
| 80 | Route did not close in time |
| 120 | Device fault / mode change (route opening) |
| 130 | Device fault / mode change (starting AP201) |
| 140 | Device fault / mode change (starting AP202) |
| 150 | Device fault / mode change (waiting for flow) |
| 160 | Device fault / mode change (holding flow) |
| 250 | Pump stopped while waiting for flow |
| 260 | Pump stopped while holding flow |

Die Werte müssen zu FB5 passen: Ein neuer Schritt oder Fehlercode im Programm braucht einen neuen Eintrag in der Textliste. Grafiklisten gibt es keine.

---

## 6. Bild 1 – Overview (Startbild)

![Overview](Bilder/01_Overview.jpg)

### 6.1 Aufbau

Rohrleitungsschema der Anlage nach R&I: Tank **BB001** rechts, obere Leitung mit **AP201**, untere Leitung mit **AP202**, senkrechte Abzweige mit **AA101**, **AA102** und **AA201**, Rücklauf „return to tank“ mit **AA203**, links der Ausgang „out“ mit **AA106** und der Ablass mit **AA107**. Strömungspfeile zeigen die Förderrichtung.

Förderweg der Schrittkette: Tank → AA004 → AA007 → AP201 → AA010 → AA102 → AA013 → AP202 → AA014 → AA201 → AA203 → AA003 → Tank.

Objekte laut Druck 26.09.2026: 124 – 16 Linien, 4 Polygone (Strömungspfeile), 1 Rechteck (Tank), 1 Balken (Füllstand), 1 Kreis (CL101), 58 Textfelder, 15 E/A-Felder, 10 symbolische E/A-Felder (M/A), 17 Bibliothekssymbole, 1 Funktionstaste (Softkey_F3, global). Stand Screenshot 09.10.2026 siehe 6.4 und 13.

### 6.2 Gerätesymbole

Jedes der 10 Geräte hat vier Elemente: **Symbol** (klickbar), **Mode-Feld** „M/A“ (symbolisches Ausgabefeld, Textliste AutoMan), **„!“** (rot, nur bei Störung sichtbar) und **Name**.

| Gerät | Symbol (X, Y, Größe, Lage) | Farbe über | „!“ bei | Klick öffnet |
|---|---|---|---|---|
| AA101 | library_4 (1385, 525, 50 × 50, 90°) | Opened | FaultTimeout | pop_AA101 |
| AA102 | library_3 (926, 525, 50 × 50, 90°) | Opened | FaultTimeout | pop_AA102 |
| AA104 | library_1 (770, 325, 50 × 50, 0°) | Opened | FaultTimeout | pop_AA104 |
| AA106 | library_2 (120, 325, 50 × 50, 0°) | Opened | FaultTimeout | pop_AA106 |
| AA107 | library_5 (ca. 52, 725, 50 × 50, 90°) | Opened | FaultTimeout | pop_AA107 |
| AA201 | library_8 (376, 490, 50 × 50, 90°) | Readback | Fault | pop_AA201 |
| AA202 | library_9 (490, 325, 50 × 50, 0°) | Readback | Fault | pop_AA202 |
| AA203 | library_10 (206, 725, 50 × 50, 90°) | Readback | Fault | pop_AA203 |
| AP201 | library_6 (1150, 340, 80 × 80, gespiegelt) | Running | Fault | pop_AP201 |
| AP202 | library_7 (641, 790, 80 × 80, gespiegelt) | Running | Fault | pop_AP202 |

**Klick auf ein Symbol:** Ereignis *Click* → `ShowPopupScreen` (Pop-up des Geräts, X **1000**, Y **600**, Display mode **Toggle**). Ein zweiter Klick schließt das Pop-up wieder.

### 6.3 Anzeigen

| Anzeige | Variable | Einheit im Bild | Format (Screenshot) |
|---|---|---|---|
| CF204 | Measurements_CF204_Value | „1/min“ (gemeint l/min) | 000.0 |
| CT202 | Measurements_CT202_Value | °C | 00.0 |
| CP202 | Measurements_CP202_Value | bar | 0.00 |
| CT203 | Measurements_CT203_Value | °C | 00.0 |
| CF203 | Measurements_CF203_Value | „1/s“ (gemeint l/s) | 0.00 |
| CP201 | Measurements_CP201_Value | bar | 0.00 |
| CL201 | Measurements_CL201_Value | % | 000.0 |
| CT201 | Measurements_CT201_Value | °C | 00.0 |
| CT204 | Measurements_CT204_Value | °C | 00.0 |
| CP203 | Measurements_CP203_Value | bar | 0.00 |
| Speed AP201 | Devices_AP201_SpeedActPct | % | 000.0 |
| Speed AP202 | Devices_AP202_SpeedActPct | % | 000.0 |
| AA201 / AA202 / AA203 | Devices_AA20x_Readback | % | 000 |

Alle Anzeigen sind **nur Ausgabe**. Weitere Objekte:

| Objekt | Funktion |
|---|---|
| Tank BB001 (Rechteck 1580, 250, 220 × 420) | Behälter |
| Balken (1610, 275, 160 × 360) | Füllstand `Measurements_CL201_Value`, Skala 0 … 100 |
| Kreis CL101 (1590, 130) | `Measurements_CL101_High`: 0 rot, 1 grün; Text „CL101 high level“ |
| Textfelder | Gerätenamen, Einheiten, „out“, „return to tank“, „BB001“, „Speed“ |

Der Füllstandsbalken zeigt im Screenshot zwei Grenzmarken (rot oben, orange unten). Ob dafür Grenzen projektiert sind oder es die Standardmarken des Balkenobjekts sind, ist aus den Unterlagen nicht ersichtlich; die HMI-Variablen haben laut Variablendoku keine Grenzwerte.

**CT203** zeigt zurzeit immer 0: Der Fühler ist nicht angeschlossen, FC5 setzt den Wert fest auf 0 (T-36).

### 6.4 Handventile

Handventile haben **keine Verbindung zur SPS**. Sie sind nur als graue Bibliothekssymbole gezeichnet (ohne Animation, ohne Ereignis), damit der Bediener weiß, welche er vor Ort stellen muss (U-118).

| Ventil | Lage | Beschriftung (Screenshot 09.10.2026) |
|---|---|---|
| AA004 | Tankauslauf | „AA004 (manual to open)“ |
| AA007 | vor AP201 | „AA007 (manual to open)“ |
| AA010 | nach AP201 | „AA010 (manual to open)“ |
| AA013 | vor AP202 | „AA013 (manual to open)“ |
| AA014 | nach AP202 | „AA014 (manual to open)“ |
| AA003 | Rücklauf in den Tank | „AA003 (manual to open)“ |

Im Druck vom 26.09.2026 war zusätzlich **AA016** (vor AA201) eingezeichnet; im Screenshot vom 09.10.2026 ist es **nicht mehr** im Bild. AA016 ist laut Projektnotiz ein Rückschlagventil (T-31). Die vollständige Liste der Handventile (offen und zu) steht im Bild Sequence (Kapitel 8).

---

## 7. Bild 2 – Control (Durchflussregler CF204)

![Control](Bilder/02_Control.jpg)

### 7.1 Bereich „Flow control CF204“ (alle Ausgabe, Format 999.9)

| Beschriftung | Objekt | Variable | Adresse |
|---|---|---|---|
| Flow (PV): … l/min | io_PV | Measurements_CF204_Value | DB1.DBD226 |
| Flow (PV): … % | io_PVpct | FlowControl_CF204_PV_Pct | DB13.DBD38 |
| Setpoint: … % | io_SP | FlowControl_CF204_SP | DB13.DBD18 |
| Control error: … % | io_Err | FlowControl_CF204_Error | DB13.DBD42 |
| Controller output: … % | io_Out | FlowControl_CF204_Out | DB13.DBD10 |
| Average (100 val.): … l/min | io_Avg | FlowAverage_CF204_Average | DB15.DBD6 |
| AP202 speed: … % | io_Pump | Devices_AP202_SpeedActPct | DB2.DBD142 |
| CONTROLLER RELEASED (grün) | tf_Released | sichtbar bei FlowControl_CF204_Release = 1 (AP202 läuft) | DB13.DBX4.0 |
| IN TOLERANCE (grün) | tf_InTol | sichtbar bei FlowControl_CF204_InTolerance = 1 (Abweichung ≤ Toleranz) | DB13.DBX14.0 |

„Flow (PV)“ steht zweimal: derselbe Messwert in l/min und in % von `PV_Range` (U-104, kein Fehler).

### 7.2 Bereich „Controller settings“

| Beschriftung | Objekt | Format | Modus | Variable | Adresse |
|---|---|---|---|---|---|
| Mode: | symIO_Mode | Textliste AutoMan | Ausgabe | FlowControl_CF204_Auto | DB13.DBX16.0 |
| Setpoint [%]: | io_SPin | 999.9 | **Ein/Ausgabe** | FlowControl_CF204_SP | DB13.DBD18 |
| Gain Kp: | io_Kp | 999.9 | **Ein/Ausgabe** | FlowControl_CF204_Gain | DB13.DBD26 |
| Integral time Ti [ms]: | io_Ti | 99999 | **Ein/Ausgabe** | FlowControl_CF204_Ti (Time) | DB13.DBD30 |
| Tolerance [%]: | io_Tol | 999.9 | **Ein/Ausgabe** | FlowControl_CF204_Tolerance | DB13.DBD34 |
| PV range max [l/min]: | io_Range | 999.9 | **Ein/Ausgabe** | FlowControl_CF204_PV_Range | DB13.DBD22 |
| AUTO | btn_Auto | – | Click → **SetBit** | FlowControl_CF204_Auto | DB13.DBX16.0 |
| MANUAL | btn_Manual | – | Click → **ResetBit** | FlowControl_CF204_Auto | DB13.DBX16.0 |

- **Ti in Millisekunden:** Time-Variablen zeigt WinCC als ms; Format 99999 → höchstens 99 999 ms ≈ 100 s. Projektwert 10 000 ms.
- Startwerte in DB13: SP 50 %, PV_Range 100 l/min, Gain 1,0, Ti 10 s, Tolerance 2 %. DB13 ist remanent; beim **Laden des DB** gehen Eingaben auf die Startwerte zurück.

### 7.3 Trend „Flow PV and setpoint [%]“ (trend_Flow)

| Parameter | Wert |
|---|---|
| Position / Größe | 620, 190 / 1240 × 620 |
| Zeitachse | 300 s, 100 Punkte |
| Y-Achse links / rechts | 0 … 100 / 0 … 100, Hilfslinie bei 50 |
| Kurve „Flow PV“ | FlowControl_CF204_PV_Pct, Echtzeit zyklisch 1 s, 300 Werte, **blau** |
| Kurve „Setpoint“ | FlowControl_CF204_SP, Echtzeit zyklisch 1 s, 300 Werte, **rot** |
| Symbolleiste | aus |
| Wertetabelle | unter dem Trend (Spalten Trend, Tag connection, Value, Date/time) – im Screenshot sichtbar |

### 7.4 Wie Regler, Kette und AP202 zusammenspielen

Der Regler (FB4) arbeitet nur, wenn `Auto = 1` **und** `Release = 1` (AP202 läuft). Sonst folgt sein Ausgang der aktuellen Drehzahl von AP202 (stoßfreies Umschalten).

| Situation | Was passiert |
|---|---|
| **Kette läuft** (Schritt ≠ 0) | FB5 überschreibt in jedem Zyklus `Auto := cmdAP202` (1 in Schritt 40 … 60) und `SP := FlowSP` aus dem Bild Sequence. AUTO/MANUAL und Setpoint im Bild Control **wirken dann nicht**. |
| **Kette steht**, Bediener drückt **AUTO** | FB5 erkennt die steigende Flanke und setzt `AP202.HmiAuto` → AP202 geht auf Auto. AP202 läuft, solange Regler AUTO und **AP201 läuft** (`AP202.SeqStart := … OR (NOT Active AND FlowControl.Auto AND AP201.Running)`). Die Drehzahl kommt vom Regler. |
| **Kette steht**, Bediener drückt **MANUAL** | Fallende Flanke: AP202 übernimmt die aktuelle Solldrehzahl als `HmiSpeed` und geht auf Hand → kein Drehzahlsprung. |
| **Kette steht**, AP202 wird im Pop-up auf **MANUAL** gesetzt | FB5 setzt den Regler ebenfalls auf MANUAL (`FlowControl.Auto := FALSE`). |
| Regler in AUTO | `AP202.HmiSpeed` folgt laufend der Solldrehzahl, damit ein späterer Wechsel auf Hand stoßfrei ist. |

Die Kopplung Regler-AUTO → AP202 gibt es seit 26.09.2026 (U-119).

---

## 8. Bild 3 – Sequence (Schrittkette)

![Sequence](Bilder/03_Sequence.jpg)

### 8.1 Bereich „Sequence control“

| Beschriftung | Objekt | Typ / Format | Variable | Adresse |
|---|---|---|---|---|
| Step: | io_Step | E/A-Feld 999, Ausgabe | Sequence_DB_Step | DB14.DBW2 |
| (Schritttext) | symIO_StepText | symbolisch, Textliste SequenceSteps | Sequence_DB_Step | DB14.DBW2 |
| Error code: | io_Err | E/A-Feld 999, Ausgabe | Sequence_DB_FaultCode | DB14.DBW16 |
| (Fehlertext) | symIO_ErrText | symbolisch, Textliste SequenceFaults | Sequence_DB_FaultCode | DB14.DBW16 |
| SEQUENCE RUNNING | tf_Running | sichtbar bei DispRunning = 1 | Sequence_DB_DispRunning | DB14.DBX56.1 |
| SEQUENCE STOPPED | tf_Stopped | sichtbar bei DispStopped = 1 | Sequence_DB_DispStopped | DB14.DBX56.2 |
| ERROR (rot) | tf_Error | sichtbar bei Fault = 1 | Sequence_DB_Fault | DB14.DBX14.2 |
| START | btn_Start | Click → SetBit | Sequence_DB_HmiStart | DB14.DBX0.0 |
| STOP | btn_Stop | Click → SetBit | Sequence_DB_HmiStop | DB14.DBX0.1 |
| ACKNOWLEDGE | btn_Ack | Click → SetBit | Sequence_DB_HmiReset | DB14.DBX0.2 |

Die drei Statustexte liegen an derselben Position (40, 290); zur Laufzeit ist immer genau einer sichtbar.

### 8.2 Bereich „Sequence settings“

| Beschriftung | Objekt | Format | Modus | Variable | Adresse |
|---|---|---|---|---|---|
| Flow setpoint [%]: | io_FlowSP | 999.9 | Ein/Ausgabe | Sequence_DB_FlowSP (Startwert 50) | DB14.DBD18 |
| Hold time [ms]: | io_Hold | 9999999 | Ein/Ausgabe | Sequence_DB_HoldTime (Time, Startwert 15 000) | DB14.DBD22 |
| Loop mode: | symIO_Loop | Textliste OnOff (Auswahlliste) | Ein/Ausgabe | Sequence_DB_LoopMode | DB14.DBX0.3 |
| Time in step [ms]: | io_StepTime | 9999999 | Ausgabe | Sequence_DB_StepTime (Time) | DB14.DBD10 |

### 8.3 Bereich „Devices in automatic“

Für AA101, AA102, AA104, AA106, AA107, AA201, AA202, AA203, AP201, AP202 je ein Textfeld und ein symbolisches Ausgabefeld (Textliste AutoMan) auf `Devices_<Gerät>_AutoMode`. Hier sieht man, ob Schritt 10 („alle Geräte in Automatik“) erfüllt werden kann.

### 8.4 Hinweistext Handventile (bestätigt im Druck 09.10.2026)

| Objekt | Position / Größe | Schrift | Text |
|---|---|---|---|
| Text field_1 | 43, 650 / 405 × 28 | Tahoma 20 px fett, schwarz | „Before START – manual valves (on site)“ |
| Text field_2 | 43, 690 / 542 × 25 | Tahoma 17 px fett, **grün** 0/128/0 | „OPEN: AA003, AA004, AA007, AA010, AA013, AA014, AA023“ |
| Text field_3 | 43, 715 / 741 × 25 | Tahoma 17 px fett, **rot** 255/0/0 | „CLOSE: AA001, AA008, AA009, AA011, AA012, AA017, AA018, AA019, AA024, AA025“ |

### 8.5 Funktion

- **START** (wirkt nur in Schritt 0 und ohne anstehenden Fehler) → Schritt 10: FB5 setzt bei allen zehn Geräten `HmiAuto`; die M/A-Felder springen auf „A“.
- **STOP** (wirkt in Schritt 10 … 60) → geordnetes Abschalten über Schritt 70 (AP202 aus → AP201 aus → Weg zu).
- **ACKNOWLEDGE** löscht `Fault` und `FaultCode` – **nur in Schritt 0**. Nach einem Fehler fährt die Kette immer selbst bis Schritt 0.
- Mit **Loop mode = ON** beginnt die Kette nach Schritt 90 wieder bei 20, bis STOP gedrückt wird.
- **Nicht im Bild** (nur über DB14 in TIA änderbar): TimeoutValves 30 s, TimeoutPumps 20 s, TimeoutSettle 120 s, SpeedAP201 60 %, Route-Einstellungen.

---

## 9. Bild 4 – Alarms und Meldesystem

![Alarms](Bilder/04_Alarms.jpg)

### 9.1 Meldeanzeige alarmView

| Parameter | Wert |
|---|---|
| Typ | Alarm view, Display type Advanced |
| Position / Größe | 40, 140 / 1840 × 820 |
| Meldeklassen | Errors, Warnings, System |
| Quelle | anstehende und unquittierte Meldungen (*Pending* und *Unacknowledged alarms*), kein Meldearchiv |
| Spalten (Screenshot) | Klasse, Nr., Zeit, Datum, Status, Text |
| Sortierung | nach Zeit, neueste oben |
| Tasten | links „Info text“, rechts **Acknowledge** (Loop-In-Alarm aus) |
| Scrollen | vertikal und horizontal |

### 9.2 Meldeklassen

| Klasse | Anzeige | Quittierung | Farbe beim Kommen |
|---|---|---|---|
| **Errors** | ! | **mit Quittierung** (einzeln) | Hintergrund rot |
| **Warnings** | – | ohne | – |
| System | $ | ohne | – |
| Diagnosis events | S7 | ohne | – |
| Acknowledgement / No Acknowledgement | A / NA | mit / ohne | rot / – |

Statustexte in der Liste: **I** = kommend, **O** = gehend, **A** = quittiert. Ohne Meldearchiv sind nach einem Neustart der Runtime alle Meldungen weg (U-102).

### 9.3 Weg einer Meldung

```mermaid
flowchart LR
    U["Ursache, z. B. FB1 setzt FaultTimeout"] --> B["Bit in DB1 / DB2 / DB14 / DB16"]
    B --> F["FC7 BuildAlarms (OB35, alle 100 ms): Wort := 0, dann Bit für Bit setzen"]
    F --> W["DB16: Word1, Word2, Word3"]
    W -->|Cyclic continuous, 1 s| H["WinCC: Bitmeldung je Bit"]
    H --> V["Meldeanzeige im Bild Alarms"]
```

- FC7 hat **keine Selbsthaltung**: Ist die Ursache weg, ist das Bit im nächsten OB35-Lauf weg. Gespeichert wird nur der Quittierstatus in WinCC.
- Bei allen 37 Meldungen: keine Meldegruppe, kein Infotext, keine Quittiervariable und keine PLC-Quittierung, Reporting aus.
- Freie Bits für neue Meldungen: Word1 Bit 13 … 15, Word3 Bit 8 … 15.

**Byte-Reihenfolge:** S7 legt im Wort das höherwertige Byte zuerst ab. Bit 0 … 7 eines Worts liegen deshalb im **zweiten** Byte, Bit 8 … 15 im **ersten**. Word1 = DBW0: Bit 0 = DBX1.0, Bit 8 = DBX0.0. Word2 = DBW2: Bit 0 = DBX3.0, Bit 8 = DBX2.0. Word3 = DBW4: Bit 0 = DBX5.0.

### 9.4 Alle 37 Bitmeldungen

| ID | Meldetext | Klasse | Wort / Bit | Adresse | Ursache in der SPS |
|---|---|---|---|---|---|
| 1 | AA101 travel time exceeded | Errors | W1 / 0 | DB16.DBX1.0 | Devices.AA101.FaultTimeout |
| 2 | AA102 travel time exceeded | Errors | W1 / 1 | DB16.DBX1.1 | Devices.AA102.FaultTimeout |
| 3 | AA104 travel time exceeded | Errors | W1 / 2 | DB16.DBX1.2 | Devices.AA104.FaultTimeout |
| 4 | AA106 travel time exceeded | Errors | W1 / 3 | DB16.DBX1.3 | Devices.AA106.FaultTimeout |
| 5 | AA107 travel time exceeded | Errors | W1 / 4 | DB16.DBX1.4 | Devices.AA107.FaultTimeout |
| 6 | AA201 valve fault (feedback / deviation) | Errors | W1 / 5 | DB16.DBX1.5 | Devices.AA201.Fault |
| 7 | AA202 valve fault (feedback / deviation) | Errors | W1 / 6 | DB16.DBX1.6 | Devices.AA202.Fault |
| 8 | AA203 valve fault (feedback / deviation) | Errors | W1 / 7 | DB16.DBX1.7 | Devices.AA203.Fault |
| 9 | AP201 drive fault | Errors | W1 / 8 | DB16.DBX0.0 | Devices.AP201.Fault |
| 10 | AP202 drive fault | Errors | W1 / 9 | DB16.DBX0.1 | Devices.AP202.Fault |
| 11 | AP201 start blocked by interlock | Warnings | W1 / 10 | DB16.DBX0.2 | Devices.AP201.InterlockMissing |
| 12 | AP202 start blocked by interlock | Warnings | W1 / 11 | DB16.DBX0.3 | Devices.AP202.InterlockMissing |
| 13 | Sequence aborted with fault | Errors | W1 / 12 | DB16.DBX0.4 | Sequence_DB.Fault |
| 14 | CF203 flow transmitter wire break | Errors | W2 / 0 | DB16.DBX3.0 | CF203.Fault |
| 15 | CL201 level transmitter wire break | Errors | W2 / 1 | DB16.DBX3.1 | CL201.Fault |
| 16 | CP201 pressure transmitter wire break | Errors | W2 / 2 | DB16.DBX3.2 | CP201.Fault |
| 17 | CT201 temperature transmitter wire break | Errors | W2 / 3 | DB16.DBX3.3 | CT201.Fault |
| 18 | CT202 temperature transmitter wire break | Errors | W2 / 4 | DB16.DBX3.4 | CT202.Fault |
| 19 | CT203 temperature transmitter wire break | Errors | W2 / 5 | DB16.DBX3.5 | CT203.Fault |
| 20 | CT204 temperature transmitter wire break | Errors | W2 / 6 | DB16.DBX3.6 | CT204.Fault |
| 21 | Tank BB001 level very low - dry running risk | Errors | W2 / 7 | DB16.DBX3.7 | CL201.AlarmLL |
| 22 | Tank BB001 level very high | Warnings | W2 / 8 | DB16.DBX2.0 | CL201.AlarmHH |
| 23 | CP201 pressure very high | Errors | W2 / 9 | DB16.DBX2.1 | CP201.AlarmHH |
| 24 | CF203 flow very low | Warnings | W2 / 10 | DB16.DBX2.2 | CF203.AlarmLL |
| 25 | CT201 temperature very high | Warnings | W2 / 11 | DB16.DBX2.3 | CT201.AlarmHH |
| 26 | CT202 temperature very high | Warnings | W2 / 12 | DB16.DBX2.4 | CT202.AlarmHH |
| 27 | CT203 temperature very high | Warnings | W2 / 13 | DB16.DBX2.5 | CT203.AlarmHH |
| 28 | CT204 temperature very high | Warnings | W2 / 14 | DB16.DBX2.6 | CT204.AlarmHH |
| 29 | CL101 high level reached / switch fault | Warnings | W2 / 15 | DB16.DBX2.7 | NOT CL101_High |
| 30 | CF204 measurement status bad | Errors | W3 / 0 | DB16.DBX5.0 | CF204.Fault |
| 31 | CP202 measurement status bad | Errors | W3 / 1 | DB16.DBX5.1 | CP202.Fault |
| 32 | CP203 measurement status bad | Errors | W3 / 2 | DB16.DBX5.2 | CP203.Fault |
| 33 | CF204 flow very high | Warnings | W3 / 3 | DB16.DBX5.3 | CF204.AlarmHH |
| 34 | CF204 flow very low | Warnings | W3 / 4 | DB16.DBX5.4 | CF204.AlarmLL |
| 35 | CP202 pressure very high | Warnings | W3 / 5 | DB16.DBX5.5 | CP202.AlarmHH |
| 36 | CP203 pressure very high | Warnings | W3 / 6 | DB16.DBX5.6 | CP203.AlarmHH |
| 37 | PROFIBUS station failure (see diagnostic buffer) | Errors | W3 / 7 | DB16.DBX5.7 | DpFailCount > 0 (OB86 → FC8) |

Summe: **24 Errors**, **13 Warnings**. Die Belegung stimmt vollständig mit FC7 überein.

**Im Stillstand dauernd anstehend:** Warnungen **11** und **12** (ohne offenen Weg fehlt die Pumpenfreigabe, U-126) und Warnung **24** (kein Durchfluss).

---

## 10. Pop-ups (Bedienfenster der Geräte)

### 10.1 Übersicht

| Pop-up | Gerät | Variante | Größe |
|---|---|---|---|
| pop_AA101, pop_AA102, pop_AA104, pop_AA106, pop_AA107 | Auf/Zu-Ventile | ValveOnOff (FB1, typValveOnOff) | 420 × 320 |
| pop_AA201, pop_AA202, pop_AA203 | Stellventile ND9000P | ValveCtrl (FB2, typValveCtrl) | 400 × 340 |
| pop_AP201, pop_AP202 | Pumpen (ACS880 / FPBA-01) | Drive (FB3, typDrive) | 420 × 400 |

- Aufruf im Overview: Click → `ShowPopupScreen`, Position **X 1000 / Y 600** für alle, Modus **Toggle** (zweiter Klick schließt). Das größte Pop-up reicht bis 1420 / 1000 und liegt damit ganz im 1920 × 1080-Bild.
- Jedes Pop-up ist eine eigene Kopie mit den fest eingetragenen Variablen seines Geräts (keine Faceplates).
- Alle Tasten: Click → `SetBit` auf das `Hmi…`-Bit in DB2; der Gerätebaustein wertet aus und löscht.
- Gemeinsamer Aufbau: Titel mit Gerätename, „Status:“ bzw. Messwerte, „Mode:“ (M/A, nur Ausgabe), Tasten AUTO und MANUAL, Störtexte rot unten.

### 10.2 Auf/Zu-Ventil (Beispiel pop_AA101)

![pop_AA101](Bilder/pop_AA101.jpg)

| Objekt | Anzeige / Funktion | Variable |
|---|---|---|
| tf_Device | Titel „AA101“ | – |
| tf_Open / tf_Closed / tf_Travelling | „OPEN“ / „CLOSED“ / „TRAVELLING“ hinter „Status:“, gleiche Position, je sichtbar bei 1 | Devices_AA101_Opened / _Closed / _Moving |
| symIO_Mode | „Mode:“ M/A (Ausgabe) | Devices_AA101_AutoMode |
| btn_Auto | AUTO | Devices_AA101_HmiAuto |
| btn_Manual | MANUAL | Devices_AA101_HmiMan |
| btn_Open | OPEN – nur sichtbar im Handbetrieb | Devices_AA101_HmiOpen |
| btn_Close | CLOSE – nur sichtbar im Handbetrieb | Devices_AA101_HmiClose |
| tf_TravelTimeFault | „TRAVEL TIME FAULT“, sichtbar bei 1 | Devices_AA101_FaultTimeout |
| tf_Interlocked | „INTERLOCKED“, sichtbar bei 1 | Devices_AA101_InterlockMissing |

Verhalten:
- In Hand: OPEN setzt `CmdOpen := 1`, CLOSE `CmdOpen := 0` (bleibt gespeichert, auch über STOP → RUN). In Auto folgt das Ventil der Kette (`SeqOpen`).
- TRAVEL TIME FAULT kommt, wenn die Endlage nicht in 15 s erreicht wird oder beide Endlagen gleichzeitig melden; sie verschwindet beim nächsten Fahrbefehl von selbst (U-92).
- „INTERLOCKED“ erscheint bei den Auf/Zu-Ventilen praktisch nie: ihre Freigabe ist fest TRUE.

### 10.3 Stellventil (Beispiel pop_AA201)

![pop_AA201](Bilder/pop_AA201.jpg)

| Objekt | Anzeige / Funktion | Modus | Variable |
|---|---|---|---|
| tf_Title | „AA201“ | – | – |
| io_SP | Setpoint [%] (aktiver Sollwert) | Ausgabe | Devices_AA201_SP |
| io_RB | Position [%] (Readback des Stellungsreglers) | Ausgabe | Devices_AA201_Readback |
| io_Dev | Deviation [%] (SP − Readback) | Ausgabe | Devices_AA201_Deviation |
| bar_RB | Balken der Position, Skala 0 … 100 | – | Devices_AA201_Readback |
| symIO_Mode | Mode M/A | Ausgabe | Devices_AA201_AutoMode |
| io_HmiSP | Manual SP [%] – nur sichtbar im Handbetrieb | **Ein/Ausgabe** | Devices_AA201_HmiSP |
| btn_Auto / btn_Manual | AUTO / MANUAL | – | Devices_AA201_HmiAuto / _HmiMan |
| tf_Fault | „VALVE FAULT“, sichtbar bei 1 | – | Devices_AA201_Fault |
| tf_Interlocked | „INTERLOCKED“, sichtbar bei 1 | – | Devices_AA201_InterlockMissing |

Verhalten:
- In Hand gilt `SP := HmiSP`, in Auto `SP := SeqSP` (aus der Kette: AA201 100 %, AA202 0 %, AA203 100 %); begrenzt auf 0 … 100 %.
- **VALVE FAULT** = Readback-Status nicht GOOD **oder** Abweichung > 5 % länger als 30 s (FB2).

### 10.4 Antrieb (Beispiel pop_AP201)

![pop_AP201](Bilder/pop_AP201.jpg)

| Objekt | Anzeige / Funktion | Modus | Variable |
|---|---|---|---|
| tf_Title | „AP201“ | – | – |
| io_SpeedAct | Speed act. [%] | Ausgabe | Devices_AP201_SpeedActPct |
| io_SpeedRef | Speed ref. [%] | Ausgabe | Devices_AP201_SpeedRefPct |
| bar_Speed | Balken Istdrehzahl, Skala 0 … 100 | – | Devices_AP201_SpeedActPct |
| symIO_Mode | Mode M/A | Ausgabe | Devices_AP201_AutoMode |
| io_HmiSpeed | Manual speed [%] – nur sichtbar im Handbetrieb | **Ein/Ausgabe** | Devices_AP201_HmiSpeed |
| tf_Running / tf_Stopped / tf_Ready | „RUNNING“ / „STOPPED“ / „READY“ hinter „Status:“, Position (140, 182), immer genau einer | – | Devices_AP201_Running / _ShowStopped / _ShowReady |
| btn_Auto / btn_Manual | AUTO / MANUAL | – | Devices_AP201_HmiAuto / _HmiMan |
| btn_Start / btn_Stop | START / STOP – nur sichtbar im Handbetrieb | – | Devices_AP201_HmiStart / _HmiStop |
| btn_Reset | RESET FAULT – immer sichtbar | – | Devices_AP201_HmiReset |
| tf_Fault | „DRIVE FAULT“, sichtbar bei 1 | – | Devices_AP201_Fault |
| tf_Interlocked | „INTERLOCKED“, sichtbar bei 1 | – | Devices_AP201_InterlockMissing |

Verhalten (FB3):
- In Hand: START setzt den gespeicherten Laufbefehl `ManRun`, STOP löscht ihn; Drehzahl = Manual speed. In Auto: Laufbefehl und Drehzahl kommen von der Kette (AP201 60 %) bzw. vom Regler (AP202).
- Eine Störung oder fehlende Freigabe löscht `ManRun` – die Pumpe läuft danach **nicht von selbst** wieder an. Beim Anlauf der CPU löscht OB100 `ManRun` ebenfalls.
- **RESET FAULT** setzt im Steuerwort Bit 7 für **1 s** (16#04FE bzw. 16#04FF) und quittiert so den Umrichter.
- „INTERLOCKED“: Freigabe aus FC6 fehlt – gilt auch im Handbetrieb.
  - AP201: Tank nicht zu leer (CL201 ohne AlarmLL/Fault) **und** Weg offen (AA102 offen und AA201 > 5 %, oder AA104 offen und AA202 > 5 %) **und** AA203 > 5 %.
  - AP202: **AP201 läuft** **und** Tank nicht zu leer **und** (AA101 oder AA102 offen) **und** AA201 > 5 % **und** AA203 > 5 %.

---

## 11. Benutzerverwaltung und Sicherheit

| Punkt | Stand |
|---|---|
| Benutzer | Administrator (Nr. 1, Gruppe Administrator group, automatische Abmeldung nach 5 min) |
| Gruppen | Administrator group (User administration, Monitor, Operate) · Users (Operate) |
| Rechte | User administration (1), Monitor (2), Operate (3) |
| Berechtigungen an Bedienobjekten | **keine** – *Authorization* leer, *Allow operator control* = Enabled |
| Ergebnis | jeder kann ohne Anmeldung alles bedienen |
| Vollbild / Task-Umschaltung | ein / nicht gesperrt (Windows erreichbar) |

Bewusst so für Test- und Inbetriebnahmebetrieb (U-110). Für einen Endstand: Bedienobjekte mit *Operate* belegen, Parameter (Regler, Kette) mit einem höheren Recht, Task-Umschaltung sperren.

---

## 12. Typische Abläufe aus Sicht der HMI

| Aktion | Was in der HMI passiert | Was in der SPS passiert |
|---|---|---|
| **Runtime startet** | Startbild Overview, Verbindung zur CPU über MPI | – |
| **Automatik starten** | Bild Sequence: Einstellungen prüfen, START | FB5 Schritt 0 → 10 → 20 …; M/A-Felder werden „A“, Symbole werden grün, Schritttext wechselt |
| **Automatik stoppen** | STOP | Schritt 70 → 75 → 80 → 90 → 0 |
| **Fehler in der Kette** | ERROR rot, Fehlercode und Text, Meldung 13 im Bild Alarms | Kette fährt geordnet bis 0 |
| **Fehler quittieren** | Ursache beheben, ACKNOWLEDGE (Bild Sequence), Meldungen im Bild Alarms quittieren | Fault/FaultCode gelöscht (nur in Schritt 0) |
| **Gerät von Hand bedienen** | Overview → Symbol anklicken → Pop-up → MANUAL → OPEN/CLOSE bzw. Sollwert/Drehzahl | Gerät in Hand; eine laufende Kette (Schritt 20 … 60) bricht mit Fehler 100 + Schritt ab |
| **Gerät zurück an die Kette** | AUTO im Pop-up | AutoMode = 1 |
| **Regler ohne Kette** | Bild Control: Werte eingeben, AUTO | AP202 → Auto, läuft solange AP201 läuft, Drehzahl vom Regler |
| **Verbindung bricht ab** | Felder zeigen „####“ bzw. keine Werte | SPS arbeitet unverändert weiter |
| **CPU in STOP** | Werte bleiben stehen, Tasten setzen Bits, die erst nach dem Anlauf wirken | – |
| **Runtime-Neustart** | Meldungsliste leer (kein Archiv) | – |

---

## 13. Abweichungen und offene Punkte

### 13.1 Unterschiede Doku ↔ Screenshot 09.10.2026

| Punkt | Doku (Druck 26.09.2026) | Screenshot 09.10.2026 |
|---|---|---|
| Handventile im Overview | 7 (inkl. AA016), Beschriftung „AAxxx (manual)“ | **6** (ohne AA016), Beschriftung „AAxxx (manual to open)“ |
| AA107-Koordinaten | ca. aus Screenshot geschätzt | im Druck 09.10. keine Symboldetails (T-27) |
| Trend im Bild Control | Symbolleiste aus | zusätzlich Wertetabelle unter dem Trend sichtbar |

### 13.2 Offene Punkte an der HMI

| Nr | Punkt | Stand |
|---|---|---|
| U-117 / T-28 | Antriebsleistung CE201 / CE202 (kW) wird nicht angezeigt; Aufgabe A3 verlangt alle Eingänge im Bild | zurückgestellt |
| U-110 | keine Berechtigungen, Task-Umschaltung offen | bewusst (Testbetrieb) |
| U-50 | CP 5711: MPI projektiert, Zuweisung CP5711(PROFIBUS) | am HMI-PC prüfen |
| U-51 | Lizenz für 150 PowerTags | prüfen |
| U-54 | „Date of last download“ leer | prüfen |
| T-37 | Grünfärbung der Symbole zur Laufzeit | online testen |
| T-31 | Overview erweitern: weitere Handventile (AA008, AA009, AA011, AA012, AA017, AA018, AA019, AA024, AA025), CP001 / CP003 nur als Symbol (Vor-Ort-Manometer, kein SPS-Signal) | offen |
| U-126 | Warnungen 11/12 stehen im Stillstand dauernd an | Vorschlag: nur bei Laufwunsch melden |
| – | Einheiten im Overview „1/min“, „1/s“ statt „l/min“, „l/s“ | Schönheitsfehler |
| – | AA023 steht im Hinweistext, ist im Overview aber nicht gezeichnet | Hinweis |
| – | Text „LFA01 Pumping Module“ in der Kopfzeile sehr kontrastarm | Schönheitsfehler |
| B-1 | Nach STOP (oder Abbruch 1xx/2xx) in einem Schritt, der länger als 20 s lief, zeigt die HMI Fehlercode **70** statt der eigentlichen Ursache (FB5 rechnet `StepTime` vor dem Schrittwechsel) | Programmbefund, online nicht bestätigt |

### 13.3 Erledigte HMI-Änderungen (Verlauf)

| Datum | Nr | Änderung |
|---|---|---|
| 25.09.2026 | U-106 | pop_AA107: alle Tasten schrieben auf AA102 → auf AA107 umgestellt, 4 neue Variablen |
| 26.09.2026 | U-105 | Tasten im Bild Sequence: Ereignis Activate → **Click** |
| 26.09.2026 | U-107 | Manual SP / Manual speed eingebbar, Istwerte nur Ausgabe |
| 26.09.2026 | U-108 | Mode-Feld pop_AA201 nur Ausgabe |
| 26.09.2026 | U-109 | exklusive Statustexte (ShowReady, ShowStopped, DispRunning, DispStopped) |
| 26.09.2026 | U-111 | „Only master on the bus“ aus |
| 26.09.2026 | U-74 | CL101: 1 = grün, Meldung 29 bei `NOT CL101_High` |
| 26.09.2026 | U-112 | Farbbereich Stellventile 0 / 1 … 110 |
| 26.09.2026 | U-118 | Handventile im Overview, Hinweistext im Bild Sequence |
| 26.09.2026 | U-119 | Regler-AUTO setzt AP202 auf Auto (FB5) |
| 26.09.2026 | U-122 | AA107 als Ablass in eigenem Abgang |
| 26.09.2026 | U-123 | Textliste SequenceFaults 120 … 160, 250, 260 |
| 26.09.2026 | T-20 | Meldung 37, Meldungen 6 … 8, „VALVE FAULT“, Vollbild |
| 08.10.2026 | T-30 | Hinweistext Handventile aufsteigend sortiert |
| 08.10.2026 | T-37 | Farbanimation auf Vordergrundfarbe |
| 08.10.2026 | T-38 | Pop-ups: Tasten waren durch ein darüberliegendes Objekt verdeckt → Ebenen korrigiert |

---

## 14. Alle 156 Variablen

### DB1 Measurements (11)

| Variable | Typ | Adresse |
|---|---|---|
| Measurements_CF203_Value | Real | DB1.DBD2 |
| Measurements_CL201_Value | Real | DB1.DBD34 |
| Measurements_CP201_Value | Real | DB1.DBD66 |
| Measurements_CT201_Value | Real | DB1.DBD98 |
| Measurements_CT202_Value | Real | DB1.DBD130 |
| Measurements_CT203_Value | Real | DB1.DBD162 |
| Measurements_CT204_Value | Real | DB1.DBD194 |
| Measurements_CL101_High | Bool | DB1.DBX224.0 |
| Measurements_CF204_Value | Real | DB1.DBD226 |
| Measurements_CP202_Value | Real | DB1.DBD250 |
| Measurements_CP203_Value | Real | DB1.DBD274 |

### DB13 FlowControl_CF204 (11)

| Variable | Typ | Adresse | Variable | Typ | Adresse |
|---|---|---|---|---|---|
| FlowControl_CF204_Release | Bool | DB13.DBX4.0 | FlowControl_CF204_PV_Range | Real | DB13.DBD22 |
| FlowControl_CF204_Out | Real | DB13.DBD10 | FlowControl_CF204_Gain | Real | DB13.DBD26 |
| FlowControl_CF204_InTolerance | Bool | DB13.DBX14.0 | FlowControl_CF204_Ti | Time | DB13.DBD30 |
| FlowControl_CF204_Auto | Bool | DB13.DBX16.0 | FlowControl_CF204_Tolerance | Real | DB13.DBD34 |
| FlowControl_CF204_SP | Real | DB13.DBD18 | FlowControl_CF204_PV_Pct | Real | DB13.DBD38 |
| | | | FlowControl_CF204_Error | Real | DB13.DBD42 |

### DB15 FlowAverage_CF204 (1)

FlowAverage_CF204_Average – Real – DB15.DBD6

### DB14 Sequence_DB (13)

| Variable | Typ | Adresse | Variable | Typ | Adresse |
|---|---|---|---|---|---|
| Sequence_DB_HmiStart | Bool | DB14.DBX0.0 | Sequence_DB_Active | Bool | DB14.DBX14.0 |
| Sequence_DB_HmiStop | Bool | DB14.DBX0.1 | Sequence_DB_Fault | Bool | DB14.DBX14.2 |
| Sequence_DB_HmiReset | Bool | DB14.DBX0.2 | Sequence_DB_FaultCode | Int | DB14.DBW16 |
| Sequence_DB_LoopMode | Bool | DB14.DBX0.3 | Sequence_DB_FlowSP | Real | DB14.DBD18 |
| Sequence_DB_Step | Int | DB14.DBW2 | Sequence_DB_HoldTime | Time | DB14.DBD22 |
| Sequence_DB_StepTime | Time | DB14.DBD10 | Sequence_DB_DispRunning | Bool | DB14.DBX56.1 |
| | | | Sequence_DB_DispStopped | Bool | DB14.DBX56.2 |

### DB16 HmiAlarms (3)

HmiAlarms_Word1 – Word – DB16.DBW0 · HmiAlarms_Word2 – DB16.DBW2 · HmiAlarms_Word3 – DB16.DBW4 (alle *Cyclic continuous*)

### DB2 Devices – Auf/Zu-Ventile (5 × 11 = 55)

Basis b: AA101 = 0, AA102 = 2, AA104 = 4, AA106 = 6, AA107 = 8. Alle Bool.

| Element | Adresse | verwendet in |
|---|---|---|
| AutoMode | DB2.DBX b.3 | Overview, Sequence, Pop-up |
| HmiAuto | DB2.DBX b.4 | Pop-up |
| HmiMan | DB2.DBX b.5 | Pop-up |
| HmiOpen | DB2.DBX b.6 | Pop-up |
| HmiClose | DB2.DBX b.7 | Pop-up |
| Opened | DB2.DBX (b+1).2 | Overview, Pop-up |
| Closed | DB2.DBX (b+1).3 | Pop-up |
| Moving | DB2.DBX (b+1).4 | Pop-up |
| FaultTimeout | DB2.DBX (b+1).5 | Overview, Pop-up |
| ManualMode | DB2.DBX (b+1).6 | Pop-up |
| InterlockMissing | DB2.DBX (b+1).7 | Pop-up |

Beispiel AA107 (b = 8): HmiOpen = DB2.DBX8.6, Opened = DB2.DBX9.2.

### DB2 Devices – Stellventile (3 × 10 = 30)

Basis b: AA201 = 10, AA202 = 40, AA203 = 70.

| Element | Typ | Adresse | verwendet in |
|---|---|---|---|
| SP | Real | DB2.DBD b | Pop-up |
| Readback | Real | DB2.DBD b+6 | Overview, Pop-up |
| AutoMode | Bool | DB2.DBX (b+13).0 | Overview, Sequence, Pop-up |
| HmiAuto | Bool | DB2.DBX (b+13).1 | Pop-up |
| HmiMan | Bool | DB2.DBX (b+13).2 | Pop-up |
| HmiSP | Real | DB2.DBD b+14 | Pop-up |
| Deviation | Real | DB2.DBD b+24 | Pop-up |
| Fault | Bool | DB2.DBX (b+28).0 | Overview, Pop-up |
| ManualMode | Bool | DB2.DBX (b+28).1 | Pop-up |
| InterlockMissing | Bool | DB2.DBX (b+28).2 | Pop-up |

Beispiel AA201: SP = DBD10, Readback = DBD16, HmiSP = DBD24, Deviation = DBD34, AutoMode = DBX23.0, Fault = DBX38.0.

### DB2 Devices – Antriebe (2 × 16 = 32)

Basis b: AP201 = 100, AP202 = 130.

| Element | Typ | Adresse | verwendet in |
|---|---|---|---|
| SpeedRefPct | Real | DB2.DBD b+8 | Pop-up |
| SpeedActPct | Real | DB2.DBD b+12 | Overview, Pop-up (AP202 auch Control) |
| AutoMode | Bool | DB2.DBX (b+16).0 | Overview, Sequence, Pop-up |
| HmiAuto | Bool | DB2.DBX (b+16).1 | Pop-up |
| HmiMan | Bool | DB2.DBX (b+16).2 | Pop-up |
| HmiStart | Bool | DB2.DBX (b+16).3 | Pop-up |
| HmiStop | Bool | DB2.DBX (b+16).4 | Pop-up |
| HmiSpeed | Real | DB2.DBD b+18 | Pop-up |
| Running | Bool | DB2.DBX (b+28).1 | Overview, Pop-up |
| Ready | Bool | DB2.DBX (b+28).2 | Pop-up |
| Fault | Bool | DB2.DBX (b+28).3 | Overview, Pop-up |
| ManualMode | Bool | DB2.DBX (b+28).4 | Pop-up |
| InterlockMissing | Bool | DB2.DBX (b+28).5 | Pop-up |
| HmiReset | Bool | DB2.DBX (b+28).6 | Pop-up |
| ShowReady | Bool | DB2.DBX (b+28).7 | Pop-up |
| ShowStopped | Bool | DB2.DBX (b+29).0 | Pop-up |

Beispiel AP202: SpeedActPct = DBD142, HmiStart = DBX146.3, Running = DBX158.1, ShowStopped = DBX159.0.

**Summe:** DB2 117 + DB14 13 + DB1 11 + DB13 11 + DB16 3 + DB15 1 = **156**.
