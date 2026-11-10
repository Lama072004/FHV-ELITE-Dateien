# Program_Overview – Wie das SPS-Programm abläuft

> **Ziel:** Verstehen, was beim Übergang **STOP → RUN** passiert, was wann gestartet wird, wie die Bausteine zusammenhängen und welche Codezeilen wann ausgeführt werden.
> **Grundlage:** TIA-Druck `Program-Modules(Print)_2026_10_09` (Zeilennummern = Zeilennummern im TIA-Editor / Druck), CPU-Eigenschaften (`HW_PLC_1_Konfiguration.md`), Stand 09.10.2026.
> **Änderung 09.10.2026:** Der Merker **M0.2 „CommissioningRelease“** (Wiederanlaufsperre) ist aus dem Programm entfernt. OB1 und OB35 rufen alle Bausteine **ohne Bedingung** auf, OB100 hat nur noch **5 Netzwerke**.
> **Kennzeichnung:** Was aus dem Programm oder der Projektierung **sicher** ablesbar ist, steht ohne Zusatz. Allgemeines S7-300-Systemverhalten (Betriebssystem, nicht unser Code) ist mit **(System)** markiert. Folgerungen, die noch am echten Gerät geprüft werden sollten, sind mit *(im Online-Test prüfen)* markiert.
> Detaildateien je Baustein folgen in diesem Ordner (siehe Abschnitt 9).

---

## 1. Die Bausteine auf einen Blick

```
Betriebssystem der CPU
│
├─ OB100  Anlauf ──────────── einmal bei STOP → RUN
│   ├─ NW1  FC4 InitMeasurements
│   ├─ NW2  DpFailCount := 0
│   ├─ NW3  Sequence_DB.Step := 0
│   └─ NW4/5  R Drive_AP201/202.ManRun
│
├─ OB1    Hauptzyklus ─────── immer wieder, so schnell wie möglich (Priorität 1)
│   ├─ NW1  M0.0 AlwaysTRUE  := 1
│   ├─ NW2  M0.1 AlwaysFALSE := 0
│   ├─ NW3  FC6 Interlocks
│   ├─ NW4  FB5 Sequence      / DB14
│   ├─ NW5–9   FB1 ValveOnOff / DB3–DB7     5 Auf/Zu-Ventile
│   ├─ NW10–12 FB2 ValveCtrl  / DB8–DB10    3 Stellventile
│   └─ NW13–14 FB3 Drive      / DB11–DB12   2 Pumpen
│
├─ OB35   Weckalarm ───────── alle 100 ms, unterbricht OB1 (Priorität 12)
│   ├─ NW1  FC5 ReadMeasurements
│   │        ├─ FC2 ProcessAI ×7 ── FC1 Scale
│   │        └─ FC3 ProcessAI_PA ×3
│   ├─ NW2  FB4 FlowControl / DB13 (darin FB41 CONT_C als Multiinstanz)
│   ├─ NW3  FB6 FlowAverage / DB15
│   └─ NW4  FC7 BuildAlarms
│
├─ OB86   Stationsausfall PROFIBUS ── bei Ereignis (Priorität 26)
│   └─ NW1  FC8 DpStationDiag
│
└─ OB82, OB85, OB87, OB121, OB122 ─── leer, verhindern nur den CPU-STOP
```

Alle Aufrufe hängen **direkt an der Stromschiene** – es gibt keine Bedingung mehr. Bis 08.10.2026 hingen alle Aufrufe in OB1/OB35 an **M0.2 „CommissioningRelease“** (Wiederanlaufsperre, von OB100 bei jedem Anlauf gelöscht). Am 09.10.2026 wurde M0.2 entfernt (PLC-Variablentabelle jetzt 58 Variablen) – Folgen siehe 2.3 und Abschnitt 7.

### Prioritäten – wer unterbricht wen

| OB | Priorität | Bedeutung |
|---|---|---|
| OB1 | 1 (niedrigste) | läuft immer dann, wenn nichts anderes zu tun ist |
| OB35 | 12 | unterbricht OB1 alle 100 ms an **beliebiger Stelle**, danach läuft OB1 an derselben Stelle weiter |
| OB82 / 85 / 86 / 87 | 26 | unterbrechen OB1 und OB35 |
| OB100 | – | läuft nur im Anlauf, dann gibt es noch keinen OB1 und keinen OB35 |

Folge: OB35 kann **mitten in OB1** kommen, zum Beispiel zwischen FB5 und FB3. Das ist unkritisch, weil die Bausteine nur über die DBs Daten austauschen: FB3 liest dann eben schon den neuen Drehzahlwert von FB4.

---

## 2. Von STOP nach RUN – Schritt für Schritt

### 2.1 Zustand im STOP (System)

