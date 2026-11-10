# OB100_COMPLETE_RESTART – Anlauf-OB

> **Grundlage:** TIA-Druck `Program-Modules(Print)_2026_10_09/01_Program Blocks/OBs.pdf` (Stand 09.10.2026), Seite 2.
> Was auf dem Screenshot nicht zu sehen ist, ist mit **[fehlt]** markiert. Offene Punkte zusätzlich in `Unklar.md`.

---

## 1. Kopf

| Punkt | Wert |
|---|---|
| Baustein | OB100 |
| Name | COMPLETE RESTART |
| Typ | Organisationsbaustein – Anlauf (Neustart / Warmstart) |
| Sprache | KOP (LAD) |
| Block title | "Complete Restart" |
| Bausteinkommentar | Only for initialisation after CPU Start |
| Anzahl Netzwerke | **5** (bis 08.10.2026: 6 – NW „R M0.2“ entfernt) |
| Nummerierung | Manual |
| Author / Family / User-defined ID | – (leer) |
| Version | 0.1 |

---

## 2. Zweck

Wird **einmal** beim Übergang STOP → RUN ausgeführt (laut CPU-Einstellung *Startup after POWER ON = Warm restart*, siehe `HW_PLC_1_Konfiguration.md` 7.1).
Laut Kommentar nur für die Initialisierung nach dem CPU-Start.

---

## 3. Schnittstelle

Input / Output / InOut: bei OBs nicht vorhanden. **Temp** (Startinformation des Betriebssystems, 20 Byte):

