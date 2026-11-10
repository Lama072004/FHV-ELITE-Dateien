# Pumping Module LFA01 – Dokumentation Steuerung und HMI

| | |
|---|---|
| Projekt | Project_Pumping-Station (TIA Portal V16) |
| Steuerung | PLC_1 – SIMATIC S7-300, CPU 314C-2 DP (6ES7 314-6CG03-0AB0, FW V2.6) |
| HMI | HMI_PC – SIMATIC PC Station, WinCC RT Advanced V16.0.0.0, Verbindung über MPI |
| Stand der Unterlagen | TIA-Druck `Program-Modules(Print)_2026_10_09` (09.10.2026), Inbetriebnahme 08./09.10.2026 |
| Erstellt | 15.10.2026 aus der Projektdokumentation (`Claude_Doku`, `Unklar`, `Doku-Todo`, Projektprüfung) |
| Beilagen | Ordner `Grafiken` (SVG 01 … 10) und `Bilder` (HMI-Entwurfsansichten, Topologie) |

> **Schwerpunkt HMI.** Kapitel 13 beschreibt die Bedienoberfläche vollständig: wie sie aufgebaut ist und **warum** sie so gemacht wurde. Die übrigen Kapitel enthalten alles Wichtige zu Hardware, Programm, Bedienung und Stand.
>
> **Kennzeichnung.** *(System)* = Verhalten des S7-300-Betriebssystems, nicht des Programms. *(online prüfen)* = noch an der Anlage zu bestätigen. U-xxx / T-xx = Nummern aus den Projektlisten *Unklar* und *Doku-Todo*. B-1 / B-2 = Befunde aus der Code-Analyse dieser Dokumentation.

## Auf einen Blick

- **Anlage:** Behälter BB001, zwei Pumpen AP201/AP202 in Reihe, 5 Auf/Zu-Ventile (AS-i), 3 Stellventile und 3 PA-Messungen (PROFIBUS PA über DP/PA-Koppler), 7 verdrahtete 4 … 20-mA-Messungen, Hochstandschalter CL101.
- **Programm:** OB1 (Verriegelungen, Schrittkette, Gerätebausteine), OB35 alle 100 ms (Messwerte, Regler, Ringpuffer, Meldungen), OB100 (Anlauf), OB86 (PROFIBUS-Ausfall). Alle Bausteine sprechen nur über Datenbausteine miteinander.
- **Automatik:** Schrittkette FB5 – Geräte auf Auto, Weg öffnen, AP201 (60 %) und AP202 starten, Durchfluss CF204 per PI-Regler auf 50 % ±2 % bringen, 15 s halten, geordnet abschalten. Ein Lauf dauert im Modell rund 90 s.
- **HMI:** 4 Bilder (Overview, Control, Sequence, Alarms) + 10 Pop-ups, 156 Variablen, 37 Bitmeldungen. Jede Taste setzt nur ein Bit; die SPS entscheidet.
- **Stand:** Programm und HMI vollständig; offen sind Tests an der Anlage (Kette, Regler, AP202 nach STO-Fehler), Koppler-Tempo, CF204-Messbereich und zwei FB5-Befunde.

## Inhalt

1. Systemüberblick
2. Hardware-Konfiguration
3. Adressen und Signalliste
4. Software-Architektur
5. Anlauf STOP → RUN
6. Hauptzyklus OB1
7. Messwertverarbeitung (OB35)
8. Verriegelungen (FC6)
9. Gerätebausteine (FB1, FB2, FB3)
10. Schrittkette (FB5)
11. Durchflussregelung (FB4, FB6)
12. Meldungen und Diagnose
13. **HMI – wie sie gemacht wurde und warum**
14. Zeitverhalten
15. Bedienung Schritt für Schritt
16. Fehlersuche
17. Stand und offene Punkte
18. Anhang (UDTs, DB2, Instanz-DBs, Änderungen, Glossar)

---
## 1. Systemüberblick

Die Anlage **LFA01** ist ein *Pumping module*: Ein Behälter **BB001** wird über zwei Pumpen **AP201** und **AP202** im Kreis gefördert. Ein Durchflussregler hält den Durchfluss **CF204** auf einem Sollwert. Kennzeichen: **AA** = Armatur, **AP** = Pumpe, **CF** = Durchfluss, **CL** = Füllstand, **CP** = Druck, **CT** = Temperatur.

**Funktionen der Steuerung**

- Messwerte erfassen, skalieren, überwachen (10 Analog-Messstellen plus Hochstandschalter CL101, 4 Grenzwerte je Stelle mit Hysterese)
- 10 Geräte ansteuern: 5 Auf/Zu-Ventile (AS-i), 3 Stellventile (PROFIBUS), 2 Pumpenantriebe (PROFIBUS)
- Verriegelungen: Trockenlaufschutz, Weg-Prüfung über Ventilstellungen
- Schrittkette **Umwälzbetrieb**: Geräte → Auto, Förderweg öffnen, AP201 starten, AP202 starten, Durchfluss im Toleranzband, Haltezeit, geordnet abschalten
- PI-Durchflussregelung CF204 → Drehzahl AP202
- 37 Störungs- und Grenzwertmeldungen für das HMI
- Handbetrieb jedes Geräts über Pop-ups am HMI

**Förderweg der Sequenz** (Rohrleitungsschema im Bild Overview): Tank → AA004 → AA007 → AP201 → AA010 → AA102 → AA013 → AP202 → AA014 → AA016 → AA201 → AA203 → AA003 → Tank. AA107 (Ablass) bleibt geschlossen. Die Ventile mit Nummern ohne SPS-Anbindung (AA001, AA003, AA004 … AA025) sind **Handventile vor Ort**, die der Bediener vor dem Start einstellt (Kapitel 15).

---

## 2. Hardware-Konfiguration

![Grafik 01 – Hardware und Netzwerk](Grafiken/01_Hardware_Topologie.svg)

### 2.1 Rack und Baugruppen

| Slot | Baugruppe | Artikelnummer | Adressen | Verwendung |
|---|---|---|---|---|
| 1 | PS 307 2A | 6ES7 307-1BA00-0AA0 | – | Stromversorgung |
| 2 | **CPU 314C-2 DP**, FW V2.6 | 6ES7 314-6CG03-0AB0 | – | 96 KB Arbeitsspeicher, 0,1 ms / 1000 Anweisungen |
| 2 X1 | MPI-Schnittstelle | – | MPI-Adr. 2 | HMI-Verbindung |
| 2 X2 | DP-Schnittstelle | – | PROFIBUS-Adr. 11, Diagnoseadr. 1023 | DP-Master |
| 2.2 | DI 24 / DO 16 (integriert) | – | E 124…126, A 124…125 | CL101 an I124.0 |
| 2.3 | AI 5 / AO 2 (integriert) | – | E 800…809, A 800…803 | nicht verwendet |
| 2.4 | Count (integriert) | – | 816…831 | nicht verwendet |
| 2.5 | Positioning (integriert) | – | 832…847 | nicht verwendet |
| 3 | leer | | | |
| 4 | **AI 8x12BIT** | 6ES7 331-7KF02-0AB0 | E 256…271 | 7 aktive Analogmessungen |
| 5 … 11 | leer | | | |

CPU-Betriebsverhalten (Projektierung): Anlauf nach POWER ON = **Warmstart**; Anlauf bei Soll ≠ Ist-Ausbau = **erlaubt**; Überwachung Fertigmeldung Baugruppen 65 s, Parameterübertragung 10 s; Zykluszeitüberwachung 150 ms. Remanent: **MB 0 … 15** und **Z 0 … 7**. Alle Datenbausteine sind remanent.

**Integrierte Digitalbaugruppe** (DI 24 / DO 16): Eingangsverzögerung 3 ms je Kanalgruppe, keine Prozessalarme aktiv, Prozessabbild OB1-PI. Alle anderen Baugruppen haben Prozessabbild *None*, deshalb werden die Analog- und PROFIBUS-Werte im Programm direkt mit dem Zusatz **:P** gelesen bzw. geschrieben.

### 2.2 Analogbaugruppe AI 8x12BIT (Slot 4)

Alle Kanäle liefern 4 … 20 mA; der Wertebereich 0 … 27648 entspricht 4 … 20 mA.

| Kanal | Adresse | Messstelle | Messgröße | Bereich | Hinweis |
|---|---|---|---|---|---|
| 0 | IW256 | CF203 | Durchfluss nach den Pumpen | 0 … 5 l/s | |
| 1 | IW258 | CL201 | Füllstand Behälter BB001 | 0 … 100 % | Trockenlaufschutz |
| 2 | IW260 | CP201 | Druck nach den Pumpen | 0 … 6 bar | |
| 3 | IW262 | CT201 | Temperatur Behälter BB001 | 0 … 60 °C | |
| 4 | IW264 | CT202 | Temperatur | 0 … 60 °C | |
| 5 | IW266 | – | Reserve | – | |
| 6 | IW268 | CT204 | Temperatur | 0 … 60 °C | |
| 7 | IW270 | CT203 | Temperatur | 0 … 30 °C | **vorübergehend aus** (Fühler nicht angeschlossen) |

### 2.3 Netze

| Netz | Typ | Teilnehmer | Geschwindigkeit |
|---|---|---|---|
| **PROFIBUS_1** | PROFIBUS DP | PLC_1 (DP-Master, Adr. 11) + 9 DP-Slaves | 1,5 Mbit/s |
| **MPI_1** | MPI | PLC_1 (Adr. 2) ↔ HMI_PC (CP 5711, Adr. 0) | 187,5 kbit/s |

PROFIBUS-Busparameter (Profil *User-defined*): Tslot 100 t_Bit, Max. Tsdr 60 t_Bit, Min. Tsdr 11 t_Bit, Ttr 13,5 ms (typ. 3,2 ms), Gap-Faktor 10, Retry-Limit 1, **Watchdog 5000 ms**. Kein äquidistanter Betrieb, SYNC/FREEZE nicht aktiv. Folge des Watchdogs: Bei Master- oder Busausfall halten die Slaves ihre Ausgänge bis zu 5 s, bevor sie in den Ersatzwert-Zustand gehen. Die Busparameter-Werte weichen vom Standardprofil „DP“ ab (Tslot 300, Max. Tsdr 150) und sind als offener Punkt U-115 geführt (Kapitel 17).

### 2.4 DP-Slaves am PROFIBUS_1

| Name | Adr. | Gerät | GSD | Eingänge | Ausgänge | Zugeordnet zu |
|---|---|---|---|---|---|---|
| LFA01-ASi | 12 | FLX ASI MA PB SF (AS-i-Gateway, Phoenix Contact) | 597_1745 | E 0…3 | A 0…3 | Auf/Zu-Ventile (FB1) |
| AA201 | 13 | YP0 ND9000P2 (Metso, Stellungsregler) | yp0206ca | E 272…278 | A 256…260 | Stellventil (FB2) |
| AA202 | 14 | YP0 ND9000P2 | yp0206ca | E 279…285 | A 261…265 | Stellventil (FB2) |
| AA203 | 15 | YP0 ND9000P2 | yp0206ca | E 286…292 | A 266…270 | Stellventil (FB2) |
| CP202 | 16 | Cerabar M 5x (Endress+Hauser, PA) | eh3x1553 | E 293…302 | A 271…280 | Druck (FC3) |
| CP203 | 17 | Cerabar M 5x | eh3x1553 | E 303…312 | A 281…290 | Druck (FC3) |
| CF204 | 18 | FEX300/FEX500 (ABB, PA-Durchfluss) | abb_3430 | E 313…344 | A 291…297 | Durchfluss (FC3, FB4, FB6) |
| AP201 | 19 | ABB FPBA-01 DP-V0 am ACS880 | abb0959 | E 345…356 | A 298…309 | Pumpe (FB3) |
| AP202 | 20 | ABB FPBA-01 DP-V0 am ACS880 | abb0959 | E 357…368 | A 310…321 | Pumpe (FB3) |

**Gerätespezifische Parametrierung**

- **ND9000P2 (AA201 … AA203):** Modul *SP + READBACK + POS_D*: Ausgänge 5 Byte (Sollwert REAL + Statusbyte), Eingänge 7 Byte (Readback REAL + Status, diskrete Position + Status). Das Sollwert-Statusbyte muss **16#80** sein, sonst ignoriert der Stellungsregler den Sollwert.
- **Cerabar / FEX (PA):** Messwert als REAL (IEEE-754) in Einheit des Geräts plus ein Statusbyte (PA-Profil: Qualität in den zwei höchsten Bits).
- **FPBA-01 (AP201/AP202):** Telegramm **PPO-04**, 0 PKW + 6 PZD. PZD1 = Steuer-/Statuswort, PZD2 = Drehzahl-Sollwert/-Istwert (100 % = 20000). Failsafe-Timeout 30, **PZD1-Failsafe-Wert 1150 = 16#047E = Stopp**: Bei Kommunikationsausfall übernimmt der Antrieb das Stopp-Steuerwort.
- **LFA01-ASi:** AS-i-Master mit 4 Byte Digital-Eingang und 4 Byte Digital-Ausgang. Die fünf Auf/Zu-Ventile hängen über AS-i-Slaves an diesem Gateway, nicht einzeln am PROFIBUS.

### 2.5 HMI-Rechner

SIMATIC PC Station **HMI_PC** mit CP 5711 (MPI-Adresse 0), Runtime **HMI_RT_1** – WinCC RT Advanced V16.0.0.0. Verbindung `HMI_Connection_1` über MPI zur CPU (Adresse 2). Die Verbindung läuft über einen PC-Adapter (USB, S7ONLINE → *PC Adapter.MPI.1*) und kann **nicht gleichzeitig mit TIA Portal online** genutzt werden.

---

## 3. Adressen und Signalliste

Alle E/A-Variablen stehen in der **Default tag table** (58 Variablen, alle HMI-sichtbar und -schreibbar). Seit 09.10.2026 gibt es den früheren Merker M0.2 nicht mehr.

### 3.1 AS-i – Auf/Zu-Ventile

| Ventil | Bezeichnung | Endlage auf (E) | Endlage zu (E) | Befehl auf (A) |
|---|---|---|---|---|
| AA101 | Linienwahl | I0.0 | I0.1 | Q1.4 |
| AA102 | Ventil im Förderweg | I0.2 | I0.3 | Q1.5 |
| AA104 | Ventil | I1.4 | I1.5 | Q1.6 |
| AA106 | Ventil | I1.6 | I1.7 | Q1.7 |
| AA107 | Wasser zum Ablauf | I1.0 | I1.1 | Q1.0 |

### 3.2 PROFIBUS – Stellventile

| Ventil | Sollwert (REAL) | Sollwert-Status | Readback (REAL) | Readback-Status | Position diskret | Pos.-Status |
|---|---|---|---|---|---|---|
| AA201 | QD256 | QB260 | ID272 | IB276 | IB277 | IB278 |
| AA202 | QD261 | QB265 | ID279 | IB283 | IB284 | IB285 |
| AA203 | QD266 | QB270 | ID286 | IB290 | IB291 | IB292 |

### 3.3 PROFIBUS – PA-Messungen

| Messstelle | Wert (REAL) | Statusbyte |
|---|---|---|
| CP202 | ID293 | IB297 |
| CP203 | ID303 | IB307 |
| CF204 | ID313 | IB317 |

### 3.4 PROFIBUS – Antriebe

| Antrieb | Steuerwort (PZD1 aus) | Drehzahl-Sollwert (PZD2 aus) | Statuswort (PZD1 ein) | Drehzahl-Istwert (PZD2 ein) |
|---|---|---|---|---|
| AP201 | QW298 | QW300 | IW345 | IW347 |
| AP202 | QW310 | QW312 | IW357 | IW359 |

### 3.5 Hilfsmerker

| Merker | Name | Wert | Verwendung |
|---|---|---|---|
| M0.0 | AlwaysTRUE | in jedem OB1-Zyklus 1 | Konstante „TRUE“ an Bausteinparametern, z. B. Interlock der Ventile |
| M0.1 | AlwaysFALSE | in jedem OB1-Zyklus 0 | Konstante „FALSE“ |

Beide Merker liegen im remanenten Bereich MB 0 … 15.

---

## 4. Software-Architektur

![Grafik 02 – Programmstruktur](Grafiken/02_Programmstruktur.svg)

### 4.1 Bausteinübersicht