| Bereich | Zustand im STOP |
|---|---|
| Programm | kein OB wird bearbeitet |
| Zentrale Ausgänge (DO der CPU) | gesperrt → 0 |
| PROFIBUS | Der DP-Master schickt keine Ausgangsdaten mehr (Zustand „Clear“). Die Slaves gehen in ihren Ersatzwert-Zustand: bei den Antrieben AP201/AP202 ist als Failsafe-Steuerwort **1150 = 16#047E = Stopp** projektiert (`HW_Netzwerk.md` 10.3) → **Pumpen stoppen**. AS-i-Ausgänge → aus (Auf/Zu-Ventile fahren in ihre Ruhestellung). |
| Datenbausteine | behalten ihren Inhalt. Das HMI bleibt verbunden und kann **weiter lesen und schreiben**. |

### 2.2 Ablauf beim Umschalten auf RUN

Projektierung der CPU: *Startup after POWER ON = **Warm restart***, *Startup if expected ≠ actual configuration = **erlaubt***, Überwachung Fertigmeldung Baugruppen 65 s, Parameterübertragung 10 s.

| # | Was passiert | Wer | Ergebnis in unserem Projekt |
|---|---|---|---|
| 1 | Nicht remanente Merker, Zeiten und Zähler werden gelöscht, das Prozessabbild der Ein- und Ausgänge wird gelöscht | System | Remanent sind **MB 0 … 15** (damit M0.0, M0.1) und Z 0 … 7 → bleiben erhalten. |
| 2 | Datenbausteine: remanente Werte bleiben erhalten | System | **Alle DBs** (DB1 … DB16) sind komplett remanent → alle Werte bleiben so, wie sie vor dem STOP waren. Nur ein **Laden mit Neuinitialisierung** oder **Urlöschen** setzt sie auf die Startwerte zurück. |
| 3 | Ist-Ausbau mit Soll-Ausbau vergleichen, Baugruppen parametrieren | System | Fehlende PROFIBUS-Slaves verhindern den Anlauf **nicht**. |
| 4 | **OB100** wird genau **einmal** bearbeitet | Programm | siehe 2.3 |
| 5 | Ende des Anlaufs: Ausgänge werden freigegeben, der DP-Master geht in den Datenaustausch („Operate“) | System | Die Slaves bekommen wieder Ausgangsdaten, sobald sie bereit sind. |
| 6 | **RUN**: Prozessabbild der Eingänge lesen → **OB1** → Prozessabbild der Ausgänge schreiben → wieder von vorne | System + Programm | erster OB1-Zyklus, siehe 2.4 |
| 7 | Der Takt für **OB35** läuft ab RUN (100 ms, Phasenversatz 0). Weckalarme werden erst **nach** dem Anlauf bearbeitet, nicht während OB100. | System | Die ersten OB1-Zyklen laufen also **vor** dem ersten OB35-Aufruf. |
| 8 | Für jeden Slave, der beim Übergang in RUN noch nicht im Datenaustausch ist, bzw. sobald er kommt, meldet das Betriebssystem das über **OB86** | System | FC8 zählt: „Ausfall kommt“ +1, „Ausfall geht“ −1 → `DpFailCount` (siehe 2.3 und 5.3) *(im Online-Test prüfen: Meldung 37 beim Anlauf kurz sichtbar?)* |

### 2.3 OB100 – was im Anlauf ausgeführt wird

Stand 09.10.2026 – fünf Netzwerke, alle **ohne** Bedingung (das frühere NW1 `R M0.2` ist entfernt):

| Netzwerk | Bedingung | Aktion | Warum |
|---|---|---|---|
| NW1 | immer | **FC4 InitMeasurements** | Messbereiche und Grenzwerte in DB1 schreiben (Abschnitt 3) – liegen damit schon bereit, bevor OB35 das erste Mal FC5 aufruft |
| NW2 | immer | `MOVE 0 → "HmiAlarms".DpFailCount` | Der Zähler der ausgefallenen PROFIBUS-Teilnehmer beginnt bei jedem Anlauf bei 0. Die Slaves, die noch fehlen, meldet das Betriebssystem danach über OB86 neu an. So stimmt der Zähler immer, auch wenn vor dem STOP ein Slave ausgefallen war. |
| NW3 | immer | `MOVE 0 → "Sequence_DB".Step` | Die Schrittkette steht nach jedem Anlauf auf **idle**. Eine beim STOP unterbrochene Sequenz läuft **nicht** von selbst weiter. (Titel von NW3 erwähnt noch „CommissioningRelease“ – veraltet, U-129.) |
| NW4 / NW5 | immer (Schließer ‖ Öffner auf M0.0) | `R "Drive_AP201".ManRun`, `R "Drive_AP202".ManRun` | gespeicherter Handstart der Pumpen ist remanent → ohne Löschen würde eine vorher von Hand laufende Pumpe nach dem Anlauf von selbst anlaufen |

OB100 verwendet seine Startinformation (Temp-Variablen wie `OB100_STRTUP`) nicht.

### 2.4 Zeitstrahl der ersten Millisekunden

