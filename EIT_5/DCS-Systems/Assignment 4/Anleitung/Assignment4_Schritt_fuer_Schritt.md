# DCS Assignment 4 – Cascade & Ratio Control
## Detaillierte Schritt-für-Schritt-Anleitung (Projekt AI4623)

*Version 3 (07.11.2026): Pins, Parameter und Bedeutungen aus deinen DXF-Exporten und der FbCADHelp (pid, mtr2, ccoa) übernommen, siehe Teil 0.2a. Wichtigste Korrekturen gegenüber V1: `ma` ist ein Zustand (0 = M, 1 = A), deshalb Auto-Wechsel über **ccob mode=1**; R-Betrieb = Sollwertwahl `isp`/`sp2`; Ausgangsbereich über `COMI`/`COMA`; Tracking über `conb`.*

**Abgabe:** Fr. 11.12.2026, 23:59 · **Variante:** Cascade and ratio controls (Faktor 1, max. 50 Punkte)
**Grundlage:** Dein Stand aus Assignment 3 (Screenshots in `StartGrundlage`), Spec aus `DCSA4.docx` / Moodle „Cascade and ratio controls“, IO-Liste Rev 14.

---

### Wie du diese Anleitung benutzt

- Arbeite die Teile **in der vorgegebenen Reihenfolge** ab. Spätere Loops lesen Signale aus früheren Loops (z. B. braucht HS-1 den SS-Loop). Wenn der Quell-Loop noch nicht existiert, findet die Referenzsuche nichts.
- Jeder Teil endet mit einer **✅ Kontrolle**. Erst weitermachen, wenn alle Punkte passen.
- **⚠️ PRÜFEN** heißt: Das Verhalten habe ich nicht direkt aus der FbCADHelp, sondern aus deinen bestehenden Loops abgeleitet. Es ist nur noch an wenigen Stellen nötig. Alle Pin-Namen und -Bedeutungen in 0.2a stammen aus deinen DXF-Exporten und der Hilfe.
- Begriffe:
  - **Externer Verweis**: das sechseckige Feld am Blattrand, z. B. `pr:AI4623-P-2:ins`
  - **Externer Ausgang**: das grüne bzw. schwarze Quadrat am rechten Rand mit `:NAME`
  - **Blocknummer**: die Zahl im Blockkopf, z. B. `200pls`. Sie bestimmt die Ausführungsreihenfolge im Loop: kleine Nummer = früher.

### Dateien in deinem Ordner

| Datei | Zweck |
|---|---|
| `AI4623_Loop_and_IO_list_A4.xlsx` | Ausgefüllte IO-Liste (Rev 15), dein „Spickzettel“ für Adressen |
| `AI4623_Tuning_formulas_A4.xlsx` | Tuning-Rechner: Blätter **FIC-1**, **FFIC-1**, **LIC-1 (integrating)**, **Summary** |
| `StartGrundlage/…` | Originale – nicht verändern |

---

## Zeitplan (Vorschlag)

| Woche | Teile | Ergebnis |
|---|---|---|
| bis 15.11. | Teil 0–5 | SS, Messungen, Ventile, Pumpen fertig, Download ok |
| bis 22.11. | Teil 6–10 | alle Regler fertig, Referenzen sauber |
| bis 29.11. | Teil 11–12 | Display fertig, Funktionstest komplett |
| bis 06.12. | Teil 13 | Tuning mit Trends |
| bis 11.12. | Teil 14–15 | PDFs abgeben, Präsentation |

---

## Fortschritt (live, wird im Chat nachgeführt)

| Teil | Status | Notiz |
|---|---|---|
| 0 Vorbereitung | ✅ erledigt | |
| 1 Gesamtbild | ✅ erledigt | |
| 2.1 SS anlegen | ✅ erledigt | `$DESTINATION` auf **GP01** setzen (nicht AP01) |
| 2.2 Bedienknopf `:OUT` / `:CASC` | ✅ erledigt | Block `-IPBIN` (Common → Interfaces in…) |
| 2.3 Speichern + Check | ✅ erledigt | Check ohne Fehler |
| 3.1 FI-2 ändern | ✅ erledigt | Limits ±9999, HH/H in use = 0 |
| 3.2 FI-1 neu | ✅ erledigt | SLAVE_ID 7, MAX 200, H 170 |
| 3.3 LZ-3 Text | ✅ erledigt | |
| 4.1 HS-1 | ✅ erledigt | Verweis `pr:AI4623-SS.F:OUT`, ccob mode 3 |
| 4.2 HS-2 | ✅ erledigt | |
| 4.3 HS-3 | ✅ erledigt | `:CLOSED` per `-OPBIN`, Linie direkt (keine Locals) |
| 5.1 P-2 ändern | ⏳ offen | |
| 3–15 | ⬜ | |

---

## Teil 0 – Vorbereitung (≈ 20 min)

**0.1 Stand sichern**
1. FbCAD öffnen und jeden Loop aus dieser Liste nacheinander öffnen: FI-2, FIC-1, HS-1, HS-2, HS-3, LI-1, LI-3, LIC-2, LZ-1, LZ-2, LZ-3, P-2.
2. Jeden Loop über `File → Plot/Print` als PDF speichern (Dateiname z. B. `A3_AI4623-FIC-1.pdf`) in einen Unterordner `Assignment 4\Stand_A3`.
3. In Picture Designer das Display `gd:G1:AI4623` öffnen und einen Screenshot davon machen. Falls erlaubt, eine Kopie speichern.

**0.2 Referenz lesen**
Die **Pin- und Parameter-Referenz** (0.2a) einmal durchlesen. Sie stammt aus deinen DXF-Exporten und der FbCADHelp zu pid, mtr2 und ccoa. Die Hilfe musst du dann nur noch bei Unklarheiten öffnen.

**0.2a Pin- und Parameter-Referenz**

Die Farbe am Pin zeigt den Signaltyp:
- **grün** = analog
- **weiß/schwarz** = binär
- **cyan** = Integer
- **gelb** = Alarmgrenze

**pid – Eingänge**

| Pin | Typ | Bedeutung (FbCADHelp) | Verwendung in A4 |
|---|---|---|---|
| `me` | analog | Messwert, begrenzt auf `MEMI…MEMA` | Messung |
| `kp`, `ti`, `td`, `tdf` | analog | Verstärkung; Nachstellzeit **in s**; Vorhaltzeit in s; D-Filter | Tuning-Werte |
| `sp1` | analog | Sollwert 1 = **LOCAL** | Sollwert vom Display |
| `sp2` | analog | Sollwert 2 = **REMOTE** | **Kaskade: ← LIC-1:con** |
| `sp3` | analog | Sollwert 3 = COMPUTER | nicht benutzt |
| `isp` | integer | **Auswahl des aktiven Sollwerts** (Default 1) | 1 = sp1, 2 = sp2 |
| `ma` | binär | **Betriebsart: 0 = MANUAL, 1 = AUTO** (ein Zustand, kein Puls!) | über **ccob** setzen |
| `mac` | binär | Wechsel M→A erlaubt (Default 1) | HC-2: **0** |
| `amc` | binär | Wechsel A→M erlaubt (Default 1) | – |
| `fm` | binär | Zwang Manuell, siehe `AFTFM` | – |
| `fc` | binär | Zwangssteuerung: bei 1 wird `fcin` nach `con` kopiert | Verriegelungen |
| `fcin` | analog | Zwangswert | 0 % bzw. 20 % |
| `conb` | analog | Rücklesewert, **Startwert für `con` bei jedem Umschalten**; in M wird `con` aus `conb` + Bedieneränderung gebildet (wenn `actconb` = 1) | LIC-1: ← FIC-1:me (Tracking) |
| `actconb` | binär | 1 = in M wird `con` aus `conb` berechnet (Default 1) | so lassen |
| `colmi` / `colma` | **analog** | **externe Ausgangsgrenze min / max** (Default 0 / **100**) | Anti-Windup LIC-1 |
| `ion` | binär | I-Anteil an/aus (Default 1) | so lassen |
| `parch` | binär | übernimmt neue `kp`/`ti`/`td` (Skalierung) | so lassen |
| `pos` | analog | nur Anzeige im Leitstand | wie bisher |
| `mehh…mell`, `eh`/`el`, `coh`/`col` | Alarmgrenze | Alarme für Messwert / Abweichung / **Ausgang** – *nicht* der Bereich! | ±9999 = aus |

**pid – Ausgänge:** `con`, `spa` (aktiver Sollwert, gemäß `isp`), `e` (= spa − me), `colmista`/`colmasta` (Ausgang hängt an der Grenze), Alarm-Bits `mehha…cola`, `outctrl`, `wd`, `wdd` (Störungs-Bits: lokal, Aktor-, Sollwert-, Messwertfehler – **kein** Betriebsart-Bit).

