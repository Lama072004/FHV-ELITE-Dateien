# 04 – FC4 „InitMeasurements“ erklärt

> Teil der Bausteinreihe in `_Program_Explanation` (Einstieg: `Program_Overview.md`).
> Grundlage: TIA-Druck `Program-Modules(Print)_2026_10_09/01_Program Blocks/FCs.pdf`, InitMeasurements [FC4]; OB100 laut Druck 09.10.2026 (NW1). Zeilennummern = TIA-Editor.

---

## 1. Aufgabe in einem Satz

FC4 schreibt beim Anlauf der CPU für jede Messstelle die **Messbereiche** (RangeMin/Max) und die **vier Alarmgrenzen** (HH, H, L, LL) in DB1 „Measurements“.

Name: **Init** (initialisieren) **Measurements** (Messungen).

## 2. Wo und wie oft wird FC4 aufgerufen?

```
STOP → RUN → OB100 Network 1 → FC4   (genau einmal pro Anlauf, ohne Bedingung)
```

Nicht im OB1 und nicht im OB35 → die Werte werden **nicht zyklisch** geschrieben.

---

## 3. Block Interface

```
Input       –
Output      –
InOut       –
Temp        –
Constant    –
Return
    InitMeasurements   Void
```

**Komplett leer – warum?**

| Bereich | Warum leer |
|---|---|
| Input | FC4 braucht keine Information von außen. Alle Werte sind fest im Code. |
| Output / Return | Er liefert kein Ergebnis zurück, sondern schreibt **direkt in den globalen DB1**. |
| InOut | Möglich wäre `M : "typAI"` wie bei FC2. Dann bräuchte man aber 10 Aufrufe mit je 6 Parametern im OB100. Direkter Zugriff auf DB1 ist hier einfacher und übersichtlicher. |
| Temp | Es wird nichts zwischengerechnet. |
| Constant | Die Zahlen stehen direkt in den Zuweisungen. Mit Konstanten wäre es nicht lesbarer. |

**Unterschied zu FC1–FC3:** Die sind **allgemein** (eine Messstelle über Parameter). FC4 ist **projektspezifisch**: Er kennt jede Messstelle mit Namen. Er ist also kein wiederverwendbarer Baustein, sondern eine Art „Parameterliste in Codeform“.

---

## 4. Programminhalt

Jede Zeile ist eine einfache Zuweisung `"DB".Messstelle.Element := Wert;`. Keine Bedingungen → **alle Zeilen laufen bei jedem Aufruf genau einmal**.

### 4.1 Verdrahtete Messstellen (typAI) – Bereich + 4 Grenzen

| Zeilen | Messstelle | RangeMin … Max | LL | L | H | HH |
|---|---|---|---|---|---|---|
| 0001–0007 | CF203 Durchfluss | 0 … 5 l/s | 0,05 | 0,2 | 4,5 | 4,8 |
| 0009–0015 | CL201 Füllstand | 0 … 100 % | **10** | 20 | 85 | 95 |
| 0017–0023 | CP201 Druck | 0 … 6 bar | 0,1 | 0,3 | 5,0 | 5,5 |
| 0025–0031 | CT201 Temperatur | 0 … 60 °C | 2 | 5 | 50 | 55 |
| 0033–0038 | CT202 Temperatur | 0 … 60 °C | 2 | 5 | 50 | 55 |
| 0040–0045 | CT203 Temperatur | 0 … 30 °C | 1 | 3 | 25 | 28 |
| 0047–0052 | CT204 Temperatur | 0 … 60 °C | 2 | 5 | 50 | 55 |

Beispiel CF203:
```scl
0002 "Measurements".CF203.RangeMin := 0.0;    // 4 mA  = 0 l/s
0003 "Measurements".CF203.RangeMax := 5.0;    // 20 mA = 5 l/s
0004 "Measurements".CF203.LimitHH  := 4.8;
0005 "Measurements".CF203.LimitH   := 4.5;
0006 "Measurements".CF203.LimitL   := 0.2;
0007 "Measurements".CF203.LimitLL  := 0.05;
```