```
STOP ──► RUN-Befehl
         │
         ├─ Anlauf (System): Merker/Zeiten nicht remanent löschen, PAE/PAA löschen,
         │                   Ist-/Soll-Ausbau prüfen
         ├─ OB100: NW1 FC4 ── NW2 DpFailCount := 0 ── NW3 Step := 0 ── NW4/5 ManRun := 0
         ├─ Ausgänge frei, DP-Master „Operate“
         │
RUN  t = 0 ms
         ├─ erster OB1-Zyklus: NW1/NW2 Hilfsmerker → FC6 → FB5 → FB1 ×5 → FB2 ×3 → FB3 ×2
         │     (Zykluszeit typisch wenige ms; Überwachung 150 ms)
         ├─ erster OB35 (≤ 100 ms später): FC5 → FB4 → FB6 → FC7
         │     ab jetzt: aktuelle Messwerte in DB1, Alarmwörter in DB16
         ├─ danach: OB1 laufend, OB35 alle 100 ms (unterbricht OB1 an beliebiger Stelle)
         │
     irgendwann (Slave meldet sich)
         └─ OB86 → FC8 (DpFailCount ±1)
```

**Wichtig im ersten Zyklus:** FC6 und FB5 arbeiten in den ersten OB1-Zyklen noch mit den **Messwerten von vor dem STOP** (DB1 ist remanent), bis zum ersten OB35 (≤ 100 ms). Harmlos, weil die Pumpen zu diesem Zeitpunkt stehen (ManRun gelöscht, Kette in Schritt 0).

**Ohne Wiederanlaufsperre:** Geräte im **Handbetrieb** führen ihren gespeicherten Befehl sofort im ersten OB1-Zyklus wieder aus – ein von Hand geöffnetes Auf/Zu-Ventil öffnet, ein Stellventil fährt auf seinen `HmiSP`. Nur die Pumpen bleiben aus (ManRun gelöscht). Siehe Abschnitt 7.

---

## 3. Warum FC4 initialisiert – und warum im OB100

### 3.1 Das Problem ohne FC4

In **DB1 „Measurements“** sind die Startwerte aller Messbereiche und Grenzwerte **0.0** (`DB1_Measurements.md`). Nach dem ersten Laden oder nach Urlöschen stehen dort also nur Nullen. Dann würde:

| Baustein | Zeile | Folge bei Bereich 0 … 0 und Grenzwerten 0 |
|---|---|---|
| FC1 Scale | 0015 | `Value = 0 + (0 − 0) × r / 27648` → **jeder Messwert = 0** |
| FC2 ProcessAI | 0020–0026 | `Value ≥ LimitHH (0)` → AlarmHH **und** `Value ≤ LimitLL (0)` → AlarmLL gleichzeitig |
| FC6 Interlocks | NW1 | `CL201.AlarmLL` = 1 → **keine Freigabe für AP201 und AP202** |
| FC7 BuildAlarms | 0075 … | Alarmflut im HMI |

→ Ohne FC4 ist die Anlage nicht bedienbar.

### 3.2 Was FC4 schreibt (Zeilen)

| Zeilen | Messstelle | geschrieben |
|---|---|---|
| 0001–0007 | CF203 Durchfluss 0 … 5 l/s | RangeMin/Max + 4 Grenzwerte |
| 0009–0015 | CL201 Füllstand 0 … 100 % | dto., **Zeile 0015: LimitLL = 10 % = Trockenlaufschutz** |
| 0017–0023 | CP201 Druck 0 … 6 bar | dto. |
| 0025–0052 | CT201 … CT204 Temperaturen | dto. |
| 0054–0069 | CF204, CP202, CP203 (PROFIBUS PA) | **nur die 4 Grenzwerte** – ein PA-Gerät liefert schon den fertigen Wert in l/min bzw. bar, es gibt nichts zu skalieren. |

FC4 hat keine Schnittstelle und keine Bedingungen: Jede Zeile wird bei jedem Aufruf genau einmal ausgeführt.

### 3.3 Warum im OB100 und nicht im OB1

- Die Werte sind **Konstanten**. Es reicht, sie einmal zu schreiben. Im OB1 würden sie in jedem Zyklus neu geschrieben: unnötige Zykluszeit.
- **Eine Quelle der Wahrheit:** Die gültigen Werte stehen lesbar im Code (FC4), nicht versteckt als Startwert in einem DB. Wer einen Wert ändern will, ändert FC4, lädt und macht STOP → RUN.
- **Definierter Zustand nach jedem Anlauf:** Hat jemand zwischendurch einen Grenzwert online oder über das HMI verstellt, gilt nach dem nächsten Anlauf wieder der Wert aus FC4.
- OB100 läuft **vor** dem ersten OB1 und OB35 → alle Bausteine, die DB1 benutzen, finden von Anfang an gültige Bereiche vor.

### 3.4 FC4 ohne Bedingung