**pid – Parameter** (Doppelklick auf `600 pid`)

| Parameter | Bedeutung | A4-Wert |
|---|---|---|
| **`MEMI` / `MEMA`** | Messbereich (Sollwerte werden ebenfalls darauf begrenzt) | FIC-1 0/200 · FFIC-1 0/100 · LIC-1 0/100 |
| **`COMI` / `COMA`** | Ausgangsbereich | FIC-1 **20/100** · FFIC-1 0/100 · LIC-1 **0/200** |
| `CONDIR` | +1 = direct (e > 0 → Ausgang steigt), −1 = reversed. Mit e = sp − me ist **+1 richtig** für alle drei Regler | +1 |
| `CMODE` | 0 = absolut | 0 |
| **`SP2U`** | **Sollwert 2 in Benutzung** | FIC-1: **1**, sonst 0 |
| `TRACK1` | sp1 folgt in M dem Messwert | 1 |
| **`TRACK2`** / `CHA2` | Nachführung / Sprungdämpfung für sp2 | FIC-1: **0 / 0** (sp2 kommt jeden Zyklus von LIC-1) |
| `AFTFC` | nach Ende von `fc`: 1 = Zustand laut `ma` | 1 |
| `AFTFM` | nach Ende von `fm`: 1 = Zustand laut `ma` | 0 (unverändert) |
| `MAU` / `EAU` / `COAU` | Alarme Messwert / Abweichung / Ausgang in Benutzung | 1 / 0 / 0 |
| `AHYS` | Alarm-Hysterese in % | 1.0 |

**mtr2 (Pumpen)**
- Eingänge:
  - `ins` (läuft)
  - `m` / `a` / `l` (Befehl je Betriebsart)
  - `ma` (0 = M, 1 = A), `mac`/`amc`, `ld`
  - `ron`/`roff` (Freigaben, Default 1), `fon`/`foff` (Zwang)
  - **`e1…e6`**: externe Verriegelungen, alle gleichwertig. **Bei Aktivierung wird die Pumpe gestoppt** (außer bei `AFTEx` = 4).
  - `cur` (Strom, nur wenn `CUU` = 1), `curh`/`curhh`, `insmask`, `insfa`
- Ausgänge: `on`/`off`, `s` (0 = aus, 1 = startet, 2 = läuft, 3 = stoppt), `fone`/`foffe`, `wd`/`wdd`, `curha`/`curhha`, `disa`
- **`AFTE1…6`** – Wirkung der e-Eingänge auf `ma`:
  - 0 = Pumpe auf M, solange e aktiv (Standard bei P-2)
  - 1 = nur im ersten Zyklus auf M
  - 2 = nur wenn e die Pumpe gestoppt hat
  - 3 = `ma` unbeeinflusst
  - 4 = `ma` unbeeinflusst und kein Stopp
- `CUU` = 1 → Strom und Stromalarme aktiv (bei P-2 schon 1)
- Alarme der e-Eingänge werden in der **Event-Funktion** (Glocke `mtr*`) definiert: Alarm bzw. Meldung auf der steigenden Flanke.

**mgv2 (Ventile):** gleiche Logik wie mtr2, mit `son`/`soff` (Endlagen), `TON`/`TOFF` (HS-1/2: 3 s, HS-3: 10 s), `AFTE1…6` = 1.

**ccoa / ccob (bedingtes Kopieren)** – kopiert `in` → `out`, wenn die Bedingung an `cnd` erfüllt ist. `mode`:
- 0 = solange `cnd` = 1
- **1 = bei steigender Flanke von `cnd`**
- 2 = bei fallender Flanke
- **3 = bei jeder Änderung von `cnd`**
- 4 = solange `cnd` = 0
- 5 = bei Änderung von `in`

Nach dem Kopieren bleibt `out` stehen, der Operator kann den Wert danach wieder ändern. **So setzt man `ma` sauber automatisch auf AUTO:** `in` = 1, `cnd` = Bedingung, `mode` = 1. In deinen HS-Loops (Block 235/300ccob, mode=3) ist genau das schon umgesetzt.

**0.3 Simulator-Adressen** – liegen in `AI4623_Loop_and_IO_list_A4.xlsx`, Spalte **Address**. Die wichtigsten:

| Signal | Adresse |
|---|---|
| FT-1 Gesamtfluss | `pr:AI4623SIMU.F:5.7.0m` |
| FT-2 Fluss P-2 | `pr:AI4623SIMU.F:5.9.0m` |
| LV-1 / LV-2 Stellwert | `pr:AI4623SIMU.F:5.5.0c` / `5.8.0c` |
| LT-1 (T2) / LT-3 (T3) | `pr:AI4623SIMU.F:5.6.0m` / `5.10.2m` |
| HV-1 / HV-2 / HV-3 Befehl | `pr:AI4623SIMU.F:5.10.0.0c` / `0.1c` / `0.2c` |
| HV-3 Endlage auf / zu | `pr:AI4623SIMU.F:5.10.5.0m` / `5.10.5.1m` |
| LS-1 / LS-2 / LS-3 | `pr:AI4623SIMU.F:5.10.4.0m` / `4.1m` / `4.2m` |
| SC-1: Befehl / läuft / Sollwert / Strom / Drehzahl | `5.11.8c` / `5.11.8.4m` / `5.11.10c` / `5.11.16m` / `5.11.14m` |
| SC-2: Befehl / läuft / Sollwert / Strom / Drehzahl | `5.12.8c` / `5.12.8.4m` / `5.12.10c` / `5.12.16m` / `5.12.14m` |

✅ **Kontrolle:** Die Stand-A3-PDFs sind vorhanden, und du kennst die Referenz 0.2a.

---

## Teil 1 – Gesamtbild verstehen (≈ 15 min, nicht überspringen)

```
                 SP (Display, %)
                      │
 LI-3 (T3 %) ──► [LIC-1 PID]  Master, Ausgang 0…200 l/min
                      │ con
                      ▼  (R = extern)
 FI-1 (l/min) ─► [FIC-1 PID]  Slave, Ausgang 20…100 %
                      │ con
                      ▼
                [P-1 mtr2] ─► SC-1 Drehzahl (×100 → 2000…10000)

 FI-2/FI-1·100 ─► [FFIC-1 PID] Ratio, Ausgang 0…100 % ─► LV-1
 SP (Display, %)

 [SS Button] ─► HS-1 (auf), HS-2 (auf), HS-3 (zu), Freigabe P-1 / P-2
 [HC-2]      ─► LV-2 nur Hand
```

Prozessweg bei **SS = 1**:
- P-1 fördert T1 → HV-1 → T3.
- P-2 fördert T1 → LV-1 → HV-2 → T3. HV-3 ist zu, also fließt nichts nach T2.
- **FI-1** misst die Summe beider Pumpen, **FI-2** nur P-2.
- **FFIC-1** hält den Anteil von P-2 am Gesamtfluss konstant.
- Die Kaskade **LIC-1 → FIC-1 → P-1** hält den Füllstand in T3.

---

## Teil 2 – Loop **SS** (Ready for Start) neu (≈ 30 min)

**2.1 Anlegen**
1. FbCAD: `File → New` bzw. einen neuen Loop anlegen. Wie bei Assignment 3 aus dem Projekt AI4623 heraus.
2. Name/Tag: **`AI4623-SS`**. Loop name: `READY FOR START`.
3. Kopfdaten: Package `GP01`, Execution `1000 ms`, Order **`10`**. Order 10 ist kleiner als bei allen anderen Loops, damit SS zuerst gerechnet wird.

**2.2 Bedienbaren Binärwert einfügen**
1. Menü **Common → Interfaces in…** → binär (`-IPBIN`). Im selben Stil wie `:in3` in `SIM-T1`.
2. Dialog: `$NAME` = **`:OUT`**, `$COMMENT` = `READY FOR START`, `$VALUE` = `0`. Block platzieren.
3. Den Block ein zweites Mal einfügen: `$NAME` = **`:CASC`**, `$COMMENT` = `CASCADE ON`, `$VALUE` = `0`. Er wird für die Kaskade gebraucht (Teil 10.4 / 11.3).
4. Die Signale sind danach als `pr:AI4623-SS.F:OUT` und `pr:AI4623-SS.F:CASC` lesbar. Schreibweise wie bei den Sim-Loops (`pr:AI4623-SIM-T3.F:pohja`): **`.F`** nach dem Loopnamen, Portname exakt wie im Dialog. Das Display schreibt später direkt darauf.
5. Optional als „Excellent“-Extra: ein `bin`-Alarmblock mit Text „READY FOR START“ für den Ereignis-Log.

**2.3 Speichern und prüfen**
1. Speichern.
2. Check/Verify ausführen. Es darf keine Fehler geben.

