# HMI_Popups – Pop-up-Bilder der Geräte (Faceplates)

> **Grundlage:** `Program-Modules(Print)_2026_09_26/05_HMI_Print_all.pdf` (Stand 26.09.2026), geprüft gegen Druck und Screenshots `Program-Modules(Print)_2026_10_09` (`_HMI_Screenshots/Popup-Screens`) – Tasten bedienbar (T-38), Aufbau unverändert; Runtime-Screenshots `_HMI_Screenshots/Popup_*.png`.
> Offene Punkte zusätzlich in `Unklar.md`.

Es gibt 10 Pop-up-Bilder, je eines pro Gerät, in drei Varianten passend zu FB1, FB2 und FB3.
Geöffnet werden die Pop-ups im Bild **Overview** per **Klick auf das Gerätesymbol** (Funktion *ShowPopupScreen*, Display mode **Toggle** – zweiter Klick schließt). Position seit 26.09.2026 für **alle** Pop-ups **X 1000 / Y 600** (siehe `HMI_Screen1_Overview.md` 3).

| Pop-up | Gerät | Variante | Größe |
|---|---|---|---|
| pop_AA101, pop_AA102, pop_AA104, pop_AA106, pop_AA107 | Auf/Zu-Ventile | ValveOnOff (FB1) | 420 × 320 |
| pop_AA201, pop_AA202, pop_AA203 | Stellventile | ValveCtrl (FB2) | 400 × 340 |
| pop_AP201, pop_AP202 | Pumpenantriebe | Drive (FB3) | 420 × 400 |

---

## 1. Variante Auf/Zu-Ventil (pop_AA101 … pop_AA107)

![pop_AA101](HMI_Bilder/pop_AA101.png)

| Objekt | Anzeige / Funktion | Variable (Beispiel AA101) |
|---|---|---|
| tf_Device | Titel „AA101“ | – |
| tf_Open / tf_Closed / tf_Travelling | „OPEN“ / „CLOSED“ / „TRAVELLING“ (gleiche Position, jeweils sichtbar bei 1) | Devices_AA101_Opened / _Closed / _Moving |
| symIO_Mode | Betriebsart M/A (Ausgabe, Textliste AutoMan) | Devices_AA101_AutoMode |
| btn_Auto | „AUTO“ – Click → SetBit | Devices_AA101_HmiAuto |
| btn_Manual | „MANUAL“ – Click → SetBit | Devices_AA101_HmiMan |
| btn_Open | „OPEN“ – Click → SetBit, **nur sichtbar im Handbetrieb** | Devices_AA101_HmiOpen |
| btn_Close | „CLOSE“ – Click → SetBit, **nur sichtbar im Handbetrieb** | Devices_AA101_HmiClose |
| tf_TravelTimeFault | „TRAVEL TIME FAULT“ sichtbar bei 1 | Devices_AA101_FaultTimeout |
| tf_Interlocked | „INTERLOCKED“ sichtbar bei 1 | Devices_AA101_InterlockMissing |

Die Tasten setzen nur das Bit, FB1 setzt es nach der Auswertung zurück (Tastfunktion).

Runtime-Screenshot ohne PLC-Verbindung (26.09.2026): OPEN / CLOSE und die Statustexte sind ausgeblendet, weil die Sichtbarkeits-Variablen keinen gültigen Wert haben – passt zur Projektierung. Pop-up öffnet bei (1000, 600).

![pop_AA106](HMI_Bilder/pop_AA106.png)

### pop_AA107 – korrigiert (25.09.2026)

Neuer Druck `11_HMI_Screen management-Popup screens/Popups.pdf` (Stand 25.09.2026): Alle Tasten in pop_AA107 schreiben jetzt auf **AA107** – btn_Auto → Devices_AA107_HmiAuto, btn_Manual → Devices_AA107_HmiMan, btn_Open → Devices_AA107_HmiOpen, btn_Close → Devices_AA107_HmiClose (Ereignis Click, SetBit). Kein Verweis auf AA102 mehr (U-106 erledigt).

---

## 2. Variante Stellventil (pop_AA201 … pop_AA203)

![pop_AA201](HMI_Bilder/pop_AA201.png)

