# FC5_ReadMeasurements – Alle Messwerte einlesen

> **Grundlage:** `Program-Modules(Print)_2026_09_25/01_Program Blocks/FCs.pdf`, Seite 10 – 11.
> **Code-Stand 09.10.2026:** TIA-Druck `Program-Modules(Print)_2026_10_09` – CT203 vorübergehend abgeschaltet (T-36), Aufrufe einzeilig. Im Druck war Zeile 0015 (CT204) statt 0014 (CT203) auskommentiert – **am 09.10.2026 korrigiert** (Screenshot), Code unten = korrigierter Stand (T-40).
> Was im Ausdruck nicht zu sehen ist, ist mit **[fehlt]** markiert. Offene Punkte zusätzlich in `Unklar.md`.

---

## 1. Kopf

| Punkt | Wert |
|---|---|
| Baustein | FC5 |
| Name | ReadMeasurements |
| Typ | FC |
| Sprache | **SCL** |
| Nummerierung | Automatic |
| Title / Author / Family | – (leer) |
| Version | 0.1 |
| Aufruf | OB35 Network 1 (100 ms), ohne Bedingung |

**Bausteinkommentar:**

> FC ReadMeasurements – Called cyclically from OB35. Reads the peripheral area and hands every channel to the common processing block.

---

## 2. Zweck

Liest alle Messwerte der Anlage ein und schreibt sie über FC2 / FC3 in DB1 "Measurements":

- 1 Binärsignal (Hochstand-Schalter CL101),
- 7 verdrahtete Analogwerte (AI 8x12BIT) über FC2,
- 3 PROFIBUS-PA-Werte über FC3.

---

## 3. Schnittstelle

| Bereich | Inhalt |
|---|---|
| Input / Output / InOut / Temp / Constant | leer |
| Return | ReadMeasurements : Void |

---

## 4. Code (SCL, Zeile 1 – 28, Stand 09.10.2026)

```scl
// Reads the peripheral area and hands every channel to the common
// processing block. Called cyclically from OB35.

// binary input on the CPU onboard DI - inside the process image
"Measurements".CL101_High := "LFA01CL101_High";

// SM 331 AI 8x12Bit, slot 4, addresses 256..271
// above 127 -> outside the process image -> direct peripheral access
"ProcessAI"(Raw := "LFA01CF203_Raw":P, M := "Measurements".CF203);
"ProcessAI"(Raw := "LFA01CL201_Raw":P, M := "Measurements".CL201);
"ProcessAI"(Raw := "LFA01CP201_Raw":P, M := "Measurements".CP201);
"ProcessAI"(Raw := "LFA01CT201_Raw":P, M := "Measurements".CT201);
"ProcessAI"(Raw := "LFA01CT202_Raw":P, M := "Measurements".CT202);
//"ProcessAI"(Raw := "LFA01CT203_Raw":P, M := "Measurements".CT203);
"ProcessAI"(Raw := "LFA01CT204_Raw":P, M := "Measurements".CT204);

// PROFIBUS PA measurements - IEEE-754 float plus status byte
"ProcessAI_PA"(Value := "LFA01CF204_Value":P, Status := "LFA01CF204_Status":P, M := "Measurements".CF204);
"ProcessAI_PA"(Value := "LFA01CP202_Value":P, Status := "LFA01CP202_Status":P, M := "Measurements".CP202);
"ProcessAI_PA"(Value := "LFA01CP203_Value":P, Status := "LFA01CP203_Status":P, M := "Measurements".CP203);
"Measurements".CT203.Raw := 0;
"Measurements".CT203.Value := 0.0;
"Measurements".CT203.Fault := FALSE;
"Measurements".CT203.AlarmHH := FALSE;
"Measurements".CT203.AlarmH := FALSE;
"Measurements".CT203.AlarmL := FALSE;
"Measurements".CT203.AlarmLL := FALSE;
```

---

### Hinweis 09.10.2026 – CT203/CT204 korrigiert (T-40)

Im Druck vom 09.10.2026 war versehentlich Zeile 0015 (CT204) statt Zeile 0014 (CT203) auskommentiert. **Am 09.10.2026 korrigiert** (Screenshot Martin): Zeile 0014 CT203 auskommentiert, Zeile 0015 CT204 aktiv. Der obige Code zeigt den korrigierten Stand.

## 5. Zuordnung Eingang → Messstelle