✅ **Kontrolle:** Der Loop existiert. Die Referenzsuche nach `pr:AI4623-SS.F:OUT` findet ihn.

> Ab hier heißt das Signal in der Anleitung **SS** = `pr:AI4623-SS.F:OUT`. Falls dein Ausgang anders heißt, ersetze den Namen überall.

---

## Teil 3 – Messungen (≈ 40 min)

### 3.1 FI-2 ändern
1. `AI4623-FI-2` öffnen (Template `WP_MEAS`). Die Alarmgrenzen sind **Parameter** im Dialog `--DESIGNMEMBERS` (Doppelklick darauf), nicht Konstanten am Block.
2. Werte ändern:

   | Feld | alt | **neu** |
   |---|---|---|
   | `ALIMITHH` | 110 | **9999** |
   | `ALIMITH` | 40 | **9999** |
   | `ALIMITL` | 0 | **-9999** |
   | `ALIMITLL` | 0 | **-9999** |
3. Die „in use“-Flags **`HH` und `H` auf 0** setzen (`L`, `LL` stehen schon auf 0). Kontrolle: `DEVICETAG1:MAX` = 120, Einheit l/min, `PB_FBC` 5, `PB_SLAVE_ID` 9, `SIMULATOR` 1.
4. OK, speichern und prüfen.

### 3.2 FI-1 neu (Kopie von FI-2)
1. In `AI4623-FI-2` `File → Save As` wählen und **`AI4623-FI-1`** eingeben.
2. `-FADMIN`: `$NAME` = `pr:AI4623-FI-1.F`. Package `GP01`, Ordinal wie bei FI-2.
3. Schriftfeld (`-ADMIN`): Tag `AI4623-FI-1`, Text `TOTAL FLOW`.
4. `--DESIGNMEMBERS` ändern:

   | Feld | neu |
   |---|---|
   | `TAG` | `AI4623-FI-1` |
   | `NAME20` | `TOTAL FLOW` |
   | `DEVICETAG1:MAX` | **200** |
   | `HH` in use | **0** |
   | `H` in use | **1** |
   | `ALIMITHH` | **9999** |
   | `ALIMITH` | **170** |
   | `ALIMITL` | **-9999** |
   | `ALIMITLL` | **-9999** |
   | `PB_SLAVE_ID` | **7** (gehört zu `5.7.0m`; FI-2 hat 9 für `5.9.0m`) |
5. Eingangsverweis kontrollieren: `pr:AI4623SIMU.F:5.7.0m`. Falls dort noch `5.9.0m` steht, per Doppelklick ändern.
6. Der externe Ausgang `:ME` bleibt.
7. Speichern und prüfen.

### 3.3 LZ-3 Text
1. `AI4623-LZ-3` öffnen (Template `WP_BINALARM`).
2. Doppelklick auf **`--DESIGNMEMBERS`**. Das Feld mit dem Wert `LEVEL HIGH` auf **`LEVEL LOW`** ändern. Der Text steht im Export auch im Block `-DPBIN pr:AI4623-LZ-3`, im Alarm-/Meldungsblock und in `-ADMIN`. Das Template überträgt ihn bei OK automatisch.
3. OK. Danach prüfen: Im `-DPBIN`-Symbol auf dem Blatt steht `LEVEL LOW`. Falls dort noch `LEVEL HIGH` steht, per Doppelklick auf den `-DPBIN` den Text von Hand ändern.
4. Speichern und prüfen.

✅ **Kontrolle:**
- FI-1 und FI-2 kompilieren ohne Fehler.
- FI-1 liest **5.7.0m** und hat h = 170.
- FI-2 hat alle Alarme auf ±9999.

---

## Teil 4 – Absperrventile (≈ 45 min)

### 4.1 HS-1 (offen, wenn SS = 1)
Ist-Zustand (Screenshot 095003): `pr:AI4623-P-2:ins` → Inverter (230) → `a`, und `P-2:ins` → `cnd` vom 235ccob mode=3 → `ma`.

1. `AI4623-HS-1` öffnen.
2. Den externen Verweis `pr:AI4623-P-2:ins` per Doppelklick in **`pr:AI4623-SS.F:OUT`** umbenennen. Text: `READY FOR START (1 = ready)`.
3. Den **Inverter 230 entfernen**:
   1. Block 230 markieren und löschen.
   2. Die Linie direkt vom Verweis zum Eingang **`a`** ziehen.
4. Der Zweig zu `235ccob` (`in` = 1, `cnd` = SS, mode=3) → `ma` bleibt. Damit geht das Ventil bei SS = 1 automatisch in den A-Betrieb.
5. Schriftfeld: Loop name `SHUT-OFF VALVE FROM P-1`.
6. Der externe Ausgang `:OPEN` (Valve opened) **muss bleiben**, FFIC-1 und FIC-1 brauchen ihn.
7. Speichern und prüfen.

### 4.2 HS-2 (offen, wenn SS = 1)
1. Wie 4.1, nur in `AI4623-HS-2`. Der Inverter heißt hier `235`, der ccob `300`.
2. Loop name `SHUT-OFF VALVE FROM P-2`.

### 4.3 HS-3 (ZU, wenn SS = 1)
Ist-Zustand (Screenshot 095033): `P-2:ins` geht **ohne** Inverter direkt auf `a`, plus ein 300ccob auf `ma`. Die Endlagen kommen über `1ccob` → `son` (5.10.5.0m) und `2ccob` → `soff` (5.10.5.1m).

1. `AI4623-HS-3` öffnen.
2. `pr:AI4623-P-2:ins` in **`pr:AI4623-SS.F:OUT`** umbenennen.
3. **Einen Inverter einfügen** zwischen Verweis und `a`. Gleicher Block wie der Inverter in HS-1, Nummer z. B. `290`. Logik: SS = 1 → a = 0 → Ventil zu.
4. Der Zweig zu `300ccob` → `ma` bleibt, `cnd` = SS.
5. Die Endlagen-Eingänge nicht anfassen.
6. **Neuer Ausgang für „Endlage zu“:**
   1. **Common → Interfaces out…** (binär, `-OPBIN`). Dialog: `$NAME` = **`:CLOSED`**, `$COMMENT` = `Valve closed limit`. (Nicht `Externals out continuous`: der schreibt auf eine fremde Adresse.)
   2. Den Ausgang des `2ccob` (soff-Signal, `5.10.5.1m`) mit einer **Linie direkt** auf den `-OPBIN :CLOSED` ziehen. **Keine Locals** (`-INTBIN`) benutzen: jeder definiert den Namen neu, das gibt „CLOSED local defined more than once“.
   3. Andere Loops lesen das Signal dann als `pr:AI4623-HS-3.F:CLOSED`.
7. Loop name: im `--DESIGNMEMBERS` das Feld **`NAME20`** auf `SHUT-OFF VALVE TO T2` setzen (HS-1: `SHUT-OFF VALVE FROM P-1`, HS-2: `SHUT-OFF VALVE FROM P-2`, falls zu lang jeweils `SHUT-OFF FROM P-x`).
8. Speichern und prüfen.

✅ **Kontrolle:**
- In keinem HS-Loop gibt es noch `P-2:ins`.
- HS-1 und HS-2: SS → a direkt. HS-3: SS → Inverter → a.
- Die Ausgänge `:OPEN` (HS-1, HS-2) und `:CLOSED` (HS-3) existieren.

---

## Teil 5 – Pumpen (≈ 75 min)

### 5.1 P-2 ändern
Ist-Zustand (Screenshot 095226):
- `ins` ← 1ccob ← 5.12.8.4m
- e1 ← ≥1 (200) von LZ-1, LZ-2, LZ-3
- `on` → 700diss (1143/1151) → 5.12.8c
- Rückmeldung über 710disb (bv = 1150) → `onb`
- Drehzahlsollwert: EXT1 (100) → 980calc `o=a*100.0` → 985 → 990ccos → 5.12.10c

1. `AI4623-P-2` öffnen.
2. **SS-Freigabe** über den Verriegelungseingang **`e2`**. Laut Hilfe stoppt jeder aktive e-Eingang die Pumpe. Parameter **`AFTE2` = 0** lassen: Die Pumpe steht dann auf M, solange SS fehlt, und muss danach vom Operator neu gestartet werden. Das ist sicher und erwünscht. Für e2 in der Event-Funktion **keinen Alarm** anlegen. Der Alarm laut Spec gehört zu **e1** (LZ-Verriegelung).
   1. Links unter den LZ-Verweisen einen neuen externen Verweis `pr:AI4623-SS.F:OUT` mit Text `READY FOR START` einfügen.
   2. Einen Inverter (z. B. Nr. `205`) einfügen und die Kette **SS → Inverter → `e2`** verdrahten.
   3. Bedeutung: Ist SS = 0, ist e2 = 1. Die Pumpe ist dann verriegelt bzw. stoppt.
   4. **Nicht** in das ≥1 (200) der LZ-Signale legen, sonst löst auch „SS aus“ den LZ-Alarm auf e1 aus.