| Objekt | Anzeige / Funktion | Modus | Variable (Beispiel AA201) |
|---|---|---|---|
| tf_Title | „AA201“ | – | – |
| io_SP | Setpoint [%], 999.9 | Ausgabe | Devices_AA201_SP |
| io_RB | Position [%], 999.9 | Ausgabe | Devices_AA201_Readback |
| io_Dev | Deviation [%], 999.9 | Ausgabe | Devices_AA201_Deviation |
| bar_RB | Balken Position | – | Devices_AA201_Readback |
| symIO_Mode | Mode M/A | Ausgabe (alle drei, seit 26.09.2026) | Devices_AA201_AutoMode |
| io_HmiSP | Manual SP [%], sichtbar nur im Handbetrieb | **Ein/Ausgabe** | Devices_AA201_HmiSP |
| btn_Auto / btn_Manual | Click → SetBit | – | Devices_AA201_HmiAuto / _HmiMan |
| tf_Fault | „VALVE FAULT“ sichtbar bei 1 (Readback-Status oder Abweichung, FB2) | – | Devices_AA201_Fault |
| tf_Interlocked | „INTERLOCKED“ sichtbar bei 1 | – | Devices_AA201_InterlockMissing |

Korrigiert 26.09.2026: io_HmiSP eingebbar (U-107), symIO_Mode in pop_AA201 nur Ausgabe (U-108), Text „VALVE FAULT“ (U-91).

---

## 3. Variante Antrieb (pop_AP201, pop_AP202)

![pop_AP201](HMI_Bilder/pop_AP201.png)

| Objekt | Anzeige / Funktion | Modus | Variable (Beispiel AP201) |
|---|---|---|---|
| tf_Title | „AP201“ | – | – |
| io_SpeedAct | Speed act. [%], 999.9 | Ausgabe | Devices_AP201_SpeedActPct |
| io_SpeedRef | Speed ref. [%], 999.9 | Ausgabe | Devices_AP201_SpeedRefPct |
| bar_Speed | Balken Drehzahl | – | Devices_AP201_SpeedActPct |
| symIO_Mode | Mode M/A | Ausgabe | Devices_AP201_AutoMode |
| io_HmiSpeed | Manual speed [%], sichtbar nur im Handbetrieb | **Ein/Ausgabe** | Devices_AP201_HmiSpeed |
| tf_Running / tf_Stopped / tf_Ready | „RUNNING“ (Running = 1) / „STOPPED“ (ShowStopped = 1) / „READY“ (ShowReady = 1), gleiche Position (140, 182), immer genau einer sichtbar | – | Devices_AP201_Running / _ShowStopped / _ShowReady |
| btn_Auto / btn_Manual | Click → SetBit | – | Devices_AP201_HmiAuto / _HmiMan |
| btn_Start / btn_Stop | Click → SetBit, nur sichtbar im Handbetrieb | – | Devices_AP201_HmiStart / _HmiStop |
| btn_Reset | „RESET FAULT“ – Click → SetBit | – | Devices_AP201_HmiReset |
| tf_Fault | „DRIVE FAULT“ sichtbar bei 1 | – | Devices_AP201_Fault |
| tf_Interlocked | „INTERLOCKED“ sichtbar bei 1 | – | Devices_AP201_InterlockMissing |

Korrigiert 26.09.2026: io_HmiSpeed eingebbar, io_SpeedAct nur Ausgabe (U-107); Statustexte über ShowReady/ShowStopped aus FB3 gegenseitig ausschließend (U-109).

---

## 4. Bemerkungen / offene Punkte

- Keine offenen Punkte zu den Pop-ups (U-106, U-107, U-108, U-109 erledigt 25./26.09.2026).
- Neue HMI-Variablen für pop_AA107: Devices_AA107_HmiAuto / _HmiMan / _HmiOpen / _HmiClose (vorher fehlten sie, die Tasten schrieben auf AA102).

---

## 5. Quelle

- HMI_Doku.pdf, Seite 57 – 142
- `09_HMI Screens/Overview_ungrouped.pdf` (Aufruf der Pop-ups)
- `Program-Modules(Print)_2026_09_26/05_HMI_Print_all.pdf` (Stand 26.09.2026), pop_AA101 … pop_AP202
- `_HMI_Screenshots/Popup_AA104.png`, `Popup_AA106.png`, `Popup_AA202.png`, `Popup_AP201.png` (Runtime ohne PLC-Verbindung)
