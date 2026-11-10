# Pumping module LFA01 – Vollständige Dokumentation der Steuerung

**Von der Hardware-Konfiguration bis zum HMI**

| | |
|---|---|
| Projekt | Project_Pumping-Station (TIA Portal V16) |
| Steuerung | PLC_1 – SIMATIC S7-300, CPU 314C-2 DP (6ES7 314-6CG03-0AB0, FW V2.6) |
| HMI | HMI_PC – SIMATIC PC Station, WinCC RT Advanced V16 |
| Stand der Programmunterlagen | TIA-Druck `Program-Modules(Print)_2026_10_09` (09.10.2026), Inbetriebnahme-Stand 08.10.2026 |
| Erstellt | 10.10.2026, aus der Projektdokumentation `Claude-Doku` |
| Begleitende Grafiken | Ordner `Grafiken` (SVG und PDF), Nummern 01 … 10 |

> **Zweck dieses Dokuments.** Es beschreibt vollständig und in logischer Reihenfolge, wie die Anlage aufgebaut ist und wie das SPS-Programm und das HMI funktionieren: Hardware → Adressen → Programmstruktur → Anlauf → Messwerte → Verriegelungen → Geräte → Schrittkette → Regelung → Meldungen → HMI → Zeitverhalten → Bedienung. Jedes Kapitel verweist auf die passende Grafik.
>
> **Kennzeichnung.** Was aus Projektierung oder Programm sicher ablesbar ist, steht ohne Zusatz. Verhalten des S7-300-Betriebssystems (nicht unser Code) ist mit *(System)* markiert. Was noch am echten Gerät geprüft werden muss, ist mit *(online prüfen)* markiert.

## Inhaltsverzeichnis

1. Systemüberblick
2. Hardware-Konfiguration (CPU, Baugruppen, Netze, Slaves)
3. Adressen und Signalliste
4. Software-Architektur
5. Anlauf STOP → RUN (OB100, FC4)
6. Hauptzyklus OB1
7. Messwertverarbeitung (OB35: FC5, FC2, FC1, FC3)
8. Verriegelungen (FC6)
9. Gerätebausteine (FB1, FB2, FB3)
10. Schrittkette (FB5)
11. Durchflussregelung (FB4, FB6)
12. Meldungen und Diagnose (FC7, OB86, FC8, DB16)
13. HMI (WinCC RT Advanced)
14. Zeitverhalten – Zeitstrahl
15. Bedienung Schritt für Schritt
16. Stand Inbetriebnahme und offene Punkte
17. Anhang (Datentypen, Bit- und Codetabellen, Glossar)

**Grafikverzeichnis**

| Nr | Grafik | Kapitel |
|---|---|---|
| 01 | Hardware und Netzwerk | 2 |
| 02 | Programmstruktur | 4 |
| 03 | Datenfluss | 4 |
| 09 | Anlauf STOP → RUN | 5 |
| 04 | Messwertkette | 7 |
| 05 | Gerätelogik | 9 |
| 06 | Schrittkette FB5 | 10 |
| 07 | Regelkreis | 11 |
| 08 | Meldungen und HMI | 12, 13 |
| 10 | Zeitstrahl | 14 |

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

PROFIBUS-Busparameter (Profil *User-defined*): Tslot 100 t_Bit, Max. Tsdr 60 t_Bit, Min. Tsdr 11 t_Bit, Ttr 13,5 ms (typ. 3,2 ms), Gap-Faktor 10, Retry-Limit 1, **Watchdog 5000 ms**. Kein äquidistanter Betrieb, SYNC/FREEZE nicht aktiv. Folge des Watchdogs: Bei Master- oder Busausfall halten die Slaves ihre Ausgänge bis zu 5 s, bevor sie in den Ersatzwert-Zustand gehen. Die Busparameter-Werte weichen vom Standardprofil „DP“ ab (Tslot 300, Max. Tsdr 150) und sind als offener Punkt U-115 geführt (Kapitel 16).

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

Die Elemente der UDTs stehen in Kapitel 17.1.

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
| Hysterese | `hyst = |RangeMax − RangeMin| · 0,01` (1 % des Bereichs) |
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
| Hysterese | `hyst = |LimitHH − LimitLL| · 0,01` |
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
| Abweichungsüberwachung | `|Deviation| > DevLimit (5 %)` bei gültiger Rückmeldung startet einen Timer; **DevFault** nach **DevDelay = 30 s** |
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

## 13. HMI

### 13.1 Runtime und Verbindung

