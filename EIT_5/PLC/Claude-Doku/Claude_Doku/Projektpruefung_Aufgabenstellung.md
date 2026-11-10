# Projektprüfung – Abgleich Aufgabenstellung ↔ TIA-Projekt LFA01

> **Stand:** 26.09.2026 – Durchgang 25.09.2026, nachgeführt mit dem TIA-Druck `Program-Modules(Print)_2026_09_26` (Code-Paket 26.09.2026 umgesetzt und geprüft).
> **Grundlage:** Projektdokumente in `C:\Claude_Workspace\PLC` (siehe Abschnitt 1) und die bisherige Doku in diesem Ordner (Stand TIA-Projekt 24.09.2026).
> Befunde mit Nummer U-xxx stehen zusätzlich in `Unklar.md`.
> ✔ = erfüllt, ⚠ = teilweise / zu prüfen, ✘ = nicht erfüllt.

---

## 1. Projektdokumente (gelesen)

| Datei | Inhalt | Bedeutung für LFA01 |
|---|---|---|
| `01_Pumping module_2022` (.docx/.pdf) | **Aufgabenstellung** TSAAA520 PLC, Pumping Module, 29.8.2022; Bewertungskriterien Note 1 … 5 | Hauptanforderung |
| `02_Modules_in_DP38` (.docx) | Kursanleitung: PROFIBUS PA / Koppler, DPV0, Antrieb FPBA-01, Distributed IO, Stellventile ND9000P, **PROFIBUS-Einstellungen**, Regelkreis, A/M-Betrieb, **Sequenz** | Detailanforderungen (gilt für mehrere Module; Beispiel-Screenshots aus Modul „WaterProcess“) |
| `03_ PI-diagram_DP39.1.pdf` | R&I-Schema (Prozessikaavio 35900) LAA01 + **LFA01** | Rohrleitungen, Hand- und Motorventile, Messstellen |
| `04_System topology DP39.1` | Bustopologie Rev11 (5.9.2025) | PROFIBUS-Adressen, AS-i-Slaves, PA-Segment |
| `05_Positions DP39.1` | Kennzeichensystem (10 Zeichen; 8. Zeichen 0 = Hand, 1 = binär, 2 = analog) | Namenskonvention |
| `06_ IO-list DP39.1` (12.12.2025) | E/A-Liste | Adressen CL101, AI-Kanäle |
| `07_Device list` | Geräteliste (Rev1 5/2012): CPU, AS-i, **DP/PA-Koppler** | Hardware |
| `08_ GSD -files …` (Ordner + zip) | GSD-Quellen (ABB FEP311, FPBA-01 zwei Stände, E+H, Metso, Phoenix, Wago) | GSD-Stände |
| `09_ Measurement ranges` | Messbereiche Pumpmodul | Skalierung |
| `10_3_STL-perusteet_ratkaisu.mp4` | Video „STL-Grundlagen Lösung“ (41 MB) | nicht ausgewertet (kein Bezug zur Konfiguration) |
| `11_… LFA01AA101 … AA107` | Stromlaufpläne der AS-i-Ventile (AA102 **REV2** 12.9.2025) | AS-i-Belegung |
| `12_.ASi-bus course material` (AA106 10.11.2025) | AS-i-Kursunterlage mit Tutor-Beispielprojekt „Lisävesimoduuli“ | Referenz-Adressen |
| `12_.__BA168PEN`, `EH Promag53`, `EN_RPBA01`, `ND9000P_Users_guide`, `Vacon…` | Gerätehandbücher (Moodle-Ordner) | Nachschlagewerk; **kein FPBA-01-Handbuch** dabei |
| `Claude outputs\` | Entwürfe aus dem früheren Chat (SCL-Quelle, Bausteinanleitung, Tag-Import, Overview-Entwurf) | nur Entwurfsstände |

---

## 2. Aufgabenstellung (01) – Abgleich

| Nr | Anforderung | Stand im Projekt | Bewertung |
|---|---|---|---|
| A1 | PLC-Konfiguration, Programm und Bedienbild | vorhanden (PLC_1, HMI_RT_1) | ✔ |
| A2 | **Alle Aktoren bedienbar** | Pop-ups für alle 10 Geräte; Sollwerte AA201 … 203 und Drehzahl AP201/202 seit 26.09.2026 eingebbar (U-107 erledigt) | ✔ |
| A3 | **Alle Eingänge im Bedienbild** | alle Messungen, Ventilstellungen, CL101 sichtbar – **Antriebsleistung CE201/CE202 (kW) fehlt** (U-117) | ⚠ |
| A4 | Bedienbild informativ, klar, **sicher**, benutzerfreundlich | Vollbild ein, exklusive Statustexte, Handventile im Overview eingezeichnet, Hinweistext im Bild Sequence (U-118 erledigt); keine Anmeldung/Berechtigung (U-110, bewusst Testbetrieb) | ⚠ (nur U-110) |
| A5 | Risiken analysieren, **Verriegelungen** | FC6: Trockenlauf (CL201 LL), Weg offen, AP202 nur mit AP201 | ✔ (Details U-67, U-120) |
| A6 | **AP201 muss laufen, wenn AP202 läuft** | FC6: AP202.Interlock enthält AP201.Running; FB5 stoppt AP202 vor AP201 | ✔ |
| A7 | **Alle Messungen mit einem FC/FB skalieren**, in **einem gemeinsamen DB** | FC2 (Analog, ruft FC1 Scale) + FC3 (PA, keine Skalierung nötig); alle in DB1 | ✔ (Hinweis U-121) |
| A8 | Ein Regelkreis: **Durchfluss CF204 über Drehzahl AP202** | FB4 (CONT_C, PI) → AP202 | ✔ |
| A9 | Best practices | UDTs, FBs je Gerätetyp, Instanz-DBs, SCL | ✔ |
| A10 | **Programm funktionsfähig** | Alle Bausteine laufen ohne Bedingung (Freigabe M0.2 „CommissioningRelease“ am 09.10.2026 entfernt, U-130); OB100: FC4, DpFailCount, Step := 0, ManRun := 0 | ✔ (Funktion online noch zu testen) |

### Bewertungskriterien

| Note | Kriterium | Stand | Bewertung |
|---|---|---|---|
| 1 | **Keine Busfehler** | Busparameter / Baudrate zu prüfen (U-115, U-116) | ⚠ |
| 2 | Alle Geräte bedienbar, **alle Messungen richtige Werte** | bedienbar ✔ (U-107 erledigt); Messwerte aktiv (CT203 vorübergehend aus, T-36); CF204-Bereich offen (U-85) | ⚠ |
| 3 | Geräte-FBs, FCs zur Skalierung | FB1 … FB3, FC1 … FC3 | ✔ |
| 3 | Globale DBs und Instanz-DBs | DB1, DB2, DB16 + Instanz-DBs | ✔ |
| 3 | Alles funktioniert, Automatik, Regelkreis ok | U-60, U-119 umgesetzt – Online-Test offen | ⚠ (Online-Test) |
| 4 | SCL-Elemente | FB1 … FB6, FC1 … FC4 in SCL | ✔ |
| 4 | Gute Sequenz, **alle Aktoren mit A/M-Betrieb** | FB5; A/M in FB1 … FB3 | ✔ |
| 5 | **Ringpuffer 100 Werte** des Regelkreis-Istwerts, **Mittelwert im Bild** | FB6 / DB15, Bild Control „Average (100 val.)“ | ✔ |
| 5 | WinCC-Werkzeuge (Trend, Alarm) | Trendanzeige (Control), Meldeanzeige (Alarms) | ✔ |
| 5 | Indirekte Adressierung, UDTs | FB6 `Buffer[#Index]`, 5 UDTs | ✔ |
| 5 | Guter, **abgestimmter** Regelkreis | Gain 1.0, Ti 10 s – Abstimmung nicht dokumentiert | ⚠ (Online-Test) |
| 5 | HMI-Hilfsfunktionen | Pop-ups, Störanzeige „!“, Sequenzbild mit Fehlertext (Textliste SequenceFaults), PROFIBUS-Stationsausfall als Meldung 37 | ✔ |

---

## 3. Kursanleitung (02) – Abgleich

| Nr | Anforderung | Stand im Projekt | Bewertung |
|---|---|---|---|
| K1 | CPU laut Tutor | CPU 314C-2 DP 6ES7 314-6CG03-0AB0 V2.6 = Tutor-Screenshot (auch Tutor-Projekt „Lisävesimoduuli“) | ✔ (Geräteliste 2012 nennt „PN/DP“, siehe U-71) |
| K2 | **DP interrupt mode DPV0 für alle Geräte** | alle 9 Slaves DPV0 | ✔ (klärt U-20) |
| K3 | Antrieb ACS880 + FPBA-01, gleicher PPO-Typ wie im Kurs | PPO-4 | ✔ |
| K4 | Antrieb: Start/Stopp, Läuft/Steht, **Drehzahlsollwert**, Istdrehzahl | alles im Pop-up, Sollwert eingebbar (26.09.2026) | ✔ |
| K5 | Pumpe: **mindestens Trockenlaufschutz** | CL201 LL + Fault in FC6 | ✔ (Hinweis U-120) |
| K6 | Stellventil: Statusbyte-Wert nötig (Handbuch) | SP-Status 16#80 in FB2 | ✔ |
| K7 | Stellventil: **Stellungssollwert**, Iststellung | Sollwert eingebbar (26.09.2026); Abweichungsüberwachung in FB2 (U-91) | ✔ |
| K8 | **Füllstandsschalter = 1/TRUE, wenn Schalter ok** | FC7 invertiert: Meldung 29 bei FALSE; Kreis im Overview 1 = grün (U-74 erledigt) | ✔ |
| K9 | PROFIBUS: Profil **User-defined**, **Watchdog 7500000 t_Bit = 5000 ms**, sonst nichts ändern, **nicht Recalculate** | Profil und Watchdog ✔; aber **Tslot_Init 100 / Max. Tsdr 60** statt 300 / 150 wie im Kurs-Screenshot (U-115) | ⚠ |
| K10 | PI-Regler mit Siemens-PID (nur P und I) | CONT_C, D-Anteil aus | ✔ |
| K11 | A/M je Gerät (SR-Flipflop), Umschaltung von HMI **und** Programm | HMI ✔, Programm nur über FB5 Schritt 10 (HmiAuto-Puls); `SeqAutoReq/ManReq` ungenutzt (U-68) | ✔ |
| K12 | **Regler in Auto → Pumpe (und Weg) in Auto** | FB5: Regler-AUTO (Flanke) setzt AP202 in Auto; AP202 läuft außerhalb der Sequenz, wenn Regler AUTO und AP201 läuft (U-119 erledigt) | ✔ (Online-Test) |
| K13 | Im Handbetrieb keine Befehle vom Programm | FB1 … FB3: Seq-Befehle nur bei AutoMode | ✔ |
| K14 | Sequenz: Start vom Bedienbild | FB5 HmiStart (Bild Sequence) | ✔ |
| K15 | Weg Tank → Tank öffnen, Geräte in A-Modus | Schritt 10/20: AA102 auf, AA201 100 %, AA203 100 %, übrige zu | ✔ (Weg laut R&I plausibel, siehe 4.3) |
| K16 | **Durchfluss 50 % für 15 s**, Toleranz z. B. ±2 % | FlowSP 50 %, HoldTime 15 s, Tolerance 2 % | ✔ (50 % = 50 l/min nur bei PV_Range 100, U-85) |
| K17 | **Handventile** in richtige Stellung (Bedieneraufgabe) | 7 Handventile im Overview eingezeichnet, Hinweistext OPEN/CLOSED vor dem Start im Bild Sequence (U-118) | ✔ |
| K18 | Pumpe abschalten, Weg schließen | Schritt 70/75/80 | ✔ |
| K19 | Optional: Sequenz A/M mit Wiederholung | LoopMode | ✔ |

---

## 4. Hardware – Abgleich mit Topologie, E/A-Liste, Stromlaufplänen

### 4.1 PROFIBUS-Adressen (Topologie Rev11)

| Gerät | Topologie | Projekt | |
|---|---|---|---|
| S7-300 Master | 11 | 11 | ✔ |
| LFA01-ASi (DP/AS-i) | 12 | 12 | ✔ |
| AA201 / AA202 / AA203 (PA) | 13 / 14 / 15 | 13 / 14 / 15 | ✔ |
| CP202 / CP203 (PA) | 16 / 17 | 16 / 17 | ✔ |
| CF204 (PA) | 18 | 18 | ✔ |
| AP201 / AP202 (DP, LFA01-AC1) | 19 / 20 | 19 / 20 | ✔ |

- AA201 … 203, CP202/203, CF204 hängen laut Topologie am **PA-Segment LFA01-PA1** hinter dem **DP/PA-Koppler** (transparent, daher in TIA als DP-Slaves). → Der FB2-Kommentar „ND9000P on PROFIBUS PA“ ist **richtig** (U-90 erledigt).
- Geräteliste: Koppler **Pepperl+Fuchs SK1 KFD2-BR-1.PA.93** – laut Beschreibung DP-seitig **93,75 kbit/s**. Projekt und Kurs-Screenshot: **1,5 Mbps**. Die GSD-Kommentare (E+H, ABB) nennen dagegen Koppler SK2/SK3 → **Koppler-Typ vor Ort prüfen** (U-116).

### 4.2 Hardwired-Signale (E/A-Liste 12.12.2025)

| Signal | E/A-Liste | Projekt | |
|---|---|---|---|
| CL101 (BI) | DI 24/DO 16 .0 | %I124.0 | ✔ |
| CF203 / CL201 / CP201 / CT201 / CT202 | AI 8x12BIT Kanal 0 … 4 | %IW256 … 264 | ✔ |
| Reserve | Kanal 5 | %IW266 Spare | ✔ |
| CT204 / CT203 | Kanal 6 / 7 | %IW268 / 270 | ✔ |
| Zugriff | Peripherie `:P` | `:P` | ✔ |

Messbereiche (09) = FC4: CF203 0 … 5 l/s, CL201 0 … 100 % (*„Too short sensor“*), CP201 0 … 6 bar, CT201/202/204 0 … 60 °C, CT203 0 … 30 °C ✔. CP202/CP203 in **bar** (klärt U-76), CF204 in **l/min**, Bereich nicht angegeben (U-85).

### 4.3 AS-i (Stromlaufpläne 11_, Tutor-Variablentabelle)

| Ventil | Befehl | Endlagen | Projekt | |
|---|---|---|---|---|
| AA101 | Slave 2 DO-1 | Slave 1 DI-1/2 | Q1.4 / I0.0, I0.1 | ✔ |
| AA102 | Slave 2 **DO-2** (REV2, 12.9.2025) | Slave 1 DI-3/4 | Q1.5 / I0.2, I0.3 | ✔ |
| AA104 | Slave 2 DO-3 | Slave 2 DI-1/2 | Q1.6 / I1.4, I1.5 | ✔ |
| AA106 | Slave 2 DO-4 | Slave 2 DI-3/4 (**I1.6 / I1.7** korrigiert 10.11.2025) | Q1.7 / I1.6, I1.7 | ✔ |
| AA107 | Slave 3 DO-1 | Slave 3 DI-1/2 | Q1.0 / I1.0, I1.1 | ✔ |

→ Befehl und Endlagen von AA101/AA102 liegen **laut Stromlaufplan** auf verschiedenen Slaves – richtig so (klärt U-26, U-73). **AA103 / AA105 gibt es nicht** (Topologie, R&I) – klärt U-02.

### 4.4 R&I – Förderweg der Sequenz *(Interpretation aus dem R&I)*

Tank BB001 → AA004 (Hand) → AA007 (Hand) → **AP201** → AA010 → **AA102** → AA013 → **AP202** → AA014 → AA016 (Hand, im R&I *normal geschlossen*) → **AA201** → CF204 → **AA203** → Rücklauf 203 → AA003 (Hand) → Tank.
Das passt zur Sequenz (AA102 auf, AA201 100 %, AA203 100 %, AA101/104/106/107 zu, AA202 0 %). Welche Handventile für den Weg offen sein müssen, sollte mit dem Tutor bestätigt werden (U-118).

### 4.5 Weitere Punkte aus den Dokumenten

- **FPBA-01-GSD:** Zwei Stände (v.2145 und älter / v.2161 und neuer) – das Projekt nutzt den älteren Stand (PZD1 … 10), passend zu „v.2145 and older“ (U-114 erledigt, keine Aktion).
- **CE201/CE202 (kW, „Programmable Measurement, PROFIBUS DP“)** stehen in der Messstellenliste – = Leistung der Umrichter AP201/AP202, über PZD3 … 6 verfügbar, im Projekt nicht gelesen (U-117, U-36).

---

## 5. Befunde – Stand 26.09.2026 (Details in `Unklar.md`)

| Nr | Priorität | Befund | Stand |
|---|---|---|---|
| U-60 | kritisch | Inbetriebnahme-Sperre M0.2 | ✔ erledigt (CommissioningRelease) – am 09.10.2026 wieder entfernt (U-130) |
| U-107 | hoch | Sollwerte nicht eingebbar | ✔ erledigt |
| U-74 | hoch | CL101-Meldung im Gut-Zustand | ✔ erledigt |
| U-119 | mittel | Regler AUTO → AP202 Auto | ✔ erledigt (FB5) |
| U-63 / U-03 | mittel | Fehler-OBs leer / OB87 fehlt | ✔ erledigt (OB86 → FC8, Meldung 37; OB87 angelegt) |
| U-123 | mittel | Textliste SequenceFaults: Texte 130 … 160 unvollständig | ✔ erledigt |
| U-118 | niedrig | Handventile: Overview + Hinweistext im Bild Sequence | ✔ erledigt |
| U-112 | niedrig | Farbbereiche Stellventil-Symbole | ✔ erledigt (0 / 1 … 110) |
| U-122 | niedrig | AA107 im Overview in der Rücklaufleitung | ✔ erledigt (eigener Ablass-Abgang) |
| U-115 | zurückgestellt | Busparameter Tslot_Init 100 / Max. Tsdr 60 statt 300 / 150 | zurückgestellt |
| U-117 | zurückgestellt | Antriebsleistung CE201/CE202 nicht angezeigt | zurückgestellt |
| U-116 | mittel | DP/PA-Koppler SK1 (93,75 kbit/s) ↔ 1,5 Mbps → vor Ort prüfen | offen (vor Ort) |
| U-110 | Hinweis | keine Benutzerverwaltung (Testbetrieb) | teilweise (Vollbild ein) |
| U-120 | Hinweis | Trockenlaufschutz nur über CL201 („Too short sensor“) | offen (vor Ort) |
| U-121 | Hinweis | Skalierung FC2 + FC3 statt „ein FC/FB“ – begründbar | Hinweis |

---

## 6. Durch die Dokumente geklärte Punkte

| Nr | Klärung |
|---|---|
| U-02 | AA103 / AA105 existieren nicht (Topologie, R&I). |
| U-20 | DPV0 ist Kursvorgabe („Set the DP interrupt mode for all devices to DPV0“); FPBA-01-Readme: im S7-kompatiblen Modus laufen alle Teilnehmer DP-V0. |
| U-26 / U-73 | AS-i-Belegung = Stromlaufpläne (AA102 REV2 DO-2, AA106 Endlagen I1.6/I1.7). |
| U-61 | Aufgabe: nur **ein** Regelkreis CF204 ↔ AP202; AP201 mit fester Drehzahl ist zulässig. |
| U-76 | CP202 / CP203 in bar (Messstellenliste). |
| U-90 | Ventile ND9000P sind am PA-Segment (Topologie) – Kommentar richtig. |
| U-103 | AA004 ist ein Handventil (Kennzeichen 8. Zeichen = 0, R&I) – Bedieneraufgabe; weiter in U-118. |
