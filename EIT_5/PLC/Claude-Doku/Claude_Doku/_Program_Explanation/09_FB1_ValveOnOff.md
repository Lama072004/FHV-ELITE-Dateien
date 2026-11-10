# 09 – FB1 „ValveOnOff“ erklärt

> Teil der Bausteinreihe in `_Program_Explanation` (Einstieg: `Program_Overview.md`).
> Grundlage: TIA-Druck `Program-Modules(Print)_2026_10_09/01_Program Blocks/FBs.pdf`, ValveOnOff [FB1]; DBs.pdf (DB3 … DB7). Zeilennummern = TIA-Editor.

---

## 0. Vorab: Was bei FBs neu ist

| | FC (bisher) | FB (ab jetzt) |
|---|---|---|
| Gedächtnis | keins (nur über globale DBs) | **Static-Variablen** im eigenen **Instanz-DB** |
| Aufruf | `"FC"(…)` | `"Instanz-DB"(…)` – z. B. OB1 NW5: FB1 mit **DB3 „ValveOnOff_AA101“** |
| Parameter | alle müssen beschaltet sein | dürfen offen bleiben (dann gilt der Wert im Instanz-DB) |

Ein Code (FB1), **fünf Instanz-DBs** (DB3 … DB7) → jedes Ventil hat sein eigenes Gedächtnis (eigene Bewegungszeit, eigene Flanken).

---

## 1. Aufgabe in einem Satz

FB1 steuert **ein Auf/Zu-Ventil am AS-i-Bus**: Betriebsart Auto/Hand, Öffnen/Schließen von der Sequenz oder vom Bediener, Verriegelung, Auswertung der beiden Endlagenschalter und **Laufzeitüberwachung** (15 s).

Name: **Valve** (Ventil) **OnOff** (auf/zu).

## 2. Wo und wie oft wird FB1 aufgerufen?

```
OB1 (jeder Zyklus) → NW5 … NW9 → FB1 mit DB3 … DB7
```

| NW | Ventil | Instanz-DB | LS_Open | LS_Closed | CmdOpen → | V (InOut) |
|---|---|---|---|---|---|---|
| 5 | AA101 | DB3 | %I0.0 | %I0.1 | %Q1.4 | "Devices".AA101 |
| 6 | AA102 | DB4 | %I0.2 | %I0.3 | %Q1.5 | "Devices".AA102 |
| 7 | AA104 | DB5 | %I1.4 | %I1.5 | %Q1.6 | "Devices".AA104 |
| 8 | AA106 | DB6 | %I1.6 | %I1.7 | %Q1.7 | "Devices".AA106 |
| 9 | AA107 | DB7 | %I1.0 | %I1.1 | %Q1.0 | "Devices".AA107 |

Bei allen: `SeqOpen` = `"Devices".AAxxx.SeqOpen` (von FB5), `Interlock` = `"AlwaysTRUE"`, `SeqAutoReq` / `SeqManReq` = false.
Die Ein- und Ausgänge liegen auf Adresse 0 … 3 (AS-i-Gateway) → **im Prozessabbild**, deshalb **ohne `:P`**.

FB1 läuft **nach** FB5 → die Befehle der Sequenz wirken im selben Zyklus.

---

## 3. Block Interface

```
Input
    LS_Open      Bool   Endlage „offen“ (AS-i)
    LS_Closed    Bool   Endlage „zu“ (AS-i)
    SeqOpen      Bool   Öffnen-Befehl der Sequenz
    SeqAutoReq   Bool   Programm schaltet auf Auto      (nicht beschaltet)
    SeqManReq    Bool   Programm schaltet auf Hand      (nicht beschaltet)
    Interlock    Bool   TRUE = Öffnen erlaubt           (immer TRUE)
Output
    CmdOpen      Bool   Ausgang zum AS-i-Slave
InOut
    V            "typValveOnOff"   Gerätedaten in DB2 "Devices"
Static
    TravelTime   Time   T#15S   maximale Stellzeit
    MoveStart    Time           Zeitpunkt Bewegungsbeginn
    TravelPrev   Bool           Flankenmerker „unterwegs“
    CmdPrev      Bool           Flankenmerker Befehl
Temp
    now          Time           Systemzeit
    travelling   Bool           Ventil ist unterwegs
```