Bis 28.09.2026 hing FC4 an M0.2. Wurde die Freigabe erst im RUN gesetzt, war OB100 schon vorbei → FC4 lief nie → Messwerte 0.
Seit 29.09.2026 läuft FC4 in OB100 **ohne Bedingung**, seit 09.10.2026 als **NW1** (M0.2 gibt es nicht mehr) → die Bereiche und Grenzwerte stehen bei jedem Anlauf in DB1.

---

## 4. Initialisierung im ganzen Programm – fünf Arten

Nicht nur FC4 „initialisiert“. Im Programm gibt es fünf verschiedene Mechanismen, wann ein Wert gesetzt wird:

### A – Startwerte beim Laden (Parameter in den Instanz-DBs)

Werden nur beim Laden mit Neuinitialisierung übernommen (oder durch „Snapshot / Startwerte laden“). Danach sind sie remanent und können online bzw. über das HMI geändert werden – **ein STOP → RUN setzt sie nicht zurück**.

| Instanz-DB | Parameter (Startwert) | Wofür |
|---|---|---|
| DB3 … DB7 (FB1) | TravelTime = 15 s | Laufzeitüberwachung Auf/Zu-Ventil |
| DB8 … DB10 (FB2) | DevLimit = 5 %, DevDelay = 30 s | Abweichungsüberwachung Stellventil |
| DB13 (FB4) | PV_Range = 100 l/min, Gain = 1.0, Ti = 10 s, Tolerance = 2 % | Regler |
| DB14 (FB5) | FlowSP = 50 %, SpeedAP201 = 60 %, HoldTime = 15 s, TimeoutValves = 30 s, TimeoutPumps = 20 s, TimeoutSettle = 120 s, Route… (nur AA102 offen, AA201 / AA203 = 100 %), LoopMode = false | Schrittkette |

### B – Einmal beim Anlauf (OB100)

| Was | Wo |
|---|---|
| Messbereiche und Grenzwerte | OB100 NW1 → FC4, alle Zeilen |
| `DpFailCount := 0` | OB100 NW2 |
| Schrittkette `Step := 0` | OB100 NW3 |
| gespeicherter Handstart `ManRun` := 0 | OB100 NW4 / NW5 |

### C – In jedem Aufruf neu berechnet („Zeile für Zeile frisch“)

Diese Werte hängen nur von den aktuellen Eingängen ab. Egal was vorher im DB stand – nach dem ersten Aufruf stimmen sie.

| Baustein | Zeilen | Was |
|---|---|---|
| OB1 | NW1, NW2 | M0.0 := 1, M0.1 := 0 |
| FC7 | 0009, 0052, 0104 | Alarmwort erst **auf 0 setzen**, dann Bit für Bit wieder einsammeln (0011–0130) |
| FC2 | 0005–0013 | Rohwert, Fault, skalierter Wert |
| FC3 | 0006–0014 | Wert, Status, Good, Fault |
| FB1 | 0011–0014, 0044–0046, 0077–0078, 0081 | Spiegelung der Eingänge, Opened/Closed/Moving, Anzeige-Bits, Ausgang |
| FB2 | 0015–0023, 0053–0054, 0067–0075 | Spiegelung, Statusbyte 16#80, Abweichung, Fault, Ausgänge |
| FB3 | 0022–0029, 0060–0071, 0092–0122 | Zeit, Spiegelung, Laufbefehl, Steuerwort, Drehzahl, Statuswort-Bits, Ausgänge |
| FB4 | 0011–0015, 0040–0041 | Istwert in %, Regelabweichung, InTolerance |
| FB5 | 0015–0038, 0174–0176, 0263–0267 | Zeit, Zusammenfassungen (allAuto, routeOpen …), Befehle aus dem Schritt, Active, Anzeige-Bits |
| FB6 | 0021–0030 | Summe `sum := 0.0`, dann Mittelwert |
| Temp-Variablen | überall | Temp-Variablen haben beim Aufruf **keinen definierten Wert** – deshalb werden alle Temps (`now`, `hyst`, `quality`, `run`, `rbBad`, `travelling`, `sum`, `i` …) **vor** ihrer ersten Verwendung zugewiesen. |

### D – Gespeicherte Zustände (bleiben über STOP → RUN erhalten)

Diese Werte „merken“ sich etwas. Weil alle Instanz-DBs und DB2 remanent sind, stehen sie nach dem Anlauf **genauso wie vor dem STOP**.

