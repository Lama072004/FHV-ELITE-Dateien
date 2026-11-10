# OB122_MOD_ERR – Peripheriezugriffsfehler

> **Grundlage:** `Program-Modules(Print)_2026_09_25/01_Program Blocks/OB122_MOD_ERR.pdf` (TIA-Druck) sowie Screenshot Programmeditor *Program blocks → MOD_ERR [OB122]*.
> Was auf dem Screenshot nicht zu sehen ist, ist mit **[fehlt]** markiert. Offene Punkte zusätzlich in `Unklar.md`.

---

## 1. Kopf

| Punkt | Wert |
|---|---|
| Baustein | OB122 |
| Name | MOD_ERR |
| Typ | Organisationsbaustein – Peripheriezugriffsfehler (synchroner Fehler) |
| Priorität | Priorität des OBs, in dem der Fehler aufgetreten ist (synchroner Fehler-OB) |
| Sprache | KOP (LAD) |
| Block title | "Module Access Error" |
| Bausteinkommentar | – (leer) |
| Anzahl Netzwerke | 1 (leer) |
| Nummerierung | Manual |
| Author / Family / User-defined ID | – (leer) |
| Version | 0.1 |

---

## 2. Zweck

Wird vom Betriebssystem aufgerufen, wenn ein **direkter Peripheriezugriff** fehlschlägt, z. B. weil die Baugruppe oder der DP-Slave nicht erreichbar ist.
Das betrifft in diesem Projekt vor allem die `:P`-Zugriffe in OB1 auf die ND9000-Stellventile (AA201 … AA203) und die Antriebe AP201 / AP202 (siehe `OB1_Main.md` 6.4): Fällt einer dieser Slaves aus, wird bei jedem Zugriff OB122 aufgerufen.
Da OB122 vorhanden ist, geht die CPU dabei **nicht in STOP**.

---

## 3. Schnittstelle

Input / Output / InOut: bei OBs nicht vorhanden. **Temp** (Startinformation des Betriebssystems, 20 Byte):

| Name | Datentyp | Offset | Kommentar |
|---|---|---|---|
| OB122_EV_CLASS | Byte | 0.0 | 16#29, Event class 2, Entering event state, Internal fault event |
| OB122_SW_FLT | Byte | 1.0 | 16#XX Software error code |
| OB122_PRIORITY | Byte | 2.0 | Priority of OB Execution |
| OB122_OB_NUMBR | Byte | 3.0 | 122 (Organization block 122, OB122) |
| OB122_BLK_TYPE | Byte | 4.0 | 16#88/8C/8E Type of block fault occured in |
| OB122_MEM_AREA | Byte | 5.0 | Memory area where access error occured |
| OB122_MEM_ADDR | Word | 6.0 | Memory address where access error occured |
| OB122_BLK_NUM | Word | 8.0 | Block number in which error occured |
| OB122_PRG_ADDR | Word | 10.0 | Program address where error occured |
| OB122_DATE_TIME | Date_And_Time | 12.0 | Date and time OB1 started (so im Original – gemeint OB122) |

Constant: leer. Die Temp-Variablen werden im Programm **nicht** verwendet.
---

## 4. Code

### Network 1 (ohne Titel, ohne Kommentar)

**Leer** – keine Anweisungen.

---

## 5. Funktionsbeschreibung

OB122 ist **leer**. Er dient nur dazu, einen CPU-STOP zu verhindern. Der Fehler wird im Programm nicht ausgewertet und nicht gemeldet.

---

## 6. Aufrufe

| Richtung | Baustein |
|---|---|
| Ruft auf | – |
| Wird aufgerufen von | Betriebssystem |

---

## 7. Bemerkungen / offene Punkte

- **U-63:** Alle Fehler-OBs (OB82, OB85, OB86, OB121, OB122) sind leer – keine Auswertung / Meldung. Absicht?

---

## 8. Quelle

- Screenshot MOD_ERR [OB122] (Programmeditor)
- TIA-Druck `OB122_MOD_ERR.pdf` (Eigenschaften, Temp-Schnittstelle, Netzwerke – mit den Screenshots abgeglichen, keine Abweichung im Code)