| Punkt | Wert |
|---|---|
| Gerät | HMI_PC / HMI_RT_1, WinCC RT Advanced V16.0.0.0 |
| Startbild | **Overview**, Vollbild, 1920 × 1080, Stil WinCC Dark |
| Verbindung | `HMI_Connection_1` über **MPI** zur CPU (Adresse 2) |
| Variablen | 156 HMI-Variablen, alle **absolut** adressiert, Erfassungszyklus 1 s |
| Services | Sm@rtServer, OPC, HTTP, Web service: aus |
| Sprache | English (United States), Schrift Tahoma 13 px |
| Zugriffsrechte | keine Benutzer-Zugriffsrechte projektiert |
| Meldearchiv | keines → Meldungen gehen beim Neustart der Runtime verloren |

### 13.2 Vorlage und Navigation

`Template_Main` liefert die Kopfzeile mit der Navigation **[Overview] [Control] [Sequence] [Alarms]**.

### 13.3 Bild 1 – Overview (Startbild)

Anlagenschema LFA01 mit Behälter BB001, Pumpen, Ventilen und Messwerten. 17 Bibliothekssymbole: 10 Geräte (klickbar) und 7 Handventile (nur Darstellung).

- **Klick auf ein Gerätesymbol** öffnet das Pop-up des Geräts (Funktion *ShowPopupScreen*, Modus **Toggle**, Position X 1000 / Y 600); ein zweiter Klick schließt es.
- **Farbe:** grau = geschlossen / steht, **grün** = offen / läuft (Auf/Zu-Ventile: `Opened`, Stellventile: `Readback` 1 … 100, Pumpen: `Running`).
- **„!“ (rot)** neben dem Gerät bei Störung (`FaultTimeout` bzw. `Fault`).
- Mode-Feld „M/A“ je Gerät (Textliste AutoMan: 0 = M, 1 = A).
- Messwertfelder der Messstellen (Durchfluss, Druck, Temperaturen, Füllstand).

### 13.4 Bild 2 – Control (Durchflussregler CF204)

- **Anzeigen:** Flow (PV) in l/min und %, Setpoint, Control error, Controller output, Average (100 Werte), AP202 speed, „CONTROLLER RELEASED“, „IN TOLERANCE“.
- **Eingaben:** Setpoint [%], Gain Kp, Integral time Ti, Tolerance, PV range max.
- **Tasten:** AUTO (`SetBit` auf `FlowControl_CF204.Auto`) und MANUAL (`ResetBit`).
- **Trend** „Flow PV and setpoint [%]“: 300 s, 100 Punkte, PV blau, Setpoint rot.

### 13.5 Bild 3 – Sequence (Schrittkette FB5)

- **Tasten:** START, STOP, ACKNOWLEDGE (Ereignis *Click* → `SetBit` auf `HmiStart / HmiStop / HmiReset` in DB14; FB5 löscht sie).
- **Anzeigen:** Step (Zahl + Schritttext aus SequenceSteps), Error code (Zahl + Text aus SequenceFaults), je ein Textfeld **SEQUENCE RUNNING** (aktiv, kein Fehler), **SEQUENCE STOPPED** (nicht aktiv, kein Fehler) oder **ERROR** (rot) – an derselben Position, immer genau eines sichtbar.
- **Einstellungen:** Flow setpoint [%], Hold time [ms], Loop mode (On/Off), Time in step [ms].
- **Devices in automatic:** für alle 10 Geräte ein M/A-Feld.
- **Hinweistext Handventile** (vor dem Start): *OPEN:* AA003, AA004, AA007, AA010, AA013, AA014, AA023 (grün) · *CLOSE:* AA001, AA008, AA009, AA011, AA012, AA017, AA018, AA019, AA024, AA025 (rot).
- Nicht im Bild einstellbar (nur über DB14): TimeoutValves, TimeoutPumps, TimeoutSettle, SpeedAP201, Route-Einstellungen.

### 13.6 Bild 4 – Alarms

Meldeanzeige der 37 Bitmeldungen (Kapitel 12.3). Errors müssen quittiert werden; Statustexte: I = kommend, O = gehend, A = quittiert.

### 13.7 Pop-ups (Faceplates)

| Variante | Geräte | Größe | Inhalt |
|---|---|---|---|
| ValveOnOff | pop_AA101, AA102, AA104, AA106, AA107 | 420 × 320 | Titel, **OPEN / CLOSED / TRAVELLING** (je eines sichtbar), Mode M/A, **AUTO**, **MANUAL**, **OPEN**, **CLOSE** (nur Hand), „TRAVEL TIME FAULT“, „INTERLOCKED“ |
| ValveCtrl | pop_AA201, AA202, AA203 | 400 × 340 | Setpoint, Position, Deviation, Balken, Mode, **AUTO**, **MANUAL**, Manual SP (Eingabe, nur Hand), „VALVE FAULT“, „INTERLOCKED“ |
| Drive | pop_AP201, AP202 | 420 × 400 | Speed act., Speed ref., Balken, Mode, **AUTO**, **MANUAL**, Manual speed (Eingabe, nur Hand), **START / STOP** (nur Hand), **RESET FAULT** (immer sichtbar), **RUNNING / STOPPED / READY** (immer genau eines), „DRIVE FAULT“, „INTERLOCKED“ |