| Wert | Baustein / Zeilen | Bedeutung nach STOP → RUN |
|---|---|---|
| `AutoMode` jedes Geräts | FB1 0019–0024, FB2 0026–0031, FB3 0032–0037 | Gerät bleibt in der Betriebsart, die es vorher hatte |
| `CmdOpen` Auf/Zu-Ventil im Handbetrieb | FB1 0030–0035 | ein vorher von Hand geöffnetes Ventil wird **wieder geöffnet** |
| `HmiSP` Stellventil | FB2 0037 | Stellventil fährt im Handbetrieb wieder auf den alten Handsollwert |
| `HmiSpeed` Pumpe | FB3 0065 | Drehzahl-Handwert bleibt |
| `ManRun` Pumpe (gespeicherter Handstart) | FB3 0042–0057 | wird von **OB100 NW4/5 gelöscht** → Pumpe startet im Handbetrieb **nicht** von selbst |
| `ResetActive` / `ResetStart` | FB3 0082–0089 | Quittierung läuft max. 1 s, danach aus |
| `Fault`, `FaultCode`, `StepStart` der Schrittkette | FB5 | `Step` wird von OB100 NW3 auf 0 gesetzt; ein anstehender Fehler bleibt bis zur Quittierung stehen |
| Alarmbits mit Selbsthaltung (Hysterese) | FC2 0020–0026 / FC3 0019–0025 | werden im ersten OB35 neu bewertet |
| Integrator des Reglers | FB4 → CONT_C (Multiinstanz, `COM_RST := FALSE`) | Regler steht im Hand (Pumpe steht) → Ausgang folgt dem TrackValue, kein Sprung |
| Ringpuffer, Index, Count | FB6 | Mittelwert enthält die ersten 10 s noch Werte von vor dem STOP |
| Zeitstempel `MoveStart`, `DevStart` | FB1 0058, FB2 0060 | werden bei der nächsten Bewegung / Abweichung neu gesetzt |

### E – Taster-Bits (Impulse) am Ende jedes Aufrufs zurücksetzen

Das HMI setzt nur das Bit. Der Baustein wertet es in diesem Aufruf aus und löscht es in den letzten Zeilen:

| Baustein | Zeilen | Bits |
|---|---|---|
| FB1 | 0084–0087 | HmiAuto, HmiMan, HmiOpen, HmiClose |
| FB2 | 0078–0079 | HmiAuto, HmiMan |
| FB3 | 0125–0129 | HmiAuto, HmiMan, HmiStart, HmiStop, HmiReset (START / STOP wirken über den gespeicherten `ManRun`, RESET über den 1-s-Puls) |
| FB5 | 0270–0272 | HmiStart, HmiStop, HmiReset |

Auch FB5 benutzt diesen Mechanismus: In Schritt 10 setzt es `HmiAuto` aller Geräte (0180–0191) – genau so, als hätte der Bediener überall AUTO gedrückt. FB1 … FB3 laufen im OB1 **nach** FB5, werten das Bit noch im selben Zyklus aus und löschen es.

---

## 5. Was in welchem Aufruf passiert – Zeilenlandkarte

Die Reihenfolge entspricht der Bearbeitung in der CPU. „Immer“ = in jedem Aufruf. Die Details pro Zeile folgen in den Einzeldateien.

### 5.1 OB1 – jeder Zyklus

**NW1 / NW2 – Hilfsmerker**
M0.0 „AlwaysTRUE“ := 1, M0.1 „AlwaysFALSE“ := 0. Werden als Konstanten an Bausteinparameter gelegt (z. B. `Interlock` der Ventile = AlwaysTRUE).

**NW3 – FC6 Interlocks (KOP)**

| Netzwerk FC6 | Ergebnis |
|---|---|
| NW1/2 | `AP201.Interlock` = Füllstand ok AND ((AA104.Opened AND AA202 > 5 %) OR (AA102.Opened AND AA201 > 5 %)) AND AA203 > 5 % |
| NW3 | `AP202.Interlock` = AP201.Running AND Füllstand ok AND (AA101.Opened OR AA102.Opened) AND AA201 > 5 % AND AA203 > 5 % |

Liest DB1 (vom letzten OB35) und DB2 (Rückmeldungen vom letzten OB1-Zyklus). Schreibt nur die zwei Freigabebits.

**NW4 – FB5 Sequence / DB14**

| Zeilen | Wann | Was |
|---|---|---|
| 0015–0016 | immer | `now` = Systemzeit, `StepTime` = Zeit seit Schrittbeginn |
| 0019–0038 | immer | Zusammenfassungen: `allAuto`, `routeOpen`, `allClosed`, `devFault` |
| 0043–0046 | nur bei STOP-Taste in Schritt 10 … 60 | StopReq, → Schritt 70 |
| 0051–0057 | nur in Schritt 20 … 60 | Gerät nicht in Auto oder gestört → Fault 100 + Schritt, → 70 |
| 0059–0063 | nur in Schritt 50 / 60 | eine Pumpe läuft nicht mehr → Fault 200 + Schritt, → 70 |
| 0066–0165 | immer, aber nur **ein** CASE-Zweig | Weiterschaltbedingung des aktuellen Schritts |
| 0174–0176 | immer | Befehle aus dem Schritt: cmdRoute (20 … **75**, seit 05.10.2026), cmdAP201 (30 … 70), cmdAP202 (40 … 60) → Reihenfolge beim Abschalten: AP202 aus → AP201 aus → Weg zu |
| 0180–0191 | nur in Schritt 10 | `HmiAuto` an alle 10 Geräte |
| 0194–0209 | immer | Ventilbefehle `SeqOpen` / `SeqSP` in DB2 |
| 0214–0240 | nur wenn Kette **nicht** aktiv | Regler-AUTO aus dem Bild Control ↔ AP202 Auto/Hand |
| 0243–0245 | immer | Pumpenbefehle `SeqStart`, `SeqSpeed` in DB2 |
| 0249–0252 | nur wenn Kette aktiv | Regler `Auto` und `SP` vorgeben |
| 0255 | immer | Flankenmerker `LoopAutoOld` |
| 0258–0261 | nur bei Schrittwechsel | `StepStart := now` |
| 0263–0267 | immer | `Active`, Anzeige-Bits |
| 0270–0272 | immer | Taster zurücksetzen |

