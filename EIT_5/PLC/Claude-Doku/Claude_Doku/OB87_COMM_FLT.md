# OB87_COMM_FLT – Kommunikationsfehler

> **Grundlage:** TIA-Druck `Program-Modules(Print)_2026_09_26/01_Program Blocks/OBs.pdf` (COMM_FLT [OB87]), neu angelegt 26.09.2026 (U-03).

---

## 1. Kopf

| Punkt | Wert |
|---|---|
| Baustein | OB87 |
| Name | COMM_FLT |
| Typ | Organisationsbaustein – asynchroner Fehleralarm (Kommunikationsfehler) |
| Sprache | KOP (LAD) |
| Block title | "Communication Fault" |
| Bausteinkommentar | – (leer) |
| Nummerierung | Manual |
| Version | 0.1 |

---

## 2. Zweck

OB87 wird bei Kommunikationsfehlern aufgerufen (z. B. fehlerhafte Global-Daten-/Verbindungstelegramme). Priorität 26 laut CPU-Eigenschaften (`HW_PLC_1_Konfiguration.md` 7.4).
Ohne OB87 ginge die CPU bei einem solchen Ereignis in STOP. Der OB ist **bewusst leer** und verhindert nur den STOP – wie OB82, OB85, OB121 und OB122.

---

## 3. Schnittstelle / Code

Standard-Temp-Variablen (OB87_EV_CLASS … OB87_DATE_TIME), im Programm nicht verwendet. Kein Netzwerk mit Anweisungen.

---

## 4. Aufrufe

| Richtung | Baustein |
|---|---|
| Ruft auf | – |
| Wird aufgerufen von | Betriebssystem |

---

## 5. Quelle

- TIA-Druck `Program-Modules(Print)_2026_09_26/01_Program Blocks/OBs.pdf`, Seite 1