### Input – Signale von außen

| Name | Warum Input |
|---|---|
| `LS_Open`, `LS_Closed` | Hardware-Signale – je Ventil andere Adresse → als Parameter, damit **ein** Code für alle passt |
| `SeqOpen` | Befehl der Sequenz (FB5 schreibt ihn nach DB2, OB1 legt ihn hier an) |
| `SeqAutoReq`, `SeqManReq` | vorgesehen, damit das Programm Auto/Hand umschalten kann; FB5 nutzt stattdessen `V.HmiAuto` (Schritt 10) → hier false |
| `Interlock` | Freigabe zum Öffnen; für Ventile nicht benötigt (U-67) → `"AlwaysTRUE"` |

### Output – `CmdOpen`

Der einzige Hardware-Ausgang: 1 = Ventil öffnen (Magnetventil des Antriebs), 0 = schließen. Als Output, weil OB1 ihn **direkt auf den Ausgang** %Q1.x legt.

### InOut – `V` vom Typ `"typValveOnOff"` (UDT3, 2 Byte)

Wie bei FC2: **Zeiger** auf den Bereich des Ventils in DB2. Über `V` liest FB1 die **Taster vom HMI** (HmiAuto, HmiMan, HmiOpen, HmiClose) und schreibt alles, was **HMI, FC6 und FB5** sehen sollen:

| Element | FB1 … | gelesen von |
|---|---|---|
| HmiAuto / HmiMan / HmiOpen / HmiClose | liest, **setzt zurück** | (vom HMI gesetzt) |
| AutoMode | liest + schreibt (gespeichert) | HMI, FB5 (allAuto) |
| CmdOpen | liest + schreibt (gespeichert im Handbetrieb) | HMI |
| LS_Open / LS_Closed / SeqOpen / Interlock | schreibt (Spiegel) | HMI |
| Opened / Closed / Moving | schreibt | **FC6**, **FB5**, HMI |
| FaultTimeout | schreibt | **FC7** (Meldung 1 … 5), HMI |
| ManualMode / InterlockMissing | schreibt | HMI (Sichtbarkeit im Pop-up) |

**Warum die Daten in DB2 und nicht im Instanz-DB?** So liegen alle Gerätedaten **an einer Stelle** (DB2 „Devices“) mit **einheitlicher Struktur** – das HMI, FC6, FB5 und FC7 greifen dort zu, ohne die Instanz-DBs zu kennen.

### Static – das Gedächtnis (im Instanz-DB DB3 … DB7)

