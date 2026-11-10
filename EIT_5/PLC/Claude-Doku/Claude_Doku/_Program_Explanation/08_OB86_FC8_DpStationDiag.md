# 08 – OB86 + FC8 „DpStationDiag“ erklärt

> Teil der Bausteinreihe in `_Program_Explanation` (Einstieg: `Program_Overview.md`).
> Grundlage: TIA-Druck `Program-Modules(Print)_2026_10_09` (OBs.pdf RACK_FLT [OB86], FCs.pdf DpStationDiag [FC8]). Zeilennummern = TIA-Editor.
> Allgemeines Systemverhalten der S7-300 ist mit **(System)** gekennzeichnet.

---

## 1. Aufgabe in einem Satz

Fällt ein PROFIBUS-Teilnehmer aus, meldet das Betriebssystem das über **OB86**. OB86 ruft **FC8** auf, und FC8 **zählt**, wie viele Teilnehmer gerade fehlen. Solange der Zähler > 0 ist, zeigt das HMI Meldung 37.

Namen: **OB86 RACK_FLT** = „Rack Fault“ (Baugruppenträger- / Stationsausfall), **FC8 DpStationDiag** = Diagnose der **DP-Stationen**.

---

## 2. Warum OB86 überhaupt da sein muss

**(System)** Fällt bei einer S7-300 ein DP-Slave aus und es gibt **keinen** OB86, geht die CPU in **STOP**. Mit OB86 (auch leer) läuft die CPU weiter. Das ist der wichtigste Grund für OB86.

Ohne Auswertung wüsste aber niemand an der HMI, dass ein Teilnehmer fehlt – die Werte würden einfach stehen bleiben. Deshalb ruft OB86 bei uns FC8 auf.

| Ereignis | Wer ruft | wann |
|---|---|---|
| Teilnehmer fällt aus (Kabel, Spannung, Adresse …) | Betriebssystem → OB86 mit **16#39** („kommend“) | sofort |
| Teilnehmer ist wieder da | Betriebssystem → OB86 mit **16#38** („gehend“) | sofort |
| Teilnehmer beim Anlauf noch nicht bereit | Betriebssystem → OB86 mit 16#39 nach dem Anlauf, 16#38 sobald er da ist | (System) |

OB86 hat **Priorität 26** → er unterbricht OB1 und OB35 kurz, läuft durch und gibt die CPU zurück.

---

## 3. OB86 – Network 1

```
                         %FC8 "DpStationDiag"
 ───────────────────[EN                 ENO]──
  #OB86_EV_CLASS ── EvClass
```

- **EN direkt an der Stromschiene** → die Diagnose läuft immer.
- `#OB86_EV_CLASS` ist eine **Temp-Variable** des OB86. Das Betriebssystem füllt beim Aufruf eines OBs die ersten 20 Byte der Temp-Variablen mit der **Startinformation** – hier u. a.:

| Temp-Variable | Inhalt |
|---|---|
| OB86_EV_CLASS | 16#39 = Ereignis kommt, 16#38 = Ereignis geht |
| OB86_FLT_ID | Fehlerkennung, z. B. 16#C4 = Ausfall einer DP-Station, 16#C5 = Störung in einer DP-Station |
| OB86_MDL_ADDR | Adresse des betroffenen Teilnehmers |
| OB86_DATE_TIME | Zeitpunkt |

Wir verwenden nur `OB86_EV_CLASS`. **Welcher** Teilnehmer ausgefallen ist, steht im **Diagnosepuffer** der CPU (TIA → Online & Diagnostics → Diagnostic buffer).

---

## 4. FC8 – Block Interface

```
Input
    EvClass        Byte    16#39 = kommend, 16#38 = gehend
Output / InOut / Temp / Constant   –
Return
    DpStationDiag  Void
```