Alle Tasten sind *Click → SetBit* auf das entsprechende `Hmi…`-Bit in DB2; der Gerätebaustein wertet es aus und löscht es. Tasten, die nur im Handbetrieb gelten, sind im Automatikbetrieb ausgeblendet (`ManualMode`).

### 13.8 Textlisten

SequenceSteps, SequenceFaults (Kapitel 10), **AutoMan** (0 = „M“, 1 = „A“), **OnOff**.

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

## 16. Stand Inbetriebnahme und offene Punkte

### 16.1 Stand (08. / 09.10.2026)

- HMI-Verbindung läuft (PC-Adapter USB, MPI).
- Messwerte ✔, alle Auf/Zu-Ventile und Stellventile im Handbetrieb ✔, AP201 Handstart und Handbetrieb ✔.
- **Offen:** AP202 Fault 5091 *Safe torque off* (STO-Kreis XSTO offen – Hardware); AP202 Handstart (nach STO); Schrittkette komplett (Schritte 10 … 80); FaultCodes 1xx / 2xx; Reglerabstimmung (Gain/Ti); PROFIBUS-Stecker ziehen (Meldung 37, `DpFailCount`).
- CT203 vorübergehend aus der Software genommen (T-36).
- Overview-Farben der Pumpen (Grün zur Laufzeit) noch testen (T-37).

### 16.2 Offene Änderungen im TIA-Projekt

| Nr | Änderung |
|---|---|
| T-41 | OB100 NW3: Titel enthält noch „…if CommissioningRelease is false…“ (veraltet) |
| T-36 | CT203: FC5 zurückbauen, sobald der Fühler angeschlossen ist |
| T-31 | Bild Overview um weitere Handventile und Druckanzeigen erweitern (CP001 / CP003 sind Vor-Ort-Manometer, kein SPS-Signal) |
| T-14 | PROFIBUS-Busparameter (Tslot_Init 300 / Max. Tsdr 150) prüfen (U-115) |
| T-28 | Antriebsleistung CE201 / CE202 lesen und anzeigen (U-117, zurückgestellt) |

### 16.3 Online-Tests

STOP → RUN (FC4 schreibt Messbereiche, DB1 prüfen), CT204-Wert aktualisiert sich nach Korrektur, Sequenz komplett, Regler abstimmen, PROFIBUS-Stecker ziehen → Meldung 37, `DpFailCount` zählt, wieder stecken → 0.

---

## 17. Anhang

### 17.1 Datentypen (UDT)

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

### 17.2 DB2 Devices – Offsets

| Gerät | Typ | Offset |
|---|---|---|
| AA101 / AA102 / AA104 / AA106 / AA107 | typValveOnOff | 0 / 2 / 4 / 6 / 8 |
| AA201 / AA202 / AA203 | typValveCtrl | 10 / 40 / 70 |
| AP201 / AP202 | typDrive | 100 / 130 |

### 17.3 Instanz-DBs

| DB | Name | Baustein |
|---|---|---|
| DB3 – DB7 | ValveOnOff_AA101 … AA107 | FB1 |
| DB8 – DB10 | ValveCtrl_AA201 … AA203 | FB2 |
| DB11 / DB12 | Drive_AP201 / Drive_AP202 | FB3 |
| DB13 | FlowControl_CF204 | FB4 (mit FB41 CONT_C) |
| DB14 | Sequence_DB | FB5 |
| DB15 | FlowAverage_CF204 | FB6 |

### 17.4 Änderungen seit der ersten Dokumentation (26.09.2026 → 09.10.2026)

| Änderung | Wirkung |
|---|---|
| M0.2 „CommissioningRelease“ entfernt; OB1/OB35 ohne Bedingung; OB100 mit 5 NW | Programm läuft nach STOP → RUN sofort |
| FB3: gespeicherter Handstart `ManRun`, Quittierung 1 s | stabiles Handstart-Verhalten, kein Selbstanlauf |
| OB100 NW4/5: `R ManRun` | Pumpen laufen nach Anlauf nicht von selbst |
| FB5: `cmdRoute` bis Schritt 75 | Weg bleibt offen, bis beide Pumpen aus sind |
| FC6: Weg-Prüfung über Readback > 5 % | Pumpenfreigabe nur bei wirklich offenen Stellventilen |
| FC2/FC3/FC7/FB2/FB3: Bitmasken binär (`WORD#2#…`, `BYTE#2#…`) | bessere Lesbarkeit, keine Funktionsänderung |
| FC5: CT203 abgeschaltet, CT203/CT204 Zuordnung korrigiert | Fühler nicht angeschlossen; Fehler T-40 behoben |

### 17.5 Glossar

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