3. **Strom anzeigen:**
   1. Einen externen Verweis `pr:AI4623SIMU.F:5.12.16m` → neuer `ccoa` (Nr. `30`) → Eingang **`cur`** des mtr2 verdrahten.
   2. Die Grenzwerte `curh` = 105.0 und `curhh` = 999.0 sind schon gesetzt, `CUU` = 1 auch. Damit zeigt der Faceplate den Strom.
   3. Zusätzlich einen externen Ausgang **`:CUR`** vom ccoa-Ausgang ziehen, für das Display.
4. **Drehzahl anzeigen:** `pr:AI4623SIMU.F:5.12.14m` → neuer `ccoa` (Nr. `35`) → externer Ausgang **`:RPM`**.
5. Den Drehzahlsollwert **nicht ändern**: EXT1 = 100 → 10000 bedeutet 100 %.
6. Speichern und prüfen.

### 5.2 P-1 neu (Kopie von P-2)
1. `AI4623-P-2` → `File → Save As` → **`AI4623-P-1`**.
2. Kopf: `pr:AI4623-P-1.F`, Order 70.
3. Schriftfeld: Tag `AI4623-P-1`, Loop name `Pump P-1`.
4. Den mtr2-Blocknamen auf `pr:AI4623-P-1` ändern.
5. **Alle Adressen ändern.** Jeden externen Verweis bzw. Ausgang per Doppelklick bearbeiten:

   | Wo | alt | **neu** |
   |---|---|---|
   | Eingang → 1ccob → ins | `pr:AI4623SIMU.F:5.12.8.4m` | **`pr:AI4623SIMU.F:5.11.8.4m`** |
   | 700diss → Ausgang | `pr:AI4623SIMU.F:5.12.8c` | **`pr:AI4623SIMU.F:5.11.8c`** |
   | 990ccos → Ausgang | `pr:AI4623SIMU.F:5.12.10c` | **`pr:AI4623SIMU.F:5.11.10c`** |
   | Strom → cur | `…5.12.16m` | **`…5.11.16m`** |
   | Drehzahl → :RPM | `…5.12.14m` | **`…5.11.14m`** |

6. Die Freigaben (LZ-OR → e1, NOT SS → e2) sind durch die Kopie schon richtig.
7. **Drehzahlsollwert von FIC-1:**
   1. Den Eingang links unten `EXTERNAL SPEED REFERENCE :EXT1 (0,100.0)` vorerst so lassen.
   2. Nach Teil 8 wird er durch den Verweis **`pr:AI4623-FIC-1:con`** ersetzt. Dafür ein Post-it machen oder die Checkliste nutzen.
   3. Bis dahin läuft P-1 mit 100 %.
8. Speichern und prüfen.

✅ **Kontrolle:**
- In P-1 steht kein `5.12` mehr. Suchen über `Edit → Find`, falls vorhanden.
- P-1 und P-2 haben e1 (LZ) und e2 (SS) sowie `:CUR` und `:RPM`.

---

## Teil 6 – Zwischen-Download & Grundtest (≈ 30 min)

Laden und testen, bevor die Regler drankommen. So weißt du, dass die Basis stimmt.

1. Alle bisher geänderten bzw. neuen Loops laden: SS, FI-1, FI-2, LZ-3, HS-1…3, P-1, P-2. Weg wie bei Assignment 3, oder per Function Test (siehe Anhang A).
2. **Wichtig:** Der alte FIC-1 und LIC-2 laufen noch. Das ist ok, sie werden in Teil 7/8 umgebaut.
3. In DNA Operate testen:

| # | Aktion | Erwartet |
|---|---|---|
| G1 | SS = 0 | HV-1 und HV-2 zu, HV-3 offen. P-1 und P-2 lassen sich nicht starten (verriegelt). |
| G2 | SS = 1 | HV-1 und HV-2 öffnen, HV-3 schließt. Die Endlage zu wird angezeigt (Laufzeit ~10 s). |
| G3 | P-1 starten | läuft, FI-1 > 0, Strom und Drehzahl sichtbar |
| G4 | P-2 starten | läuft, FI-2 > 0, FI-1 steigt |
| G5 | SS = 0 bei laufenden Pumpen | Pumpen stoppen, Ventile fahren in die Grundstellung |

✅ **Kontrolle:** G1–G5 funktionieren. Wenn nicht, zuerst hier den Fehler suchen.

---

## Teil 7 – Umbenennen: FIC-1 → **FFIC-1** und LIC-2 → **HC-2** (≈ 20 min)

> **Reihenfolge ist wichtig:** Erst umbenennen und den alten Loop löschen, dann erst den neuen FIC-1 anlegen (Teil 9).

### 7.1 FIC-1 → FFIC-1
1. `AI4623-FIC-1` öffnen → `File → Save As` → **`AI4623-FFIC-1`**.
2. Kopf `pr:AI4623-FFIC-1.F`, Schriftfeld-Tag `AI4623-FFIC-1`, Loop name `RATIO CONTROL FI-2/FI-1`.
3. Den pid-Blocknamen auf `pr:AI4623-FFIC-1` ändern.
4. Speichern.
5. Den alten Loop **`AI4623-FIC-1` löschen**: im Repository bzw. Loop-Liste, wie in deinem Screenshot 094651. Falls er schon geladen war, auch aus der Station entfernen bzw. „delete from station“, je nachdem wie ihr das bei Assignment 3 gemacht habt.

### 7.2 LIC-2 → HC-2
1. `AI4623-LIC-2` → Save As → **`AI4623-HC-2`**.
2. Kopf, Tag und pid-Name anpassen. Loop name `FLOW FROM TANK T2`.
3. Speichern und den alten `AI4623-LIC-2` löschen.

✅ **Kontrolle:** In der Loop-Liste gibt es kein FIC-1 und kein LIC-2 mehr, dafür FFIC-1 und HC-2.

---

## Teil 8 – **HC-2** fertig machen (≈ 15 min)

Ist-Zustand (Screenshot 095118): Verweis `P-2:ins` → 200pls (PULSE) → `fc`, `fcin` = 100.0.

1. `AI4623-HC-2` öffnen.
2. **Verriegelung löschen:**
   1. Den externen Verweis `pr:AI4623-P-2:ins` löschen.
   2. Den Block `200pls` löschen.
   3. Die Konstante `100.0` an `fcin` löschen oder auf 0 setzen.
   4. `fc` bleibt unbeschaltet.
3. Messwerteingang (`MEASUREMENT`, EXT1): unbeschaltet lassen. Optional `pr:AI4623-LI-1:me` als Info-Anzeige.
4. Der Ausgang `con` → `pr:AI4623SIMU.F:5.8.0c` bleibt. `:CON` bleibt ebenfalls.
5. **Nur M-Betrieb:**
   1. Am Eingang **`ma`** die Konstante **`0`** setzen (= MANUAL).
   2. Am Eingang **`mac`** (Wechsel M→A erlaubt) die Konstante **`0`** setzen. Damit kann der Operator gar nicht auf A schalten.
   3. Im Bericht schreiben: „A mode disabled with mac = 0“.
6. Speichern und prüfen.

✅ **Kontrolle:** In HC-2 gibt es keine Verbindung mehr zu P-2. Der Ausgang geht nur auf 5.8.0c.

---

## Teil 9 – **FFIC-1** umbauen (Ratio-Regler) (≈ 60 min)

Ist-Zustand (Screenshot 094924):
- `MEASUREMENT` → 1ccoa → (Filterfeld) → `me`
- `P-2:ins` → 200pls (PULSE) → `fc`, `fcin` = 50
- kp 0.5, ti 60 (laut Hilfe in **Sekunden**)
- `con` → `pr:AI4623SIMU.F:5.5.0c`

### 9.1 Messwert = Verhältnis
1. Den externen Eingang `MEASUREMENT` (EXT1) löschen.
2. Links zwei externe Verweise einfügen:
   - **`pr:AI4623-FI-2:me`** mit Text `FLOW FROM P-2`
   - **`pr:AI4623-FI-1:me`** mit Text `TOTAL FLOW`
3. Einen **calc**-Block einfügen (Nr. `5`):
   - `a` ← FI-2, `b` ← FI-1
   - Formel: `o=a/b*100.0;`
4. Schutz gegen Division durch 0:
   1. Einen **cmp**-Block (Nr. `3`) einfügen: `a` ← FI-1, `b` ← Konstante `1.0`, Formel `o=a<b;`
   2. Einen **disa**-Block (Nr. `8`) einfügen: `in1` ← calc `o`, `in2` ← Konstante `0.0`, `bse` ← cmp `o`. Bei bse = 1 wird in2 genommen, das ist die bekannte Logik aus deinen SIM-Loops.
