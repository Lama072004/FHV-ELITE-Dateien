# Umsetzung 26.09.2026 – Schritt für Schritt

> Code-Dateien liegen im selben Ordner. Jeweils **zuerst die Schnittstelle** ergänzen, **dann** den kompletten Code ersetzen (Strg+A im Editor, Inhalt der Datei einfügen), übersetzen.
> Neue Variablen immer **ans Ende** des jeweiligen Abschnitts setzen.

---

## 1. FC2 "ProcessAI" – `FC2_ProcessAI_neu.scl` (U-78, U-79)

- Schnittstelle **Temp**: `hyst` – Real
- Code komplett ersetzen.
- Wirkung: Drahtbruch nach NAMUR NE43 (< 3,6 mA / > 21 mA), Grenzwerte mit 1 % Hysterese.

## 2. FC3 "ProcessAI_PA" – `FC3_ProcessAI_PA_neu.scl` (U-79, U-80)

- Schnittstelle **Temp**: `quality` – Byte, `hyst` – Real
- Code komplett ersetzen.
- Wirkung: Fehler nur bei Status BAD, UNCERTAIN wird weiter verwendet; Hysterese 1 % der Spanne LL … HH.

## 3. FB2 "ValveCtrl" – `FB2_ValveCtrl_neu.scl` (U-91)

- Schnittstelle **Static** (ans Ende):

  | Name | Datentyp | Startwert |
  |---|---|---|
  | DevLimit | Real | 5.0 |
  | DevDelay | Time | T#30S |
  | DevStart | Time | T#0MS |
  | DevTiming | Bool | false |
  | DevFault | Bool | false |

- Schnittstelle **Temp**: `now` – Time, `rbBad` – Bool
- Code komplett ersetzen. Instanz-DBs DB8, DB9, DB10 werden neu erzeugt (Startwerte).
- Wirkung: `V.Fault` = Readback-Status nicht GOOD **oder** Abweichung > 5 % länger als 30 s.

## 4. FB5 "Sequence" – `FB5_Sequence_neu.scl` (U-119, U-89)

> Ersetzt die Datei vom Vormittag (falls schon eingefügt: einfach nochmal komplett ersetzen).

- Schnittstelle **Static** (ganz ans Ende, nach `RouteSP_AA203`, in dieser Reihenfolge): `LoopAutoOld` – Bool, `DispRunning` – Bool, `DispStopped` – Bool (je Startwert false)
- Code komplett ersetzen.
- `DispRunning` = Active UND kein Fehler, `DispStopped` = nicht Active UND kein Fehler → im Bild Sequence ist immer nur **ein** Statustext sichtbar (U-109).
- Neue FaultCodes: **100 + Schritt** = Gerätefehler / Betriebsart gewechselt, **200 + Schritt** = Pumpe während der Regelung ausgefallen (60 wird nicht mehr erzeugt).

## 4a. UDT typDrive + FB3 "Drive" – `FB3_Drive_neu.scl` (U-109)

1. **PLC data types → typDrive**: ans Ende (nach `HmiReset`) zwei Bool anhängen: `ShowReady`, `ShowStopped` (Startwert false). Sie liegen im bisher ungenutzten Rest des 30-Byte-Blocks (28.7 / 29.0) → **alle Adressen in DB2 bleiben gleich**. DB2 wird beim Laden neu initialisiert.
2. **FB3**: Code komplett ersetzen (nur zwei Zeilen neu: `ShowReady` = Ready UND NICHT Running, `ShowStopped` = NICHT Ready UND NICHT Running).

## 5. PROFIBUS-Stationsausfall (U-63, U-03)

1. **DB16 "HmiAlarms"**: neue Variable ans Ende: `DpFailCount` – Int – Startwert 0 (Offset 6.0).
2. **Neuer Baustein FC8** (Add new block → Function, Name `DpStationDiag`, Sprache **SCL**):
   - Schnittstelle **Input**: `EvClass` – Byte
   - Code aus `FC8_DpStationDiag_neu.scl`