### 4.2 PROFIBUS-PA-Messstellen (typAI_PA) – nur 4 Grenzen

| Zeilen | Messstelle | LL | L | H | HH |
|---|---|---|---|---|---|
| 0054–0059 | CF204 Durchfluss (l/min) | 0,5 | 2 | 50 | 55 |
| 0061–0064 | CP202 Druck (bar) | 0,1 | 0,3 | 5,0 | 5,5 |
| 0066–0069 | CP203 Druck (bar) | 0,1 | 0,3 | 5,0 | 5,5 |

Kein RangeMin/Max, weil typAI_PA diese Elemente gar nicht hat. Das PA-Gerät liefert den Wert schon in l/min bzw. bar.

### 4.3 Was die Werte bewirken

| Wert | wird gelesen von | Wirkung |
|---|---|---|
| RangeMin / RangeMax | FC2 → FC1 (Zeile 0015) | Rohwert → Messwert |
| RangeMin / RangeMax | FC2 Zeile 0017 | Hysterese = 1 % des Bereichs |
| Limit LL … HH | FC2 / FC3 Zeile 0019–0026 | Alarmbits in DB1 |
| LimitLL / LimitHH (PA) | FC3 Zeile 0017 | Hysterese = 1 % der Spanne LL … HH |
| CL201.LimitLL = 10 % | über FC2 → `CL201.AlarmLL` → FC6 | **Trockenlaufschutz**: beide Pumpen gesperrt |

Welche Alarmbits wirklich Meldungen auslösen, entscheidet FC7 (z. B. bei CF203 nur LL, siehe `02_FC2_ProcessAI.md` 5).

---

## 5. Warum im OB100 und nicht zyklisch?

- Die Werte sind **Konstanten**. Einmal schreiben reicht, zyklisch wäre verschwendete Zykluszeit.
- DB1 ist **remanent** und hat Startwerte 0. Ohne FC4 stünde nach dem ersten Laden überall 0 → alle Messwerte 0, HH und LL gleichzeitig aktiv, Pumpen gesperrt (siehe `Program_Overview.md` 3.1).
- **Definierter Zustand:** Wer einen Grenzwert online verstellt, bekommt nach dem nächsten STOP → RUN wieder den Wert aus FC4.
- Läuft seit 29.09.2026 **ohne Bedingung** (seit 09.10.2026 als OB100 NW1) → die Werte stehen bereit, bevor OB35 das erste Mal FC5 aufruft.

## 6. Grenzwert ändern – so geht's

1. In FC4 die Zahl ändern, übersetzen, laden.
2. CPU einmal **STOP → RUN** (sonst läuft FC4 nicht). Danach läuft das Programm sofort weiter (keine Freigabe M0.2 mehr seit 09.10.2026).

Alternativ zum Testen: Wert in der Beobachtungstabelle direkt in DB1 ändern – gilt aber nur bis zum nächsten Anlauf.

---

## 7. Gut zu wissen

- **Woher die Zahlen kommen:** Die **Messbereiche** stammen aus der Messbereichsliste (Kursdokument 09). Die **Grenzwerte** stehen in keinem Kursdokument, sie wurden als sinnvolle Werte gewählt. Der Bausteinkommentar sagt selbst: *„Adjust the limits to what your process really needs.“*
- **Bausteinkommentar vs. HMI:** Der Kommentar sagt, die Werte werden geschrieben „so that the HMI can show them“. Tatsächlich gibt es im HMI **keine** Variablen für RangeMin/Max oder Limits – der Bargraph CL201 hat seinen Bereich 0 … 100 fest im Bild. Die Werte wirken also nur im Programm.
- **CF204:** LimitH = 50 l/min ist genau der Sollwert der Sequenz (FlowSP 50 % = 50 l/min bei PV_Range 100) → U-87, offen bis der Messbereich von CF204 bekannt ist (U-85).
- **CL201:** Messstellenliste sagt „Too short sensor“ → ob 10 % als Trockenlaufgrenze passt, vor Ort prüfen (U-120).