5. Einen **lim**-Block (Nr. `9`) einfügen: `in` ← disa `out`, `h` = 100.0, `l` = 0.0.
6. lim `out` → der vorhandene 1ccoa → `me` des pid.
7. Im pid-Parameterdialog (Doppelklick auf `600 pid`) den Messbereich setzen: **`MEMI = 0`, `MEMA = 100`**.

### 9.2 Ausgang
1. `con` → `pr:AI4623SIMU.F:5.5.0c` bleibt (LV-1).
2. Ausgangsbereich prüfen: **`COMI = 0`, `COMA = 100`**. Das ist der Standard, nur kontrollieren.
3. Die Ausgangs-Alarmgrenzen `coh`/`col` (gelbe Pins) unbeschaltet lassen bzw. auf 9999/-9999. Sie sind **nur Alarme**, nicht der Bereich.

### 9.3 Verriegelung „0 %, wenn P-2 nicht läuft“
1. Den Block `200pls` **löschen**.
2. Den Verweis `pr:AI4623-P-2:ins` behalten. Einen **Inverter** (Nr. `200`) einfügen und **P-2:ins → Inverter → `fc`** verdrahten.
3. Die Konstante an `fcin` von `50.0` auf **`0.0`** ändern.
4. Wirkung: Solange P-2 steht, ist der Ausgang dauerhaft 0 %. Läuft P-2, gibt es keinen Zwang.

### 9.4 Auto nach 3 s (per ccob auf `ma`)
1. Externe Verweise einfügen bzw. wiederverwenden:
   - `pr:AI4623-P-2:ins` (schon da)
   - `pr:AI4623-HS-1:open`
   - `pr:AI4623-HS-2:open`
   - `pr:AI4623-HS-3:closed` (bzw. `pr:AI4623SIMU.F:5.10.5.1m`)
2. Einen **&-Block (AND)** mit 4 Eingängen einfügen (Nr. `210`) und die vier Signale daran legen.
3. **pls** Nr. `215` einfügen: `cntrl` ← AND, **mode = DELAY, uds = UP, pl = 3.0** (Format wie in AI4623SIMU: `pl=0,3.0`). Der Ausgang geht 3 s nach Erfüllung aller Bedingungen auf 1.
4. **ccob** Nr. `220` einfügen: **`mode = 1`** (steigende Flanke), `in` ← Konstante **`1`**, `cnd` ← 215 `pbout`.
5. 220 `out` → pid-Eingang **`ma`**.
6. Wirkung: Bei Erfüllung wird einmalig `ma` = 1 (AUTO) geschrieben. Danach kann der Operator wieder auf M schalten, denn der ccob schreibt erst bei der nächsten Flanke wieder.

> **Warum kein Puls direkt auf `ma`?** Laut Hilfe ist `ma` ein Zustand (0 = M, 1 = A). Ein Puls würde den Regler nach 0,5 s wieder auf M schalten.

### 9.5 Parameter & Kopf
1. Startwerte: kp **0.5**, ti **10** s, td 0. Das endgültige Tuning folgt in Teil 14. `CONDIR` = +1 lassen.
2. Sollwert `sp1` als Startwert **30** %.
3. Execution 700 ms, Order **75**.
4. Speichern und prüfen.

✅ **Kontrolle:**
- Keine Referenz mehr auf `MEASUREMENT`/EXT1.
- `fcin` = 0, kein 200pls mehr vor `fc`.
- Das AND hat 4 Eingänge, die Kette pls DELAY 3 s → ccob mode=1 (in = 1) führt auf `ma`.

---

## Teil 10 – **FIC-1 neu** (Slave, Gesamtfluss über P-1) (≈ 60 min)

### 10.1 Anlegen
1. Am schnellsten geht es mit `AI4623-FFIC-1` → Save As → **`AI4623-FIC-1`**. Danach aufräumen.
2. Kopf `pr:AI4623-FIC-1.F`, Order **70**, Execution 700 ms.
3. Tag `AI4623-FIC-1`, Loop name `TOTAL FLOW CONTROLLER`.
4. Den pid-Namen auf `pr:AI4623-FIC-1` ändern.

### 10.2 Messwert
1. calc, cmp, disa und lim und den Verweis FI-2 **löschen**.
2. Kette **`pr:AI4623-FI-1:me` → 1ccoa → `me`** verdrahten.
3. Den Messbereich setzen: **`MEMI = 0`, `MEMA = 200`** (l/min).

### 10.3 Ausgang 20…100 % → P-1
1. Die Verbindung `con` → `pr:AI4623SIMU.F:5.5.0c` **löschen**. Der neue FIC-1 steuert **nicht** LV-1!
2. Den Ausgangsbereich im pid-Parameterdialog setzen: **`COMI = 20`, `COMA = 100`**.
   - **Nicht** über `coh`/`col` – das sind nur Ausgangs-**Alarm**grenzen (gelbe Pins).
   - Alternative bzw. zusätzliche Absicherung: Konstanten `20.0` an **`colmi`** und `100.0` an **`colma`** (dynamische Ausgangsgrenzen, analog).
3. `con` → externer Ausgang **`:CON`**. Ist schon da (`CONTROL :CON`).
4. **Jetzt P-1 nachziehen:**
   1. `AI4623-P-1` öffnen.
   2. Den Eingang `EXTERNAL SPEED REFERENCE :EXT1` durch einen externen Verweis **`pr:AI4623-FIC-1:con`** ersetzen.
   3. Die Kette calc `o=a*100.0` → 990ccos → 5.11.10c bleibt.
   4. Speichern.

### 10.4 Betriebsarten M / A / R (Kaskade über `isp`)
Laut Hilfe gibt es beim pid nur **MANUAL und AUTO** (`ma`). „R“ bedeutet: **AUTO mit Sollwert 2 (REMOTE)**. Welcher Sollwert aktiv ist, bestimmt **`isp`** (1 = sp1, 2 = sp2).

1. Parameter setzen: **`SP2U = 1`** (sp2 in Benutzung), **`TRACK2 = 0`**, **`CHA2 = 0`**.
2. Lokaler Sollwert `sp1`: vom Display, Startwert z. B. **60** l/min.
3. Externer Sollwert: Verweis **`pr:AI4623-LIC-1:con`** → **`sp2`**.
4. **Umschaltung über das Signal CASC** (Button „CASCADE ON“, wird in Teil 2 bzw. 11.3 angelegt):
   1. Verweis `pr:AI4623-SS.F:CASC` einfügen.
   2. **disa** Nr. `50` einfügen: `in1` ← `1.0`, `in2` ← `2.0`, `bse` ← CASC. Bei bse = 1 wird in2 genommen, also 2. ⚠️ Das ist aus deinen SIM-Loops abgeleitet. Im Betrieb kontrollieren, dass `isp` bei CASC = 1 wirklich 2 ist.
   3. disa 50 `out` → **ccos** Nr. `55` (wandelt analog → Integer, wie 990ccos in P-2), `mode=0` → **`isp`**.
5. Damit gilt: CASC = 0 → isp = 1 (lokaler Sollwert). CASC = 1 → isp = 2 (Sollwert von LIC-1 = „R“).
6. Der Verweis auf LIC-1 zeigt bis Teil 11 ins Leere. Das ist ok.
7. Kontrolle im Betrieb: Der Ausgang **`spa`** (aktiver Sollwert) zeigt bei CASC = 1 den LIC-1-Ausgang.

### 10.5 Verriegelung „20 %, wenn P-1 nicht läuft“
1. **`pr:AI4623-P-1:ins` → Inverter (Nr. `200`) → `fc`** verdrahten.
2. `fcin` = **20.0**.

### 10.6 Auto nach 3 s (per ccob auf `ma`)
Genau wie 9.4, nur mit **`pr:AI4623-P-1:ins`** statt P-2:
- AND(P-1:ins, HS-1:open, HS-2:open, HS-3:closed) → pls DELAY UP 3.0 → **ccob mode=1, in = 1** → **`ma`**.

### 10.7 Parameter
1. Startwerte kp **0.3**, ti **5** s.
2. Regelsinn: Ist der Fluss zu klein, ist e = sp − me > 0, und der Ausgang muss steigen. Das ist **`CONDIR = +1`** (direct), wie im alten Regler.
3. Speichern und prüfen.

✅ **Kontrolle:**
- FIC-1 hat keine Verbindung zum Simulator. Der Ausgang geht nur über `:CON` → P-1.
- `COMI`/`COMA` = 20/100, `fcin` = 20, `SP2U` = 1, `isp` ← CASC.
- P-1 liest `pr:AI4623-FIC-1:con`.

---

## Teil 11 – **LIC-1 neu** (Master, Füllstand T3) (≈ 75 min)