**NW5 … 9 – FB1 ValveOnOff (AA101, AA102, AA104, AA106, AA107)**

| Zeilen | Was |
|---|---|
| 0011–0014 | Endlagen, SeqOpen, Interlock nach DB2 spiegeln |
| 0019–0024 | Betriebsart Auto / Hand (Hand gewinnt) |
| 0027–0036 | Befehl: Auto → `SeqOpen` von FB5; Hand → HmiOpen / HmiClose |
| 0039–0041 | Verriegelung → zu |
| 0044–0046 | Rückmeldung Opened / Closed / Moving (liest FC6 und FB5 im **nächsten** Zyklus) |
| 0049–0074 | Laufzeitüberwachung 15 s, beide Endlagen = Fehler |
| 0077–0081 | Anzeige-Bits, Ausgang auf AS-i |
| 0084–0087 | Taster zurücksetzen |

**NW10 … 12 – FB2 ValveCtrl (AA201, AA202, AA203)**

| Zeilen | Was |
|---|---|
| 0012–0023 | Zeit, Rückmeldung spiegeln, Qualität der Rückmeldung |
| 0026–0031 | Betriebsart |
| 0034–0051 | Sollwert: Auto → `SeqSP`, Hand → `HmiSP`; auf 0 … 100 % begrenzen; Verriegelung → 0 % |
| 0053–0054 | Statusbyte 16#80, Abweichung |
| 0057–0067 | Abweichung > 5 % länger als 30 s oder Rückmeldung ungültig → Fault |
| 0070–0075 | Anzeige-Bits, Ausgänge Sollwert + Status |
| 0078–0079 | Taster zurücksetzen |

**NW13 … 14 – FB3 Drive (AP201, AP202)**

| Zeilen | Was |
|---|---|
| 0022 | Systemzeit |
| 0025–0029 | Statuswort, Istdrehzahl, Seq-Befehle, Interlock spiegeln |
| 0032–0037 | Betriebsart |
| 0042–0057 | gespeicherter Handstart `ManRun`: Auto → folgt `SeqStart`; Hand → START setzt, STOP löscht; Störung / fehlende Freigabe löschen |
| 0060–0066 | Laufbefehl und Drehzahl: Auto → `SeqStart` / `SeqSpeed`, Hand → `ManRun` / `HmiSpeed` |
| 0069–0071 | Verriegelung (aus FC6) → Stopp |
| 0074–0079 | Drehzahl auf 0 … 100 % begrenzen |
| 0082–0089 | Quittierung: Bit 7 für 1 s halten |
| 0092–0103 | Steuerwort 16#047F / 16#047E (+ Bit 7), Drehzahl × 200 |
| 0106–0114 | Statuswort auswerten: Ready, Running, Fault, Anzeige-Bits, Istdrehzahl in % |
| 0117–0122 | Anzeige-Bits, Ausgänge |
| 0125–0129 | Taster zurücksetzen |

### 5.2 OB35 – alle 100 ms

**NW1 – FC5 ReadMeasurements**

| Zeilen FC5 | Was |
|---|---|
| 0005 | CL101 Hochstandschalter (Prozessabbild) nach DB1 |
| 0009–0015 | 7 × **FC2** mit dem Rohwert direkt von der Peripherie (`:P`) – Zeile 0014 (CT203) auskommentiert, T-36 |
| 0018–0020 | 3 × **FC3** mit PA-Wert + Statusbyte (`:P`) |
| 0021–0027 | CT203 vorübergehend abgeschaltet: feste Werte 0, keine Alarme (T-36) |

In **FC2** (je Messstelle): 0005 Rohwert → 0009 Fault nach NAMUR NE43 → 0011 **FC1 Scale** (dort 0004–0015: Begrenzen auf 0 … 27648, linear umrechnen) → 0017 Hysterese = 1 % des Bereichs → 0020–0026 vier Grenzwertalarme mit Selbsthaltung.
In **FC3** (je PA-Gerät): 0006–0007 Wert und Status → 0011–0014 Qualität GOOD / BAD → 0017 Hysterese = 1 % der Spanne LL … HH → 0019–0025 Grenzwertalarme.

