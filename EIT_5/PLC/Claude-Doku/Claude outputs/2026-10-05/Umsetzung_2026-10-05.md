# Umsetzung 05.10.2026 – Schritt für Schritt

> Ergebnis der Gesamtprüfung vom 05.10.2026 (`Claude_Doku/_Program_Explanation/Review_2026-10-05.md`).
> Code-Dateien liegen im selben Ordner. Reihenfolge einhalten: **erst FB3 (Schnittstelle + Code), übersetzen, dann OB100.**

---

## 1. FB5 „Sequence“ – Förderweg erst in Schritt 80 schließen (U-128)

Nur **eine Zeile** ändert sich (Zeile 0166):

```scl
// alt
#cmdRoute := #Step >= 20 AND #Step <= 60;
// neu
#cmdRoute := #Step >= 20 AND #Step <= 75;   // route stays open until both pumps have stopped
```

Entweder nur diese Zeile ändern **oder** den kompletten Code durch `FB5_Sequence_neu.scl` ersetzen (sonst identisch mit dem Stand vom 26.09.2026). Schnittstelle bleibt gleich.

---

## 2. FB3 „Drive“ – Handstart speichern, Quittierung 1 s halten (U-82)

### 2.1 Schnittstelle ergänzen

| Bereich | Name | Datentyp | Startwert | Kommentar |
|---|---|---|---|---|
| **Static** | `ManRun` | Bool | false | stored manual run command |
| **Static** | `ResetActive` | Bool | false | fault reset bit active |
| **Static** | `ResetStart` | Time | T#0MS | start time of the fault reset |
| **Temp** (ans Ende, nach `run`) | `now` | Time | – | – |

### 2.2 Code ersetzen

Im FB3 den kompletten Code markieren (Strg+A) und durch den Inhalt von `FB3_Drive_neu.scl` ersetzen. Übersetzen.

→ Die Instanz-DBs **DB11 „Drive_AP201“** und **DB12 „Drive_AP202“** werden dabei angepasst (neue Statics). DB2 „Devices“ bleibt unverändert, alle HMI-Adressen bleiben gleich.

---

## 3. OB100 – gespeicherten Handstart beim Anlauf löschen

Grund: `ManRun` ist remanent. Ohne diesen Schritt würde eine Pumpe, die vor dem STOP von Hand lief, nach dem Setzen von M0.2 **von selbst wieder anlaufen**.

1. OB100 öffnen, **Network 1** markieren → Strg+C → hinter Network 4 einfügen (Strg+V) → wird **Network 5**.
2. In Network 5 nur die **Spule** ändern: Operand `"Drive_AP201".ManRun` (Rücksetzspule **R** bleibt).
3. Network 5 noch einmal kopieren und einfügen → **Network 6**, Spule: `"Drive_AP202".ManRun`.
4. Titel z. B. „Reset stored manual start AP201“ / „… AP202“.

(Die Kontakte Schließer ‖ Öffner auf M0.2 sind wie in Network 1 nur dazu da, dass die Spule immer angesteuert wird.)

---

## 4. Übersetzen, laden, testen

1. **Übersetzen** (Software, alles neu).
2. **Laden** – TIA meldet, dass DB11 / DB12 neu initialisiert werden → bestätigen (dort steht nichts, was erhalten bleiben muss).
3. CPU **STOP → RUN**, danach M0.2 setzen.

### Test in der Beobachtungstabelle (auch mit PLCSIM möglich)

| Test | Erwartung |
|---|---|
| AP201 in Hand, AA102 auf, AA201 + AA203 > 5 %, im Pop-up **START** | `"Drive_AP201".ManRun` = 1 und **bleibt** 1; `"Devices".AP201.CtrlWord` = 16#047F **dauerhaft** |
| **STOP** im Pop-up | ManRun = 0, CtrlWord = 16#047E |
| START, dann AA203 auf 0 % fahren | Freigabe fällt → ManRun = 0 → Pumpe bleibt aus, auch wenn AA203 wieder öffnet |
| **RESET** im Pop-up | CtrlWord für ca. **1 s** 16#04FE bzw. 16#04FF (Bit 7), danach wieder ohne |
| Sequenz bis Schritt 70 laufen lassen | in Schritt **70 und 75** bleiben `AA102.SeqOpen` = 1 und `AA201/AA203.SeqSP` = 100.0; erst in **Schritt 80** gehen sie auf 0 |
| STOP → RUN, nachdem AP201 von Hand lief | nach dem Setzen von M0.2 läuft AP201 **nicht** von selbst an |

---

## 5. Danach

Neue Drucke **FBs.pdf** (FB3, FB5), **OBs.pdf** (OB100), **DBs.pdf** (DB11, DB12) – siehe `Claude_Doku/_Doku_Todo.md` T-33 … T-35.