| Bereich | Warum so |
|---|---|
| Input `EvClass` | Ein FC kann die Temp-Variablen des OB86 nicht sehen – sie gehören nur dem OB. Deshalb wird die Ereignisklasse als **Parameter** übergeben. Byte, weil das Betriebssystem sie als Byte liefert. |
| kein Output | FC8 schreibt direkt in den globalen Zähler `"HmiAlarms".DpFailCount` (DB16) – den lesen FC7 und OB100. |
| kein Temp / Static | Das „Gedächtnis“ ist der Zähler in **DB16** (remanent) → ein FC reicht. |

---

## 5. FC8 – Programminhalt

```scl
0011 IF #EvClass = B#16#39 THEN
0012     "HmiAlarms".DpFailCount := "HmiAlarms".DpFailCount + 1;
0013 ELSIF #EvClass = B#16#38 THEN
0014     IF "HmiAlarms".DpFailCount > 0 THEN
0015         "HmiAlarms".DpFailCount := "HmiAlarms".DpFailCount - 1;
0016     END_IF;
0017 END_IF;
```

| Zeile | Wann | Was |
|---|---|---|
| 0011–0012 | Teilnehmer fällt aus | Zähler + 1 |
| 0013–0016 | Teilnehmer wieder da | Zähler − 1, **aber nicht unter 0** (Schutz, falls ein „gehend“ ohne vorheriges „kommend“ kommt, z. B. nach dem Rücksetzen im OB100) |

**Warum ein Zähler und kein einfaches Bit?** Fallen zwei Teilnehmer aus und kommt nur einer zurück, würde ein Bit die Meldung schon löschen. Der Zähler bleibt dann auf 1 → Meldung bleibt, bis **alle** wieder da sind.

`ELSIF` = „sonst wenn“ (C: `else if`). Andere Ereignisklassen werden ignoriert.

---

## 6. Zusammenspiel

```
Teilnehmer fällt aus
   │  (System)
   ▼
OB86 (Prio 26) ──► FC8: DpFailCount + 1          DB16.DBW6
                                                     │
OB35 alle 100 ms ──► FC7 Zeile 0128: DpFailCount > 0 ─► Word3 Bit 7
                                                     │
HMI (Cyclic continuous) ─────────────────────────► Meldung 37 „PROFIBUS station failure
                                                     (see diagnostic buffer)“, Klasse Error
OB100 NW2 bei jedem Anlauf ──► DpFailCount := 0
```

Was mit den Werten des ausgefallenen Teilnehmers passiert:
- PA-Messung (CF204, CP202, CP203): `:P`-Zugriff schlägt fehl → OB122 (leer); Status nicht mehr GOOD → zusätzlich Meldung „… status bad“ *(im Online-Test prüfen, welcher Wert stehen bleibt)*.
- Antrieb (AP201, AP202): bekommt kein Steuerwort mehr → übernimmt sein **Failsafe-Steuerwort 1150 = 16#047E = Stopp** (Hardware-Einstellung).
- AS-i-Gateway: Auf/Zu-Ventile bekommen keine Befehle mehr → fahren in Ruhestellung (zu); Endlagen fehlen → Laufzeitfehler.

---

## 7. Gut zu wissen

- **Meldung 37 läuft über FC7** – FC8 zählt nur, die Meldung bildet FC7 im nächsten OB35 (≤ 100 ms).
- **DP/PA-Koppler:** Fällt der Koppler oder das PA-Segment aus, fallen **alle sechs** PA-Geräte (CF204, CP202, CP203, AA201 … AA203) aus → Zähler = 6.
- **Sonderfälle (System):** Fällt das ganze DP-Mastersystem aus oder kehrt ein Teilnehmer „mit Fehler“ zurück, liefert OB86 andere Fehlerkennungen. Der Zähler kann dann theoretisch einmal nicht ganz stimmen – spätestens der nächste Anlauf (OB100) setzt ihn wieder auf 0. Für ein Lehrprojekt ausreichend.
- **Die anderen Fehler-OBs** (OB82 Diagnose, OB85 Programmablauf, OB87 Kommunikation, OB121 Programmierfehler, OB122 Peripheriezugriff) sind **leer** – sie verhindern nur den CPU-STOP. Was passiert ist, steht jeweils im Diagnosepuffer.