### 11.1 Anlegen
1. `AI4623-FIC-1` → Save As → **`AI4623-LIC-1`**.
2. Kopf `pr:AI4623-LIC-1.F`, **Order 60** (der Master rechnet vor dem Slave), Execution 1000 ms.
3. Tag `AI4623-LIC-1`, Loop name `LEVEL CONTROLLER T3`.
4. Den pid-Namen auf `pr:AI4623-LIC-1` ändern.
5. Alles **löschen**, was für FIC-1 spezifisch war: P-1-Verriegelung, AND/pls-Kette, externer Sollwert.

### 11.2 Messwert & Ausgang
1. Kette **`pr:AI4623-LI-3:me` → 1ccoa → `me`** verdrahten. Bereich **0…100 %**.
2. Den Ausgangsbereich setzen: **`COMI = 0`, `COMA = 200`** (l/min). Der Ausgang ist der Flusssollwert für FIC-1, also nicht 20…100!
   - Den Messbereich ebenfalls setzen: **`MEMI = 0`, `MEMA = 100`** (%).
3. `con` → externer Ausgang **`:CON`**.
4. Sollwert `sp1` vom Display, Startwert **50** %.
5. **Achtung:** Der Eingang `colma` hat den Default **100**. Ohne Beschaltung wäre der LIC-1-Ausgang also bei 100 l/min begrenzt. In 11.5 wird `colma` auf 200 gesetzt.

### 11.3 Signal CASC (Kaskade ein/aus)
Laut Hilfe gibt es keinen „R“-Status und auch kein Statusbit dafür (`wdd` enthält nur Störungen). Deshalb steuerst du die Kaskade über einen eigenen Button:
1. Im Loop **SS** einen zweiten bedienbaren Binärwert anlegen, genauso wie den SS-Button (Teil 2): externer Ausgang **`:CASC`**, Text „CASCADE ON“, Startwert 0.
2. Optional, aber sinnvoll: CASC nur zulassen, wenn SS = 1. Dafür im SS-Loop `CASC_out = CASC AND SS` bilden.
3. Im Bericht schreiben: „R mode is realised by setpoint selection `isp` = 2 (remote setpoint `sp2` = LIC-1 output), switched by the CASCADE button.“

### 11.4 M-Betrieb: Ausgang folgt dem FIC-1-Messwert (Tracking über `conb`)
Laut Hilfe ist **`conb` der Startwert für `con`** bei jedem Umschalten. Im M-Betrieb wird `con` aus `conb` berechnet, wenn `actconb` = 1 ist (Default). Genau das verlangt die Spec.

1. Die bisherige Rückführung **2ccoa → `conb`** trennen.
2. Neuer Verweis **`pr:AI4623-FIC-1:me`** → **`conb`**.
3. `actconb` = 1 lassen (Default).
4. `pos` darf weiter vom eigenen `con` kommen (nur Anzeige).
5. Wirkung: In M steht der LIC-1-Ausgang auf dem aktuellen Gesamtfluss. Beim Wechsel auf A startet der Regler stoßfrei von diesem Wert.
6. Gegenprobe im Betrieb (Test T8): LIC-1 in M, FI-1 ändern, und der LIC-1-Ausgang muss mitlaufen.

### 11.5 LIC-1 → A, wenn die Kaskade geschlossen wird
1. **ccob** Nr. `110` einfügen: **`mode = 3`** (bei jeder Änderung), `in` ← CASC, `cnd` ← CASC.
2. 110 `out` → **`ma`** von LIC-1.
3. Wirkung:
   - CASCADE ON → LIC-1 auf **A**
   - CASCADE OFF → LIC-1 auf **M**, der Ausgang folgt wieder FI-1
   - Dazwischen kann der Operator frei umschalten.
4. Das ist dasselbe Muster wie in deinen HS-Loops (235ccob / 300ccob mode=3).

### 11.5a Begrenzungen (Anti-Windup) mit `colmi` / `colma`
`colmi`/`colma` sind laut Hilfe die **externen Grenzen des Ausgangs** (analog). Für „nicht weiter steigen bzw. fallen“ wird die Grenze auf den aktuellen eigenen Ausgang gesetzt, sobald die Bedingung erfüllt ist. Sonst gilt der normale Bereich.

1. Verweis **`pr:AI4623-FIC-1:con`** einfügen. Er wird zweimal verwendet.
2. Den eigenen Ausgang `con` von LIC-1 intern abgreifen (Abzweig von der `con`-Leitung). Er wird ebenfalls zweimal verwendet.
3. **„Darf nicht steigen, wenn FIC-1-Ausgang > 98 %“**
   1. **cmp** (Nr. `120`): `a` ← FIC-1:con, `b` ← `98.0`, Formel `o=a>b;`
   2. **disa** (Nr. `122`): `in1` ← **`200.0`** (= `COMA`), `in2` ← LIC-1 `con`, `bse` ← cmp 120
   3. 122 `out` → **`colma`**
4. **„Darf nicht fallen, wenn FIC-1-Ausgang < 22 %“**
   1. **cmp** (Nr. `125`): `a` ← FIC-1:con, `b` ← `22.0`, Formel `o=a<b;`
   2. **disa** (Nr. `127`): `in1` ← **`0.0`** (= `COMI`), `in2` ← LIC-1 `con`, `bse` ← cmp 125
   3. 127 `out` → **`colmi`**
5. Die Blocknummern 120–127 sind kleiner als 600. Dadurch wird mit dem `con` des letzten Zyklus gerechnet, das ist gewollt.
6. Laut Hilfe muss immer `colma` > `colmi` gelten. Das ist erfüllt, weil nie beide Bedingungen gleichzeitig wahr sind: FIC-1-Ausgang > 98 und < 22 schließen sich aus.
7. Kontrolle im Betrieb: **`colmasta`** bzw. **`colmista`** gehen auf 1, wenn die Begrenzung greift. Zeig das im Trend, das gibt Punkte in der Präsentation.

### 11.6 Regelsinn & Parameter
1. Ist der Füllstand zu niedrig, ist e = sp − me > 0, und es braucht mehr Zufluss, der LIC-1-Ausgang muss steigen. Also **`CONDIR = +1`**.
2. Startwerte kp **2.0**, ti **120** s.
3. Speichern und prüfen.

✅ **Kontrolle:**
- LIC-1: Order 60, `MEMA` = 100, `COMA` = 200.
- `conb` ← FIC-1:me (Tracking in M).
- ccob mode=3 (in = cnd = CASC) → `ma`.
- `colma`/`colmi` über cmp + disa (98 / 22 %; Normalwerte 200 / 0).
- Die Referenzsuche findet `pr:AI4623-LIC-1:con` jetzt auch in FIC-1.

---

## Teil 12 – Referenzen, Download, Funktionstest (≈ 60 min)

### 12.1 Referenzen
1. Für jeden Loop die Referenzsuche ausführen. Im Screenshot 095625 sieht man die Meldung „Searching … storage Repository External …“.
2. Diese Verweise müssen gefunden werden:

| Verweis | wird gelesen in |
|---|---|
| `pr:AI4623-SS.F:OUT` | HS-1, HS-2, HS-3, P-1, P-2 |
| `pr:AI4623-FI-1:me` | FFIC-1, FIC-1 |
| `pr:AI4623-FI-2:me` | FFIC-1 |
| `pr:AI4623-LI-3:me` | LIC-1 |
| `pr:AI4623-HS-1:open`, `HS-2:open`, `HS-3:closed` | FFIC-1, FIC-1 |
| `pr:AI4623-P-1:ins` | FIC-1 |
| `pr:AI4623-P-2:ins` | FFIC-1 |
| `pr:AI4623-FIC-1:con` | P-1, LIC-1 |
| `pr:AI4623-FIC-1:me` | LIC-1 |
| `pr:AI4623-LIC-1:con` | FIC-1 |

3. Diese Verweise dürfen **nirgends** mehr gefunden werden: `AI4623-LIC-2` und die alte Verwendung von FIC-1 auf 5.5.0c.

### 12.2 Download
1. Alle Loops laden.
2. **Download-Fehler sofort beheben.** Allein für den erfolgreichen Download gibt es 5 Punkte.

### 12.3 Funktionstest

Von **jedem** Test einen Screenshot bzw. Trend machen und die Tabelle für den Bericht ausfüllen.

