# 06 – FC6 „Interlocks“ erklärt

> Teil der Bausteinreihe in `_Program_Explanation` (Einstieg: `Program_Overview.md`).
> Grundlage: TIA-Druck `Program-Modules(Print)_2026_10_09/01_Program Blocks/FCs.pdf`, Interlocks [FC6].

---

## 1. Aufgabe in einem Satz

FC6 bildet die **Freigaben** (Verriegelungen) für die beiden Pumpen: Eine Pumpe darf nur laufen, wenn genug Wasser im Tank ist, ein Weg für das Wasser offen ist und – bei AP202 – die Vorpumpe AP201 läuft.

Name: **Interlocks** = Verriegelungen.

## 2. Wo und wie oft wird FC6 aufgerufen?

```
OB1 Network 3 → FC6   [jeder Zyklus, ohne Bedingung]
```

FC6 läuft im OB1 **vor** FB5 (Schrittkette) und **vor** FB3 (Pumpen) → die Pumpenbausteine sehen im selben Zyklus schon die aktuelle Freigabe.

---

## 3. Sprache: KOP statt SCL

FC6 ist der einzige FC in **KOP** (Kontaktplan, LAD). Verriegelungen sind reine UND/ODER-Verknüpfungen – im Kontaktplan sieht man sie wie einen Stromlaufplan, und ein Instandhalter kann sie online direkt „mitverfolgen“ (grün = Strom fließt).

| KOP-Symbol | Name | Bedeutung | SCL | C |
|---|---|---|---|---|
| `─┤ ├─` | Schließer | Durchgang, wenn Bit = 1 | `x` | `x` |
| `─┤/├─` | Öffner | Durchgang, wenn Bit = 0 | `NOT x` | `!x` |
| Kontakte hintereinander | Reihenschaltung | UND | `a AND b` | `a && b` |
| Kontakte übereinander (Zweig) | Parallelschaltung | ODER | `a OR b` | `a \|\| b` |
| `─( )─` | Spule (Zuweisung) | Ergebnis ins Bit schreiben – **jeden Zyklus**, 1 oder 0 | `y := …;` | `y = …;` |

Eine einfache Spule `( )` ist **kein Speicher**: Sobald die Bedingung wegfällt, wird das Bit im selben Zyklus 0. Für eine Verriegelung ist das genau richtig.

---

## 4. Block Interface

```
Input     –
Output    –
InOut     –
Temp
    LevelOK     Bool    Zwischenergebnis „Füllstand OK“ (Offset 0.0)
Constant  –
Return
    Interlocks  Void
```

| Bereich | Warum so |
|---|---|
| Input / Output / InOut leer | FC6 ist **projektspezifisch**: Er liest direkt DB1 (Messwerte) und DB2 (Ventile, Pumpe) und schreibt direkt die zwei Freigabebits in DB2. Parameter würden nur den Aufruf aufblähen. |
| Temp `LevelOK` | Die Bedingung „Füllstand OK“ wird von **beiden** Pumpen gebraucht. Einmal in Netzwerk 1 gebildet, in Netzwerk 2 und 3 wiederverwendet → keine doppelte Logik. Temp, weil nur während dieses Aufrufs nötig; Netzwerk 1 schreibt es **vor** der Verwendung. |
| Return Void | kein Ergebnis zurück, alles steht in DB2 |

---

## 5. Programminhalt – drei Netzwerke

### Network 1 – „Füllstand OK (Trockenlaufschutz)“

```
  "Measurements".CL201.AlarmLL   "Measurements".CL201.Fault            #LevelOK
 ────────┤/├──────────────────────────┤/├───────────────────────────────( )──
      %DB1.DBX62.3                 %DB1.DBX62.4
```

```scl
#LevelOK := NOT "Measurements".CL201.AlarmLL AND NOT "Measurements".CL201.Fault;
```

Zwei **Öffner** in Reihe: Füllstand ist OK, wenn
- **kein LL-Alarm** (Füllstand nicht ≤ 10 %, mit Hysterese bis 11 %, aus FC2) **und**
- **kein Sensorfehler** (Drahtbruch etc., aus FC2).

**Warum auch der Fault?** Bei einem kaputten Sensor weiß niemand, wie viel Wasser im Tank ist. FC2 schaltet bei Fault die Grenzwertalarme ab (`NOT Fault AND …`) – ohne den zweiten Öffner wäre die Pumpe dann **frei**, obwohl der Tank leer sein könnte. So gilt: **Sensor unklar → sicherer Zustand → Pumpen gesperrt.**

