# OB82_IO_FLT1 – Diagnosealarm

> **Grundlage:** `Program-Modules(Print)_2026_09_25/01_Program Blocks/OB82_IO_FLT1.pdf` (TIA-Druck) sowie Screenshot Programmeditor *Program blocks → I/O_FLT1 [OB82]*.
> Was auf dem Screenshot nicht zu sehen ist, ist mit **[fehlt]** markiert. Offene Punkte zusätzlich in `Unklar.md`.

---

## 1. Kopf

| Punkt | Wert |
|---|---|
| Baustein | OB82 |
| Name | I/O_FLT1 |
| Typ | Organisationsbaustein – Diagnosealarm |
| Priorität | 26 (aus CPU-Eigenschaften, `HW_PLC_1_Konfiguration.md` 7.4) |
| Sprache | KOP (LAD) |
| Block title | "I/O Point Fault" |
| Bausteinkommentar | – (leer) |
| Anzahl Netzwerke | 1 (leer) |
| Nummerierung | Manual |
| Author / Family / User-defined ID | – (leer) |
| Version | 0.1 |

---

## 2. Zweck

Wird vom Betriebssystem aufgerufen, wenn eine diagnosefähige Baugruppe oder ein DP-Slave einen Diagnosealarm meldet.
Da OB82 vorhanden ist, geht die CPU bei einem Diagnosealarm **nicht in STOP**.

---

## 3. Schnittstelle

Input / Output / InOut: bei OBs nicht vorhanden. **Temp** (Startinformation des Betriebssystems, 20 Byte):

| Name | Datentyp | Offset | Kommentar |
|---|---|---|---|
| OB82_EV_CLASS | Byte | 0.0 | 16#39, Event class 3, Entering event state, Internal fault event |
| OB82_FLT_ID | Byte | 1.0 | 16#XX, Fault identifcation code |
| OB82_PRIORITY | Byte | 2.0 | Priority of OB Execution |
| OB82_OB_NUMBR | Byte | 3.0 | 82 (Organization block 82, OB82) |
| OB82_RESERVED_1 | Byte | 4.0 | Reserved for system |
| OB82_IO_FLAG | Byte | 5.0 | Input (01010100), Output (01010101) |
| OB82_MDL_ADDR | Word | 6.0 | Base address of module with fault |
| OB82_MDL_DEFECT | Bool | 8.0 | Module defective |
| OB82_INT_FAULT | Bool | 8.1 | Internal fault |
| OB82_EXT_FAULT | Bool | 8.2 | External fault |
| OB82_PNT_INFO | Bool | 8.3 | Point information |
| OB82_EXT_VOLTAGE | Bool | 8.4 | External voltage low |
| OB82_FLD_CONNCTR | Bool | 8.5 | Field wiring connector missing |
| OB82_NO_CONFIG | Bool | 8.6 | Module has no configuration data |
| OB82_CONFIG_ERR | Bool | 8.7 | Module has configuration error |
| OB82_MDL_TYPE | Byte | 9.0 | Type of module |
| OB82_SUB_MDL_ERR | Bool | 10.0 | Sub-Module is missing or has error |
| OB82_COMM_FAULT | Bool | 10.1 | Communication fault |
| OB82_MDL_STOP | Bool | 10.2 | Module is stopped |
| OB82_WTCH_DOG_FLT | Bool | 10.3 | Watch dog timer stopped module |
| OB82_INT_PS_FLT | Bool | 10.4 | Internal power supply fault |
| OB82_PRIM_BATT_FLT | Bool | 10.5 | Primary battery is in fault |
| OB82_BCKUP_BATT_FLT | Bool | 10.6 | Backup battery is in fault |
| OB82_RESERVED_2 | Bool | 10.7 | Reserved for system |
| OB82_RACK_FLT | Bool | 11.0 | Rack fault, only for bus interface module |
| OB82_PROC_FLT | Bool | 11.1 | Processor fault |
| OB82_EPROM_FLT | Bool | 11.2 | EPROM fault |
| OB82_RAM_FLT | Bool | 11.3 | RAM fault |
| OB82_ADU_FLT | Bool | 11.4 | ADU fault |
| OB82_FUSE_FLT | Bool | 11.5 | Fuse fault |
| OB82_HW_INTR_FLT | Bool | 11.6 | Hardware interupt input in fault |
| OB82_RESERVED_3 | Bool | 11.7 | Reserved for system |
| OB82_DATE_TIME | Date_And_Time | 12.0 | Date and time OB82 started |

Constant: leer. Die Temp-Variablen werden im Programm **nicht** verwendet.
---

## 4. Code

### Network 1 (ohne Titel, ohne Kommentar)

**Leer** – keine Anweisungen.

---

## 5. Funktionsbeschreibung

OB82 ist **leer**. Er dient nur dazu, einen CPU-STOP bei Diagnosealarmen zu verhindern. Die Diagnose wird im Programm nicht ausgewertet.

Hinweis: Bei der AI 8x12BIT ist der Diagnosealarm ohnehin **nicht** aktiviert (`HW_PLC_1_Konfiguration.md` 6.2), und alle DP-Slaves laufen im DPV0-Modus.

---

## 6. Aufrufe

| Richtung | Baustein |
|---|---|
| Ruft auf | – |
| Wird aufgerufen von | Betriebssystem (Diagnosealarm) |

---

## 7. Bemerkungen / offene Punkte

- **U-63:** Alle Fehler-OBs (OB82, OB85, OB86, OB121, OB122) sind leer – keine Auswertung / Meldung. Absicht?

---

## 8. Quelle

- Screenshot I/O_FLT1 [OB82] (Programmeditor)
- TIA-Druck `OB82_IO_FLT1.pdf` (Eigenschaften, Temp-Schnittstelle, Netzwerke – mit den Screenshots abgeglichen, keine Abweichung im Code)