| Aufruf | Eingang | Adresse | Ziel in DB1 | Kommentar (Querverweis) |
|---|---|---|---|---|
| direkt | "LFA01CL101_High" | %I124.0 | "Measurements".CL101_High (%DB1.DBX224.0) | Water tank BB001 high level switch (1 = switch OK) |
| FC2 | "LFA01CF203_Raw":P | %IW256:P | CF203 (P#DB1.DBX0.0) | flow after the pumps 0..5 l/s |
| FC2 | "LFA01CL201_Raw":P | %IW258:P | CL201 (P#DB1.DBX32.0) | tank BB001 level 0..100 % |
| FC2 | "LFA01CP201_Raw":P | %IW260:P | CP201 (P#DB1.DBX64.0) | pressure after the pumps 0..6 bar |
| FC2 | "LFA01CT201_Raw":P | %IW262:P | CT201 (P#DB1.DBX96.0) | tank BB001 temperature 0..60 C |
| FC2 | "LFA01CT202_Raw":P | %IW264:P | CT202 (P#DB1.DBX128.0) | temperature 0..60 C |
| FC2 | "LFA01CT203_Raw":P | %IW270:P | CT203 (P#DB1.DBX160.0) | temperature 0..30 C |
| FC2 | "LFA01CT204_Raw":P | %IW268:P | CT204 (P#DB1.DBX192.0) | temperature 0..60 C hardwired binary |
| FC3 | "LFA01CF204_Value":P / "_Status":P | %ID313:P / %IB317:P | CF204 (P#DB1.DBX226.0) | flow, controlled variable of the loop |
| FC3 | "LFA01CP202_Value":P / "_Status":P | %ID293:P / %IB297:P | CP202 (P#DB1.DBX250.0) | pressure |
| FC3 | "LFA01CP203_Value":P / "_Status":P | %ID303:P / %IB307:P | CP203 (P#DB1.DBX274.0) | pressure |

- Kanal 5 (IW266, "LFA01_Spare_AI") wird **nicht** eingelesen (Reserve).
- CT203 liegt auf Kanal **7** (IW270), CT204 auf Kanal **6** (IW268) – Reihenfolge im Code nach Messstelle, nicht nach Kanal.
- Von CP202 / CP203 wird nur **AI: OUT_1**, von CF204 nur **AI_1** gelesen. AI: OUT_2, DAO_EH, die Totalizer, AI_2 … AI_4, DI_1, AO_1, DO_1 werden **nicht** benutzt (beantwortet U-28 / U-33 für das Programm).

---

## 6. Funktionsbeschreibung

- **Binärwert:** CL101_High aus dem Prozessabbild (I124.0).
- **AI 8x12BIT:** laut Kommentar liegen die Adressen 256 … 271 „above 127 → outside the process image“ → **direkter Peripheriezugriff `:P`**. Das beantwortet U-10 für die AI 8x12BIT: Das Programm greift über `:P` zu, unabhängig von der Anzeige „OB1-PI“ in der Adressübersicht.
- **PA-Geräte:** Real-Wert + Statusbyte, ebenfalls mit `:P`.
- Alle Werte landen in DB1 "Measurements" und werden dort von FC6 (Verriegelung), OB35 (FB4 / FB6) und FC7 (Alarme) verwendet.

---

## 7. Aufrufe

| Richtung | Baustein |
|---|---|
| Ruft auf | FC2 "ProcessAI" (7 ×), FC3 "ProcessAI_PA" (3 ×) |
| Wird aufgerufen von | OB35 Network 1 (ohne Bedingung) |

---

## 8. Bemerkungen / offene Punkte

- **U-60:** FC5 läuft zurzeit nicht → DB1 wird nicht aktualisiert → FB4 / FB6 arbeiten mit alten Werten, FC6 / FC7 werten alte Alarme aus.
- **U-74:** Kommentar zu CL101_High in DB1: „tank high level switch, TRUE = switch OK PROFIBUS PA“ – der Schalter hängt aber an der integrierten DI (I124.0), nicht an PROFIBUS PA.
- **T-36:** CT203 vorübergehend aus (nicht angeschlossen) – Zeile 0014 auskommentiert, Zeile 0021 – 0027 feste Werte. Rückbau, sobald CT203 angeschlossen ist. (T-40: Vertauschung CT203/CT204 am 09.10.2026 korrigiert.)
- **U-81:** Kommentar zu CT204 in DB1: „temperature 0..60 C hardwired binary“ – CT204 ist ein Analogwert.

---

## 9. Quelle

- FCs.pdf, Seite 10 – 11