### Network 2 – AP201

```
   #LevelOK      "Devices".AA104.Opened   "Devices".AA202.Readback          "Devices".AA203.Readback    "Devices".AP201.Interlock
 ────┤ ├────┬─────────┤ ├────────────────[ > Real  5.0 ]────────┬───────[ > Real  5.0 ]──────────────( )──
            │    %DB2.DBX5.2               %DB2.DBD46           │        %DB2.DBD76                %DB2.DBX128.0
            │  "Devices".AA102.Opened   "Devices".AA201.Readback│
            └─────────┤ ├────────────────[ > Real  5.0 ]────────┘
                 %DB2.DBX3.2               %DB2.DBD16
```

```scl
"Devices".AP201.Interlock := #LevelOK
    AND (("Devices".AA104.Opened AND "Devices".AA202.Readback > 5.0)
      OR ("Devices".AA102.Opened AND "Devices".AA201.Readback > 5.0))
    AND "Devices".AA203.Readback > 5.0;
```

> **Stand 05.10.2026 (U-127):** Vergleicher auf die Iststellung (Readback aus DB2) der Stellventile ergänzt, damit der **ganze Weg bis zurück in den Tank** offen ist. AA106 / AA107 werden nicht benutzt → einziger Rückweg ist AA203.

AP201 darf laufen, wenn der Füllstand OK ist **und** ein kompletter Weg zurück in den Tank offen ist:
- **oben:** AA104 → (AA015 Rückschlag) → **AA202** → AA203 → Tank, **oder**
- **unten:** AA102 → AA013 → AP202 → AA014 → (AA016 Rückschlag) → **AA201** → AA203 → Tank.

Sonst würde die Pumpe gegen geschlossene Ventile fördern („gegen Null fördern“) → Druckanstieg, Erwärmung, Verschleiß.

`Readback > 5.0`: Iststellung des Stellventils (von FB2 nach DB2 geschrieben). 5 % statt 0, weil ein geschlossenes ND9000 oft 0,2 … 0,5 % zurückmeldet.

`Opened` kommt von FB1 (Endlage „offen“ erreicht, nicht nur befohlen).

### Network 3 – AP202

```
 "Devices".AP201.Running  #LevelOK  "Devices".AA101.Opened    "Devices".AA201.Readback  "Devices".AA203.Readback  "Devices".AP202.Interlock
 ────────┤ ├────────────────┤ ├─────┬───────┤ ├───────┬─────────[ > Real  5.0 ]─────────[ > Real  5.0 ]───────────( )──
     %DB2.DBX128.1                  │  %DB2.DBX1.2    │          %DB2.DBD16                %DB2.DBD76              %DB2.DBX158.0
                                    │ "Devices".AA102.Opened
                                    └───────┤ ├───────┘
                                       %DB2.DBX3.2
```

```scl
"Devices".AP202.Interlock := "Devices".AP201.Running AND #LevelOK
                             AND ("Devices".AA101.Opened OR "Devices".AA102.Opened)
                             AND "Devices".AA201.Readback > 5.0
                             AND "Devices".AA203.Readback > 5.0;
```

AP202 darf laufen, wenn
- **AP201 läuft** (Aufgabenstellung: „AP201 must run when AP202 runs“ – AP202 bekommt sein Wasser von AP201),
- der Füllstand OK ist,
- AA101 **oder** AA102 offen ist (Zulauf zu AP202),
- **AA201 und AA203** offen sind (Druckseite: Weg zurück in den Tank).

`Running` kommt von FB3 (Statuswort des Umrichters, Bit 2) – also die **echte Rückmeldung**, nicht nur der Startbefehl.

---

## 5a. Hydraulik dazu – warum genau diese Ventile *(aus Bild Overview / R&I)*

```
Tank ─AA004─┬──────────AA007──► AP201 ──AA010──┬──AA104──► (weiter zu AA202 / Ausgang)
            │                                  │
          AA101                              AA102
            │                                  │
            └────────────────┬─────────────────┘
                             ▼
                   AA013 ──► AP202 ──AA014──AA016──AA201──► zurück in die obere Leitung
```