| # | Vorbereitung | Aktion | Erwartet | OK |
|---|---|---|---|---|
| T1 | alles aus | SS = 0 | HV-1 und HV-2 zu, HV-3 offen, Pumpen gesperrt | |
| T2 | – | SS = 1 | HV-1 und HV-2 auf, HV-3 zu (Endlage) | |
| T3 | SS = 1 | P-1 Start | P-1 läuft; FIC-1 nach 3 s in A; Strom und rpm sichtbar | |
| T4 | P-1 läuft | P-1 Stopp | FIC-1-Ausgang = 20 % (Zwang) | |
| T5 | SS = 1 | P-2 Start | P-2 läuft mit 100 %; FFIC-1 nach 3 s in A | |
| T6 | P-2 läuft | P-2 Stopp | FFIC-1-Ausgang = 0 % (Zwang) | |
| T7 | P-1 läuft, FIC-1 in A | SP 60 → 90 l/min | FI-1 folgt, kein Dauerschwingen | |
| T8 | FIC-1 in A, CASC = 0, LIC-1 in M | LIC-1-Ausgang beobachten | entspricht FI-1 (Tracking über `conb`) | |
| T9 | wie T8 | CASCADE ON | FIC-1: `isp` = 2, `spa` = LIC-1-Ausgang; LIC-1 springt automatisch in A | |
| T9b | Kaskade aktiv | CASCADE OFF | FIC-1 zurück auf sp1; LIC-1 auf M, Ausgang folgt FI-1 | |
| T10 | Kaskade aktiv | LIC-1 SP 40 → 60 % | T3 steigt auf 60 %, der FIC-1-SP ändert sich | |
| T11 | Kaskade aktiv | LIC-1 SP sehr hoch (z. B. 95 %) | FIC-1-Ausgang > 98 % → LIC-1-Ausgang steigt nicht weiter | |
| T12 | P-1 und P-2 laufen | FFIC-1 SP 30 → 40 % | FI-2/FI-1 folgt | |
| T13 | Kaskade aktiv | Störung: P-2 Start/Stopp oder HC-2 verstellen | LIC-1 und FIC-1 regeln aus | |
| T14 | – | T3 läuft voll (LS-2) | LZ-2 Alarm, Pumpen stoppen | |
| T15 | – | FI-1 > 170 l/min | FI-1 Alarm „H“ | |
| T16 | – | SS = 0 im Betrieb | Pumpen aus, Ventile in die Grundstellung, Regler auf Zwang | |

✅ **Kontrolle:** Alle Tests sind ✓ oder im Bericht ehrlich als „nicht funktioniert“ dokumentiert.

---

## Teil 13 – Display (Picture Designer) (≈ 2 h)

Ist-Zustand (Screenshot 095301): T1, T2, T3, P-2, LV-1, LV-2, HV-1…3, LZ-Felder, Titel „DCS 1 Exercise 3“.

1. **Titel** auf `DCS 1 Exercise 4 – Cascade & Ratio Control` ändern.
2. **P-1 einzeichnen** (nach P&ID Figure 1 in `DCSA4.docx`):
   1. Das Pumpensymbol von P-2 kopieren und links unter T1/T3 platzieren.
   2. Die Leitungen T1 → P-1 → nach rechts → HV-1 → obere Leitung → T3 zeichnen.
   3. Das Pumpensymbol und den M-Button auf **`AI4623-P-1`** binden: Objekt-Eigenschaften → Variable bzw. Loop wie bei P-2 ändern.
3. **Ventile neu zuordnen:**
   1. HV-1 sitzt jetzt auf der P-1-Leitung (oben rechts).
   2. HV-2 sitzt auf der P-2-Leitung zu T3, HV-3 auf der Abzweigung zu T2.
   3. Die Buttons M auf HS-1/2/3 kontrollieren.
4. **Werte einfügen** (Textfeld mit Variable, wie die „000 %“-Felder):

   | Feld | Variable | Einheit |
   |---|---|---|
   | FI-1 an der Leitung zu T3 | `AI4623-FI-1` me | l/min |
   | FI-2 an der LV-1-Leitung | `AI4623-FI-2` me | l/min |
   | P-1 Strom / Drehzahl | `AI4623-P-1` :CUR / :RPM | A / rpm |
   | P-2 Strom / Drehzahl | `AI4623-P-2` :CUR / :RPM | A / rpm |
   | Ratio | FFIC-1 me | % |

5. **Regler-Buttons bzw. Faceplates** (wie die vorhandenen M-Buttons an LV-1/LV-2):
   - **LIC-1** neben T3 (Betriebsart, SP, ME, OUT)
   - **FIC-1** neben P-1
   - **FFIC-1** an LV-1. ⚠️ Der vorhandene LV-1-Button zeigt noch auf den alten FIC-1 und muss **auf FFIC-1 umgestellt** werden!
   - **HC-2** an LV-2. Der vorhandene Button zeigt auf LIC-2 und muss **auf HC-2 umgestellt** werden.
   - Einen Button **„CASCADE ON“** neben FIC-1, gebunden an `AI4623-SS` → `:CASC`.
6. **SS-Button** oben links unter dem Titel einbauen: Text „READY FOR START“, Farbe grün = 1, grau = 0. Anleitung im Tips-Video.
7. Optional für „Excellent“:
   - kleine Trendfenster für LI-3/SP und FI-1/SP
   - eine Statusanzeige „Cascade active“ (FIC-1 in R)
8. Speichern und das Display laden.
9. In DNA Operate kontrollieren:
   - Jedes Feld zeigt Werte.
   - Jeder Button öffnet den richtigen Faceplate.

✅ **Kontrolle:** Auf keinem Button bzw. Feld steht noch eine Bindung auf `FIC-1` alt oder `LIC-2`. Ein Klick auf LV-1 öffnet **FFIC-1**.

---

## Teil 14 – Tuning (≈ 3 h)

**Vorbereitung**
1. DNA Operate: Login **User `eng` / Passwort `eng`**. Das Schlüssel-Symbol ist in der Moodle-Anleitung gezeigt.
2. Für jede Messung ein **Trendfenster** öffnen: me, sp und con des jeweiligen Reglers.
3. `AI4623_Tuning_formulas_A4.xlsx` öffnen. Gelbe Felder füllst du aus, grüne werden berechnet.

**Reihenfolge:** **FIC-1 → FFIC-1 → LIC-1** (von innen nach außen).

### 14.1 FIC-1 (Blatt „FIC-1“)
1. SS = 1, P-1 läuft, P-2 aus. FIC-1 auf **M**, LIC-1 egal.
2. FIC-1-Ausgang auf **50 %** setzen und warten, bis FI-1 ruhig ist.
3. Im Excel eintragen: C9 = 50 (u Start), D9 = FI-1 aktuell.
4. Ausgang auf **60 %** springen lassen und die Zeit notieren bzw. den Trend laufen lassen.
5. Warten, bis FI-1 wieder ruhig ist. Dann C10 = 60 und D10 = FI-1 neu eintragen.
6. Den grünen Wert in **C16** ablesen (63 %-Wert von y).
7. Im Trend ablesen:
   - **L** = Zeit vom Sprung bis zur ersten Bewegung von FI-1 → C17
   - **T** = Zeit vom Ende von L bis FI-1 den Wert aus C16 erreicht → C18
8. **Screenshot des Trends** machen und L, T und Δy später im Bericht einzeichnen.
9. C19 (λ) prüfen: Der Standard ist λ = T. Wenn es ruhiger sein soll, den Wert erhöhen.
10. C20 zeigt den Prozesstyp. Die passende Zeile im Block „Lambda method“ nehmen:
    - L ≈ T → Zeile „L ≈ T – PI“
    - L > 2T → Zeile „Long delay“
    - T > 4L → Zeile „Long time constant – PI“
11. Die Werte als **Parameter set 1** (Zeile 40) übernehmen. Für **Parameter set 2** (Zeile 41) z. B. Ziegler–Nichols PI nehmen oder λ halbieren.
12. FIC-1 in **A**:
    1. Set 1 eintragen (Faceplate → Parameter kp/ti).
    2. **Sollwertsprung**, z. B. 60 → 80 l/min, und den Trend als Screenshot speichern.
    3. Mit Set 2 wiederholen und den Trend speichern.
13. Den besseren Satz in **FINAL** (Zeile 42) eintragen und in C43 begründen. Kriterien: Überschwingen, Ausregelzeit, Unruhe des Ausgangs.

### 14.2 FFIC-1 (Blatt „FFIC-1“)
1. P-1 und P-2 laufen. **FIC-1 in A mit festem Sollwert**, damit FI-1 konstant bleibt. FFIC-1 in **M**.
2. LV-1 auf 40 % → warten → C9 = 40 und D9 = Ratio eintragen (FFIC-1 me).
3. Sprung auf 50 % → warten → C10 und D10 eintragen.
4. L und T ablesen und weiter wie 14.1 ab Schritt 9.
5. Test in A: Sollwertsprung des Verhältnisses 30 → 40 %.

