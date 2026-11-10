# 05 – FC5 „ReadMeasurements“ erklärt

> Teil der Bausteinreihe in `_Program_Explanation` (Einstieg: `Program_Overview.md`).
> Grundlage: TIA-Druck `Program-Modules(Print)_2026_10_09/01_Program Blocks/FCs.pdf`, ReadMeasurements [FC5]; PLC-Variablen (`PLCTags.md`); CPU-Eigenschaften (`HW_PLC_1_Konfiguration.md`). Zeilennummern = TIA-Editor.

---

## 1. Aufgabe in einem Satz

FC5 ist der **Verteiler für alle Messwerte**: Er liest jeden Messkanal von der Peripherie und gibt ihn an den passenden Verarbeitungsbaustein (FC2 bzw. FC3) mit dem passenden Platz in DB1 weiter.

Name: **Read** (einlesen) **Measurements** (Messungen).

## 2. Wo und wie oft wird FC5 aufgerufen?

```
OB35 (alle 100 ms) → Network 1 → FC5   [ohne Bedingung]
                                   ├─ 1× Zuweisung CL101
                                   ├─ 7× FC2 ProcessAI    (→ je 1× FC1)
                                   └─ 3× FC3 ProcessAI_PA
```

**Warum im OB35 und nicht im OB1?** OB35 kommt **genau alle 100 ms**. Der Regler FB4 (läuft direkt nach FC5) rechnet mit fester Abtastzeit 100 ms und der Ringpuffer FB6 mit „100 Werte = 10 s“. Beides stimmt nur, wenn die Messwerte im festen Takt frisch sind. Im OB1 schwankt die Zykluszeit.

---

## 3. Block Interface

```
Input     –
Output    –
InOut     –
Temp      –
Constant  –
Return
    ReadMeasurements   Void
```

**Komplett leer – warum?** Wie FC4 ist FC5 **projektspezifisch**: Er kennt jeden Kanal beim Namen (PLC-Variablen) und jeden Platz in DB1. Er braucht von außen nichts und gibt nichts zurück – alle Ergebnisse schreiben FC2/FC3 über ihren InOut direkt in DB1.

Seine Rolle ist die einer **Verdrahtungsliste in Codeform**: „Kanal X gehört zu Messstelle Y“. Die eigentliche Arbeit machen die allgemeinen Bausteine FC2 und FC3.

---

## 4. Programminhalt Zeile für Zeile

Stand **09.10.2026** (Druck + Korrektur laut Screenshot) – jeder Aufruf steht jetzt auf **einer** Zeile (vorher zwei bzw. drei Zeilen), CT203 ist vorübergehend abgeschaltet (Abschnitt 7).

```scl
0001 // Reads the peripheral area and hands every channel to the common
0002 // processing block. Called cyclically from OB35.
0003
0004 // binary input on the CPU onboard DI - inside the process image
0005 "Measurements".CL101_High := "LFA01CL101_High";
0006
0007 // SM 331 AI 8x12Bit, slot 4, addresses 256..271
0008 // above 127 -> outside the process image -> direct peripheral access
0009 "ProcessAI"(Raw := "LFA01CF203_Raw":P, M := "Measurements".CF203);
0010 "ProcessAI"(Raw := "LFA01CL201_Raw":P, M := "Measurements".CL201);
0011 "ProcessAI"(Raw := "LFA01CP201_Raw":P, M := "Measurements".CP201);
0012 "ProcessAI"(Raw := "LFA01CT201_Raw":P, M := "Measurements".CT201);
0013 "ProcessAI"(Raw := "LFA01CT202_Raw":P, M := "Measurements".CT202);
0014 //"ProcessAI"(Raw := "LFA01CT203_Raw":P, M := "Measurements".CT203);
0015 "ProcessAI"(Raw := "LFA01CT204_Raw":P, M := "Measurements".CT204);
0016
0017 // PROFIBUS PA measurements - IEEE-754 float plus status byte
0018 "ProcessAI_PA"(Value := "LFA01CF204_Value":P, Status := "LFA01CF204_Status":P, M := "Measurements".CF204);
0019 "ProcessAI_PA"(Value := "LFA01CP202_Value":P, Status := "LFA01CP202_Status":P, M := "Measurements".CP202);
0020 "ProcessAI_PA"(Value := "LFA01CP203_Value":P, Status := "LFA01CP203_Status":P, M := "Measurements".CP203);
0021 "Measurements".CT203.Raw := 0;
0022 "Measurements".CT203.Value := 0.0;
0023 "Measurements".CT203.Fault := FALSE;
0024 "Measurements".CT203.AlarmHH := FALSE;
0025 "Measurements".CT203.AlarmH := FALSE;
0026 "Measurements".CT203.AlarmL := FALSE;
0027 "Measurements".CT203.AlarmLL := FALSE;
0028
```