**NW2 – FB4 FlowControl / DB13**
Eingänge aus OB35: `PV` = CF204.Value, `Release` = AP202.Running, `TrackValue` = AP202.SpeedRefPct. Ausgang `Out` → **AP202.SeqSpeed**.

| Zeilen | Was |
|---|---|
| 0011–0015 | Istwert in % des Messbereichs |
| 0022–0035 | Aufruf CONT_C (Multiinstanz `PID`): Hand, solange nicht (Auto UND Pumpe läuft); PI, Abtastzeit 100 ms |
| 0037 | `Out` = Reglerausgang |
| 0040–0041 | Regelabweichung, `InTolerance` (für FB5) |

**NW3 – FB6 FlowAverage / DB15**

| Zeilen | Was |
|---|---|
| 0009–0018 | nur bei gültigem Messwert: in den Ringpuffer schreiben, Index weiterzählen |
| 0021–0030 | Summe über alle gespeicherten Werte, Mittelwert |

**NW4 – FC7 BuildAlarms**

| Zeilen | Wort | Inhalt |
|---|---|---|
| 0009–0049 | Word1 | Gerätefehler, fehlende Pumpenfreigabe, Sequenzfehler |
| 0052–0101 | Word2 | Fehler und Grenzwerte der verdrahteten Messungen, CL101 (0099: Meldung wenn Schalter **nicht** ok) |
| 0104–0130 | Word3 | PA-Messungen, 0128: PROFIBUS-Stationsausfall (DpFailCount > 0) |

### 5.3 OB86 – bei jedem Stationsausfall / jeder Wiederkehr

**FC8 DpStationDiag**, Zeilen 0011–0017: Ereignis 16#39 (Ausfall kommt) → `DpFailCount + 1`; Ereignis 16#38 (Ausfall geht) → `DpFailCount − 1` (nicht unter 0). Die Meldung 37 bildet erst FC7 (Zeile 0128) im nächsten OB35.

---

## 6. Wie die Module zusammenhängen

### 6.1 Wer schreibt, wer liest

| Daten | Schreibt | Liest |
|---|---|---|
| DB1 Messwerte, Fault, Alarme | FC5 → FC2 / FC3 (OB35) | FC6, FB4, FB6, FC7, HMI |
| DB1 Bereiche, Grenzwerte | FC4 (OB100 NW2) | FC2, FC3, HMI |
| DB2 `SeqOpen`, `SeqSP`, `SeqStart`, `SeqSpeed` (AP201) | FB5 (OB1) | FB1, FB2, FB3 |
| DB2 `AP202.SeqSpeed` | FB4 (OB35) | FB3 AP202 |
| DB2 `Interlock` AP201 / AP202 | FC6 (OB1) | FB3 |
| DB2 Rückmeldungen (Opened, Running, Fault, AutoMode …) | FB1, FB2, FB3 (OB1) | FC6, FB5, FB4, FC7, HMI |
| DB2 Hmi… Befehle | HMI (und FB5 Schritt 10) | FB1, FB2, FB3 |
| DB13 `Auto`, `SP` | FB5 (Kette aktiv) oder HMI (Bild Control) | FB4 |
| DB13 `InTolerance` | FB4 | FB5 |
| DB14 HmiStart / Stop / Reset | HMI | FB5 |
| DB16 Alarmwörter | FC7 | HMI |
| DB16 DpFailCount | OB100 NW2, FC8 | FC7 |
| DB14 Step | FB5, OB100 NW3 (:= 0) | FB5, HMI |

### 6.2 Die wichtigsten Wirkketten

**Trockenlaufschutz**
`CL201 (Sensor) → FC5/FC2 (OB35): AlarmLL → FC6 (OB1): AP201.Interlock = 0 → FB3: run := FALSE → Steuerwort 16#047E → Pumpe stoppt`

**Automatikbetrieb eines Ventils**
`HMI START → DB14.HmiStart → FB5: Schritt 10 → HmiAuto an alle Geräte → FB1: AutoMode → FB5: Schritt 20, SeqOpen → FB1: CmdOpen → AS-i-Ausgang → Ventil öffnet → Endlage → FB1: Opened → FB5: routeOpen → Schritt 30`

**Durchflussregelung**
`CF204 → FC5/FC3 → DB1.CF204.Value → FB4 (OB35) → Out → DB2.AP202.SeqSpeed → FB3 AP202 (OB1, Auto) → Drehzahl-Sollwert → Pumpe → Durchfluss → CF204 …`
Solange die Pumpe steht oder der Regler in Hand ist, folgt der Reglerausgang der aktuellen Drehzahl (TrackValue) → stoßfreies Umschalten.

**Meldung**
`Gerät / Messung → Fault-Bit in DB1/DB2 → FC7 (OB35) → Bit im Alarmwort DB16 → WinCC Bitmeldung`

