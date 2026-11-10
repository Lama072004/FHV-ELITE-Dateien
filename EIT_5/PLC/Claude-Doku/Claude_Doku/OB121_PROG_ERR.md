# OB121_PROG_ERR – Programmierfehler

> **Grundlage:** `Program-Modules(Print)_2026_09_25/01_Program Blocks/OB121_PROG_ERR.pdf` (TIA-Druck) sowie Screenshot Programmeditor *Program blocks → PROG_ERR [OB121]*.
> Was auf dem Screenshot nicht zu sehen ist, ist mit **[fehlt]** markiert. Offene Punkte zusätzlich in `Unklar.md`.

---

## 1. Kopf

| Punkt | Wert |
|---|---|
| Baustein | OB121 |
| Name | PROG_ERR |
| Typ | Organisationsbaustein – Programmierfehler (synchroner Fehler) |
| Priorität | Priorität des OBs, in dem der Fehler aufgetreten ist (synchroner Fehler-OB) |
| Sprache | KOP (LAD) |
| Block title | "Programming Error" |
| Bausteinkommentar | – (leer) |
| Anzahl Netzwerke | 1 (leer) |
| Nummerierung | Manual |
| Author / Family / User-defined ID | – (leer) |
| Version | 0.1 |

---

## 2. Zweck

Wird vom Betriebssystem aufgerufen, wenn beim Bearbeiten des Programms ein Programmierfehler auftritt, z. B. Zugriff auf einen nicht vorhandenen DB, Bereichslängenfehler oder Aufruf eines nicht geladenen Bausteins.
Da OB121 vorhanden ist, geht die CPU bei diesen Fehlern **nicht in STOP** – der fehlerhafte Befehl wird übersprungen und das Programm läuft weiter.

---

## 3. Schnittstelle

Input / Output / InOut: bei OBs nicht vorhanden. **Temp** (Startinformation des Betriebssystems, 20 Byte):

| Name | Datentyp | Offset | Kommentar |
|---|---|---|---|
| OB121_EV_CLASS | Byte | 0.0 | 16#25, Event class 2, Entering event state, Internal fault event |
| OB121_SW_FLT | Byte | 1.0 | 16#XX Software programming fault |
| OB121_PRIORITY | Byte | 2.0 | Priority of OB Execution |
| OB121_OB_NUMBR | Byte | 3.0 | 121 (Organization block 121, OB121) |
| OB121_BLK_TYPE | Byte | 4.0 | 16#88/8A/8B/8C/8E Type of block fault occured in |
| OB121_RESERVED_1 | Byte | 5.0 | Reserved for system |
| OB121_FLT_REG | Word | 6.0 | 16#XX Specific register that caused fault |
| OB121_BLK_NUM | Word | 8.0 | Number of block that programming fault occured in |
| OB121_PRG_ADDR | Word | 10.0 | Address in block where programming fault occured |
| OB121_DATE_TIME | Date_And_Time | 12.0 | Date and time OB121 started |

Constant: leer. Die Temp-Variablen werden im Programm **nicht** verwendet.
---

## 4. Code

### Network 1 (ohne Titel, ohne Kommentar)

**Leer** – keine Anweisungen.

---

## 5. Funktionsbeschreibung

OB121 ist **leer**. Er dient nur dazu, einen CPU-STOP zu verhindern. Der Fehler wird im Programm nicht ausgewertet und nicht gemeldet.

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

- Screenshot PROG_ERR [OB121] (Programmeditor)
- TIA-Druck `OB121_PROG_ERR.pdf` (Eigenschaften, Temp-Schnittstelle, Netzwerke – mit den Screenshots abgeglichen, keine Abweichung im Code)
