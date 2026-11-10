# OB85_OBNL_FLT – Programmablauffehler

> **Grundlage:** `Program-Modules(Print)_2026_09_25/01_Program Blocks/OB85_OBNL_FLT.pdf` (TIA-Druck) sowie Screenshot Programmeditor *Program blocks → OBNL_FLT [OB85]*.
> Was auf dem Screenshot nicht zu sehen ist, ist mit **[fehlt]** markiert. Offene Punkte zusätzlich in `Unklar.md`.

---

## 1. Kopf

| Punkt | Wert |
|---|---|
| Baustein | OB85 |
| Name | OBNL_FLT |
| Typ | Organisationsbaustein – Programmablauffehler (asynchroner Fehler) |
| Priorität | 26 (aus CPU-Eigenschaften, `HW_PLC_1_Konfiguration.md` 7.4) |
| Sprache | KOP (LAD) |
| Block title | "Organization Block (OB) Not Loaded Fault" |
| Bausteinkommentar | – (leer) |
| Anzahl Netzwerke | 1 (leer) |
| Nummerierung | Manual |
| Author / Family / User-defined ID | – (leer) |
| Version | 0.1 |

---

## 2. Zweck

Wird vom Betriebssystem aufgerufen, z. B. wenn ein Start-Ereignis für einen OB auftritt, der nicht geladen ist, oder bei einem Fehler beim Aktualisieren des Prozessabbilds.
Da OB85 vorhanden ist, geht die CPU bei diesen Fehlern **nicht in STOP**.

Hinweis aus der CPU-Konfiguration (`HW_PLC_1_Konfiguration.md` 7.2): *OB85 call up at I/O access error* = **No OB85 call** → bei Peripheriezugriffsfehlern während der Prozessabbild-Aktualisierung wird OB85 **nicht** aufgerufen.

---

## 3. Schnittstelle

Input / Output / InOut: bei OBs nicht vorhanden. **Temp** (Startinformation des Betriebssystems, 20 Byte):

| Name | Datentyp | Offset | Kommentar |
|---|---|---|---|
| OB85_EV_CLASS | Byte | 0.0 | 16#35 Event class 3 |
| OB85_FLT_ID | Byte | 1.0 | 16#XX, Fault identification code |
| OB85_PRIORITY | Byte | 2.0 | Priority of OB Execution |
| OB85_OB_NUMBR | Byte | 3.0 | 85 (Organization block 85, OB85) |
| OB85_RESERVED_1 | Byte | 4.0 | Reserved for system |
| OB85_RESERVED_2 | Byte | 5.0 | Reserved for system |
| OB85_RESERVED_3 | Int | 6.0 | Reserved for system |
| OB85_ERR_EV_CLASS | Byte | 8.0 | Class of event causing error |
| OB85_ERR_EV_NUM | Byte | 9.0 | Number of event causing error |
| OB85_OB_PRIOR | Byte | 10.0 | Priority of OB causing error |
| OB85_OB_NUM | Byte | 11.0 | Number of OB causing error |
| OB85_DATE_TIME | Date_And_Time | 12.0 | Date and time OB85 started |

Constant: leer. Die Temp-Variablen werden im Programm **nicht** verwendet.
---

## 4. Code

### Network 1 (ohne Titel, ohne Kommentar)

**Leer** – keine Anweisungen.

---

## 5. Funktionsbeschreibung

OB85 ist **leer**. Er dient nur dazu, einen CPU-STOP zu verhindern. Der Fehler wird im Programm nicht ausgewertet und nicht gemeldet.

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

- Screenshot OBNL_FLT [OB85] (Programmeditor)
- TIA-Druck `OB85_OBNL_FLT.pdf` (Eigenschaften, Temp-Schnittstelle, Netzwerke – mit den Screenshots abgeglichen, keine Abweichung im Code)