**Bedienung von Hand**
`Pop-up MANUAL → DB2.HmiMan → FB1/2/3: AutoMode = 0 → Pop-up OPEN / START / Sollwert → Gerät folgt dem Bediener (Verriegelung gilt weiter)`

---

## 7. Besonderheiten beim Anlauf

| # | Situation | Was passiert | Bewertung |
|---|---|---|---|
| 1 | jeder Anlauf (auch nach Stromausfall) | Programm läuft **sofort** (keine Wiederanlaufsperre mehr, M0.2 seit 09.10.2026 entfernt) | **gewollt** (Martin 09.10.2026: Erstinbetriebnahme abgeschlossen, U-130) |
| 2 | Kette stand in Schritt 0 | nichts läuft an; Geräte im Auto warten auf die Kette, Geräte im Hand behalten ihren Handbefehl | ok |
| 3 | Auf/Zu-Ventil war **von Hand geöffnet** | `CmdOpen` ist remanent → Ventil öffnet **sofort nach dem Anlauf** wieder (bisher erst nach dem Setzen von M0.2) | bewusst so (Martin, 29.09. und 09.10.2026) |
| 4 | Stellventil im Handbetrieb | fährt wieder auf den alten `HmiSP` | bewusst so |
| 5 | Pumpe im Handbetrieb | bleibt **aus** – gespeicherter Handstart `ManRun` wird von OB100 NW4/5 gelöscht | sicher |
| 6 | STOP **während die Kette lief** (Schritt 10 … 80) | **Seit 29.09.2026 gelöst:** OB100 NW3 setzt `Step` := 0 → nach dem Anlauf steht die Kette auf idle, Geräte im Auto bekommen keine Befehle (Ventile zu, Pumpen aus). Vorher galt: `Step` remanent → Kette machte im selben Schritt weiter. | erledigt (U-124) |
| 7 | HMI-Taste im STOP gedrückt | Bit bleibt im DB stehen und wird im ersten Zyklus nach dem Anlauf ausgeführt (z. B. START) | Hinweis |
| 8 | PROFIBUS-Slaves noch nicht bereit | Werte über `:P` nicht lesbar (Zugriffsfehler → OB122, leer); PA-Status nicht GOOD → Fault; OB86 zählt → Meldung 37 bis alle da sind | *(im Online-Test prüfen)* |
| 9 | Mittelwert FB6 | enthält die ersten 10 s noch Werte von vor dem STOP | unkritisch |
| 10 | Messwerte nach dem Anlauf | FC5 und FC7 laufen ab dem ersten OB35 → HMI zeigt nach ≤ 100 ms aktuelle Werte und Alarme (früher bei M0.2 = 0 eingefroren) | ok |

---

## 8. Kurzfassung

1. **STOP → RUN:** System löscht nicht remanente Bereiche (bei uns fast nichts, weil alle DBs remanent sind) → **OB100** einmal → danach **OB1** zyklisch und **OB35** alle 100 ms.
2. **OB100** schreibt über **FC4** die Messbereiche und Grenzwerte, weil DB1 sonst nur Nullen enthält, setzt den Stationsausfall-Zähler auf 0, die Schrittkette auf idle und löscht den gespeicherten Handstart der Pumpen. Danach läuft das Anwenderprogramm **sofort** (keine Freigabe M0.2 mehr).
3. **OB35** liefert alle 100 ms frische Messwerte (FC5 → FC2 / FC1 / FC3), regelt (FB4 mit CONT_C), mittelt (FB6) und bildet die Alarmwörter (FC7).
4. **OB1** entscheidet (FC6 Verriegelungen, FB5 Schrittkette) und führt aus (FB1 / FB2 / FB3 → Ausgänge).
5. Alle Bausteine tauschen Daten **nur über DB1, DB2, DB13, DB14, DB16** aus – dieselben DBs liest und beschreibt das HMI.
6. Werte werden auf fünf Arten gesetzt: Startwert beim Laden, einmal im Anlauf, in jedem Aufruf neu, gespeicherter Zustand (remanent), Taster-Impuls.

---

## 9. Nächste Dateien in diesem Ordner (Vorschlag)

| Datei | Inhalt |
|---|---|
| `01_Startup_OB100_FC4.md` | Anlauf im Detail |
| `02_Measurements_FC5_FC2_FC1_FC3.md` | Messwertverarbeitung Zeile für Zeile, mit Rechenbeispielen |
| `03_Interlocks_FC6.md` | Verriegelungen |
| `04_Sequence_FB5.md` | Schrittkette Zeile für Zeile |
| `05_Devices_FB1_FB2_FB3.md` | Gerätebausteine Zeile für Zeile |
| `06_FlowControl_FB4_FB6.md` | Regler, CONT_C, Ringpuffer |
| `07_Alarms_FC7_OB86_FC8.md` | Meldungen und Diagnose |
| `08_HMI_Interface.md` | Was das HMI wo liest und schreibt |