| Name | Datentyp | Offset | Kommentar |
|---|---|---|---|
| OB100_EV_CLASS | Byte | 0.0 | 16#13, Event class 1, Entering event state, Event logged in diagnostic buffer |
| OB100_STRTUP | Byte | 1.0 | 16#81/82/83/84 Method of startup |
| OB100_PRIORITY | Byte | 2.0 | Priority of OB Execution |
| OB100_OB_NUMBR | Byte | 3.0 | 100 (Organization block 100, OB100) |
| OB100_RESERVED_1 | Byte | 4.0 | Reserved for system |
| OB100_RESERVED_2 | Byte | 5.0 | Reserved for system |
| OB100_STOP | Word | 6.0 | Event that caused CPU to stop (16#4xxx) |
| OB100_STRT_INFO | DWord | 8.0 | Information on how system started |
| OB100_DATE_TIME | Date_And_Time | 12.0 | Date and time OB100 started |

Constant: leer. Die Temp-Variablen werden im Programm **nicht** verwendet.
---

## 4. Code

> **Stand 09.10.2026 (Druck):** **5 Netzwerke.** Das frühere Netzwerk 1 (`R M0.2` „CommissioningRelease“, Wiederanlaufsperre, 29.09.2026) ist **entfernt** – M0.2 gibt es im Programm nicht mehr. Die übrigen Netzwerke sind um eins nach vorn gerückt.

### Network 1 – „Init DB1 Values for Measuring“

```
 ───────────[ %FC4 "InitMeasurements" ]
             EN               ENO ──
```

EN direkt an der Stromschiene → FC4 schreibt bei **jedem** Anlauf Messbereiche und Grenzwerte in DB1.

### Network 2 – „Initial Reset for DpFailCount“

```
            MOVE
 ─────────[EN      ENO]──
       0 ── IN     OUT1 ── %DB16.DBW6 "HmiAlarms".DpFailCount
```

Zähler der ausgefallenen PROFIBUS-Teilnehmer beim Anlauf auf 0 (siehe `OB86_RACK_FLT.md`, `FC8_DpStationDiag.md`).

### Network 3 – „Initial Reset on Sequence for Safety reason if "CommissioningRelease" is false and "Sequence_DB".Step isnt 0“

```
            MOVE
 ─────────[EN      ENO]──
       0 ── IN     OUT1 ── %DB14.DBW2 "Sequence_DB".Step
```

EN direkt an der Stromschiene → Schrittkette steht nach jedem Anlauf auf **Schritt 0 (idle)**. `Fault` / `FaultCode` bleiben erhalten (Quittierung weiter mit ACKNOWLEDGE).

### Network 4 – „Reset stored manual start AP201“ / Network 5 – „Reset stored manual start AP202“

```
       %M0.0 "AlwaysTRUE"                             %DB11.DBX22.0 "Drive_AP201".ManRun
 ────┬──┤ ├──┬───────────────────────────────────────( R )──
     └──┤/├──┘
       %M0.0 "AlwaysTRUE"

 (Network 5 gleich, Spule %DB12.DBX22.0 "Drive_AP202".ManRun)
```

Schließer ‖ Öffner auf M0.0 = immer TRUE (unabhängig vom Zustand von M0.0, der in OB100 noch nicht von OB1 gesetzt ist – z. B. nach Urlöschen 0). Löscht den remanenten gespeicherten Handstart von FB3 → eine vor dem STOP von Hand laufende Pumpe läuft nach dem Anlauf **nicht** von selbst an (U-82).

---

## 5. Funktionsbeschreibung

- **Keine Wiederanlaufsperre mehr** (seit 09.10.2026): Nach STOP → RUN laufen OB1 und OB35 sofort.
- **FC4** schreibt Messbereiche und Grenzwerte bei jedem Anlauf.
- **DpFailCount** := 0 bei jedem Anlauf.
- **Schrittkette** := Schritt 0 bei jedem Anlauf → eine unterbrochene Sequenz läuft nicht selbsttätig weiter (U-124). Im ersten FB5-Aufruf danach ist `Active` noch vom letzten Mal TRUE → FB5 setzt den Regler auf `Auto := FALSE`, danach wird `Active` := FALSE.
- **ManRun** beider Pumpen := FALSE → keine Pumpe startet von selbst.
- Was **nicht** zurückgesetzt wird (remanent): Betriebsart `AutoMode` aller Geräte, `CmdOpen` der Auf/Zu-Ventile im Handbetrieb, `HmiSP` der Stellventile → ein vor dem STOP von Hand geöffnetes Ventil öffnet nach dem Anlauf wieder.

## 6. Aufrufe

| Richtung | Baustein |
|---|---|
| Ruft auf | FC4 InitMeasurements (immer) |
| Wird aufgerufen von | Betriebssystem (Anlauf) |

---

## 7. Verwendete Variablen

| Operand | Symbol | Typ | Zugriff |
|---|---|---|---|
| %DB16.DBW6 | "HmiAlarms".DpFailCount | Int | schreiben |
| %DB14.DBW2 | "Sequence_DB".Step | Int | schreiben |
| %DB11.DBX22.0 / %DB12.DBX22.0 | "Drive_AP201" / "Drive_AP202".ManRun | Bool | rücksetzen |
| %M0.0 | AlwaysTRUE | Bool | lesen |

Hinweis: MB 0 liegt im remanenten Bereich (MB 0 … MB 15, siehe `HW_PLC_1_Konfiguration.md` 7.9).

---

## 8. Bemerkungen / offene Punkte

- Freigabe M0.2 seit 09.10.2026 entfernt, siehe `OB1_Main.md` 6.1.
- Netzwerk 4 / 5: Die Parallelschaltung Schließer ‖ Öffner ist immer TRUE – funktioniert, ist aber nur ein „Trick“, um die Spule an die Stromschiene zu bringen.
- Netzwerk 3: Der Titel nennt noch „if "CommissioningRelease" is false …“ – M0.2 gibt es nicht mehr, das Netzwerk hat keine Bedingung und läuft immer. **Titel anpassen**, z. B. „Reset sequence to idle at every startup“ (U-129).

---

## 9. Quelle

- OBs.pdf 09.10.2026, Seite 2 (5 Netzwerke)
- früher: Screenshots 29.09.2026 (NW1 – 4) und 05.10.2026 (NW5 – 6)
- TIA-Druck `OBI100_COMPLETE RESTART.pdf` (Eigenschaften, Temp-Schnittstelle, Netzwerke – mit den Screenshots abgeglichen, keine Abweichung im Code)
