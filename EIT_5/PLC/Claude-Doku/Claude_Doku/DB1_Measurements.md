# DB1_Measurements – Globaler DB aller Messwerte

> **Grundlage:** `Program-Modules(Print)_2026_09_25/01_Program Blocks/DBs.pdf`, Seite 12 – 14; Adressen aus den Querverweisen in `FCs.pdf`.
> Was im Ausdruck nicht zu sehen ist, ist mit **[fehlt]** markiert. Offene Punkte zusätzlich in `Unklar.md`.

---

## 1. Kopf

| Punkt | Wert |
|---|---|
| Baustein | DB1 |
| Name | Measurements |
| Typ | Globaler DB |
| Nummerierung | Automatic |
| Title / Author / Family | – (leer) |
| Version | 0.1 |
| Kommentar | Global data block – every measurement of the module lives here |
| Länge | 298 Byte (0 … 297) |

---

## 2. Aufbau (Static)

Bei **allen** Elementen: *Retain* = True, *Accessible from HMI/OPC UA/Web API* = True, *Writable* = True, *Visible in HMI engineering* = True.
*Setpoint* = **True** bei den Strukturen (CF203 … CP203), False bei allen Unterelementen und bei CL101_High.

| Name | Datentyp | Offset | Kommentar | Quelle (Peripherie) | geschrieben von |
|---|---|---|---|---|---|
| CF203 | typAI | 0.0 | flow after the pumps 0..5 l/s | IW256 Kanal 0 | FC2 |
| CL201 | typAI | 32.0 | tank BB001 level 0..100 % | IW258 Kanal 1 | FC2 |
| CP201 | typAI | 64.0 | pressure after the pumps 0..6 bar | IW260 Kanal 2 | FC2 |
| CT201 | typAI | 96.0 | tank BB001 temperature 0..60 C | IW262 Kanal 3 | FC2 |
| CT202 | typAI | 128.0 | temperature 0..60 C | IW264 Kanal 4 | FC2 |
| CT203 | typAI | 160.0 | temperature 0..30 C | IW270 Kanal 7 | FC2 |
| CT204 | typAI | 192.0 | temperature 0..60 C hardwired analog 4..20 mA | IW268 Kanal 6 | FC2 |
| CL101_High | Bool | 224.0 | tank high level switch, TRUE = switch OK PROFIBUS PA | I124.0 | FC5 direkt |
| CF204 | typAI_PA | 226.0 | flow, controlled variable of the loop | ID313 / IB317 (CF204 AI_1) | FC3 |
| CP202 | typAI_PA | 250.0 | pressure | ID293 / IB297 (CP202 AI: OUT_1) | FC3 |
| CP203 | typAI_PA | 274.0 | pressure | ID303 / IB307 (CP203 AI: OUT_1) | FC3 |

Aufbau der Strukturen: `UDT1_typAI.md` (32 Byte) bzw. `UDT2_typAI_PA.md` (24 Byte).

### 2.1 Absolute Adressen je Messstelle

| Element | CF203 | CL201 | CP201 | CT201 | CT202 | CT203 | CT204 |
|---|---|---|---|---|---|---|---|
| Raw (Int) | DBW0 | DBW32 | DBW64 | DBW96 | DBW128 | DBW160 | DBW192 |
| Value (Real) | DBD2 | DBD34 | DBD66 | DBD98 | DBD130 | DBD162 | DBD194 |
| RangeMin / RangeMax | DBD6 / 10 | DBD38 / 42 | DBD70 / 74 | DBD102 / 106 | DBD134 / 138 | DBD166 / 170 | DBD198 / 202 |
| LimitHH / H / L / LL | DBD14 … 26 | DBD46 … 58 | DBD78 … 90 | DBD110 … 122 | DBD142 … 154 | DBD174 … 186 | DBD206 … 218 |
| AlarmHH / H / L / LL / Fault | DBX30.0 … 30.4 | DBX62.0 … 62.4 | DBX94.0 … 94.4 | DBX126.0 … 126.4 | DBX158.0 … 158.4 | DBX190.0 … 190.4 | DBX222.0 … 222.4 |

| Element | CF204 | CP202 | CP203 |
|---|---|---|---|
| Value (Real) | DBD226 | DBD250 | DBD274 |
| Status (Byte) | DBB230 | DBB254 | DBB278 |
| Good | DBX231.0 | DBX255.0 | DBX279.0 |
| LimitHH / H / L / LL | DBD232 … 244 | DBD256 … 268 | DBD280 … 292 |
| AlarmHH / H / L / LL / Fault | DBX248.0 … 248.4 | DBX272.0 … 272.4 | DBX296.0 … 296.4 |

---

## 3. Startwerte

**Alle Startwerte sind 0 / 0.0 / 16#0 / false** – auch RangeMin, RangeMax und alle Grenzwerte.
Die tatsächlichen Messbereiche und Grenzwerte schreibt erst **FC4 InitMeasurements** beim Anlauf (siehe `FC4_InitMeasurements.md`).

→ FC4 läuft seit 29.09.2026 in **jedem** Anlauf ohne Bedingung (OB100 NW1, Stand 09.10.2026). Nur zwischen dem ersten Laden und dem ersten Anlauf stehen im DB **RangeMax = 0 und alle Grenzwerte = 0** – FC2 würde damit jeden Wert auf 0 skalieren (U-93, erledigt).

---

## 4. Verwendung

| Baustein | Zugriff |
|---|---|
| FC4 InitMeasurements | schreibt RangeMin/Max und Limits |
| FC5 → FC2 / FC3 | schreibt Raw, Value, Status, Good, Alarme, Fault; CL101_High |
| FC6 Interlocks | liest CL201.AlarmLL, CL201.Fault |
| OB35 → FB4 / FB6 | liest CF204.Value, CF204.Good |
| FC7 BuildAlarms | liest Fault, AlarmHH, AlarmLL, CL101_High |
| HMI | Anzeige / Bargraphen (laut Kommentar FC4) |

---

## 5. Bemerkungen / offene Punkte

- **U-74:** Kommentar CL101_High „… PROFIBUS PA“ passt nicht (Signal kommt von I124.0).
- Kommentar CT204 korrigiert (U-81 erledigt, 26.09.2026).
- **U-93:** Startwerte Range/Limits = 0, solange FC4 nicht läuft.
- Alle Elemente sind **remanent** (Retain = True).

---

## 6. Quelle

- DBs.pdf, Seite 12 – 14
- FCs.pdf (Querverweise)