| Typ | Anzahl | Bausteine |
|---|---|---|
| OB | 9 | OB1, OB35, OB82, OB85, OB86, OB87, OB100, OB121, OB122 |
| FC | 8 | FC1 Scale, FC2 ProcessAI, FC3 ProcessAI_PA, FC4 InitMeasurements, FC5 ReadMeasurements, FC6 Interlocks, FC7 BuildAlarms, FC8 DpStationDiag |
| FB | 6 | FB1 ValveOnOff, FB2 ValveCtrl, FB3 Drive, FB4 FlowControl, FB5 Sequence, FB6 FlowAverage |
| System-FB | 1 | FB41 CONT_C (PID, Multiinstanz in FB4) |
| DB global | 3 | DB1 Measurements, DB2 Devices, DB16 HmiAlarms |
| DB Instanz | 13 | DB3 … DB7 (FB1), DB8 … DB10 (FB2), DB11, DB12 (FB3), DB13 (FB4), DB14 (FB5), DB15 (FB6) |
| UDT | 5 | typAI, typAI_PA, typValveOnOff, typValveCtrl, typDrive |

Programmiersprachen: OBs und FC6 in KOP, alle anderen FCs/FBs in SCL (aus einer externen SCL-Quelle erzeugt). Alle DBs sind remanent.

### 4.2 Ausführung

| OB | Priorität | Auslöser | Inhalt |
|---|---|---|---|
| OB100 | – | einmal bei STOP → RUN | FC4, DpFailCount, Step, ManRun |
| OB1 | 1 | zyklisch | FC6, FB5, FB1 ×5, FB2 ×3, FB3 ×2 |
| OB35 | 12 | alle 100 ms | FC5, FB4, FB6, FC7 |
| OB86 | 26 | Stationsausfall / -wiederkehr | FC8 |
| OB82, OB85, OB87, OB121, OB122 | 26 | Fehlerereignisse | leer – verhindern nur den CPU-STOP |

**Alle Aufrufe in OB1 und OB35 hängen unbedingt an der Stromschiene.** Bis 08.10.2026 hingen sie an der Freigabe M0.2 „CommissioningRelease“; diese Wiederanlaufsperre ist seit 09.10.2026 entfernt.

OB35 unterbricht OB1 an beliebiger Stelle (höhere Priorität). Das ist unkritisch, weil die Bausteine **nur über Datenbausteine** miteinander sprechen.

### 4.3 Datenaustausch

![Grafik 03 – Datenfluss](Grafiken/03_Datenfluss.svg)

| Daten | Schreibt | Liest |
|---|---|---|
| DB1: Messwerte, Fault, Alarmbits | FC5 → FC2 / FC3 (OB35) | FC6, FB4, FB6, FC7, HMI |
| DB1: Bereiche, Grenzwerte | FC4 (OB100) | FC2, FC3, HMI |
| DB2: `SeqOpen`, `SeqSP`, `SeqStart`, `SeqSpeed` (AP201) | FB5 (OB1) | FB1, FB2, FB3 |
| DB2: `AP202.SeqSpeed` | FB4 (OB35) | FB3 (AP202) |
| DB2: `Interlock` AP201 / AP202 | FC6 (OB1) | FB3 |
| DB2: Rückmeldungen (Opened, Running, Fault, AutoMode …) | FB1, FB2, FB3 | FC6, FB5, FB4, FC7, HMI |
| DB2: `Hmi…`-Taster | HMI (und FB5 in Schritt 10) | FB1, FB2, FB3 |
| DB13 `Auto`, `SP` | FB5 (Kette aktiv) oder HMI (Bild Control) | FB4 |
| DB13 `InTolerance` | FB4 | FB5 |
| DB14 `HmiStart/Stop/Reset`, Einstellungen | HMI | FB5 |
| DB14 `Step`, `Fault`, `FaultCode` | FB5 (`Step` auch OB100) | FB5, HMI |
| DB16 Alarmwörter | FC7 | HMI |
| DB16 `DpFailCount` | OB100, FC8 | FC7 |

### 4.4 Datenbausteine und Datentypen

| DB | Name | Inhalt | Größe |
|---|---|---|---|
| DB1 | Measurements | 7 × typAI (CF203, CL201, CP201, CT201 … CT204), 3 × typAI_PA (CF204, CP202, CP203), `CL101_High` | 298 Byte |
| DB2 | Devices | 5 × typValveOnOff (AA101, AA102, AA104, AA106, AA107), 3 × typValveCtrl (AA201 … AA203), 2 × typDrive (AP201, AP202) | 160 Byte |
| DB16 | HmiAlarms | Word1, Word2, Word3, `DpFailCount` | 8 Byte |

Die Elemente der UDTs stehen in Kapitel 18.1.

---

## 5. Anlauf STOP → RUN

![Grafik 09 – Anlauf STOP → RUN](Grafiken/09_Anlauf_STOP_RUN.svg)

### 5.1 Zustand im STOP *(System)*

Kein OB läuft, die zentralen Ausgänge sind 0. Der DP-Master sendet keine Ausgangsdaten mehr; die Slaves gehen in ihren Ersatzwert-Zustand: AP201/AP202 übernehmen das Failsafe-Steuerwort **16#047E (Stopp)**, die AS-i-Ausgänge fallen ab. Die Datenbausteine behalten ihren Inhalt, das HMI bleibt verbunden und kann weiter lesen und schreiben.

### 5.2 Ablauf beim Umschalten auf RUN

| # | Vorgang | Wer |
|---|---|---|
| 1 | nicht remanente Merker, Zeiten, Zähler und die Prozessabbilder löschen | System |
| 2 | Remanentes bleibt: MB 0 … 15, Z 0 … 7 und **alle DBs** | System |
| 3 | Ist-/Soll-Ausbau prüfen, Baugruppen parametrieren – fehlende Slaves verhindern den Anlauf nicht | System |
| 4 | **OB100** läuft genau einmal | Programm |
| 5 | Ausgänge freigeben, DP-Master geht in den Datenaustausch („Operate“) | System |
| 6 | RUN: Eingangsabbild lesen → **OB1** → Ausgangsabbild schreiben → wieder von vorn | System + Programm |
| 7 | Der 100-ms-Takt von **OB35** läuft ab RUN; der erste OB35 kommt höchstens 100 ms nach RUN | System |
| 8 | Slaves, die noch nicht im Datenaustausch sind bzw. sich melden, lösen **OB86** aus → FC8 zählt `DpFailCount` | System + Programm |

### 5.3 OB100 – fünf Netzwerke, alle ohne Bedingung

| NW | Aktion | Zweck |
|---|---|---|
| 1 | **FC4 InitMeasurements** | schreibt Messbereiche und Grenzwerte nach DB1 |
| 2 | `DpFailCount := 0` | der Zähler ausgefallener PROFIBUS-Teilnehmer beginnt bei 0; fehlende Slaves meldet das System über OB86 danach neu |
| 3 | `Sequence_DB.Step := 0` | die Schrittkette steht nach jedem Anlauf auf *idle*; eine beim STOP unterbrochene Sequenz läuft **nicht** weiter |
| 4 | `R "Drive_AP201".ManRun` | gespeicherter Handstart der Pumpe löschen |
| 5 | `R "Drive_AP202".ManRun` | dito |

Die Kontakte Schließer ‖ Öffner auf M0.0 in NW4/5 dienen nur dazu, dass die Spule immer angesteuert wird. (Der Titel von NW3 erwähnt noch „CommissioningRelease“ – offener Punkt T-41.)

### 5.4 Warum FC4 initialisiert – und warum im OB100

Die Startwerte aller Bereiche und Grenzwerte in DB1 sind 0. Ohne FC4 wäre jeder Messwert 0 (Bereich 0 … 0), AlarmHH und AlarmLL wären gleichzeitig aktiv (Wert ≥ 0 und ≤ 0), `CL201.AlarmLL` würde die Pumpenfreigabe sperren und das HMI würde eine Alarmflut zeigen. FC4 schreibt die Konstanten **einmal je Anlauf** (nicht in jedem Zyklus), läuft vor dem ersten OB1/OB35 und schafft einen definierten Zustand: Was online oder am HMI verstellt wurde, gilt nach dem nächsten Anlauf wieder aus FC4.

**FC4-Werte** (Bereich, Grenzwerte LL / L / H / HH):

| Messstelle | Bereich | LL | L | H | HH | Bemerkung |
|---|---|---|---|---|---|---|
| CF203 | 0 … 5 l/s | 0,05 | 0,2 | 4,5 | 4,8 | |
| CL201 | 0 … 100 % | **10** | 20 | 85 | 95 | LL = Trockenlaufschutz |
| CP201 | 0 … 6 bar | 0,1 | 0,3 | 5,0 | 5,5 | |
| CT201, CT202, CT204 | 0 … 60 °C | 2 | 5 | 50 | 55 | |
| CT203 | 0 … 30 °C | 1 | 3 | 25 | 28 | Fühler aus |
| CF204 (PA) | – | 0,5 | 2 | 50 | 55 | nur Grenzwerte (l/min) |
| CP202, CP203 (PA) | – | 0,1 | 0,3 | 5,0 | 5,5 | nur Grenzwerte (bar) |

PA-Geräte liefern schon den fertigen Wert, deshalb sind für sie keine Bereiche nötig.

### 5.5 Was nach dem Anlauf gilt

| Situation | Verhalten |
|---|---|
| Programm läuft | **sofort** (keine Freigabe mehr nötig) |
| Gerät in AUTO | bleibt in AUTO (remanent), wartet auf die Kette (Schritt 0 → keine Befehle) |
| Auf/Zu-Ventil war von Hand geöffnet | `CmdOpen` ist remanent → Ventil **öffnet sofort wieder** (bewusst, U-130) |
| Stellventil im Handbetrieb | fährt wieder auf den alten `HmiSP` |
| Pumpe im Handbetrieb | bleibt **aus** (ManRun gelöscht) |
| STOP während die Kette lief | `Step := 0` → Ventile zu, Pumpen aus |
| HMI-Taste im STOP gedrückt | das Bit bleibt stehen und wird im ersten Zyklus ausgeführt |
| Erste OB1-Zyklen | arbeiten mit den Messwerten von vor dem STOP, bis der erste OB35 lief (≤ 100 ms) |
| Mittelwert FB6 | enthält die ersten 10 s noch Werte von vor dem STOP |

### 5.6 Fünf Arten, wie ein Wert gesetzt wird

| Art | Beschreibung | Beispiele |
|---|---|---|
| A | **Startwert beim Laden** – nur bei Laden mit Neuinitialisierung; danach remanent und online/HMI änderbar | TravelTime 15 s (FB1), DevLimit 5 % / DevDelay 30 s (FB2), Regler (FB4), Kettenparameter (FB5) |
| B | **Einmal im OB100** | FC4-Werte, DpFailCount, Step, ManRun |
| C | **in jedem Aufruf neu berechnet** | Spiegelung der Rückmeldungen, Opened/Closed/Moving, Alarmwörter (erst auf 0, dann neu), Skalierung, alle Temp-Variablen |
| D | **gespeicherter Zustand** (bleibt über STOP → RUN) | AutoMode, CmdOpen, HmiSP, HmiSpeed, Fault/FaultCode, Ringpuffer von FB6 |
| E | **Taster-Impuls** – HMI setzt das Bit, der Baustein wertet es aus und löscht es am Ende des Aufrufs | HmiAuto, HmiMan, HmiOpen, HmiClose, HmiStart, HmiStop, HmiReset |

---

## 6. Hauptzyklus OB1

OB1 hat 14 Netzwerke, alle ohne Bedingung:

| NW | Baustein | Aufgabe |
|---|---|---|
| 1, 2 | Merker | M0.0 := 1, M0.1 := 0 |
| 3 | FC6 Interlocks | Pumpenfreigaben → DB2 |
| 4 | FB5 Sequence / DB14 | Schrittkette |
| 5 … 9 | FB1 ValveOnOff / DB3 … DB7 | AA101, AA102, AA104, AA106, AA107 |
| 10 … 12 | FB2 ValveCtrl / DB8 … DB10 | AA201, AA202, AA203 |
| 13, 14 | FB3 Drive / DB11, DB12 | AP201, AP202 |

Die **Reihenfolge ist wichtig**: FC6 und FB5 laufen zuerst und legen Freigaben und Befehle in DB2 ab; FB1/FB2/FB3 lesen diese im **selben Zyklus** und führen aus. Die Geräte schreiben ihre Rückmeldungen erst danach – FC6 und FB5 sehen sie deshalb im **nächsten** Zyklus. HMI-Taster (und die Impulse aus FB5 Schritt 10) werden von den Gerätebausteinen im selben Zyklus ausgewertet und gelöscht, weil FB1 … FB3 nach FB5 laufen.

---

## 7. Messwertverarbeitung (OB35)

![Grafik 04 – Messwertkette](Grafiken/04_Messwertkette.svg)

OB35 ruft alle 100 ms **FC5 ReadMeasurements** auf, danach FB4, FB6 und FC7.

### 7.1 FC5 – Messwerte lesen

- `CL101_High` wird aus dem Prozessabbild gelesen (I124.0, 1 = Schalter in Ordnung).
- Sieben verdrahtete Messungen: `"ProcessAI"(Raw := "…_Raw":P, M := "Measurements".<Stelle>)` für CF203, CL201, CP201, CT201, CT202, CT204 – `:P` liest direkt von der Peripherie.
- **CT203 ist vorübergehend abgeschaltet** (Zeile 0014 auskommentiert): Raw := 0, Value := 0.0, Fault und alle Alarme := FALSE. Hintergrund: Fühler nicht angeschlossen (Transmitter meldet Sensorbruch, Rohwert 32767). Rückbau, sobald angeschlossen (T-36).
- Drei PA-Messungen: `"ProcessAI_PA"(Value := "…_Value":P, Status := "…_Status":P, M := …)` für CF204, CP202, CP203.
- Am 09.10.2026 wurde ein Fehler korrigiert: die Zuordnung CT203/CT204 war im FC5 vertauscht (T-40).

### 7.2 FC1 Scale

Wandelt den Rohwert (Integer) in Einheit:

1. `r = INT_TO_REAL(Raw)`, begrenzt auf **0 … 27648**
2. `Wert = RangeMin + (RangeMax − RangeMin) · r / 27648`

Beispiel: Füllstand 0 … 100 %, Raw 13824 → **50 %**.

### 7.3 FC2 ProcessAI (verdrahtete Messung)

| Schritt | Regel |
|---|---|
| Rohwert | `M.Raw := Raw` |
| **Fault** (NAMUR NE43) | `Raw ≥ 29376` (> 21 mA) **oder** `Raw ≤ −691` (< 3,6 mA) → Drahtbruch / Sensorfehler |
| Wert | `M.Value := Scale(Raw, RangeMin, RangeMax)` |
| Hysterese | `hyst = ABS(RangeMax − RangeMin) · 0,01` (1 % des Bereichs) |
| AlarmHH | `NOT Fault AND (Value ≥ LimitHH OR (AlarmHH AND Value > LimitHH − hyst))` |
| AlarmH | analog mit LimitH |
| AlarmL | `NOT Fault AND (Value ≤ LimitL OR (AlarmL AND Value < LimitL + hyst))` |
| AlarmLL | analog mit LimitLL |

Die Alarme haben eine **Selbsthaltung über die Hysterese**: Ein Alarm geht erst weg, wenn der Wert um die Hysterese zurückgelaufen ist. Bei Fault sind alle Grenzwertalarme aus.

### 7.4 FC3 ProcessAI_PA (PROFIBUS-PA-Messung)

| Schritt | Regel |
|---|---|
| Übernahme | `M.Value := Value`, `M.Status := Status` |
| Qualität | `quality := Status AND 2#1100_0000` |
| GOOD | `quality = 2#1000_0000` |
| **Fault** | `quality = 2#0000_0000` (nur **BAD**; UNCERTAIN wird noch verwendet) |
| Hysterese | `hyst = ABS(LimitHH − LimitLL) · 0,01` |
| Alarme | wie FC2 |

---

## 8. Verriegelungen (FC6)

FC6 (KOP, OB1 NW3) berechnet nur **zwei Bits**: die Freigaben `Interlock` für die Pumpen. Die Ventile haben keine FC6-Verriegelung (`Interlock` = AlwaysTRUE). Die Bedingungen mit **Readback > 5 %** prüfen, dass die Stellventile wirklich offen sind (Stand 05.10.2026, U-127). *LevelOK* ist der Füllstand in Ordnung (CL201 ohne Fault und ohne AlarmLL).

```
AP201.Interlock := LevelOK
                   AND ( (AA104.Opened AND AA202.Readback > 5.0)
                      OR (AA102.Opened AND AA201.Readback > 5.0) )
                   AND AA203.Readback > 5.0

AP202.Interlock := AP201.Running AND LevelOK
                   AND (AA101.Opened OR AA102.Opened)
                   AND AA201.Readback > 5.0 AND AA203.Readback > 5.0
```