| Name | Warum Static |
|---|---|
| `TravelTime` (T#15S) | **Parameter** je Ventil. Static statt Konstante, damit man ihn je Ventil im Instanz-DB ändern kann (z. B. AA106 langsamer → 20 s) |
| `MoveStart` | Zeitpunkt, an dem die Bewegung begann – muss bis zum nächsten Zyklus erhalten bleiben |
| `TravelPrev`, `CmdPrev` | Werte vom **letzten** Zyklus → zum Erkennen von **Flanken** (Bewegung beginnt, Befehl ändert sich) |

Genau das ist der Grund, warum FB1 ein **FB** und kein FC ist.

### Temp – Zwischenwerte

`now` (Systemzeit dieses Zyklus) und `travelling` (Ventil unterwegs) – werden in jedem Aufruf neu berechnet, bevor sie benutzt werden.

---

## 4. Programminhalt Zeile für Zeile

### 4.1 Zeile 0011 – 0014: Spiegeln

```scl
#V.LS_Open := #LS_Open;
#V.LS_Closed := #LS_Closed;
#V.SeqOpen := #SeqOpen;
#V.Interlock := #Interlock;
```
Die Eingänge werden nach DB2 kopiert, damit das HMI sie anzeigen kann (Pop-up, Diagnose).

### 4.2 Zeile 0019 – 0024: Betriebsart (SR-Verhalten, Hand dominant)

```scl
IF #V.HmiAuto OR #SeqAutoReq THEN  #V.AutoMode := TRUE;   END_IF;
IF #V.HmiMan  OR #SeqManReq  THEN  #V.AutoMode := FALSE;  END_IF;
```
- Wirkt wie ein **SR-Flipflop** (Kursvorgabe): Setzen = Auto, Rücksetzen = Hand. `AutoMode` bleibt gespeichert (DB2, remanent).
- **Hand steht unten → gewinnt**, wenn beide im selben Zyklus kommen. Kommentar im Code: „the operator wins, which is the safe direction“.
- `HmiAuto` kommt vom Pop-up **oder von FB5 Schritt 10** (die Sequenz „drückt“ AUTO für alle Geräte).

### 4.3 Zeile 0027 – 0036: Befehl

```scl
IF #V.AutoMode THEN
  #V.CmdOpen := #SeqOpen;              // Auto: Sequenz bestimmt
ELSE
  IF #V.HmiOpen  THEN #V.CmdOpen := TRUE;  END_IF;   // Hand: OPEN-Taste
  IF #V.HmiClose THEN #V.CmdOpen := FALSE; END_IF;   //       CLOSE-Taste
END_IF;
```
- **Auto:** `CmdOpen` folgt in jedem Zyklus `SeqOpen`.
- **Hand:** Die Taste setzt `CmdOpen` und es **bleibt gespeichert** (DB2), bis die andere Taste kommt. Befehle der Sequenz werden ignoriert (Kursvorgabe „no commands from the PLC program in manual mode“).
- Beim Umschalten Auto → Hand bleibt `CmdOpen` wie es war → das Ventil bleibt, wo es ist (stoßfrei).

### 4.4 Zeile 0039 – 0041: Verriegelung

```scl
IF NOT #Interlock THEN  #V.CmdOpen := FALSE;  END_IF;
```
Steht **nach** der Befehlslogik → gewinnt immer (Auto und Hand). Bei uns `Interlock` = AlwaysTRUE → wirkt derzeit nie.

### 4.5 Zeile 0044 – 0046: Rückmeldung

```scl
#V.Opened := #LS_Open AND NOT #LS_Closed;
#V.Closed := #LS_Closed AND NOT #LS_Open;
#V.Moving := NOT #V.Opened AND NOT #V.Closed;
```

| LS_Open | LS_Closed | Opened | Closed | Moving | Bedeutung |
|---|---|---|---|---|---|
| 1 | 0 | **1** | 0 | 0 | offen |
| 0 | 1 | 0 | **1** | 0 | zu |
| 0 | 0 | 0 | 0 | **1** | unterwegs |
| 1 | 1 | 0 | 0 | **1** | **unmöglich** → Sensorfehler (siehe 4.6) |

`AND NOT` stellt sicher, dass „beide gleichzeitig“ **nicht** als offen oder zu gilt. `Opened` / `Closed` sind die Signale, die **FC6** (Pumpenfreigabe) und **FB5** (`routeOpen`, `allClosed`) benutzen.

### 4.6 Zeile 0049 – 0074: Laufzeitüberwachung

```scl
0049 #now := TIME_TCK();

0053 #travelling := (#V.CmdOpen AND NOT #V.Opened) OR (NOT #V.CmdOpen AND NOT #V.Closed);
0054

0057 IF (#travelling AND NOT #TravelPrev) OR (#V.CmdOpen <> #CmdPrev) THEN
0058   #MoveStart := #now;
0059 END_IF;
0060 #TravelPrev := #travelling;
0061 #CmdPrev := #V.CmdOpen;

0063 IF #travelling THEN
0064   IF (#now - #MoveStart) > #TravelTime THEN
0065     #V.FaultTimeout := TRUE;
0066   END_IF;
0067 ELSE
0068   #V.FaultTimeout := FALSE;
0069 END_IF;

0072 IF #LS_Open AND #LS_Closed THEN
0073   #V.FaultTimeout := TRUE;
0074 END_IF;
```

| Zeile | Was |
|---|---|
| 0049 | `TIME_TCK()` = Systemzeit der CPU in ms (läuft seit dem Anlauf hoch) |
| 0053 | **unterwegs** = befohlen „auf“, aber noch nicht offen **oder** befohlen „zu“, aber noch nicht zu |
| 0057 – 0059 | **Stoppuhr starten**, wenn die Bewegung gerade beginnt (steigende Flanke von `travelling`) **oder** der Befehl sich ändert (Umkehr während der Fahrt) |
| 0060 – 0061 | Flankenmerker für den nächsten Zyklus merken (deshalb Static) |
| 0063 – 0066 | unterwegs **und** länger als 15 s → **FaultTimeout** |
| 0067 – 0068 | Endlage erreicht → Fehler geht **von selbst** weg |
| 0072 – 0074 | **beide Endlagen gleichzeitig** → Sensorfehler, sofort |

**Zeitmessung ohne Timer-Baustein:** Statt eines TON wird die Startzeit gemerkt und mit der aktuellen Systemzeit verglichen (`now − MoveStart`). Das spart einen Timer je Ventil und funktioniert in jedem Instanz-DB unabhängig.

**Beispiel:** Sequenz befiehlt AA102 auf

| Zeit | CmdOpen | LS_Open | LS_Closed | travelling | Wirkung |
|---|---|---|---|---|---|
| 0 s | 0 → **1** | 0 | 1 | 0 → **1** | Flanke → `MoveStart` = jetzt |
| 1 s | 1 | 0 | 0 | 1 | unterwegs, Moving = 1 |
| 4 s | 1 | **1** | 0 | **0** | offen → Opened = 1, kein Fehler |
| (Ventil klemmt) 15,1 s | 1 | 0 | 0 | 1 | **FaultTimeout = 1** → Meldung, FB5 wartet weiter (Timeout Schritt 20 nach 30 s) |

### 4.7 Zeile 0077 – 0081: Anzeige und Ausgang

```scl
#V.ManualMode := NOT #V.AutoMode;         // Sichtbarkeit OPEN/CLOSE im Pop-up
#V.InterlockMissing := NOT #Interlock;    // Anzeige „INTERLOCKED“
#CmdOpen := #V.CmdOpen;                   // → %Q1.x → AS-i → Ventil
```

### 4.8 Zeile 0084 – 0087: Taster zurücksetzen

```scl
#V.HmiAuto := FALSE;  #V.HmiMan := FALSE;  #V.HmiOpen := FALSE;  #V.HmiClose := FALSE;
```
Das HMI **setzt** die Bits nur (SetBit). FB1 wertet sie aus und löscht sie am Ende → **Tastfunktion** (Impuls für genau einen Zyklus).

---

## 5. Gut zu wissen

- **Remanenz:** `AutoMode` und `CmdOpen` stehen in DB2 (remanent) → nach STOP → RUN und Freigabe fährt ein vorher von Hand geöffnetes Ventil wieder auf (bewusst so, U-124).
- **Nach dem Anlauf:** FB1 läuft sofort (keine Freigabe M0.2 mehr) → ein im Handbetrieb geöffnetes Ventil (`CmdOpen` remanent) öffnet gleich wieder.
- **Fehler ohne Quittierung:** `FaultTimeout` geht von selbst weg, sobald die Endlage erreicht ist. Im HMI ist Meldung 1 … 5 trotzdem Klasse „Error“ → dort muss die **Meldung** quittiert werden.
- **TravelTime ändern:** im Instanz-DB (z. B. DB6 für AA106) den Wert ändern – oder im FB den Startwert, dann gilt er nach dem nächsten Laden mit Neuinitialisierung für alle.
