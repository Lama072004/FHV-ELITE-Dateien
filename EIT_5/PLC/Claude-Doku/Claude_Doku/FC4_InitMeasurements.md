# FC4_InitMeasurements – Messbereiche und Grenzwerte vorbelegen

> **Grundlage:** `Program-Modules(Print)_2026_09_25/01_Program Blocks/FCs.pdf`, Seite 4 – 5.
> **Code-Stand 09.10.2026:** TIA-Druck `Program-Modules(Print)_2026_10_09` – unverändert.
> Was im Ausdruck nicht zu sehen ist, ist mit **[fehlt]** markiert. Offene Punkte zusätzlich in `Unklar.md`.

---

## 1. Kopf

| Punkt | Wert |
|---|---|
| Baustein | FC4 |
| Name | InitMeasurements |
| Typ | FC |
| Sprache | **SCL** |
| Nummerierung | Automatic |
| Title / Author / Family | – (leer) |
| Version | 0.1 |
| Aufruf | OB100 Network 1, ohne Bedingung (jeder Anlauf) |

**Bausteinkommentar:**

> FC InitMeasurements – Called once from OB100. Puts the measuring ranges and the alarm limits into the shared DB so that the HMI can show them and the operator can see what a bar graph actually spans. Adjust the limits to what your process really needs.

---

## 2. Zweck

Schreibt beim Anlauf der CPU die **Messbereiche** (RangeMin / RangeMax) und die **Alarmgrenzen** (LimitHH / H / L / LL) aller Messstellen in DB1 "Measurements". Die HMI zeigt die Werte an (z. B. Bereich der Bargraphen).

---

## 3. Schnittstelle

| Bereich | Inhalt |
|---|---|
| Input / Output / InOut / Temp / Constant | leer |
| Return | InitMeasurements : Void |

---

## 4. Code (SCL, Zeile 1 – 70, Stand 09.10.2026)

```scl
// ---- flow after the pumps, 0..5 l/s ----
"Measurements".CF203.RangeMin := 0.0;
"Measurements".CF203.RangeMax := 5.0;
"Measurements".CF203.LimitHH := 4.8;
"Measurements".CF203.LimitH := 4.5;
"Measurements".CF203.LimitL := 0.2;
"Measurements".CF203.LimitLL := 0.05;

// ---- tank BB001 level, 0..100 % ------------------------------
"Measurements".CL201.RangeMin := 0.0;
"Measurements".CL201.RangeMax := 100.0;
"Measurements".CL201.LimitHH := 95.0;
"Measurements".CL201.LimitH := 85.0;
"Measurements".CL201.LimitL := 20.0;
"Measurements".CL201.LimitLL := 10.0; // dry running protection

// ---- pressure after the pumps, 0..6 bar ----
"Measurements".CP201.RangeMin := 0.0;
"Measurements".CP201.RangeMax := 6.0;
"Measurements".CP201.LimitHH := 5.5;
"Measurements".CP201.LimitH := 5.0;
"Measurements".CP201.LimitL := 0.3;
"Measurements".CP201.LimitLL := 0.1;

// ---- temperatures ----
"Measurements".CT201.RangeMin := 0.0;
"Measurements".CT201.RangeMax := 60.0;
"Measurements".CT201.LimitHH := 55.0;
"Measurements".CT201.LimitH := 50.0;
"Measurements".CT201.LimitL := 5.0;
"Measurements".CT201.LimitLL := 2.0;

"Measurements".CT202.RangeMin := 0.0;
"Measurements".CT202.RangeMax := 60.0;
"Measurements".CT202.LimitHH := 55.0;
"Measurements".CT202.LimitH := 50.0;
"Measurements".CT202.LimitL := 5.0;
"Measurements".CT202.LimitLL := 2.0;

"Measurements".CT203.RangeMin := 0.0;
"Measurements".CT203.RangeMax := 30.0;
"Measurements".CT203.LimitHH := 28.0;
"Measurements".CT203.LimitH := 25.0;
"Measurements".CT203.LimitL := 3.0;
"Measurements".CT203.LimitLL := 1.0;

"Measurements".CT204.RangeMin := 0.0;
"Measurements".CT204.RangeMax := 60.0;
"Measurements".CT204.LimitHH := 55.0;
"Measurements".CT204.LimitH := 50.0;
"Measurements".CT204.LimitL := 5.0;
"Measurements".CT204.LimitLL := 2.0;

// ---- PROFIBUS PA measurements ----
// CF204 is the controlled variable of the flow loop, unit l/min
"Measurements".CF204.LimitHH := 55.0;
"Measurements".CF204.LimitH := 50.0;
"Measurements".CF204.LimitL := 2.0;
"Measurements".CF204.LimitLL := 0.5;

"Measurements".CP202.LimitHH := 5.5;
"Measurements".CP202.LimitH := 5.0;
"Measurements".CP202.LimitL := 0.3;
"Measurements".CP202.LimitLL := 0.1;

"Measurements".CP203.LimitHH := 5.5;
"Measurements".CP203.LimitH := 5.0;
"Measurements".CP203.LimitL := 0.3;
"Measurements".CP203.LimitLL := 0.1;
```