> **Korrigiert am 09.10.2026 (T-40):** Im Druck war Zeile 0015 (CT204) statt Zeile 0014 (CT203) auskommentiert. Martin hat das korrigiert (Screenshot) – der Code oben zeigt den richtigen Stand.

### 4.1 Zeile 0005 – Hochstandschalter CL101

`LFA01CL101_High` = **%I124.0**, ein Digitaleingang auf der CPU (DI 24 der 314C). Wird 1:1 nach DB1 kopiert, damit alle Messdaten an **einem** Ort liegen (HMI, FC7).

Hier steht **kein `:P`**: Adresse 124 liegt **im Prozessabbild** (Adressen 0 … 127). Gelesen wird also der Wert, den das Betriebssystem zu Beginn des letzten OB1-Zyklus ins Prozessabbild geholt hat. Für einen Schalter ist das völlig ausreichend.

Bedeutung: 1 = Schalter OK (kein Hochstand), 0 = Hochstand **oder** Drahtbruch → FC7 Zeile 0099 meldet bei 0 (Meldung 29).

### 4.2 Zeile 0009–0015 – 7 verdrahtete Messungen → FC2

| Zeile | Kanal | Adresse | Messstelle in DB1 | Stand 09.10.2026 |
|---|---|---|---|---|
| 0009 | AI 0 | %IW256 | CF203 | aktiv |
| 0010 | AI 1 | %IW258 | CL201 | aktiv |
| 0011 | AI 2 | %IW260 | CP201 | aktiv |
| 0012 | AI 3 | %IW262 | CT201 | aktiv |
| 0013 | AI 4 | %IW264 | CT202 | aktiv |
| 0014 | AI 7 | %IW270 | CT203 | **auskommentiert** – Fühler nicht angeschlossen (T-36) |
| 0015 | AI 6 | %IW268 | CT204 | aktiv |

(AI 5 = %IW266 ist frei/Reserve.)

Aufbau eines Aufrufs:
```scl
"ProcessAI"(Raw := "LFA01CF203_Raw":P, M := "Measurements".CF203);
//          Input: Rohwert direkt von der Karte   InOut: Datensatz in DB1
```
In C etwa: `ProcessAI(read_peripheral(IW256), &Measurements.CF203);`

### 4.3 Was bedeutet `:P`?

Die CPU hat zwei Wege, einen Eingang zu lesen:

| | Prozessabbild (ohne `:P`) | Peripheriezugriff (mit `:P`) |
|---|---|---|
| Wie | Betriebssystem kopiert **vor jedem OB1-Zyklus** alle Eingänge in einen Speicher (PAE), das Programm liest diese Kopie | Programm liest **direkt von der Baugruppe / dem Bus** im Moment der Anweisung |
| Bereich bei uns | Adressen **0 … 127** | jede Adresse |
| Vorteil | schnell, innerhalb eines Zyklus konstant | **aktueller Wert**, auch außerhalb des Prozessabbilds |

Warum hier `:P`:
1. Die Analogkarte liegt auf **256 … 271**, die PA-Geräte auf **293 … 317** – beides **über 127**, also **gar nicht im Prozessabbild** (Kommentar Zeile 0008). Ohne `:P` würde der Compiler den Zugriff zwar annehmen, aber im Prozessabbild steht dafür nichts.
2. FC5 läuft im **OB35**. Selbst wenn die Werte im Prozessabbild lägen, würden sie dort nur bei jedem OB1-Zyklus erneuert. Mit `:P` holt sich OB35 alle 100 ms garantiert den echten aktuellen Wert.

In der PLC-Variablentabelle steht die Variable trotzdem als `%IW256` (ohne P). Das `:P` hängt man **beim Zugriff** im Code an, nicht an die Variable.