| Ventil | Lage | Bedeutung für die Pumpen |
|---|---|---|
| AA104 | obere Leitung **hinter** AP201 | Druckseite AP201 → Weg weiter Richtung AA202 / Ausgang |
| AA102 | Abzweig **hinter** AP201 nach unten | Druckseite AP201 **und** Zulauf AP202 (Reihenschaltung: AP201 fördert in AP202) |
| AA101 | Abzweig **vor** AP201 (Tankseite) nach unten | Zulauf AP202 direkt aus dem Tank, an AP201 vorbei |

- **AP201** braucht einen offenen Weg **hinter** sich → AA104 oder AA102.
- **AP202** braucht einen offenen **Zulauf** → AA102 (von AP201) oder AA101 (vom Tank).
- Standard-Förderweg der Sequenz: nur **AA102** offen → AP201 und AP202 in Reihe, beide Freigaben erfüllt.

**Seit 05.10.2026 (U-127):** FC6 prüft den **ganzen Weg** bis AA203 (einziger Rückweg, AA106 / AA107 werden nicht benutzt). Handventile kann die SPS nicht prüfen – dafür der Hinweistext im Bild Sequence.

| Situation | Wirkung |
|---|---|
| Sequenz Schritt 20 | AA201 / AA203 fahren auf 100 % → Freigaben kommen, sobald > 5 %; ist ein Stellventil langsamer als die Auf/Zu-Ventile, wartet Schritt 30 kurz (Timeout 20 s) |
| Sequenz Schritt 70 | Ventile fahren schon zu → Pumpen verlieren die Freigabe und stoppen zusätzlich über die Verriegelung – unkritisch |
| Handbetrieb | Bediener muss zuerst AA203 (und für AP202 bzw. den unteren Weg AA201) öffnen |

## 6. Wie die Freigabe wirkt

```
FC6 (OB1 NW3) → "Devices".AP20x.Interlock → FB3 (OB1 NW13/14) Zeile 0048:
                                             IF NOT #Interlock THEN #run := FALSE;
                                           → Steuerwort 16#047E (Stopp)
```

- Die Verriegelung gilt in **jeder Betriebsart** – Auto und Hand. Auch der Bediener kann eine Pumpe ohne Freigabe nicht starten.
- Fällt die Freigabe im Lauf weg (z. B. Füllstand ≤ 10 %), stoppt die Pumpe **im selben OB1-Zyklus**.
- Kaskade: Stoppt AP201, fällt `AP201.Running` → im nächsten Zyklus fällt `AP202.Interlock` → AP202 stoppt ebenfalls.
- FB3 schreibt zusätzlich `InterlockMissing = NOT Interlock` → Anzeige „INTERLOCKED“ im Pop-up und Warnung 11 / 12 über FC7.

## 7. Wer setzt die Bits, die FC6 liest?

| Bit | geschrieben von | wann |
|---|---|---|
| CL201.AlarmLL, CL201.Fault | FC2 (über FC5) | OB35, alle 100 ms |
| AA101 / AA102 / AA104.Opened | FB1 | OB1, nach FC6 → FC6 sieht den Wert des **letzten** Zyklus |
| AP201.Running | FB3 | OB1, nach FC6 → Wert des letzten Zyklus |

Ein Zyklus Verzögerung (wenige ms) ist für eine Verriegelung unkritisch.

---

## 8. Gut zu wissen

- **Stellventil-Rückmeldung:** Ist der Readback ungültig (Status BAD), bleibt der Wert meist 0 bzw. alt → im Zweifel Pumpe gesperrt.
- **Ventile haben keine Verriegelung:** In OB1 ist bei FB1 / FB2 `Interlock = "AlwaysTRUE"`. Die Ventile sind also nie gesperrt – nur die Pumpen (bewusst so, U-67).
- **Warnung 11 / 12 im Stillstand** *(Hinweis, U-126)*: Im Ruhezustand sind alle Ventile zu und AP201 steht → beide Freigaben fehlen → FC7 meldet „AP201/AP202 start blocked by interlock“ **dauerhaft**, auch wenn niemand die Pumpe starten will.
- **Welche Ventile genau Saug- oder Druckseite sind**, steht nicht im Programm; die Zuordnung ergibt sich aus dem R&I. Mit dem Standard-Förderweg der Sequenz (nur AA102 offen) sind beide Pumpen frei.