---

## 5. Übersicht der Werte

| Messstelle | Bedeutung | Einheit | RangeMin | RangeMax | LL | L | H | HH |
|---|---|---|---|---|---|---|---|---|
| CF203 | Durchfluss nach den Pumpen | l/s | 0.0 | 5.0 | 0.05 | 0.2 | 4.5 | 4.8 |
| CL201 | Füllstand Behälter BB001 | % | 0.0 | 100.0 | 10.0 (Trockenlaufschutz) | 20.0 | 85.0 | 95.0 |
| CP201 | Druck nach den Pumpen | bar | 0.0 | 6.0 | 0.1 | 0.3 | 5.0 | 5.5 |
| CT201 | Temperatur (Behälter BB001) | °C | 0.0 | 60.0 | 2.0 | 5.0 | 50.0 | 55.0 |
| CT202 | Temperatur | °C | 0.0 | 60.0 | 2.0 | 5.0 | 50.0 | 55.0 |
| CT203 | Temperatur | °C | 0.0 | **30.0** | 1.0 | 3.0 | 25.0 | 28.0 |
| CT204 | Temperatur | °C | 0.0 | 60.0 | 2.0 | 5.0 | 50.0 | 55.0 |
| CF204 (PA) | Durchfluss, Regelgröße | **l/min** | – | – | 0.5 | 2.0 | 50.0 | 55.0 |
| CP202 (PA) | Druck | bar *(vermutet)* | – | – | 0.1 | 0.3 | 5.0 | 5.5 |
| CP203 (PA) | Druck | bar *(vermutet)* | – | – | 0.1 | 0.3 | 5.0 | 5.5 |

Die Bereiche passen zu den Kommentaren der PLC-Variablen (`PLCTags.md` 3.3). Für die PA-Geräte gibt es keinen Messbereich (typAI_PA hat kein RangeMin/Max).

---

## 6. Funktionsbeschreibung

- Reine Wertzuweisung, keine Logik.
- Die Werte überschreiben beim Anlauf alles, was vorher (z. B. von der HMI) in DB1 geschrieben wurde *(Interpretation)*.
- FC4 läuft bei **jedem** Anlauf ohne Bedingung (seit 29.09.2026; bis dahin hing FC4 an M0.2, U-93). Geänderte Grenzwerte gelten nach Laden + STOP → RUN.

---

## 7. Verwendete globale Daten (Adressen laut Querverweis im Ausdruck)

| Element | CF203 | CL201 | CP201 | CT201 | CT202 | CT203 | CT204 | CF204 | CP202 | CP203 |
|---|---|---|---|---|---|---|---|---|---|---|
| RangeMin | DBD6 | DBD38 | DBD70 | DBD102 | DBD134 | DBD166 | DBD198 | – | – | – |
| RangeMax | DBD10 | DBD42 | DBD74 | DBD106 | DBD138 | DBD170 | DBD202 | – | – | – |
| LimitHH | DBD14 | DBD46 | DBD78 | DBD110 | DBD142 | DBD174 | DBD206 | DBD232 | DBD256 | DBD280 |
| LimitH | DBD18 | DBD50 | DBD82 | DBD114 | DBD146 | DBD178 | DBD210 | DBD236 | DBD260 | DBD284 |
| LimitL | DBD22 | DBD54 | DBD86 | DBD118 | DBD150 | DBD182 | DBD214 | DBD240 | DBD264 | DBD288 |
| LimitLL | DBD26 | DBD58 | DBD90 | DBD122 | DBD154 | DBD186 | DBD218 | DBD244 | DBD268 | DBD292 |

(alle in DB1 "Measurements", Datentyp Real)

---

## 8. Aufrufe

| Richtung | Baustein |
|---|---|
| Ruft auf | – |
| Wird aufgerufen von | OB100 Network 1 (ohne Bedingung) |

---

## 9. Bemerkungen / offene Punkte

- **U-76:** Einheiten: CF203 in **l/s**, CF204 in **l/min**. Für CP202 / CP203 ist die Einheit nicht angegeben.

---

## 10. Quelle

- FCs.pdf, Seite 4 – 5