### 14.3 LIC-1 (Blatt „LIC-1 (integrating)“)
1. Die Kaskade vorbereiten: FIC-1 (getunt) in **R**, LIC-1 in **M**. Damit gibt LIC-1 den Flusssollwert direkt vor.
2. Das Gleichgewicht suchen: den LIC-1-Ausgang so einstellen, dass T3 **ungefähr konstant** ist. Zufluss = Abfluss, P-2 aus oder fest.
3. Eintragen: C9 = LIC-1-Ausgang. C13 = Steigung vorher in %/s (0, wenn der Füllstand ruhig war).
4. Sprung: Ausgang **+20 l/min** → C10 eintragen.
5. Der Füllstand steigt **als Rampe**. Zwei Punkte auf der geraden Rampe ablesen: t1/y1 → C11/D11, t2/y2 → C12/D12. Die Zeiten in Sekunden, z. B. die Uhrzeit aus dem Trend.
6. **L** (Sprung bis Beginn des Anstiegs) → C19.
7. **Rechtzeitig abbrechen:** Den Ausgang zurücksetzen, bevor **LS-2 (T3 hoch)** auslöst!
8. λ (C20): Der Standard ist max(3L, 60 s). Ein Füllstand darf langsam sein.
9. Für Set 1 die Zeile **„PI (standard IMC / lambda) ← recommended“** nehmen. Für Set 2 ZN (Zeile 33) oder ein anderes λ.
   > Hinweis: Die PI-Formel für integrierende Prozesse in Figure 3 der Guidelines sieht wie ein Kopierfehler aus (identisch zu „long delay“). Beide Varianten stehen im Blatt. Erkläre die Wahl im Bericht. Das gibt Know-how-Punkte.
10. Test in A (Kaskade: FIC-1 R, LIC-1 A):
    - SP 40 → 60 %
    - Störung: P-2 ein/aus oder HC-2 verstellen
    - Trends speichern
11. Den Endsatz in Zeile 39 eintragen und in C40 begründen.

### 14.4 Summary
1. Blatt **Summary** prüfen: Alle Werte werden automatisch übernommen.
2. Davon einen Screenshot für den Tuning-Bericht machen.

✅ **Kontrolle:** Pro Regler gibt es einen Sprungtest, eine Excel-Rechnung, zwei geschlossene Sprungantworten und eine Begründung.

---

## Teil 15 – Abgabe & Präsentation (≈ 3 h)

### 15.1 PDFs (Moodle „Application engineering for the water process“)
1. **FbCAD-Loops (ein PDF):**
   1. Folgende Loops plotten: SS, FI-1, FI-2, LI-1, LI-3, LZ-1…3, HS-1…3, P-1, P-2, FFIC-1, HC-2, FIC-1, LIC-1. Die SIM-Loops sind nicht nötig.
   2. Alles zu einer Datei zusammenfügen: `AI4623_Lampert_FbCAD_Loops.pdf`.
2. **Display im Betrieb:** Screenshot mit laufenden Pumpen, Kaskade aktiv (FIC-1 R, LIC-1 A), FFIC-1 in A → `AI4623_Lampert_Display.pdf`.
3. **Tuning-Dokument:** `AI4623_Lampert_Tuning.pdf`. Pro Regler:
   1. Kurz beschreiben, wie getestet wurde (Betriebsarten, Sprunghöhe).
   2. Den Sprungtest-Trend mit eingezeichnetem L, T und Δy bzw. der Steigung zeigen.
   3. Einen Screenshot des Excel-Blatts einfügen.
   4. Die Trends Set 1 vs. Set 2 im geschlossenen Kreis zeigen.
   5. Die Wahl begründen: Überschwingen, Ausregelzeit, Störverhalten.
   6. Am Ende das Summary-Blatt einfügen.
4. Optional **IO-Liste** `AI4623_Loop_and_IO_list_A4.xlsx` als PDF beilegen. Das zeigt Sorgfalt.

### 15.2 Präsentation
1. Einen Termin über **Teams Booking** machen oder in einer Stunde ohne Unterricht vorführen.
2. Demo-Ablauf (≈ 10 min), passend zu den Tests T1–T16:
   1. SS = 0 → 1
   2. P-1 und P-2 starten (Auto nach 3 s)
   3. FIC-1 → R → LIC-1 geht automatisch in A
   4. LIC-1-Sollwertsprung
   5. FFIC-1-Sollwertsprung
   6. Störung
   7. Begrenzung bei 98 %
   8. Interlock SS = 0
3. Fragen vorbereiten (Know-how = 10 Punkte):
   - Warum Kaskade? Der innere Flussregler regelt Störungen im Fluss aus, bevor der Füllstand reagiert.
   - Warum zuerst den Slave tunen? Der Master „sieht“ den geschlossenen Slave als Strecke.
   - Warum folgt der LIC-1-Ausgang im M-Betrieb FI-1? Für eine stoßfreie Umschaltung auf R.
   - Warum werden Erhöhung/Verringerung bei 98/22 % gesperrt? Gegen Windup, weil der Slave am Anschlag ist (Grenze 20…100 %).
   - Warum hat FIC-1 eine Untergrenze von 20 %? Mindestdrehzahl der Pumpe.
   - Was ist ein integrierender Prozess, und warum ist der Tank einer? Der Füllstand ist das Integral von Zufluss minus Abfluss.
   - Was würdest du verbessern?
     - Messwertfilter im leeren Feld „MITTAUKSEN SUODATUS“
     - Alarm „Pumpe läuft, aber Fluss < x“
     - Trend auf dem Display
     - Auto-Tuner von Valmet

### 15.3 Alternativ: schriftlicher Bericht (JAMK-Template)
Gliederung:
1. Einleitung und Aufgabe
2. Prozess und P&ID
3. Regelungskonzept (Blockbild aus Teil 1)
4. Umsetzung pro Loop (kurz, mit Bild)
5. Display
6. Testtabelle T1–T16 mit Screenshots
7. Tuning
8. Was funktioniert und was nicht
9. Erkenntnisse und Lessons learned
10. Fazit

---

## Anhang A – Function Test / lokal simulieren

Laut Valmet gibt es das Testwerkzeug **„Virtual Valmet DNA – Function Test“**. Es zeigt Live-Daten direkt im FbCAD-Diagramm. Die Bewertung erlaubt ausdrücklich „tested using the simulator **or Function Test**“.

Den genauen Menüpfad konnte ich nicht überprüfen. So würde ich vorgehen:
1. In FbCAD die Menüs `Common`, `Modules` und `FbCADHelp` nach *Function Test*, *Toimintatesti* bzw. *Test* durchsuchen.
2. In der FbCADHelp nach „Function Test“ oder „Virtual DNA“ suchen.
3. Beim Test **alle zusammenhängenden Loops** mitnehmen, **inklusive aller SIM-Loops und `AI4623SIMU`**. Sonst fehlen die Prozesssignale (Fluss, Füllstand, Rückmeldungen).
4. Wenn es nicht klappt, den Dozenten nach dem genauen Weg fragen.

## Anhang B – Häufige Fehler

| Symptom | Ursache | Lösung |
|---|---|---|
| Pumpe startet nicht | SS = 0 oder ein LZ aktiv; e2 falsch invertiert | Interlock-Anzeige im mtr-Faceplate prüfen |
| FIC-1 geht nicht in A | HS-3 nicht in Endlage zu (10 s Laufzeit!) oder `:CLOSED` falsch | Signale einzeln im Function Test ansehen |
| LV-1 bewegt sich nicht | FFIC-1 noch im Zwang: P-2 läuft nicht | P-2 starten |
| Display-Button öffnet den falschen Regler | Bindung noch auf FIC-1 alt / LIC-2 | Teil 13 Schritt 5 |
| Kaskade schwingt | Master zu schnell im Vergleich zum Slave | λ des LIC-1 erhöhen (≥ 5 × Slave-Zeitkonstante) |
| FI-2/FI-1 springt auf 0 | FI-1 < 1 → Division-durch-0-Schutz | normal bei Stillstand |
| LIC-1-Ausgang hängt fest | Begrenzung 98/22 % aktiv (`colmasta`/`colmista` = 1) | FIC-1 prüfen: Pumpe am Anschlag? |
| FIC-1 nimmt den LIC-1-Sollwert nicht an | `isp` ≠ 2 oder `SP2U` = 0 | `SP2U` = 1 setzen; `spa` mit dem LIC-1-Ausgang vergleichen |
| Regler springt nach dem Auto-Wechsel sofort wieder auf M | Puls direkt auf `ma` statt ccob | ccob mode=1, in = 1 → `ma` (Teil 9.4) |
| LIC-1-Ausgang bleibt bei 100 l/min stehen | `colma` hat Default 100 | `colma` über disa mit 200 versorgen (11.5a) |
| FIC-1-Ausgang geht unter 20 % | `COMI` nicht gesetzt (nur `col` gesetzt = Alarm) | `COMI = 20`, `COMA = 100` im pid-Parameterdialog |