### 4.4 Zeile 0018–0020 – 3 PROFIBUS-PA-Messungen → FC3

| Zeile | Gerät | Value (Real) | Status (Byte) | Messstelle |
|---|---|---|---|---|
| 0018 | CF204 (Adr. 18) | %ID313 | %IB317 | CF204 |
| 0019 | CP202 (Adr. 16) | %ID293 | %IB297 | CP202 |
| 0020 | CP203 (Adr. 17) | %ID303 | %IB307 | CP203 |

`%ID` = Doppelwort (4 Byte) = Platz für eine Real-Zahl. Das Statusbyte liegt **direkt dahinter** (313 + 4 = 317).

---

## 5. Reihenfolge und Zeitverhalten

- FC5 läuft in OB35 **vor** FB4, FB6 und FC7 → diese drei arbeiten immer mit den Werten **dieses** 100-ms-Takts.
- OB1 (FC6, FB5) liest DB1 einfach, wann er dran ist → er sieht immer die Werte des letzten OB35. Maximal 100 ms alt – für Verriegelungen und Schrittkette reicht das.
- Rechenzeit: 1 Zuweisung + 10 Bausteinaufrufe, alles einfache Arithmetik → Bruchteil einer Millisekunde, weit unter 100 ms.

---

## 6. Gut zu wissen

- **Neue Messstelle hinzufügen:** PLC-Variable anlegen, Element in DB1 (typAI oder typAI_PA), **eine** Aufrufzeile in FC5, Grenzwerte in FC4. FC2/FC3 bleiben unverändert – genau dafür sind sie allgemein gebaut.
- **Teilnehmer ausgefallen:** Ist ein PA-Gerät nicht erreichbar, schlägt der `:P`-Zugriff fehl → Betriebssystem ruft **OB122** (leer, verhindert nur den STOP). Was dann im gelesenen Wert steht, ist nicht definiert *(im Online-Test prüfen)*. Gemeldet wird der Ausfall über OB86/FC8 → Meldung 37.
- **Wert und Status in zwei Zugriffen** *(Hinweis)*: Wert (4 Byte) und Status (1 Byte) eines PA-Geräts werden mit zwei getrennten `:P`-Zugriffen gelesen. Ist das Modul in der GSD als „konsistent über die gesamte Länge“ (5 Byte) definiert, empfiehlt Siemens bei der S7-300 für Datenbereiche > 4 Byte das Lesen mit SFC14 „DPRD_DAT“. Ob die Einzelzugriffe hier sauber funktionieren, im Online-Test prüfen (U-125).

---

## 7. CT203 vorübergehend abgeschaltet (T-36, seit 08.10.2026)

Der Temperaturfühler CT203 (AI 7, %IW270) ist **nicht angeschlossen**. Der offene Eingang liefert 32767 (Überlauf) → FC2 würde dauerhaft **Fault** und damit eine Meldung im HMI erzeugen. Deshalb:

1. Der FC2-Aufruf für CT203 wird **auskommentiert** (`//` am Zeilenanfang).
2. Am Ende von FC5 (Zeile 0021 – 0027) werden die CT203-Werte fest auf 0 / FALSE gesetzt → keine Alarme, HMI zeigt 0.0.

Rückbau, sobald CT203 angeschlossen ist: `//` vor dem CT203-Aufruf entfernen und die Zeilen 0021 – 0027 löschen.

### 7.1 Vertauschung im Druck 09.10.2026 – korrigiert (T-40)

Im Druck vom 09.10.2026 war versehentlich Zeile 0015 (CT204) auskommentiert und Zeile 0014 (CT203) aktiv → CT204 wurde nicht gelesen. Am 09.10.2026 korrigiert (Screenshot Martin):

| Zeile | Inhalt jetzt |
|---|---|
| 0014 | `//"ProcessAI"(Raw := "LFA01CT203_Raw":P, M := "Measurements".CT203);` – aus |
| 0015 | `"ProcessAI"(Raw := "LFA01CT204_Raw":P, M := "Measurements".CT204);` – aktiv |
| 0021 – 0027 | CT203 fest auf 0 / FALSE |

Prüfen beim nächsten Online-Termin: `"Measurements".CT204.Value` ändert sich wieder (Beobachtungstabelle oder HMI).