3. **OB86**: neues Network 1 – Aufruf FC8 "DpStationDiag", `EvClass` := `#OB86_EV_CLASS` (Temp-Variable des OB86). EN direkt an der Stromschiene (**nicht** über M0.2).
4. **OB100**: neues Network (vor oder nach FC4, **nicht** über M0.2): `MOVE` 0 → `"HmiAlarms".DpFailCount`.
5. **FC7 "BuildAlarms"**: am Ende des Word3-Abschnitts (direkt nach dem IF für CP203.AlarmHH) einfügen:

   ```scl
   IF "HmiAlarms".DpFailCount > 0 THEN
       "HmiAlarms".Word3 := "HmiAlarms".Word3 OR W#16#0080;
   END_IF;
   ```

6. **Neuer OB87** (Add new block → Organization block → *Communication error*, OB87): leer lassen, nur anlegen.

## 6. HMI

| Wo | Änderung | Unklar |
|---|---|---|
| HMI alarms → Discrete alarms | **neue Meldung 37**: Text „PROFIBUS station failure (see diagnostic buffer)“, Klasse **Errors**, Trigger tag `HmiAlarms_Word3`, **Bit 7** (= %DB16.DBX5.7) | U-63 |
| HMI alarms → Meldungen 6, 7, 8 | Text „AA20x position feedback invalid“ → **„AA20x valve fault (feedback / deviation)“** | U-91 |
| pop_AA201 … 203 → tf_Fault | Text „READBACK FAULT“ → **„VALVE FAULT“** | U-91 |
| Text and graphic lists → **SequenceFaults** | neue Einträge: 120 „Device fault / mode change (route opening)“, 130 „… (starting AP201)“, 140 „… (starting AP202)“, 150 „… (waiting for flow)“, 160 „… (holding flow)“, 250 „Pump stopped while waiting for flow“, 260 „Pump stopped while holding flow“; Eintrag 60 löschen | U-89 |
| Runtime settings → General | **Full screen mode** ein | U-110 |
| Connections → HMI_Connection_1 → Parameters | **Only master on the bus** aus | U-111 |
| Bild Sequence → btn_Start / btn_Stop / btn_Ack → Events | SetBit von **Activate** nach **Click** verschieben | U-105 |
| HMI tags (neu, 6 Stück) | `Devices_AP201_ShowReady` (Bool, %DB2.DBX128.7), `Devices_AP201_ShowStopped` (%DB2.DBX129.0), `Devices_AP202_ShowReady` (%DB2.DBX158.7), `Devices_AP202_ShowStopped` (%DB2.DBX159.0), `Sequence_DB_DispRunning`, `Sequence_DB_DispStopped` (Adresse aus DB14 nach dem Übersetzen, voraussichtlich %DB14.DBX56.1 / 56.2) – Verbindung HMI_Connection_1, Erfassungszyklus 1 s wie die anderen | U-109 |
| pop_AP201 / pop_AP202 → tf_Ready / tf_Stopped → Animations → Visibility | tf_Ready: Tag → `…_ShowReady` (Bereich 1 … 1); tf_Stopped: Tag → `…_ShowStopped` (Bereich 1 … 1); Position unverändert | U-109 |
| Bild Sequence → tf_Running / tf_Stopped → Animations → Visibility | tf_Running → `Sequence_DB_DispRunning` (1 … 1); tf_Stopped → `Sequence_DB_DispStopped` (1 … 1); tf_Error bleibt auf `Sequence_DB_Fault`; Position unverändert | U-109 |
| Bild Overview → Symbol library_8/9/10 → Animations → Appearance | Bereiche −10 … 0,99 grau, 1 … 110 grün | U-112 |

## 7. Kommentare

| Wo | alt | neu | Unklar |
|---|---|---|---|
| PLC data types → typAI → Bausteinkommentar | CPU 314C-2 PN/DP | CPU 314C-2 DP | U-71 |
| typDrive (4 ×) und FB3-Schnittstelle (4 ×) | PPO-03 | PPO-04 | U-72 |
| DB1 → CT204 | …hardwired binary | …hardwired analog 4..20 mA | U-81 |
| OB1 Network 6 | In production: replace AlwaysFALSE with AlwaysTRUE | löschen | T-11 |

---

Nach dem Übersetzen: Hardware + Software laden, danach Drucke für die Doku erzeugen (siehe `Claude_Doku/_Doku_Todo.md`).
