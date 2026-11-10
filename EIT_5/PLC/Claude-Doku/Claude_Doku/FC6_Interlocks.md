# FC6_Interlocks – Verriegelungen der Pumpen

> **Grundlage:** `Program-Modules(Print)_2026_09_25/01_Program Blocks/FCs.pdf`, Seite 6.
> Was im Ausdruck nicht zu sehen ist, ist mit **[fehlt]** markiert. Offene Punkte zusätzlich in `Unklar.md`.

---

## 1. Kopf

| Punkt | Wert |
|---|---|
| Baustein | FC6 |
| Name | Interlocks |
| Typ | FC |
| Sprache | **KOP (LAD)** |
| Nummerierung | Automatic |
| Title / Author / Comment / Family | – (leer) |
| Version | 0.1 |
| Anzahl Netzwerke | 3 |
| Aufruf | OB1 Network 3, immer |

---

## 2. Zweck

Bildet die Freigaben (`Interlock` = TRUE → Lauf erlaubt) für die beiden Pumpen **AP201** und **AP202** in DB2 "Devices":

- Trockenlaufschutz über den Füllstand CL201,
- offene Saug-/Leitungsventile,
- AP202 nur, wenn AP201 läuft.

Für die Ventile bildet FC6 **keine** Verriegelung.

---

## 3. Schnittstelle

| Bereich | Name | Datentyp | Offset | Kommentar |
|---|---|---|---|---|
| Input / Output / InOut / Constant | – | – | – | leer |
| Temp | LevelOK | Bool | 0.0 | – |
| Return | Interlocks | Void | – | – |

---

## 4. Code

### Network 1 – Füllstand OK (Trockenlaufschutz)

```
  "Measurements".CL201.AlarmLL   "Measurements".CL201.Fault            #LevelOK
 ────────┤/├──────────────────────────┤/├───────────────────────────────( )──
      %DB1.DBX62.3                 %DB1.DBX62.4
```

`LevelOK := NOT CL201.AlarmLL AND NOT CL201.Fault`

### Network 2 – AP201

```
   #LevelOK      "Devices".AA104.Opened   "Devices".AA202.Readback          "Devices".AA203.Readback    "Devices".AP201.Interlock
 ────┤ ├────┬─────────┤ ├────────────────[ > Real  5.0 ]────────┬───────[ > Real  5.0 ]──────────────( )──
            │    %DB2.DBX5.2               %DB2.DBD46           │        %DB2.DBD76                %DB2.DBX128.0
            │  "Devices".AA102.Opened   "Devices".AA201.Readback│
            └─────────┤ ├────────────────[ > Real  5.0 ]────────┘
                 %DB2.DBX3.2               %DB2.DBD16
```

`AP201.Interlock := LevelOK AND ((AA104.Opened AND AA202.Readback > 5.0) OR (AA102.Opened AND AA201.Readback > 5.0)) AND AA203.Readback > 5.0`

> Geändert am 05.10.2026 (U-127): Vergleicher auf die Iststellung der Stellventile ergänzt – nach Screenshot, Druck ausstehend (T-32).

### Network 3 – AP202

```
 "Devices".AP201.Running  #LevelOK  "Devices".AA101.Opened    "Devices".AA201.Readback  "Devices".AA203.Readback  "Devices".AP202.Interlock
 ────────┤ ├────────────────┤ ├─────┬───────┤ ├───────┬─────────[ > Real  5.0 ]─────────[ > Real  5.0 ]───────────( )──
     %DB2.DBX128.1                  │  %DB2.DBX1.2    │          %DB2.DBD16                %DB2.DBD76              %DB2.DBX158.0
                                    │ "Devices".AA102.Opened
                                    └───────┤ ├───────┘
                                       %DB2.DBX3.2
```

`AP202.Interlock := AP201.Running AND LevelOK AND (AA101.Opened OR AA102.Opened) AND AA201.Readback > 5.0 AND AA203.Readback > 5.0`

---

## 5. Funktionsbeschreibung

| Pumpe | Freigabe (Interlock = TRUE), wenn … |
|---|---|
| AP201 | Füllstand OK **und** ((AA104 offen **und** AA202 > 5 %) **oder** (AA102 offen **und** AA201 > 5 %)) **und** AA203 > 5 % (Rückweg in den Tank) |
| AP202 | **AP201 läuft** **und** Füllstand OK **und** (AA101 offen **oder** AA102 offen) **und** AA201 > 5 % **und** AA203 > 5 % |

- AP202 ist damit die **Folgepumpe**: Sie darf nur laufen, wenn AP201 läuft. Das passt dazu, dass nur AP202 vom Durchflussregler FB4 die Drehzahl bekommt (OB35) *(Interpretation)*.
- Welches Ventil welche Aufgabe hat (Saug-/Druckseite), steht nicht im Programm → **[fehlt]**. Laut Variablenkommentar ist AA101 ein „line selection valve“.

### Hinweis

Die Rückmeldungen `AAxxx.Opened` schreibt **FB1 ValveOnOff** (OB1 NW5 … 9). FC6 und FB1 laufen ohne Bedingung in jedem OB1-Zyklus. Fehlt eine Freigabe, meldet FC7 `AP201/AP202.InterlockMissing` als Alarm.

---

## 6. Verwendete globale Daten

| Operand | Symbol | Zugriff |
|---|---|---|
| %DB1.DBX62.3 | "Measurements".CL201.AlarmLL | lesen |
| %DB1.DBX62.4 | "Measurements".CL201.Fault | lesen |
| %DB2.DBX1.2 | "Devices".AA101.Opened | lesen |
| %DB2.DBX3.2 | "Devices".AA102.Opened | lesen |
| %DB2.DBX5.2 | "Devices".AA104.Opened | lesen |
| %DB2.DBX128.1 | "Devices".AP201.Running | lesen |
| %DB2.DBD16 / DBD46 / DBD76 | "Devices".AA201 / AA202 / AA203.Readback | lesen (seit 05.10.2026) |
| %DB2.DBX128.0 | "Devices".AP201.Interlock | schreiben |
| %DB2.DBX158.0 | "Devices".AP202.Interlock | schreiben |

AA106 und AA107 werden in FC6 nicht verwendet.

---

## 7. Aufrufe

| Richtung | Baustein |
|---|---|
| Ruft auf | – |
| Wird aufgerufen von | OB1 Network 3 |

---

## 8. Bemerkungen / offene Punkte

- **U-67:** Die Ventile erhalten in OB1 `Interlock` = "AlwaysTRUE" – FC6 bildet nur Pumpen-Verriegelungen. Beantwortet: Für Ventile ist in FC6 keine Verriegelung vorgesehen.
- **U-77:** Pumpen im Testbetrieb vermutlich verriegelt, weil FB1 nicht läuft.
- **U-60:** CL201.AlarmLL / Fault kommen aus FC5 → FC2, ebenfalls deaktiviert.

---

## 9. Quelle

- FCs.pdf, Seite 6