Bedeutung: AP201 darf nur laufen, wenn der Behälter nicht leer ist (**Trockenlaufschutz**), der Weg über AA104/AA202 oder AA102/AA201 offen ist und die Rückleitung AA203 offen ist. AP202 zusätzlich nur, wenn AP201 läuft (Reihenschaltung). Fällt die Freigabe weg, schalten FB3 den Laufbefehl ab (Steuerwort 16#047E) und löschen den gespeicherten Handstart `ManRun`.

**Wirkkette Trockenlaufschutz:** `CL201 → FC5/FC2 (OB35): AlarmLL → FC6 (OB1): AP201.Interlock = 0 → FB3: run := FALSE → Steuerwort 16#047E → Pumpe stoppt`.

---

## 9. Gerätebausteine

![Grafik 05 – Gerätelogik](Grafiken/05_Geraetelogik.svg)

Alle drei Gerätebausteine folgen demselben Muster (jeder OB1-Zyklus): **1 Rückmeldungen spiegeln → 2 Betriebsart → 3 Befehl bilden → 4 Verriegelung → 5 Ausgang und Rückmeldung → 6 Überwachung → 7 Taster löschen.**

**Betriebsart (alle drei):** `IF HmiAuto OR SeqAutoReq THEN AutoMode := TRUE; IF HmiMan OR SeqManReq THEN AutoMode := FALSE;` – Hand wird **nach** Auto ausgewertet und gewinnt bei gleichzeitigem Druck (sichere Richtung). **Priorität: Verriegelung > Hand > Auto.**

### 9.1 FB1 ValveOnOff – Auf/Zu-Ventil (DB3 … DB7)

| Funktion | Regel |
|---|---|
| Befehl Auto | `CmdOpen := SeqOpen` (Befehl aus der Kette) |
| Befehl Hand | `HmiOpen` → `CmdOpen := TRUE`, `HmiClose` → `CmdOpen := FALSE` (gespeichert, remanent) |
| Verriegelung | `Interlock = 0` → `CmdOpen := FALSE` |
| Rückmeldung | `Opened := LS_Open AND NOT LS_Closed`; `Closed := LS_Closed AND NOT LS_Open`; `Moving := NOT Opened AND NOT Closed` |
| Laufzeitüberwachung | `travelling := (CmdOpen AND NOT Opened) OR (NOT CmdOpen AND NOT Closed)`; Zeit startet bei Bewegungsbeginn oder Befehlswechsel; **FaultTimeout** nach **TravelTime = 15 s** oder wenn beide Endlagen gleichzeitig aktiv sind |
| HMI-Hilfsbits | `ManualMode`, `InterlockMissing` (invertiert, für Sichtbarkeiten) |
| Ausgang | `Q (AS-i) := CmdOpen` |

### 9.2 FB2 ValveCtrl – Stellventil ND9000P (DB8 … DB10)

| Funktion | Regel |
|---|---|
| Sollwert | Auto: `SP := SeqSP`; Hand: `SP := HmiSP`; auf **0 … 100 %** begrenzt; `Interlock = 0` → `SP := 0` |
| Status | `SP_Status := 2#1000_0000` (16#80) – sonst ignoriert der Stellungsregler den Sollwert |
| Rückmeldequalität | `rbBad := (RB_Status AND 2#1100_0000) <> 2#1000_0000` |
| Abweichung | `Deviation := SP − Readback` |
| Abweichungsüberwachung | `ABS(Deviation) > DevLimit (5 %)` bei gültiger Rückmeldung startet einen Timer; **DevFault** nach **DevDelay = 30 s** |
| Fault | `Fault := rbBad OR DevFault` |
| Ausgang | `SP` (REAL) und `SP_Status` → PROFIBUS `:P` |

### 9.3 FB3 Drive – Pumpenantrieb ACS880 / FPBA-01 (DB11, DB12)

**Gespeicherter Laufbefehl `ManRun`** (Stand 05.10.2026):

- Auto: `ManRun := SeqStart` – er folgt der Kette, daher bleibt die Pumpe beim Wechsel auf Hand im aktuellen Zustand (stoßfrei).
- Hand: `HmiStart` setzt, `HmiStop` löscht `ManRun`.
- `D.Fault OR NOT Interlock` löscht `ManRun` – **die Pumpe läuft nach einer Störung oder fehlender Freigabe nie von selbst wieder an**.
- OB100 löscht `ManRun` bei jedem Anlauf.

**Laufbefehl und Drehzahl:** Auto: `run := SeqStart`, `SpeedRefPct := SeqSpeed`; Hand: `run := ManRun`, `SpeedRefPct := HmiSpeed`. `Interlock = 0` → `run := FALSE`. `SpeedRefPct` wird auf 0 … 100 % begrenzt. PZD2-Ausgabe = `SpeedRefPct · 200` (100 % = 20000).

**Steuerwort (PZD1):**

| Bedingung | Steuerwort |
|---|---|
| `run = TRUE` | **16#047F** (Betrieb) |
| `run = FALSE` | **16#047E** (Stopp, OFF1-Rampe) |
| Quittierung aktiv | zusätzlich **Bit 7** (`OR 2#0000_0000_1000_0000`) → 16#04FF bzw. 16#04FE |

**Quittierung:** `HmiReset` startet `ResetActive`; Bit 7 bleibt **1 s** gesetzt (`ResetStart`, mit Überlaufschutz der Systemzeit), danach wird es wieder weggenommen.

**Statuswort (PZD1 ein):**

| Bit | Maske | Signal | Element |
|---|---|---|---|
| 0 | 2#0000_0000_0000_0001 | RDY_ON | `Ready` |
| 2 | 2#0000_0000_0000_0100 | RDY_REF (Betrieb) | `Running` |
| 3 | 2#0000_0000_0000_1000 | TRIPPED (Störung) | `Fault` |

`SpeedActPct := SpeedAct / 200`. Für die HMI gibt es zusätzlich `ShowReady` (Ready und nicht Running) und `ShowStopped` (nicht Ready und nicht Running), damit immer genau ein Text („READY“, „RUNNING“, „STOPPED“) sichtbar ist.

---

## 10. Schrittkette (FB5)

![Grafik 06 – Schrittkette FB5](Grafiken/06_Schrittkette_FB5.svg)

FB5 „Sequence“ (DB14 `Sequence_DB`, OB1 NW4) ist der **Umwälzbetrieb**: Wasser Tank → Pumpen → Tank, Durchfluss CF204 für `HoldTime` auf `FlowSP` halten, dann geordnet abschalten. Die Bedienung läuft ausschließlich über Static-Variablen in DB14 (HMI).

### 10.1 Parameter (Static, HMI-schreibbar)

| Variable | Default | Bedeutung |
|---|---|---|
| `FlowSP` | 50,0 % | Durchfluss-Sollwert |
| `HoldTime` | 15 s | Haltezeit im Toleranzband |
| `SpeedAP201` | 60,0 % | feste Drehzahl AP201 |
| `TimeoutValves` | 30 s | Timeout Ventile (Schritt 20, 80) |
| `TimeoutPumps` | 20 s | Timeout Pumpen (30, 40, 70, 75) |
| `TimeoutSettle` | 120 s | Timeout Toleranzband (Schritt 50) |
| `RouteAA101 … RouteAA107` | nur AA102 = TRUE | welche Auf/Zu-Ventile zum Förderweg gehören |
| `RouteSP_AA201 / 202 / 203` | 100 / 0 / 100 % | Stellung der Stellventile im Förderweg |
| `LoopMode` | FALSE | TRUE = wiederholen bis STOP |

### 10.2 Zusammenfassungen (jeder Zyklus)

| Größe | Bedeutung |
|---|---|
| `allAuto` | alle 10 Geräte im AutoMode |
| `routeOpen` | jedes Weg-Ventil offen, jedes andere Auf/Zu-Ventil zu |
| `allClosed` | alle fünf Auf/Zu-Ventile zu |
| `devFault` | Fault bei AP201, AP202, AA201, AA202 oder AA203 |

### 10.3 Schritte

| Schritt | Text (HMI) | Weiter, wenn … | Timeout → FaultCode → Sprung |
|---|---|---|---|
| 0 | Idle | `HmiStart` und kein Fehler (`StopReq := FALSE`); `HmiReset` löscht Fehler | – |
| 10 | Devices to automatic | `allAuto` (Schritt setzt `HmiAuto` an alle 10 Geräte) | > 5 s → 10 → 0 |
| 20 | Opening route | `routeOpen` | > TimeoutValves → 20 → **80** |
| 30 | Starting pump AP201 | `AP201.Running` | > TimeoutPumps → 30 → 70 |
| 40 | Starting pump AP202 | `AP202.Running` (Regler FB4 in Auto) | > TimeoutPumps → 40 → 70 |
| 50 | Waiting for flow in tolerance | `InTolerance` | > TimeoutSettle → 50 → 70 |
| 60 | Holding flow | `StepTime ≥ HoldTime`; verlässt der Durchfluss das Band → zurück zu **50** (Haltezeit startet neu) | – |
| 70 | Stopping pump AP202 | `NOT AP202.Running` (zuerst AP202, solange AP202 läuft muss AP201 laufen) | > TimeoutPumps → 70 → 75 |
| 75 | Stopping pump AP201 | `NOT AP201.Running` | > TimeoutPumps → 75 → 80 |
| 80 | Closing route | `allClosed` | > TimeoutValves → 80 → 0 |
| 90 | Finished | `LoopMode AND NOT StopReq AND NOT Fault` → Schritt 20, sonst Schritt 0 | – |

### 10.4 Überwachung und Abbruch

- **STOP-Taste** in Schritt 10 … 60: `StopReq := TRUE`, Sprung zu Schritt 70 (geordnetes Abschalten).
- **Schritt 20 … 60:** Gerät nicht in Auto (`NOT allAuto`) oder Gerätefehler → `Fault`, `FaultCode := 100 + Schritt`, Sprung zu 70.
- **Schritt 50 / 60:** AP201 oder AP202 läuft nicht mehr → `FaultCode := 200 + Schritt`, Sprung zu 70.
- Ein anstehender Fehler blockiert den Start, bis er in Schritt 0 mit **ACKNOWLEDGE** (`HmiReset`) gelöscht wird.
- **Befunde B-1 und B-2** (falscher Fehler 70 nach STOP, Pendeln 50 ⇄ 60): siehe Kapitel 17.2.

### 10.5 Befehle aus dem Schritt

```
cmdRoute := Step >= 20 AND Step <= 75;   // Weg bleibt offen, bis beide Pumpen aus sind
cmdAP201 := Step >= 30 AND Step <= 70;   // AP201 läuft
cmdAP202 := Step >= 40 AND Step <= 60;   // AP202 läuft
```

Die Befehle werden jeden Zyklus aus `Step` neu berechnet und in DB2 geschrieben (`SeqOpen` der Weg-Ventile, `SeqSP` der Stellventile, `SeqStart`/`SeqSpeed` AP201). Abschalten daher stets: **AP202 aus → AP201 aus → Weg zu**. Seit 05.10.2026 bleibt der Weg bis Schritt 75 offen (U-128), damit die Pumpen nie gegen geschlossene Ventile auslaufen.

Außerhalb der Kette gilt: Ist der Regler im Bild Control auf AUTO, setzt die steigende Flanke auch AP202 in Automatik; AP202 läuft dann, solange der Regler AUTO ist und AP201 läuft. Solange die Kette aktiv ist, gibt FB5 dem Regler `Auto` und `SP := FlowSP` vor.

### 10.6 Fehlercodes (Textliste SequenceFaults)

| Code | Text |
|---|---|
| 0 | No fault |
| 10 | Devices did not switch to automatic |
| 20 | Route did not open in time |
| 30 / 40 | Pump AP201 / AP202 did not start |
| 50 | Flow did not reach the tolerance band |
| 70 / 75 | Pump AP202 / AP201 did not stop |
| 80 | Route did not close in time |
| 120 … 160 | Device fault / mode change (Schritt 20 … 60) |
| 250 / 260 | Pump stopped while waiting for / holding flow |

---

## 11. Durchflussregelung

![Grafik 07 – Regelkreis](Grafiken/07_Regelkreis.svg)

### 11.1 FB4 FlowControl (DB13, OB35 NW2)

PI-Regler mit **CONT_C (FB41)** als Multiinstanz `PID`; D-Anteil aus. Regelgröße **CF204** (l/min), Stellgröße **Drehzahl AP202** (%).

| Eingang / Ausgang | Quelle / Ziel |
|---|---|
| `PV` | `CF204.Value` (l/min) |
| `Release` | `AP202.Running` |
| `TrackValue` | `AP202.SpeedRefPct` |
| `Out` | → `AP202.SeqSpeed` |

| Parameter (Static) | Default |
|---|---|
| `SP` | 50,0 % |
| `PV_Range` | 100 l/min |
| `Gain` | 1,0 |
| `Ti` | 10 s |
| `Tolerance` | 2,0 % |

Ablauf je Aufruf: Istwert in % = `PV / PV_Range · 100`; CONT_C mit `MAN_ON := NOT (Auto AND Release)`, `MAN := TrackValue`, Abtastzeit **100 ms** (= OB35-Takt), Stellbereich 0 … 100 %; Regelabweichung aus SP und PV in %; `InTolerance := |Regelabweichung| ≤ Tolerance`.

**Hand/Auto:** Der Regler ist nur in Auto, wenn `Auto` **und** `Release` gelten. Sonst folgt der Ausgang dem `TrackValue` – das ergibt **stoßfreies Umschalten** ohne Integrator-Windup.

### 11.2 FB6 FlowAverage (DB15, OB35 NW3)

Ringpuffer mit **100 Werten** von CF204 (= 10 s bei 100 ms). Nur gültige Messwerte (ohne Fault) werden eingetragen; der Index läuft im Kreis, der älteste Wert wird überschrieben. Der Mittelwert wird in jedem Aufruf über alle gespeicherten Werte neu berechnet und im Bild Control angezeigt.

### 11.3 Zusammenspiel

`CF204 → FC5/FC3 → DB1.CF204.Value → FB4 (OB35) → Out → DB2.AP202.SeqSpeed → FB3 AP202 (OB1, Auto) → Drehzahl-Sollwert → Pumpe → Durchfluss → CF204 …`

---

## 12. Meldungen und Diagnose

![Grafik 08 – Meldungen und HMI](Grafiken/08_Meldungen_HMI.svg)

### 12.1 FC7 BuildAlarms (OB35 NW4)

FC7 setzt jedes der drei Alarmwörter in DB16 zuerst auf 0 und sammelt dann Bit für Bit (mit binären `WORD#2#…`-Masken) alle Fehler- und Alarmbits ein. Es gibt keine Selbsthaltung in FC7 – Selbsthaltung steckt in den Hysterese-Alarmen von FC2/FC3. WinCC wertet jedes Bit als eigene Bitmeldung aus.

### 12.2 PROFIBUS-Stationsausfall (OB86 → FC8)

OB86 ruft FC8 auf. FC8 wertet die Ereignisklasse aus: **16#39 (Ausfall kommt)** → `DpFailCount + 1`; **16#38 (Ausfall geht)** → `DpFailCount − 1` (nicht unter 0). FC7 setzt Meldung 37, solange `DpFailCount > 0`. OB100 setzt den Zähler bei jedem Anlauf auf 0.

### 12.3 Alle 37 Bitmeldungen

Klasse **Errors** (24) = mit Quittierung, Hintergrund rot; **Warnings** (13) = ohne Quittierung. Trigger = Bit des Alarmworts in DB16.

| ID | Meldetext | Klasse | Wort / Bit | Ursache in der SPS |
|---|---|---|---|---|
| 1 – 5 | AA101 / AA102 / AA104 / AA106 / AA107 travel time exceeded | Errors | Word1 Bit 0 – 4 | `FaultTimeout` |
| 6 – 8 | AA201 / AA202 / AA203 valve fault (feedback / deviation) | Errors | Word1 Bit 5 – 7 | `Fault` |
| 9, 10 | AP201 / AP202 drive fault | Errors | Word1 Bit 8, 9 | `Fault` |
| 11, 12 | AP201 / AP202 start blocked by interlock | Warnings | Word1 Bit 10, 11 | `InterlockMissing` |
| 13 | Sequence aborted with fault | Errors | Word1 Bit 12 | `Sequence_DB.Fault` |
| 14 – 20 | CF203 / CL201 / CP201 / CT201 / CT202 / CT203 / CT204 wire break | Errors | Word2 Bit 0 – 6 | `Fault` |
| 21 | Tank BB001 level very low – dry running risk | Errors | Word2 Bit 7 | `CL201.AlarmLL` |
| 22 | Tank BB001 level very high | Warnings | Word2 Bit 8 | `CL201.AlarmHH` |
| 23 | CP201 pressure very high | Errors | Word2 Bit 9 | `CP201.AlarmHH` |
| 24 | CF203 flow very low | Warnings | Word2 Bit 10 | `CF203.AlarmLL` |
| 25 – 28 | CT201 / CT202 / CT203 / CT204 temperature very high | Warnings | Word2 Bit 11 – 14 | `AlarmHH` |
| 29 | CL101 high level reached / switch fault | Warnings | Word2 Bit 15 | `NOT CL101_High` |
| 30 – 32 | CF204 / CP202 / CP203 measurement status bad | Errors | Word3 Bit 0 – 2 | `Fault` |
| 33 | CF204 flow very high | Warnings | Word3 Bit 3 | `CF204.AlarmHH` |
| 34 | CF204 flow very low | Warnings | Word3 Bit 4 | `CF204.AlarmLL` |
| 35, 36 | CP202 / CP203 pressure very high | Warnings | Word3 Bit 5, 6 | `AlarmHH` |
| 37 | PROFIBUS station failure (see diagnostic buffer) | Errors | Word3 Bit 7 | `DpFailCount > 0` |

Adressen in DB16 (S7-Byte-Reihenfolge): Word1 Bit 0 … 7 = `DBX1.0 … 1.7`, Bit 8 … 15 = `DBX0.0 … 0.7`; Word2 Byte 2/3; Word3 Byte 4/5.

---

## 13. HMI – wie sie gemacht wurde und warum

Dieses Kapitel beschreibt die Bedienoberfläche vollständig: Hardware und Verbindung, Runtime-Einstellungen, Variablenkonzept, Bedien- und Anzeigekonzept, jedes Bild, jedes Pop-up, das Meldesystem, die Entstehungsgeschichte und die offenen Punkte. Zu jeder wichtigen Entscheidung steht ein **Warum**.

> **Herkunft der Begründungen.** „(U-xxx)“ oder „(T-xx)“ heißt: Die Entscheidung ist in den Projektlisten *Unklar* bzw. *Doku-Todo* festgehalten. „*Technischer Grund*“ heißt: Die Begründung ist nicht ausdrücklich dokumentiert, ergibt sich aber zwingend aus der Technik (WinCC, S7-300) oder aus dem Programm.

### 13.1 Grundprinzip: Der Bildschirm entscheidet nichts

Die gesamte Logik liegt in der SPS. Die HMI macht nur drei Dinge:

1. **Lesen** – Zustände und Messwerte aus den Datenbausteinen anzeigen.
2. **Bits setzen** – eine Taste setzt ein `Hmi…`-Bit; der zuständige Baustein wertet es aus und löscht es.
3. **Werte schreiben** – Sollwerte, Zeiten und Reglerparameter in Static-Variablen der DBs.

```mermaid
flowchart LR
    subgraph HMI["HMI_RT_1 (WinCC RT Advanced)"]
        T[Tasten] -->|SetBit| W
        E[Eingabefelder] -->|Wert schreiben| W
        A[Anzeigen, Farben, Texte] 
        M[Meldeanzeige]
    end
    W((MPI)) --> DB14[DB14 Sequence_DB]
    W --> DB2[DB2 Devices]
    W --> DB13[DB13 FlowControl]
    DB1[DB1 Measurements] -->|lesen 1 s| A
    DB2 -->|lesen 1 s| A
    DB13 -->|lesen 1 s| A
    DB14 -->|lesen 1 s| A
    DB15[DB15 FlowAverage] -->|lesen 1 s| A
    DB16[DB16 HmiAlarms] -->|3 Alarmwörter| M
    DB14 --> FB5[FB5 Sequence]
    DB2 --> FB123[FB1 / FB2 / FB3]
    DB13 --> FB4[FB4 FlowControl]
```

**Warum so?** *Technischer Grund:* Die SPS arbeitet deterministisch im Millisekunden-Zyklus, die HMI nur im Sekundentakt und über eine Verbindung, die abreißen kann. Liegt die Logik komplett in der SPS, bleibt die Anlage auch bei HMI-Ausfall in einem definierten Zustand: Verriegelungen, Schrittkette und Überwachungen laufen weiter. Außerdem gibt es nur **eine** Stelle, an der Regeln stehen – das erleichtert Test und Fehlersuche.

### 13.2 Hardware und Verbindung

![Topologie LFA01 (Ausschnitt)](Bilder/topo_lfa01.png)

| Punkt | Wert |
|---|---|
| Gerät | **HMI_PC** – SIMATIC PC Station |
| Runtime | **HMI_RT_1** – WinCC RT Advanced **V16.0.0.0** (Index 1) |
| Kommunikation | **CP 5711_1** (6GK1 571-1AA00, V7.1.1, Index 2) |
| Netz | **MPI_1**, 187,5 kbit/s, Profil MPI, höchste Adresse 31 |
| Adressen | HMI_PC **0**, CPU **2** (X1, Rack 0, Steckplatz 2) |
| Verbindung | **HMI_Connection_1**, Treiber SIMATIC S7 300/400, Access point **S7ONLINE**, *Cyclic operation* ein |
| Only master on the bus | **aus** (seit 26.09.2026, U-111) |
| Praxis (Inbetriebnahme 08.10.2026) | PC-Adapter USB, S7ONLINE → *PC Adapter.MPI.1*; nicht gleichzeitig mit TIA Portal online |
| Verbindungsressourcen | 1 HMI-Verbindung; auf der CPU sind je 1 Verbindung für OP- und PG-Kommunikation reserviert |

**Warum MPI und nicht PROFIBUS?** *Technischer Grund:* Der PROFIBUS_1 ist der Feldbus mit festen Zykluszeiten für die Geräte. Die HMI hängt an der eigenen MPI-Schnittstelle X1 der CPU und belastet den Feldbus damit nicht. MPI braucht nur einen einfachen Adapter.

**Warum „Only master on the bus“ aus?** *Technischer Grund:* Am MPI ist auch die CPU aktiver Teilnehmer (Master). Mit der Option „einziger Master“ würde die Schnittstelle andere Master nicht berücksichtigen.

**Achtung (U-50):** Der CP 5711 ist als **MPI** projektiert, als *Interface parameter assignment* steht aber **CP5711(PROFIBUS)**. Auf dem Zielrechner muss S7ONLINE auf die MPI-Schnittstelle zeigen. Bei der Inbetriebnahme lief die Verbindung über den PC-Adapter.

### 13.3 Runtime-Einstellungen

| Bereich | Einstellung | Wert | Warum |
|---|---|---|---|
| General | Startbild | **Overview** | Der Bediener sieht zuerst die ganze Anlage. |
| | Auflösung | 1920 × 1080 | Full-HD-Monitor des HMI-PCs; alle Bilder sind dafür gezeichnet. |
| | Vollbild | **ein** (seit 26.09.2026) | Aufgabe A4 „sicher“: Der Bediener soll nicht versehentlich in Windows arbeiten (U-110, teilweise). |
| | Task-Umschaltung sperren | aus | Bewusst offen im Testbetrieb (U-110). |
| | Stil | WinCC Dark V 1.0.1 | Standardstil des Projekts. |
| Services | Sm@rtServer, OPC UA, HTTP, Web service, HTML pages | **alle aus** | *Technischer Grund:* nicht benötigt; jeder offene Dienst ist eine zusätzliche Angriffsfläche und kann Lizenzen erfordern. |
| Screens | Grenzwerte als Tooltip | ein | Standard. |
| Keyboard | Bildschirmtastatur | aus | Bedienung mit Maus und Tastatur. |
| Language | Runtime-Sprache | English (United States), Tahoma 13 px | Alle Bedientexte sind englisch. |
| Tag settings | Namensbildung | „.“ → „_“, „[ ]“ → „{ }“, kein PLC-Präfix | ergibt Namen wie `Devices_AP201_HmiStart` (siehe 13.4). |
| Alarms | Pufferüberlauf | 10 % | Standard. |
| | S7-Diagnosemeldungen | aus | Diagnose läuft über Meldung 37 und den Diagnosepuffer. |
| User administration | 3 Fehlversuche, Passwort ≥ 3 Zeichen, SIMATIC Logon aus | – | ohne Wirkung, weil keine Berechtigungen vergeben sind (13.14). |
| Historical data | Datalogs, Alarm logs | **keine** | Entscheidung: Meldeanzeige reicht (U-102). |
| Sonstiges | Rezepte, VB-Skripte, Aufträge, Berichte | keine | Nicht nötig – alle Logik in der SPS. |

**PowerTags:** Die Runtime nutzt **150 PowerTags** (Stand 26.09.2026). Für WinCC RT Advanced reicht eine 128er-Lizenz damit nicht; nötig ist mindestens die 512er-Stufe. Welche Lizenz auf dem HMI-PC installiert ist, ist offen (U-51). „Date of last download“ war im Druck leer (U-54).

### 13.4 Variablenkonzept

| Punkt | Wert |
|---|---|
| Variablentabelle | *Default tag table*, **156 Variablen** |
| Verbindung | alle über HMI_Connection_1 |
| Zugriff | alle **absolut** (`%DB2.DBX0.4` …) |
| Erfassungszyklus | alle **1 s** |
| Erfassungsmodus | *Cyclic in operation*; nur **HmiAlarms_Word1 … Word3** = *Cyclic continuous* |
| Datentypen | 111 Bool, 37 Real, 3 Time, 3 Word, 2 Int |
| Skalierung, Grenzwerte, Logging, Multiplexing | nicht verwendet |
| Kommentar | jeweils der Kommentar aus dem PLC-DB |

| Quelle | Variablen | Was wird angebunden |
|---|---|---|
| DB2 Devices | 117 | Zustände, Tasten, Sollwerte aller 10 Geräte |
| DB14 Sequence_DB | 13 | Schritt, Fehler, Tasten, Einstellungen der Kette |
| DB1 Measurements | 11 | nur die **Value**-Werte und `CL101_High` |
| DB13 FlowControl_CF204 | 11 | Regler: Anzeigen und Parameter |
| DB16 HmiAlarms | 3 | die drei Alarmwörter |
| DB15 FlowAverage_CF204 | 1 | Mittelwert |

**Warum absolute Adressierung?** *Technischer Grund:* Bei der S7-300 sind alle Datenbausteine „standard“ (nicht optimiert). WinCC greift dann über die feste Byte-Adresse zu. Die Adresse eines Elements ergibt sich aus **Offset des Geräts in DB2 + Offset im UDT**:

| Beispiel | Geräte-Offset | UDT-Offset | HMI-Adresse |
|---|---|---|---|
| `Devices.AA102.HmiOpen` | AA102 = 2 | typValveOnOff `HmiOpen` = 0.6 | `%DB2.DBX2.6` |
| `Devices.AA201.Readback` | AA201 = 10 | typValveCtrl `Readback` = 6.0 | `%DB2.DBD16` |
| `Devices.AP202.SpeedActPct` | AP202 = 130 | typDrive `SpeedActPct` = 12.0 | `%DB2.DBD142` |
| `Devices.AP201.ShowReady` | AP201 = 100 | typDrive `ShowReady` = 28.7 | `%DB2.DBX128.7` |

**Folge, die man kennen muss:** Ändert sich der Aufbau eines DBs oder UDTs (ein Element mehr, andere Reihenfolge), verschieben sich die Adressen – und die HMI liest und schreibt **still an falschen Stellen**. Deshalb wurden spätere Programmänderungen bewusst so gemacht, dass **DB2 unverändert bleibt** (z. B. FB3 am 05.10.2026: neue Variablen nur im Instanz-DB, „alle HMI-Adressen bleiben gleich“). Alle 156 Adressen wurden gegen die DB-Ausdrucke geprüft – keine Abweichung.

**Warum 1 s Erfassungszyklus?** *Technischer Grund:* Für das menschliche Auge reicht 1 s. Ein kürzerer Zyklus belastet die MPI-Verbindung (187,5 kbit/s) und die CPU-Kommunikation, ohne dass der Bediener mehr sieht. Wichtig: Der Zyklus gilt nur fürs **Lesen**. Eine Taste schreibt **sofort**, wenn sie gedrückt wird.

**Warum „Cyclic continuous“ nur bei den Alarmwörtern?** *Technischer Grund:* *Cyclic in operation* liest eine Variable nur, solange sie in einem offenen Bild gebraucht wird. Bitmeldungen müssen aber **immer** ausgewertet werden, auch wenn gerade das Bild Overview offen ist. Deshalb lesen die drei Trigger-Wörter dauernd.

**Warum nur die Value-Werte aus DB1?** Die Grenzwerte und Bereiche setzt FC4 bei jedem Anlauf neu (Kapitel 5.4). Eingaben am Bildschirm wären nach dem nächsten Anlauf wieder weg; außerdem spart es PowerTags. Die Alarme der Messstellen kommen gebündelt über DB16.

**Namensschema:** PLC-Pfad mit „_“ statt „.“ (Runtime-Einstellung *Tag settings*). Aus `Devices.AP201.HmiStart` wird `Devices_AP201_HmiStart`. So erkennt man am HMI-Namen sofort die Stelle im Programm.

### 13.5 Bedienkonzept: vier Arten von Bedienelementen

| Art | Beispiel | Projektierung | Wer setzt zurück |
|---|---|---|---|
| **Impuls-Taste** | START, STOP, ACKNOWLEDGE, AUTO/MANUAL/OPEN/CLOSE/START/STOP/RESET FAULT in den Pop-ups | Ereignis **Click** → `SetBit` auf ein `Hmi…`-Bit | der SPS-Baustein am Ende seines Aufrufs |
| **Zustands-Taste** | AUTO / MANUAL im Bild Control | Click → `SetBit` bzw. `ResetBit` auf `FlowControl_CF204_Auto` | niemand – das Bit **ist** der Zustand |
| **Eingabefeld** | Sollwerte, Haltezeit, Gain, Ti, Toleranz, Manual SP, Manual speed | E/A-Feld Modus *Ein/Ausgabe* | – (Wert bleibt, DB ist remanent) |
| **Navigation** | Tasten der Kopfzeile, Klick auf Gerätesymbol | `ActivateScreen` bzw. `ShowPopupScreen` | – |

#### Impuls-Tasten im Detail

```mermaid
sequenceDiagram
    participant B as Bediener
    participant H as WinCC
    participant D as DB14 / DB2
    participant F as FB (z. B. FB5)
    B->>H: Klick auf START
    H->>D: SetBit HmiStart = 1 (sofort, über MPI)
    Note over D: Bit steht bis zum nächsten Aufruf
    F->>D: liest HmiStart = 1
    F->>F: wertet aus (Schritt 0 → 10)
    F->>D: HmiStart := 0 (am Ende des Aufrufs)
    H->>D: liest Schritt (spätestens nach 1 s)
    H->>B: zeigt „Devices to automatic“
```

**Warum `SetBit` und Rücksetzen in der SPS?** *Technischer Grund:*
- Der Befehl wird **genau einmal** ausgeführt – egal wie lange die Maus gedrückt bleibt und egal, wie schnell der SPS-Zyklus ist.
- Bricht die Verbindung ab, bleibt kein Bit „hängen“: Die SPS löscht es selbst. (Mit `SetBitWhileKeyPressed` könnte ein Abriss mitten im Drücken das Bit auf 1 stehen lassen.)
- Die SPS sieht das Bit sicher, auch wenn sie gerade einen langen Zyklus hat – es bleibt ja stehen, bis sie es verarbeitet hat.

**Warum Ereignis *Click*?** Ursprünglich lagen die Funktionen der Tasten im Bild Sequence auf dem Ereignis *Activate*; das wurde am 26.09.2026 auf **Click** geändert (U-105). *Technischer Grund:* *Click* ist der eigentliche Mausklick (Drücken und Loslassen auf der Taste). *Activate* reagiert auf das Aktivieren des Objekts, zum Beispiel per Tastatur-Fokus, und ist für eine Befehlstaste nicht gedacht.

**Nebenwirkung, die man kennen sollte:** Wird eine Taste gedrückt, während die CPU in STOP ist, bleibt das Bit stehen und wird im ersten Zyklus nach dem Anlauf ausgeführt (Kapitel 5.5).

**Warum beim Regler `SetBit`/`ResetBit` statt Impuls?** *Technischer Grund:* `FlowControl_CF204.Auto` ist kein Befehl, sondern die **Betriebsart** selbst. FB4 liest sie als Pegel. Die Umschaltung „Regler-AUTO → AP202 auch auf Auto“ erkennt FB5 über eine **Flanke** (`LoopAutoOld`, U-119). Läuft die Kette, überschreibt FB5 `Auto` und `SP` in jedem Zyklus – Eingaben im Bild Control wirken dann nicht.

**Warum Zeiten in Millisekunden?** *Technischer Grund:* `HoldTime`, `Ti` und `StepTime` sind vom Typ `Time`. WinCC stellt `Time` als Zahl in ms dar. Deshalb steht im Bild „Hold time [ms]“ mit 15 000 statt 15 s.

### 13.6 Anzeigekonzept

**Farbe am Gerätesymbol** (Animation *Appearance* auf die **Vordergrundfarbe**, seit 08.10.2026, T-37):

| Geräteart | Variable | grau (150/150/150) | grün (0/200/0) |
|---|---|---|---|
| Auf/Zu-Ventil | `…_Opened` | 0 | 1 |
| Stellventil | `…_Readback` | 0 | 1 … 110 (%) |
| Pumpe | `…_Running` | 0 | 1 |

*Warum Vordergrundfarbe?* Vorher wirkte die Animation so, dass die Pumpen schwarz blieben und die Ventile nicht grün wurden (T-37). *Warum 1 … 110 beim Stellventil?* WinCC nimmt in den Farbbereichen nur ganze Zahlen. Werte außerhalb aller Bereiche zeigen die statische Farbe grau. So gilt: unter 1 % (praktisch zu) = grau, ab 1 % = grün. Die Obergrenze 110 statt 100 sorgt dafür, dass ein Readback von z. B. 100,3 % nicht wieder grau zeigt (U-112, erledigt).

**Sichtbarkeit** (Animation *Visibility*, sichtbar bei Bit = 1): Störtexte („!“, „TRAVEL TIME FAULT“, „VALVE FAULT“, „DRIVE FAULT“), „INTERLOCKED“, Zustandstexte und die Hand-Tasten.

**Hilfsbits für die HMI.** WinCC kann eine Sichtbarkeit nur an **eine** Variable hängen. Wo eine Anzeige eine Verknüpfung braucht, rechnet die SPS ein eigenes Bit aus:

| Bit | Formel (SPS) | Wofür | Baustein |
|---|---|---|---|
| `ManualMode` | `NOT AutoMode` | Hand-Tasten (OPEN/CLOSE, START/STOP, Manual SP, Manual speed) nur im Handbetrieb sichtbar | FB1, FB2, FB3 |
| `InterlockMissing` | `NOT Interlock` | Text „INTERLOCKED“; zugleich Warnungen 11/12 | FB1, FB2, FB3 |
| `ShowReady` | `Ready AND NOT Running` | Text „READY“ | FB3 |
| `ShowStopped` | `NOT Ready AND NOT Running` | Text „STOPPED“ | FB3 |
| `DispRunning` | `Active AND NOT Fault` | „SEQUENCE RUNNING“ | FB5 |
| `DispStopped` | `NOT Active AND NOT Fault` | „SEQUENCE STOPPED“ | FB5 |

*Warum?* Mehrere Texte liegen an **derselben Position** übereinander (z. B. RUNNING / STOPPED / READY bei (140, 182) im Pumpen-Pop-up; RUNNING / STOPPED / ERROR bei (40, 290) im Bild Sequence). Vor dem 26.09.2026 konnten mehrere gleichzeitig sichtbar sein und überlagerten sich. Mit den exklusiven Bits ist **immer genau einer** sichtbar (U-109).

In den Entwurfsansichten (Bilder unten) sieht man deshalb alle Texte übereinander – zur Laufzeit nie.

**Textlisten statt Textfelder:** Schritt und Fehlercode stehen als **Zahl** in der SPS; WinCC macht über symbolische E/A-Felder den Text daraus (Textlisten SequenceSteps, SequenceFaults). *Technischer Grund:* Die SPS braucht keine Strings, die Zahl bleibt eindeutig für Diagnose und Meldungen, und Texte lassen sich ändern, ohne das SPS-Programm zu laden. Preis: Textliste und FB5 müssen **zusammenpassen** – neue Codes brauchen einen neuen Eintrag (so geschehen am 26.09.2026 für 120 … 160, 250, 260, U-123).

### 13.7 Bildstruktur und Navigation

```mermaid
flowchart TB
    TM["Template_Main<br/>Kopfzeile 1920 × 80"] --- O
    TM --- C
    TM --- S
    TM --- A
    O["1 Overview<br/>(Startbild)"]
    C["2 Control<br/>Regler CF204"]
    S["3 Sequence<br/>Schrittkette"]
    A["4 Alarms<br/>Meldeanzeige"]
    O -->|Klick auf Gerätesymbol| P["10 Pop-ups<br/>pop_AA101 … pop_AP202"]
```

| Objekt der Vorlage | Position / Größe | Funktion |
|---|---|---|
| Rechteck | 0, 0 / 1920 × 80 | Kopfzeile |
| Textfeld | 20, 20 | „LFA01 Pumping Module“ |
| Taste „Overview“ | 500, 15 / 200 × 50 | Click → `ActivateScreen` Overview |
| Taste „Control“ | 720, 15 / 200 × 50 | Click → `ActivateScreen` Control |
| Taste „Sequence“ | 940, 15 / 200 × 50 | Click → `ActivateScreen` Sequence |
| Taste „Alarms“ | 1160, 15 / 200 × 50 | Click → `ActivateScreen` Alarms |
| Datum/Uhrzeit | 1700, 25 / 212 × 31 | Systemzeit |

Global screen leer, Permanent area Höhe 0, alle vier Slide-in screens deaktiviert. Hintergrund der Vorlage 217/217/217, der Bilder 182/182/182.

**Warum eine Vorlage?** *Technischer Grund:* Die Navigation steht nur einmal im Projekt und ist in allen vier Bildern an derselben Stelle. Eine Änderung wirkt überall. Der Bediener findet sich sofort zurecht.

**Warum nur vier Bilder?** Jedes Bild hat genau eine Aufgabe: Anlage beobachten und Geräte bedienen (Overview), Regler einstellen (Control), Automatik fahren (Sequence), Störungen bearbeiten (Alarms). Das deckt die Aufgabe (A1 … A4, Noten 2 … 5) ab, ohne Bilder zu verschachteln.

### 13.8 Bild 1 – Overview (Startbild)

![Bild Overview, Entwurfsansicht](Bilder/hmi_overview.png)

*Entwurfsansicht aus TIA: Messwerte stehen auf 0, übereinanderliegende Objekte sind alle sichtbar.*

| Punkt | Wert |
|---|---|
| Objekte | 124: 16 Linien, 4 Polygone (Strömungspfeile), 1 Rechteck (Tank), 1 Balken (Füllstand), 1 Kreis (CL101), 58 Textfelder, 15 E/A-Felder, 10 symbolische E/A-Felder (M/A), **17 Bibliothekssymbole** (10 Geräte + 7 Handventile) |
| Aufbau | Rohrleitungsschema nach R&I: Tank rechts, obere Leitung mit AP201, untere Leitung mit AP202, senkrechter Strang mit AA201, Rücklauf mit AA203, Ablass mit AA107 |

**Gerätesymbole** (alle 10 gleich aufgebaut: Symbol + Mode-Feld „M/A“ + rotes „!“ + Name):

| Gerät | Symbol (X, Y, Größe) | Farbe über | „!“ sichtbar bei | Klick |
|---|---|---|---|---|
| AA101 | library_4 (1385, 525, 50 × 50, 90°) | Opened | FaultTimeout | pop_AA101 |
| AA102 | library_3 (926, 525, 50 × 50, 90°) | Opened | FaultTimeout | pop_AA102 |
| AA104 | library_1 (770, 325, 50 × 50) | Opened | FaultTimeout | pop_AA104 |
| AA106 | library_2 (120, 325, 50 × 50) | Opened | FaultTimeout | pop_AA106 |
| AA107 | library_5 (ca. 52, 725, 50 × 50, 90°) | Opened | FaultTimeout | pop_AA107 |
| AA201 | library_8 (376, 490, 50 × 50, 90°) | Readback | Fault | pop_AA201 |
| AA202 | library_9 (490, 325, 50 × 50) | Readback | Fault | pop_AA202 |
| AA203 | library_10 (206, 725, 50 × 50, 90°) | Readback | Fault | pop_AA203 |
| AP201 | library_6 (1150, 340, 80 × 80, gespiegelt) | Running | Fault | pop_AP201 |
| AP202 | library_7 (641, 790, 80 × 80, gespiegelt) | Running | Fault | pop_AP202 |

**Messwertanzeigen** (alle nur Ausgabe, Format 999.9): CF204, CT202, CP202, CT203, CF203, CP201, CL201, CT201, CT204, CP203 sowie die Drehzahl-Istwerte AP201/AP202 und die Readbacks AA201 … AA203 – 15 Felder. Der Tank BB001 ist ein Rechteck mit einem **Balken** (CL201, 0 … 100 %). Der Kreis **CL101** ist rot bei `CL101_High = 0` und grün bei 1 (1 = Schalter in Ordnung, passend zu Meldung 29, U-74).

**Handventile** (7 statische Symbole, 40 × 40, grau, Beschriftung „AAxxx (manual)“): AA004, AA007, AA010, AA013, AA014, AA016, AA003 – genau die Ventile im Förderweg.

**Warum so?**
- **Schema statt Liste:** Der Bediener erkennt den Förderweg und sieht auf einen Blick, welche Ventile offen sind (grün) und wo das Wasser fließt. Die Lage der Objekte folgt dem R&I (Förderweg in Kapitel 1).
- **Symbol = Bedienknopf:** Ein Klick auf das Gerät öffnet seine Bedienung. Es gibt keine eigene Gerätebedienung im Bild – das hält das Bild ruhig.
- **„!“ direkt am Gerät:** Eine Störung ist dort sichtbar, wo sie auftritt, nicht nur in der Meldeliste.
- **M/A am Gerät:** Man sieht sofort, ob ein Gerät der Kette gehorcht oder von Hand bedient wird.
- **Handventile nur gezeichnet:** Die SPS hat keine Rückmeldung von ihnen, eine Farbe wäre also gelogen. Sie stehen im Bild, damit der Bediener weiß, welche er vor Ort stellen muss (U-118).
- **AA107 im eigenen Abgang:** Die Leitung 203 teilt sich laut R&I in den Rücklauf (AA203) und den Ablass (AA107). Vorher war AA107 fälschlich in der Rücklaufleitung gezeichnet (U-122).

**Bekannte Schönheitsfehler:** Die Einheiten stehen als „1/min“ und „1/s“ im Bild – gemeint sind l/min und l/s. AA016 ist als „(manual)“ beschriftet, ist laut Projektnotiz aber ein Rückschlagventil (T-31). Weitere Handventile und die Vor-Ort-Manometer CP001/CP003 sollen ergänzt werden (T-31; CP001/CP003 haben kein SPS-Signal).

### 13.9 Bild 2 – Control (Durchflussregler CF204)

![Bild Control, Entwurfsansicht](Bilder/hmi_control.png)

**Anzeigen** (alle Ausgabe, 999.9):

| Beschriftung | Variable | Adresse |
|---|---|---|
| Flow (PV) … l/min | Measurements_CF204_Value | DB1.DBD226 |
| Flow (PV) … % | FlowControl_CF204_PV_Pct | DB13.DBD38 |
| Setpoint … % | FlowControl_CF204_SP | DB13.DBD18 |
| Control error … % | FlowControl_CF204_Error | DB13.DBD42 |
| Controller output … % | FlowControl_CF204_Out | DB13.DBD10 |
| Average (100 val.) … l/min | FlowAverage_CF204_Average | DB15.DBD6 |
| AP202 speed … % | Devices_AP202_SpeedActPct | DB2.DBD142 |
| „CONTROLLER RELEASED“ | FlowControl_CF204_Release | DB13.DBX4.0 |
| „IN TOLERANCE“ | FlowControl_CF204_InTolerance | DB13.DBX14.0 |

**Einstellungen** (Ein/Ausgabe): Setpoint [%] (DB13.DBD18), Gain Kp (DBD26), Integral time Ti [ms] (DBD30, Format 99999 → max. ≈ 100 s), Tolerance [%] (DBD34), PV range max [l/min] (DBD22). Mode als M/A-Anzeige. Tasten **AUTO** (`SetBit`) und **MANUAL** (`ResetBit`) auf `FlowControl_CF204_Auto` (DB13.DBX16.0).

**Trend** „Flow PV and setpoint [%]“: Position 620, 190, Größe 1240 × 620; Zeitachse 300 s mit 100 Punkten; Y-Achse 0 … 100 mit Hilfslinie bei 50; Kurven **Flow PV** (`PV_Pct`, blau) und **Setpoint** (rot), je Echtzeit zyklisch 1 s, 300 Werte; Symbolleiste aus.

**Warum so?**
- **Zweimal „Flow (PV)“:** Derselbe Messwert einmal in l/min (für den Menschen) und einmal in % (so rechnet der Regler, Bezug `PV_Range`). Kein Fehler (U-104).
- **Trend in %:** Istwert und Sollwert haben so dieselbe Achse 0 … 100. Eine zweite Achse wäre schwerer zu lesen.
- **300 s Trendbreite:** Ein Einregelvorgang dauert laut Kette bis zu 120 s plus 15 s Halten – der ganze Vorgang passt in ein Fenster.
- **Average (100 val.):** Pflicht der Aufgabe (Note 5: Ringpuffer 100 Werte, Mittelwert im Bild).
- **Status als Text:** „CONTROLLER RELEASED“ (Regler darf arbeiten, AP202 läuft) und „IN TOLERANCE“ (das Kriterium, auf das Schritt 50 wartet) zeigen die beiden Bedingungen, die man beim Einregeln wissen muss.
- **Parameter am Bildschirm:** Damit der Regler bei der Inbetriebnahme ohne TIA abgestimmt werden kann (Aufgabe: „guter, abgestimmter Regelkreis“). Die Werte sind in DB13 remanent; beim **Laden des DB** gehen sie auf die Startwerte zurück.

### 13.10 Bild 3 – Sequence (Schrittkette)

![Bild Sequence, Entwurfsansicht](Bilder/hmi_sequence.png)

| Bereich | Objekt | Variable / Funktion | Adresse |
|---|---|---|---|
| Sequence control | Step (Zahl + Text aus SequenceSteps) | Sequence_DB_Step | DB14.DBW2 |
| | Error code (Zahl + Text aus SequenceFaults) | Sequence_DB_FaultCode | DB14.DBW16 |
| | SEQUENCE RUNNING / SEQUENCE STOPPED / ERROR (rot) | DispRunning / DispStopped / Fault | DB14.DBX56.1 / 56.2 / 14.2 |
| | START / STOP / ACKNOWLEDGE | Click → SetBit HmiStart / HmiStop / HmiReset | DB14.DBX0.0 / 0.1 / 0.2 |
| Sequence settings | Flow setpoint [%] | FlowSP, Ein/Ausgabe | DB14.DBD18 |
| | Hold time [ms] | HoldTime, Ein/Ausgabe | DB14.DBD22 |
| | Loop mode | LoopMode, Textliste OnOff, Ein/Ausgabe | DB14.DBX0.3 |
| | Time in step [ms] | StepTime, Ausgabe | DB14.DBD10 |
| Devices in automatic | 10 × M/A | `Devices_<Gerät>_AutoMode` | DB2 |
| Hinweis | „Before START – manual valves (on site)“; **OPEN** (grün): AA003, AA004, AA007, AA010, AA013, AA014, AA023; **CLOSE** (rot): AA001, AA008, AA009, AA011, AA012, AA017, AA018, AA019, AA024, AA025 | statische Texte | – |

**Warum so?**
- **Zahl und Text nebeneinander:** Der Text ist für den Bediener, die Zahl für die Fehlersuche und den Vergleich mit dem Programm.
- **Devices in automatic:** Schritt 10 wartet darauf, dass alle zehn Geräte in Auto sind. Hier sieht man sofort, welches fehlt (Fehler 10).
- **Time in step:** zeigt, wie nahe ein Schritt an seiner Zeitgrenze ist.
- **Hinweistext Handventile:** Die Handventile sind für die SPS unsichtbar. Der Text am Ort des START-Knopfs ist die letzte Erinnerung vor dem Start (U-118, T-30). Grün = OPEN, Rot = CLOSE, aufsteigend sortiert.
- **Nicht im Bild:** Zeitgrenzen (TimeoutValves/Pumps/Settle), `SpeedAP201` und die Route-Einstellungen. *Technischer Grund:* Diese Werte legen die Sicherheit und den Förderweg fest und sollen nicht nebenbei am Bildschirm verstellt werden; sie sind nur über DB14 in TIA änderbar.

### 13.11 Bild 4 – Alarms und das Meldesystem

![Bild Alarms, Entwurfsansicht](Bilder/hmi_alarms.png)

**Meldeanzeige `alarmView`:** Position 40, 140, Größe 1840 × 820; Meldeklassen Errors, Warnings, System; Quelle: anstehende und unquittierte Meldungen (kein Archiv); Spalten Nummer, Zeit, Status, Text, Datum, Klasse; sortiert nach Zeit absteigend; Tasten „Info text“ und **Acknowledge**.

**Weg einer Meldung:**

```mermaid
flowchart LR
    U["Ursache<br/>z. B. FB1: FaultTimeout"] --> D1["Bit in DB1 / DB2 / DB14 / DB16"]
    D1 --> F7["FC7 BuildAlarms (OB35, 100 ms)<br/>Wort := 0, dann Bit für Bit"]
    F7 --> W["DB16: Word1, Word2, Word3"]
    W -->|cyclic continuous, 1 s| H["WinCC: 37 Bitmeldungen"]
    H --> V["alarmView im Bild Alarms"]
```

| Punkt | Wert |
|---|---|
| Bitmeldungen | **37** (24 Errors, 13 Warnings), Trigger = Bit eines der drei Wörter |
| Analog-, Controller-Meldungen | keine |
| Meldegruppen, Infotexte, PLC-Quittierung | nicht verwendet |
| Errors | Anzeige „!“, **mit Quittierung**, Hintergrund rot beim Kommen |
| Warnings | ohne Quittierung |
| Statustexte | I = kommend, O = gehend, A = quittiert |
| Archiv | keines → nach Runtime-Neustart sind alle Meldungen weg (U-102) |
| Freie Bits | Word1 Bit 13 … 15, Word3 Bit 8 … 15 |

**Byte-Reihenfolge (wichtig!):** S7 speichert ein Wort „Big Endian“. Bit 0 … 7 des Worts liegen im **zweiten** Byte, Bit 8 … 15 im **ersten**. Für Word1 (DBW0) heißt das: Bit 0 = `DBX1.0`, Bit 8 = `DBX0.0`. Die Trigger-Adressen in WinCC sind so eingetragen (z. B. Meldung 1 = `%DB16.DBX1.0`, Meldung 9 = `%DB16.DBX0.0`) und stimmen vollständig mit FC7 überein.

**Warum Alarmwörter statt einzelner Bits?** *Technischer Grund:*
- **3 Variablen statt 37** – spart PowerTags und Kommunikationslast.
- Die **Logik**, wann eine Meldung kommt (z. B. Meldung 29 bei `NOT CL101_High`, Meldung 37 bei `DpFailCount > 0`), steht in der SPS und ist mit dem Programm testbar.
- Neue Meldungen: Bit in FC7 belegen, Bitmeldung in WinCC anlegen – fertig.

**Warum Errors und Warnings?** Errors brauchen eine **bewusste Reaktion** (Quittierung): Ventil klemmt, Antrieb gestört, Drahtbruch, Trockenlaufgefahr, Kette abgebrochen, PROFIBUS-Ausfall. Warnings sind Hinweise, die von selbst gehen (Grenzwerte H/HH ohne unmittelbare Gefahr, fehlende Pumpenfreigabe).

**Warum keine Selbsthaltung in FC7?** Ist die Ursache weg, ist das Bit weg. Was „gespeichert“ werden muss, macht WinCC über den Quittierstatus. Gegen Flattern an Grenzwerten wirkt die 1-%-Hysterese in FC2/FC3.

**Bekannte Eigenheit (U-126):** Die Warnungen 11 und 12 („start blocked by interlock“) stehen im Stillstand dauernd an, weil ohne offenen Weg keine Pumpenfreigabe besteht. Vorschlag: nur melden, wenn ein Laufbefehl ansteht. Ebenso steht im Stillstand Warnung 24 (CF203 flow very low) an.

**Die 37 Meldungen** stehen in Kapitel 12.3.

### 13.12 Pop-ups (Bedienfenster der Geräte)

Zehn Pop-up-Bilder, eines pro Gerät, in **drei Varianten** – genau passend zu den drei Gerätebausteinen und ihren UDTs.

| Pop-up | Variante | Größe |
|---|---|---|
| pop_AA101, pop_AA102, pop_AA104, pop_AA106, pop_AA107 | Auf/Zu-Ventil (FB1, typValveOnOff) | 420 × 320 |
| pop_AA201, pop_AA202, pop_AA203 | Stellventil (FB2, typValveCtrl) | 400 × 340 |
| pop_AP201, pop_AP202 | Antrieb (FB3, typDrive) | 420 × 400 |

**Aufruf:** im Bild Overview Ereignis **Click** auf das Gerätesymbol → `ShowPopupScreen` (Bildname, X **1000**, Y **600**, Display mode **Toggle**). Zweiter Klick schließt.

#### Variante Auf/Zu-Ventil

![Pop-up Auf/Zu-Ventil, Entwurfsansicht](Bilder/pop_valve.png)

| Objekt | Funktion | Variable (Beispiel AA101) |
|---|---|---|
| Titel | „AA101“ | – |
| OPEN / CLOSED / TRAVELLING | gleiche Position, je sichtbar bei 1 | `Opened` / `Closed` / `Moving` (schließen sich in FB1 gegenseitig aus) |
| Mode | M/A, Ausgabe (Textliste AutoMan) | `AutoMode` |
| AUTO / MANUAL | Click → SetBit | `HmiAuto` / `HmiMan` |
| OPEN / CLOSE | Click → SetBit, **nur sichtbar im Handbetrieb** | `HmiOpen` / `HmiClose`, Sichtbarkeit `ManualMode` |
| „TRAVEL TIME FAULT“ | sichtbar bei 1 | `FaultTimeout` |
| „INTERLOCKED“ | sichtbar bei 1 | `InterlockMissing` |

#### Variante Stellventil

![Pop-up Stellventil, Entwurfsansicht](Bilder/pop_ctrlvalve.png)

| Objekt | Funktion | Modus | Variable (Beispiel AA201) |
|---|---|---|---|
| Setpoint [%] | aktiver Sollwert | Ausgabe | `SP` |
| Position [%] | Readback + Balken | Ausgabe | `Readback` |
| Deviation [%] | SP − Readback | Ausgabe | `Deviation` |
| Mode | M/A | Ausgabe | `AutoMode` |
| Manual SP [%] | Handsollwert, nur im Handbetrieb sichtbar | **Ein/Ausgabe** | `HmiSP` |
| AUTO / MANUAL | Click → SetBit | – | `HmiAuto` / `HmiMan` |
| „VALVE FAULT“ | Readback-Status schlecht oder Abweichung > 5 % länger als 30 s | – | `Fault` |
| „INTERLOCKED“ | sichtbar bei 1 | – | `InterlockMissing` |

#### Variante Antrieb

![Pop-up Antrieb, Entwurfsansicht](Bilder/pop_drive.png)

| Objekt | Funktion | Modus | Variable (Beispiel AP201) |
|---|---|---|---|
| Speed act. / Speed ref. [%] | Ist- und Solldrehzahl + Balken | Ausgabe | `SpeedActPct` / `SpeedRefPct` |
| Mode | M/A | Ausgabe | `AutoMode` |
| Manual speed [%] | nur im Handbetrieb sichtbar | **Ein/Ausgabe** | `HmiSpeed` |
| RUNNING / STOPPED / READY | gleiche Position (140, 182), immer genau einer | – | `Running` / `ShowStopped` / `ShowReady` |
| AUTO / MANUAL | Click → SetBit | – | `HmiAuto` / `HmiMan` |
| START / STOP | Click → SetBit, nur im Handbetrieb | – | `HmiStart` / `HmiStop` |
| RESET FAULT | Click → SetBit, immer sichtbar | – | `HmiReset` (FB3 hält Bit 7 im Steuerwort 1 s) |
| „DRIVE FAULT“ / „INTERLOCKED“ | sichtbar bei 1 | – | `Fault` / `InterlockMissing` |

**Warum Pop-ups?**
- Das Bild Overview bleibt übersichtlich; die Bedienung eines Geräts liegt **direkt über** dem Anlagenbild, ohne Bildwechsel.
- **Drei Varianten wie drei FBs:** Jede Variante zeigt genau die Elemente ihres UDTs. Wer ein Ventil-Pop-up kennt, kennt alle fünf.
- **Hand-Tasten nur im Handbetrieb:** In Auto befiehlt die Kette – eine sichtbare OPEN-Taste würde Wirkung versprechen, die sie nicht hat (FB1 … FB3 ignorieren Handbefehle in Auto, K13).
- **RESET FAULT immer sichtbar:** Eine Antriebsstörung soll man auch in Auto quittieren können.
- **„INTERLOCKED“ sichtbar:** Erklärt, warum ein Befehl nicht ausgeführt wird (Freigabe aus FC6 fehlt) – das spart Fehlersuche.
- **Feste Position 1000 / 600 für alle:** Das größte Pop-up (420 × 400) reicht bis 1420 / 1000 und liegt damit vollständig im 1920 × 1080-Bild; alle Pop-ups erscheinen an derselben Stelle.
- **Toggle:** Derselbe Klick öffnet und schließt – kein eigener Schließen-Knopf nötig.

**Wie die Pop-ups gebaut sind (und das Risiko dabei):** Jedes Pop-up ist eine **eigene Kopie** mit fest eingetragenen Variablen des Geräts – es gibt keine Faceplates mit Schnittstelle. *Technischer Grund / Abwägung:* Kopien sind einfach zu bauen und zu lesen. Der Nachteil zeigte sich am 25.09.2026: In **pop_AA107** schrieben alle Tasten noch auf **AA102**, weil die Kopie nicht vollständig umgestellt war (U-106, korrigiert; dafür wurden vier neue Variablen `Devices_AA107_Hmi…` angelegt). Bei jeder Änderung an einer Variante müssen also alle Kopien gleich nachgezogen und die Variablen geprüft werden.

**Lehre aus der Inbetriebnahme (T-38, 08.10.2026):** Die Tasten in den Pop-ups ließen sich mit der Maus nicht bedienen, weil ein anderes Objekt **darüber** lag. Die Objekt-Reihenfolge (Ebenen) wurde korrigiert; seitdem funktionieren alle Tasten.

### 13.13 Textlisten

| Textliste | Art | Inhalt | verwendet in |
|---|---|---|---|
| AutoMan | Bit | 0 = „M“, 1 = „A“ | Mode-Felder in Overview, Control, Sequence, allen Pop-ups |
| OnOff | Wert | 0 = „OFF“, 1 = „ON“ | Loop mode |
| SequenceSteps | Wert | 0 Idle · 10 Devices to automatic · 20 Opening route · 30 Starting pump AP201 · 40 Starting pump AP202 · 50 Waiting for flow in tolerance · 60 Holding flow · 70 Stopping pump AP202 · 75 Stopping pump AP201 · 80 Closing route · 90 Finished | Schritttext |
| SequenceFaults | Wert | 0 No fault · 10 Devices did not switch to automatic · 20 Route did not open in time · 30 / 40 Pump AP201 / AP202 did not start · 50 Flow did not reach the tolerance band · 70 / 75 Pump AP202 / AP201 did not stop · 80 Route did not close in time · 120 … 160 Device fault / mode change (route opening … holding flow) · 250 / 260 Pump stopped while waiting for / holding flow | Fehlertext |

Grafiklisten: keine.

### 13.14 Benutzerverwaltung und Sicherheit

| Punkt | Stand |
|---|---|
| Benutzer | nur „Administrator“ (Gruppe Administrator group, automatische Abmeldung 5 min) |
| Gruppen | Administrator group (User administration, Monitor, Operate), Users (Operate) |
| Berechtigungen an Bedienobjekten | **keine** – *Authorization* überall leer |
| Folge | jeder kann ohne Anmeldung alles bedienen |
| Vollbild | ein; Task-Umschaltung nicht gesperrt |

**Warum?** Bewusste Entscheidung für den **Testbetrieb** und die Inbetriebnahme (U-110): Während der Inbetriebnahme muss ständig bedient werden, eine Anmeldung würde nur aufhalten. Für einen Endstand wird empfohlen: Bedientasten mit dem Recht *Operate* belegen, Parameter (Regler, Kette) mit einem höheren Recht, Task-Umschaltung sperren.

### 13.15 So ist die HMI entstanden – Änderungsverlauf

| Datum | Nr | Änderung | Grund |
|---|---|---|---|
| 25.09.2026 | U-106 | pop_AA107: Tasten von AA102 auf AA107 umgestellt, 4 neue Variablen | Kopierfehler |
| 26.09.2026 | U-104 | „Flow (PV)“ doppelt – geklärt, kein Fehler | l/min und % |
| 26.09.2026 | U-105 | Tasten im Bild Sequence auf Ereignis **Click** | richtiges Bedienereignis |
| 26.09.2026 | U-107 | Manual SP / Manual speed eingebbar, Istwerte nur Ausgabe | Aufgabe A2: alle Aktoren bedienbar |
| 26.09.2026 | U-108 | Mode-Feld pop_AA201 nur Ausgabe | Betriebsart nur über AUTO/MANUAL |
| 26.09.2026 | U-109 | exklusive Statustexte (ShowReady/ShowStopped, DispRunning/DispStopped) | Texte überlagerten sich |
| 26.09.2026 | U-111 | „Only master on the bus“ aus | CPU ist auch Master am MPI |
| 26.09.2026 | U-74 | CL101-Kreis: 1 = grün (Schalter OK), Meldung 29 invertiert | Kursvorgabe K8 |
| 26.09.2026 | U-112 | Farbbereiche Stellventile 0 / 1 … 110 | 100,x % blieb sonst grau |
| 26.09.2026 | U-118 | 7 Handventile im Overview, Hinweistext im Bild Sequence | Bediener muss sie stellen (K17) |
| 26.09.2026 | U-122 | AA107 als Ablass in eigenen Abgang | wie R&I |
| 26.09.2026 | U-123 | Textliste SequenceFaults 120 … 160, 250, 260 ergänzt | neue FaultCodes in FB5 |
| 26.09.2026 | T-20 | Meldung 37, Meldungen 6–8 neu, „VALVE FAULT“, Vollbild | PROFIBUS-Diagnose, FB2-Abweichung |
| 08.10.2026 | T-30 | Hinweistext Handventile neu sortiert (OPEN/CLOSE aufsteigend) | Lesbarkeit |
| 08.10.2026 | T-37 | Farbanimation auf Vordergrundfarbe | Symbole wurden nicht grün |
| 08.10.2026 | T-38 | Objektreihenfolge in den Pop-ups korrigiert | Tasten waren verdeckt |
| 09.10.2026 | – | HMI-Druck bestätigt Hinweistext und Textlisten | – |

### 13.16 Offene Punkte und Verbesserungen an der HMI

| Nr | Punkt | Vorschlag |
|---|---|---|
| U-117 / T-28 | Antriebsleistung CE201/CE202 (kW) wird nicht angezeigt; Aufgabe A3 verlangt alle Eingänge im Bild | PZD3 … 6 der Antriebe lesen (zurückgestellt) |
| U-110 | keine Benutzerverwaltung | für Endstand Rechte vergeben (13.14) |
| U-50 | CP 5711: MPI projektiert, Zuweisung CP5711(PROFIBUS) | am HMI-PC prüfen |
| U-51 | Lizenz für 150 PowerTags | Automation License Manager prüfen |
| U-54 | „Date of last download“ leer | beim Laden prüfen |
| T-37 | Grün zur Laufzeit noch nicht gesehen | Online-Test |
| T-31 | Overview erweitern (weitere Handventile, CP001/CP003 als Symbole) | ohne SPS-Signal nur gezeichnet |
| U-126 | Warnungen 11/12 dauernd im Stillstand | in FC7 nur bei Laufwunsch melden |
| – | Einheiten „1/min“, „1/s“ | auf „l/min“, „l/s“ ändern |
| – | AA016 als „(manual)“ beschriftet, ist Rückschlagventil | Beschriftung anpassen |
| – | `StepTime` kann nach STOP/Fehler kurz falsch sein (Befund B-1, Kapitel 17) | FB5 korrigieren |

### 13.17 Checkliste: Änderungen an HMI oder DB sicher machen

1. **DB-Aufbau nicht verschieben.** Neue Elemente in DB2/DB13/DB14 nur **hinten** anfügen oder in Instanz-DBs legen. Sonst alle betroffenen HMI-Adressen neu prüfen.
2. **Neue Variable:** absolut adressieren, Name nach Schema `DB_Element_Unterelement`, Erfassung 1 s, Modus *Cyclic in operation* (bei Meldetriggern *Cyclic continuous*).
3. **Neue Taste:** Ereignis *Click* → `SetBit`; im Baustein auswerten und **am Ende des Aufrufs löschen**.
4. **Neuer Zustandstext an gleicher Stelle wie andere:** exklusives Hilfsbit in der SPS bilden.
5. **Neue Meldung:** freies Bit in FC7 belegen (Word1 Bit 13 … 15, Word3 Bit 8 … 15), Bitmeldung mit richtiger Byte-Adresse anlegen (Bit 0 … 7 → zweites Byte!), Klasse Errors oder Warnings wählen.
6. **Neuer FaultCode / Schritt in FB5:** Textliste SequenceFaults bzw. SequenceSteps ergänzen.
7. **Pop-up kopiert:** **jede** Variable der Kopie auf das neue Gerät umstellen (Lehre aus U-106), Ebenenreihenfolge prüfen (T-38).
8. **PowerTags** nach dem Übersetzen ansehen (Lizenzgrenze).
9. Runtime laden und **online** prüfen: Farben, Sichtbarkeiten, Tasten.

### 13.18 Alle HMI-Variablen (156)

**DB1 Measurements (11)** – alle Real außer CL101_High:

| Variable | Adresse | Variable | Adresse |
|---|---|---|---|
| Measurements_CF203_Value | DB1.DBD2 | Measurements_CT203_Value | DB1.DBD162 |
| Measurements_CL201_Value | DB1.DBD34 | Measurements_CT204_Value | DB1.DBD194 |
| Measurements_CP201_Value | DB1.DBD66 | Measurements_CL101_High (Bool) | DB1.DBX224.0 |
| Measurements_CT201_Value | DB1.DBD98 | Measurements_CF204_Value | DB1.DBD226 |
| Measurements_CT202_Value | DB1.DBD130 | Measurements_CP202_Value | DB1.DBD250 |
| | | Measurements_CP203_Value | DB1.DBD274 |

**DB13 FlowControl_CF204 (11):** Release DBX4.0 · Out DBD10 · InTolerance DBX14.0 · Auto DBX16.0 · SP DBD18 · PV_Range DBD22 · Gain DBD26 · Ti (Time) DBD30 · Tolerance DBD34 · PV_Pct DBD38 · Error DBD42.

**DB15 FlowAverage_CF204 (1):** Average DBD6.

**DB14 Sequence_DB (13):** HmiStart DBX0.0 · HmiStop DBX0.1 · HmiReset DBX0.2 · LoopMode DBX0.3 · Step (Int) DBW2 · StepTime (Time) DBD10 · Active DBX14.0 · Fault DBX14.2 · FaultCode (Int) DBW16 · FlowSP DBD18 · HoldTime (Time) DBD22 · DispRunning DBX56.1 · DispStopped DBX56.2.

**DB16 HmiAlarms (3):** Word1 DBW0 · Word2 DBW2 · Word3 DBW4 (alle *Cyclic continuous*).

**DB2 Devices – Auf/Zu-Ventile (je 11, AA107 hat ebenfalls 11):** Basis-Offset b = 0 (AA101), 2 (AA102), 4 (AA104), 6 (AA106), 8 (AA107).

| Element | Adresse | Element | Adresse |
|---|---|---|---|
| AutoMode | DBX b.3 | Opened | DBX (b+1).2 |
| HmiAuto | DBX b.4 | Closed | DBX (b+1).3 |
| HmiMan | DBX b.5 | Moving | DBX (b+1).4 |
| HmiOpen | DBX b.6 | FaultTimeout | DBX (b+1).5 |
| HmiClose | DBX b.7 | ManualMode | DBX (b+1).6 |
| | | InterlockMissing | DBX (b+1).7 |

Beispiel AA104 (b = 4): `HmiOpen` = DB2.DBX4.6, `Opened` = DB2.DBX5.2.

**DB2 Devices – Stellventile (je 10):** b = 10 (AA201), 40 (AA202), 70 (AA203).

| Element | Adresse | Element | Adresse |
|---|---|---|---|
| SP (Real) | DBD b | HmiSP (Real) | DBD b+14 |
| Readback (Real) | DBD b+6 | Deviation (Real) | DBD b+24 |
| AutoMode | DBX (b+13).0 | Fault | DBX (b+28).0 |
| HmiAuto | DBX (b+13).1 | ManualMode | DBX (b+28).1 |
| HmiMan | DBX (b+13).2 | InterlockMissing | DBX (b+28).2 |

**DB2 Devices – Antriebe (je 16):** b = 100 (AP201), 130 (AP202).

| Element | Adresse | Element | Adresse |
|---|---|---|---|
| SpeedRefPct (Real) | DBD b+8 | Running | DBX (b+28).1 |
| SpeedActPct (Real) | DBD b+12 | Ready | DBX (b+28).2 |
| AutoMode | DBX (b+16).0 | Fault | DBX (b+28).3 |
| HmiAuto | DBX (b+16).1 | ManualMode | DBX (b+28).4 |
| HmiMan | DBX (b+16).2 | InterlockMissing | DBX (b+28).5 |
| HmiStart | DBX (b+16).3 | HmiReset | DBX (b+28).6 |
| HmiStop | DBX (b+16).4 | ShowReady | DBX (b+28).7 |
| HmiSpeed (Real) | DBD b+18 | ShowStopped | DBX (b+29).0 |

Summe DB2: 5 × 11 + 3 × 10 + 2 × 16 = **117**. Gesamt: 117 + 13 + 11 + 11 + 3 + 1 = **156**.

### 13.19 Nachbau in TIA Portal V16 – Reihenfolge

Für jemanden, der die HMI neu aufbauen oder verstehen will, wie sie entstanden ist:

1. **Gerät anlegen:** PC-Station mit WinCC RT Advanced und CP 5711; in der Netzsicht CP 5711 an MPI_1 (Adresse 0) mit der CPU (Adresse 2) verbinden → Verbindung HMI_Connection_1 entsteht.
2. **Runtime settings:** Startbild Overview, 1920 × 1080, Vollbild, Dienste aus, Sprache English, Tag settings „.“ → „_“.
3. **Variablen:** In der Default tag table je SPS-Element eine Variable mit Verbindung HMI_Connection_1 und absoluter Adresse anlegen (bei S7-300 vorgegeben), Erfassungszyklus 1 s; Alarmwörter auf *Cyclic continuous*.
4. **Textlisten:** AutoMan, OnOff, SequenceSteps, SequenceFaults.
5. **Vorlage Template_Main:** Kopfzeile, vier Tasten mit Ereignis Click → `ActivateScreen`.
6. **Bilder anlegen** (Overview, Control, Sequence, Alarms) mit Vorlage Template_Main.
7. **Overview zeichnen:** Linien nach R&I, Bibliothekssymbole für Ventile und Pumpen; je Symbol Animation *Appearance* (Vordergrundfarbe grau/grün), Ereignis Click → `ShowPopupScreen` (X 1000, Y 600, Toggle); „!“-Text mit Sichtbarkeit; M/A als symbolisches E/A-Feld; Messwert-E/A-Felder; Tank als Rechteck mit Balken; CL101-Kreis mit Farbanimation.
8. **Pop-ups:** eine Variante je Gerätetyp bauen, testen, dann kopieren und **alle** Variablen umstellen; Sichtbarkeiten (ManualMode, InterlockMissing, Statusbits); Ebenen prüfen.
9. **Control:** E/A-Felder, AUTO (`SetBit`) / MANUAL (`ResetBit`), Trendanzeige mit zwei Kurven.
10. **Sequence:** Felder, symbolische E/A-Felder mit Textlisten, drei Statustexte übereinander mit Sichtbarkeit, START/STOP/ACKNOWLEDGE, Hinweistext.
11. **Meldungen:** Meldeklassen Errors (mit Quittierung) und Warnings; 37 Bitmeldungen mit Trigger-Variable HmiAlarms_WordX und Bitnummer.
12. **Alarms:** Meldeanzeige mit den Klassen Errors, Warnings, System.
13. **Übersetzen, laden, online testen** (13.17 Punkt 9).

---

## 14. Zeitverhalten – Zeitstrahl

![Grafik 10 – Zeitstrahl](Grafiken/10_Zeitstrahl.svg)

### 14.1 Anlauf und Zyklen

`STOP → RUN-Befehl → Anlauf (System) → OB100 (NW1 … NW5) → Ausgänge frei, DP-Master „Operate“ → RUN, t = 0 → erster OB1-Zyklus (wenige ms) → erster OB35 (≤ 100 ms) → danach OB1 laufend, OB35 alle 100 ms, OB86 bei Ereignis`

### 14.2 Schrittkette (Worst-Case-Zeitachse aus den Timeouts)

| Schritt | Dauer (Maximum) | kumuliert | endet früher, wenn … |
|---|---|---|---|
| 10 Geräte → Auto | 5 s | 5 s | alle Geräte in Auto |
| 20 Weg öffnen | 30 s | 35 s | alle Weg-Ventile offen (Laufzeit je Ventil ≤ 15 s) |
| 30 AP201 starten | 20 s | 55 s | AP201 läuft |
| 40 AP202 starten | 20 s | 75 s | AP202 läuft |
| 50 Toleranzband | 120 s | 195 s | Durchfluss im Band (±2 %) |
| 60 Halten | **15 s (fest)** | 210 s | HoldTime erreicht |
| 70 AP202 stoppen | 20 s | 230 s | AP202 steht |
| 75 AP201 stoppen | 20 s | 250 s | AP201 steht |
| 80 Weg schließen | 30 s | 280 s | alle Auf/Zu-Ventile zu |

Nur Schritt 60 dauert immer so lang; alle anderen Zeiten sind Timeouts gegen hängende Geräte.

**Typischer Lauf (Simulationsmodell, Projektwerte):** gut 90 s von START bis zurück in Schritt 0; Schritte 10 … 40 zusammen rund 5 s, Schritt 50 (Einregeln) knapp 60 s, Schritt 60 genau 15 s, Abschalten 70 … 80 rund 14 s. Die Hydraulik des Modells ist vereinfacht – an der Anlage messen *(online prüfen)*. Die 280 s sind keine echte Obergrenze (Befund B-2).

### 14.3 Zeitparameter im System

| Zeit | Bedeutung | Wo |
|---|---|---|
| 100 ms | OB35-Takt, Reglerabtastzeit, ein FB6-Wert je Aufruf | OB35, FB4, FB6 |
| 150 ms | Zykluszeitüberwachung | CPU |
| 10 s | Ringpuffer (100 × 100 ms) | FB6 |
| 1 s | Quittierung Antrieb: Bit 7 gehalten | FB3 |
| 15 s | TravelTime Auf/Zu-Ventil | FB1 |
| 5 s / 30 s / 20 s / 120 s / 15 s | Timeouts und Haltezeit der Kette | FB5 |
| 30 s | DevDelay Stellventil-Abweichung (> 5 %) | FB2 |
| 5000 ms | PROFIBUS-Watchdog | PROFIBUS_1 |
| 65 s / 10 s | Fertigmeldung Baugruppen / Parameterübertragung | CPU |
| 1 s | HMI-Erfassungszyklus | WinCC |

---

---

## 15. Bedienung Schritt für Schritt

### 15.1 Vorbereitung (vor Ort)

1. Handventile einstellen (Hinweis im Bild Sequence): **offen** AA003, AA004, AA007, AA010, AA013, AA014, AA023; **zu** AA001, AA008, AA009, AA011, AA012, AA017, AA018, AA019, AA024, AA025.
2. Antriebe: STO-Kreis (Not-Halt) geschlossen. *(Stand 08.10.2026: bei AP202 war Fault 5091 „Safe torque off“ offen – Hardware, kein Programmfehler.)*
3. CPU in RUN (Anlauf läuft sofort, Kapitel 5). HMI-Verbindung: PC-Adapter, TIA nicht gleichzeitig online.
4. Im Bild Alarms prüfen, dass keine Störung ansteht; Fehler mit ACKNOWLEDGE quittieren.

### 15.2 Automatikbetrieb (Umwälzbetrieb)

1. Im Bild **Sequence** Einstellungen prüfen: Flow setpoint (z. B. 50 %), Hold time (z. B. 15 s), Loop mode.
2. **START** drücken. Schritt 10: alle Geräte wechseln automatisch auf AUTO („A“ in allen Feldern).
3. Schritt 20 – 40: Weg öffnet, AP201 läuft mit 60 %, AP202 startet; der Regler übernimmt die Drehzahl von AP202.
4. Schritt 50 – 60: Durchfluss läuft ins Toleranzband (IN TOLERANCE im Bild Control), Haltezeit.
5. Schritt 70 – 80: AP202 aus, AP201 aus, Weg schließt, Schritt 90 → Idle (bzw. mit Loop mode weiter bei Schritt 20).
6. **STOP** in Schritt 10 … 60: geordnetes Abschalten über Schritt 70.
7. Bei Fehler: Fehlercode und Text im Bild Sequence, Meldung 13 im Bild Alarms. Ursache beseitigen, **ACKNOWLEDGE**, danach erneut START.

### 15.3 Handbetrieb eines Geräts

1. Im Bild **Overview** auf das Gerätesymbol klicken → Pop-up.
2. **MANUAL** drücken (Mode zeigt „M“). Eine Kette im Lauf bricht dabei mit Fehler 100 + Schritt ab, weil das Gerät nicht mehr in Auto ist.
3. Ventil: **OPEN** / **CLOSE**. Stellventil: **Manual SP** eingeben. Pumpe: **Manual speed** eingeben, **START** / **STOP**; **RESET FAULT** quittiert einen Antriebsfehler (Bit 7 für 1 s).
4. Die Verriegelung gilt weiter (Ventil bleibt zu, Pumpe läuft nicht, solange die Freigabe fehlt).
5. **AUTO** gibt das Gerät wieder an die Schrittkette.

### 15.4 Reglerbetrieb außerhalb der Kette

Im Bild **Control** Sollwert und Parameter eingeben, **AUTO** drücken – AP202 wird in Automatik gesetzt und läuft, solange AP201 läuft; der Regler hält den Durchfluss. **MANUAL** nimmt den Regler wieder zurück (stoßfrei).

---

---

## 16. Fehlersuche

**Grundregel:** Erst Code bzw. Meldung lesen, Ursache beheben, **dann** ACKNOWLEDGE – sonst kommt der Fehler sofort wieder. ACKNOWLEDGE im Bild Sequence wirkt nur in Schritt 0 und löscht nur den Fehler der Kette; Meldungen im Bild Alarms werden dort quittiert.

### 16.1 Fehlercodes der Schrittkette

| Code | Bedeutung | Mögliche Ursachen | Prüfen | Danach |
|---|---|---|---|---|
| 10 | Geräte nicht in 5 s auf Auto | gleichzeitig MANUAL gedrückt | Bild Sequence: alle zehn „A“? | Kette schon in 0 → ACK, START |
| 20 | Weg nicht in 30 s offen | Ventil klemmt / keine Luft, Endlage defekt, AS-i | Meldung 1 … 5, Pop-up, I0.2/I0.3 online | Kette schließt Weg (80) → ACK, START |
| 30 | AP201 startet nicht | Freigabe fehlt (Warnung 11: Tank leer, AA102 nicht offen, AA201/AA203 ≤ 5 %), Antriebsstörung, STO | Pop-up: INTERLOCKED / DRIVE FAULT | Freigabe herstellen bzw. RESET FAULT |
| 40 | AP202 startet nicht | Freigabe fehlt (Warnung 12: AP201 läuft nicht …), **Fault 5091 Safe torque off** | Pop-up, Anzeige Umrichter | STO-Kreis schließen, RESET FAULT |
| 50 | Durchfluss nicht in 120 s im Band | Sollwert nicht erreichbar (Handventil zu, AP202 am Anschlag), Regler zu langsam, CF204-Bereich (U-85) | Bild Control: Trend, AP202 speed | Ursache beheben oder Sollwert senken |
| 70 / 75 | Pumpe stoppt nicht in 20 s | Auslauframpe zu lang, Rückmeldung hängt; **oder Befund B-1** (falscher Fehler nach STOP) | Pop-up RUNNING/STOPPED; lief der Schritt vor STOP > 20 s? | Kette fährt trotzdem bis 0 |
| 80 | Weg nicht in 30 s zu | Ventil klemmt | Meldung 1 … 5 | Ventil prüfen |
| 120 … 160 | Gerät nicht mehr in Auto oder Gerätefehler (100 + Schritt) | MANUAL gedrückt, VALVE FAULT, DRIVE FAULT | M/A-Felder, Meldungen 6 … 10 | Gerät auf AUTO, ACK, START |
| 250 / 260 | Pumpe steht in Schritt 50/60 (200 + Schritt) | Freigabe weg (z. B. Tank zu leer), Umrichter abgeschaltet | CL201, Meldung 21, Pop-ups | Ursache beheben |

### 16.2 Beobachtungen am Bildschirm und an Geräten

| Beobachtung | Ursache | Abhilfe |
|---|---|---|
| START tut nichts | Fehler steht an (ERROR) oder Kette läuft schon | erst ACKNOWLEDGE in Schritt 0 |
| Werte „####“, alles grau | MPI-Verbindung weg, TIA über denselben Adapter online, U-50 | TIA offline, Adapter prüfen, Runtime neu starten |
| Warnungen 11/12 stehen immer | normal im Stillstand (U-126) | nichts |
| Meldung 29 / CL101 rot | Hochstand oder Schalterfehler (1 = OK) | Füllstand, I124.0 prüfen |
| Meldung 37 | PROFIBUS-Teilnehmer ausgefallen | Diagnosepuffer (OB86) zeigt Adresse; Stecker, Kabel, Abschluss, Spannung |
| Meldungen 30 … 32 | PA-Status BAD | Koppler, Speisung, Gerät |
| TRAVEL TIME FAULT | Endlage nicht in 15 s oder beide Endlagen gleichzeitig | Ventil, Endlagen; quittiert sich beim nächsten Fahrbefehl selbst (U-92) |
| VALVE FAULT | Readback-Status schlecht oder Abweichung > 5 % länger als 30 s | Stellungsregler, PA |
| Pumpe läuft in Hand nicht | INTERLOCKED (Freigabe gilt auch in Hand), DRIVE FAULT, nicht READY | Freigabe, RESET FAULT, STO |
| CT203 zeigt 0 | gewollt, Fühler nicht angeschlossen (T-36) | FC5 zurückbauen, sobald angeschlossen |
| Ventile öffnen nach STOP → RUN | gewollt (U-130), Handbefehle remanent | vorher von Hand schließen |
| Taste im Pop-up reagiert nicht | Objekt darüber (war T-38) | Ebenenreihenfolge prüfen |

**Werkzeuge:** Bildschirm (Schritt, Code, Zeit im Schritt, Meldungen, Pop-ups) · TIA online (Bausteine beobachten, Beobachtungstabelle, Diagnosepuffer) · vor Ort (Handventile, Endlagen, Umrichteranzeige, STO-Kreis, LEDs an Gateway und Koppler).

---
## 17. Stand und offene Punkte

### 17.1 Abgleich mit der Aufgabe (Stand 09.10.2026)

| Nr | Anforderung | Stand | |
|---|---|---|---|
| A1 | SPS-Konfiguration, Programm, Bedienbild | PLC_1, HMI_RT_1 | ✔ |
| A2 | Alle Aktoren bedienbar | 10 Pop-ups, Sollwerte und Drehzahlen eingebbar | ✔ |
| A3 | Alle Eingänge im Bedienbild | außer Antriebsleistung CE201/CE202 (U-117) | ⚠ |
| A4 | Bedienbild informativ, klar, sicher | Vollbild, exklusive Texte, Handventil-Hinweis; keine Benutzerverwaltung (U-110) | ⚠ |
| A5 | Risiken, Verriegelungen | FC6: Trockenlauf, Weg offen, AP202 nur mit AP201 | ✔ |
| A6 | AP201 läuft, wenn AP202 läuft | FC6 + Abschaltreihenfolge FB5 | ✔ |
| A7 | Skalierung in FC/FB, gemeinsamer DB | FC2 + FC3, DB1 (begründet, U-121) | ✔ |
| A8 | Regelkreis CF204 → AP202 | FB4 / CONT_C | ✔ |
| A9 | Best practices | UDTs, FB je Gerätetyp, SCL | ✔ |
| A10 | Programm funktionsfähig | läuft (seit 09.10. ohne M0.2); Kette/Regler online offen | ⚠ |

| Note | Kriterium | Stand | |
|---|---|---|---|
| 1 | Keine Busfehler | Busparameter (U-115), Koppler-Tempo (U-116) | ⚠ |
| 2 | Alles bedienbar, Messwerte richtig | Messwerte 08.10. ✔; CF204-Bereich (U-85), CT203 aus | ⚠ |
| 3 | Geräte-FBs, Skalier-FCs, globale und Instanz-DBs | vorhanden | ✔ |
| 3 | Alles funktioniert, Automatik, Regelkreis | Online-Test offen, AP202 STO | ⚠ |
| 4 | SCL, gute Sequenz, A/M für alle Aktoren | vorhanden; Befund B-1 | ⚠ |
| 5 | Ringpuffer + Mittelwert im Bild, Trend, Meldungen, indirekte Adressierung, UDTs, HMI-Hilfen | vorhanden | ✔ |
| 5 | Abgestimmter Regelkreis | Gain 1,0 / Ti 10 s, Abstimmung nicht dokumentiert | ⚠ |

Kursanleitung K1 … K19: alle erfüllt außer **K9** (Busparameter Tslot 100 / Max. Tsdr 60 statt 300 / 150, U-115).

**Inbetriebnahme 08./09.10.2026:** ✔ HMI-Verbindung, Messwerte, Auf/Zu- und Stellventile von Hand, AP201 von Hand, Pop-up-Tasten. ✘ AP202: Fault 5091 *Safe torque off* (STO-Kreis offen, Hardware). Offen: Kette komplett, Fehlercodes 1xx/2xx, Regler abstimmen, PROFIBUS-Stecker-Test (Meldung 37), Farben Overview zur Laufzeit, CT204 nach Korrektur.

### 17.2 Befunde aus dieser Dokumentation

**B-1 – Falscher Fehler 70 nach STOP (FB5).** FB5 berechnet `StepTime` am Anfang des Aufrufs und setzt `StepStart` erst am Ende neu. STOP (und die Überwachungen 1xx/2xx) setzen `Step := 70` **vor** der CASE-Anweisung; im selben Zyklus prüft Schritt 70 dann mit der Zeit des **vorigen** Schritts. War dieser länger als 20 s, kommt sofort Fehlercode 70. Das passiert auch mit Projektwerten: STOP, wenn Schritt 50 seit mehr als 20 s auf das Band wartet (im Modell nachgestellt: STOP nach 25 s in Schritt 50 → Schritt 75, Fehler 70).
Folgen: AP202 und AP201 bekommen **gleichzeitig** den Stoppbefehl; ein ursprünglicher Code 1xx/2xx wird mit 70 überschrieben; der Text führt auf eine falsche Spur. Die Anlage fährt trotzdem herunter (75 → 80 → 0). Abhilfe – direkt vor `CASE`:

```pascal
IF #Step <> #StepPrev THEN
  #StepStart := #now;
  #StepPrev  := #Step;
END_IF;
#StepTime := #now - #StepStart;   // direkt vor CASE #Step OF
```

**B-2 – Pendeln 50 ⇄ 60.** Fällt der Durchfluss in Schritt 60 kurz aus dem Band, springt die Kette nach 50, und die 120 s beginnen neu. Pendelt der Durchfluss um die Bandgrenze, endet die Kette nie und meldet keinen Fehler. Vorschlag: Zeitgrenze über 50 und 60 gemeinsam führen oder „aus dem Band“ verzögert werten.

Beide Befunde stammen aus der Code-Analyse und dem Simulationsmodell, sind **online noch nicht bestätigt**.

### 17.3 Offene Punkte

| Nr | Bereich | Punkt | Nächster Schritt |
|---|---|---|---|
| B-1 | Programm | FB5 StepTime (17.2) | Code ändern |
| B-2 | Programm | FB5 50 ⇄ 60 (17.2) | Zeitgrenze gemeinsam führen |
| STO | vor Ort | AP202 Fault 5091 | STO-Kreis schließen, dann AP202 und Kette testen |
| U-116 | Bus | DP/PA-Koppler: Geräteliste SK1 (93,75 kbit/s), Projekt 1,5 Mbit/s | Typenschild prüfen |
| U-115 / T-14 | Bus | Tslot 100 / Max. Tsdr 60 statt 300 / 150 | zurückgestellt |
| U-83 | Bus | AP201 (Adresse 19) vor Ort prüfen | PPO-4, 1,5 Mbit/s kontrollieren |
| U-125 | Programm | Datenkonsistenz: 5- und 12-Byte-Bereiche mit einzelnen `:P`-Zugriffen; Siemens empfiehlt SFC14/15 | online: kein OB122, plausible Werte |
| U-85 / U-87 | Messung | CF204-Messbereich unbekannt; Sollwert 50 % = 50 l/min = LimitH | Bereich ablesen, PV_Range und LimitH anpassen |
| U-120 | Messung | Trockenlaufschutz nur über CL201 („Too short sensor“) | LL zum Sensorbereich passend wählen |
| T-36 | Programm | CT203 abgeschaltet | FC5 zurückbauen |
| U-129 / T-41 | Programm | OB100 NW3: veralteter Titel | Titel ändern |
| U-126 | Programm/HMI | Warnungen 11/12 im Stillstand | nur bei Laufwunsch melden |
| U-93 | Programm | DB1-Startwerte 0 (FC4 läuft in jedem Anlauf) | nach STOP → RUN prüfen |
| U-35, U-28 | Bus | Failsafe-Timeout-Einheit; CP202/203 AI OUT_2 | Handbuch / Geräteparameter |
| HMI | HMI | U-117, U-110, U-50, U-51, U-54, T-37, T-31 | siehe Kapitel 13.16 |

**Bewusste Entscheidungen (keine Fehler):** U-130 kein Wiederanlauf-Merker · U-67 Auf/Zu-Ventile ohne Verriegelung · U-64 FC7 im OB35 · U-68 SeqAutoReq/SeqManReq ungenutzt · U-92 FaultTimeout selbstquittierend · U-102 kein Meldearchiv · U-121 FC2 + FC3 · U-29/U-33/U-36 ungenutzte Module und PZD3 … 6 bleiben.

---
## 18. Anhang

### 18.1 Datentypen (UDT)

**typAI** (32 Byte) – verdrahtete Messung: `Raw` Int (0.0), `Value` Real (2.0), `RangeMin` (6.0), `RangeMax` (10.0), `LimitHH` (14.0), `LimitH` (18.0), `LimitL` (22.0), `LimitLL` (26.0), `AlarmHH` (30.0), `AlarmH` (30.1), `AlarmL` (30.2), `AlarmLL` (30.3), `Fault` (30.4).

**typAI_PA** (24 Byte) – PA-Messung: `Value` Real (0.0), `Status` Byte (4.0), `Good` Bool (5.0), `LimitHH` (6.0), `LimitH` (10.0), `LimitL` (14.0), `LimitLL` (18.0), `AlarmHH` (22.0), `AlarmH` (22.1), `AlarmL` (22.2), `AlarmLL` (22.3), `Fault` (22.4).

**typValveOnOff** (2 Byte):

| Bit | Element | Bedeutung |
|---|---|---|
| 0.0 | CmdOpen | Ausgang zum AS-i-Slave |
| 0.1 / 0.2 | LS_Open / LS_Closed | Endlagen |
| 0.3 | AutoMode | TRUE = Kette, FALSE = Bediener |
| 0.4 – 0.7 | HmiAuto, HmiMan, HmiOpen, HmiClose | Bedienertaster |
| 1.0 | SeqOpen | Befehl der Kette |
| 1.1 | Interlock | TRUE = Öffnen erlaubt |
| 1.2 – 1.4 | Opened, Closed, Moving | Zustand |
| 1.5 | FaultTimeout | Endlage nicht in der Stellzeit erreicht |
| 1.6 / 1.7 | ManualMode, InterlockMissing | invertiert für das HMI |

**typValveCtrl** (30 Byte): `SP` Real (0.0), `SP_Status` Byte (4.0), `Readback` Real (6.0), `RB_Status` (10.0), `PosD` (11.0), `PosD_Status` (12.0), `AutoMode` (13.0), `HmiAuto` (13.1), `HmiMan` (13.2), `HmiSP` Real (14.0), `SeqSP` Real (18.0), `Interlock` (22.0), `Deviation` Real (24.0), `Fault` (28.0), `ManualMode` (28.1), `InterlockMissing` (28.2).

**typDrive** (30 Byte): `CtrlWord` Word (0.0), `SpeedRef` Int (2.0), `StatusWord` Word (4.0), `SpeedAct` Int (6.0), `SpeedRefPct` Real (8.0), `SpeedActPct` Real (12.0), `AutoMode` (16.0), `HmiAuto` (16.1), `HmiMan` (16.2), `HmiStart` (16.3), `HmiStop` (16.4), `HmiSpeed` Real (18.0), `SeqStart` (22.0), `SeqSpeed` Real (24.0), `Interlock` (28.0), `Running` (28.1), `Ready` (28.2), `Fault` (28.3), `ManualMode` (28.4), `InterlockMissing` (28.5), `HmiReset` (28.6), `ShowReady` (28.7), `ShowStopped` (29.0).

### 18.2 DB2 Devices – Offsets

| Gerät | Typ | Offset |
|---|---|---|
| AA101 / AA102 / AA104 / AA106 / AA107 | typValveOnOff | 0 / 2 / 4 / 6 / 8 |
| AA201 / AA202 / AA203 | typValveCtrl | 10 / 40 / 70 |
| AP201 / AP202 | typDrive | 100 / 130 |

### 18.3 Instanz-DBs

| DB | Name | Baustein |
|---|---|---|
| DB3 – DB7 | ValveOnOff_AA101 … AA107 | FB1 |
| DB8 – DB10 | ValveCtrl_AA201 … AA203 | FB2 |
| DB11 / DB12 | Drive_AP201 / Drive_AP202 | FB3 |
| DB13 | FlowControl_CF204 | FB4 (mit FB41 CONT_C) |
| DB14 | Sequence_DB | FB5 |
| DB15 | FlowAverage_CF204 | FB6 |

### 18.4 Änderungen seit der ersten Dokumentation (26.09.2026 → 09.10.2026)

| Änderung | Wirkung |
|---|---|
| M0.2 „CommissioningRelease“ entfernt; OB1/OB35 ohne Bedingung; OB100 mit 5 NW | Programm läuft nach STOP → RUN sofort |
| FB3: gespeicherter Handstart `ManRun`, Quittierung 1 s | stabiles Handstart-Verhalten, kein Selbstanlauf |
| OB100 NW4/5: `R ManRun` | Pumpen laufen nach Anlauf nicht von selbst |
| FB5: `cmdRoute` bis Schritt 75 | Weg bleibt offen, bis beide Pumpen aus sind |
| FC6: Weg-Prüfung über Readback > 5 % | Pumpenfreigabe nur bei wirklich offenen Stellventilen |
| FC2/FC3/FC7/FB2/FB3: Bitmasken binär (`WORD#2#…`, `BYTE#2#…`) | bessere Lesbarkeit, keine Funktionsänderung |
| FC5: CT203 abgeschaltet, CT203/CT204 Zuordnung korrigiert | Fühler nicht angeschlossen; Fehler T-40 behoben |

### 18.5 Glossar

| Begriff | Bedeutung |
|---|---|
| OB | Organisationsbaustein (Einstieg in das Programm) |
| FC / FB | Funktion / Funktionsbaustein (mit Instanz-DB) |
| `:P` | direkter Peripheriezugriff statt Prozessabbild |
| NAMUR NE43 | Signalbereich 3,6 … 21 mA, außerhalb = Sensor-/Leitungsfehler |
| PA | PROFIBUS PA, Messgeräteprofil mit Wert + Statusbyte |
| PPO-04 | Antriebstelegramm: 6 Prozessdatenworte (PZD) |
| PZD | Prozessdatenwort (PZD1 Steuer-/Statuswort, PZD2 Drehzahl) |
| STO | Safe Torque Off (sicher abgeschaltetes Moment) |
| Interlock | Freigabe-Bit; 0 = Gerät wird in den sicheren Zustand gezwungen |
| Hmi… | Impuls-Bit vom HMI, vom Baustein gelöscht |
| Seq… | Befehl der Schrittkette bzw. des Reglers an ein Gerät |
| Remanent | Wert bleibt über STOP → RUN und Spannungsausfall erhalten |
| DpFailCount | Zähler ausgefallener PROFIBUS-Teilnehmer |