# HW_HMI_PC – Hardwarekonfiguration HMI-PC

> **Grundlage:** Screenshots Properties *CP 5711_1* (MPI address, Assignment, Reserve LSAPs) und *HMI_RT_1* (General, Information, Connection resources).
> Was auf den Screenshots nicht zu sehen ist, ist mit **[fehlt]** markiert. Offene Punkte zusätzlich in `Unklar.md`.
> Die HMI-Projektierung (Bilder, Variablen, Meldungen) wird separat dokumentiert.

---

## 1. Übersicht

| Punkt | Wert |
|---|---|
| Gerät (Netzwerksicht) | HMI_PC – SIMATIC PC Station |
| Komponenten | CP 5711_1 (Kommunikation), HMI_RT_1 (WinCC RT Advanced) |
| Anbindung an die SPS | über **MPI_1** an PLC_1 (MPI-Adresse 2) |
| MPI-Adresse HMI_PC | **0** |

```
HMI_PC (SIMATIC PC Station)
 ├─ CP 5711_1  ── MPI_1 (187.5 kbps) ── PLC_1 [X1] MPI-Adresse 2
 │   MPI-Adresse 0
 └─ HMI_RT_1   WinCC RT Advanced V16.0.0.0
```

Properties der PC-Station: siehe `HMI_Runtime_Settings.md` 1.

**Device overview HMI_PC** (Screenshot `06_HMI_Dvice configuration/Device_configuration_Screenshot.png`):

| Modul | Index | Typ | Artikelnummer | Software/Firmware |
|---|---|---|---|---|
| HMI_RT_1 | 1 | WinCC RT Advanced | 6AV2 104-0xxxx-xxxx | 16.0.0.0 |
| CP 5711_1 | 2 | CP 5711 | 6GK1 571-1AA00 | V7.1.1 |

---

## 2. CP 5711_1

### 2.1 General / Catalog information

| Parameter | Wert |
|---|---|
| Name | CP 5711_1 |
| Autor | AI4622 |
| Slot | 2 |
| Short designation | CP 5711 |
| Description | CP 5711 communications processor for connection to PROFIBUS, S7 connections, DP master, DPV1, DP slave, PG functions, DP master class 2, USB, routing, SIMATIC NET PC Software 08/2008 SP1 … |
| Artikelnummer | **6GK1 571-1AA00** |
| Software version | **V7.1.1** |
| Operating mode | No DP (DP mode DPV0-compatible, AUTOCLEAR 0, Watchdog True) |

(Quelle: HMI_Doku.pdf, Seite 229)

### 2.2 MPI address

| Parameter | Wert |
|---|---|
| Subnetz | MPI_1 |
| Interface type | **MPI** |
| **Adresse** | **0** |
| Höchste Adresse | 31 |
| Übertragungsgeschwindigkeit | 187.5 kbps |

### 2.3 Assignment

| Parameter | Wert |
|---|---|
| Interface parameter assignment used | **CP5711(PROFIBUS)** |

> Auffällig: Die Schnittstelle ist als **MPI** projektiert, als Schnittstellenparametrierung ist aber **CP5711(PROFIBUS)** eingetragen → siehe `Unklar.md` U-50.

### 2.4 Reserve LSAPs

| Parameter | Wert |
|---|---|
| LSAP 01 … 49 | alle ☐ nicht reserviert |
| LSAP 50 | ☐ ausgegraut |

Reiter *Info* (gelbes Info-Symbol): Unterreiter *Compile* leer; Unterreiter *General* enthält nur die Meldung **„Project Project_Pumping-Station opened.“** (25.09.2026, 8:41:24 PM) → keine gerätebezogene Meldung (U-53 erledigt). Nach dem Anzeigen verschwindet das Symbol.

---

## 3. HMI_RT_1 (WinCC RT Advanced)

### 3.1 General / Catalog information

| Parameter | Wert |
|---|---|
| Name | HMI_RT_1 |
| Device/application type | SIMATIC PC station - WinCC RT Advanced (ausgegraut) |
| Autor | AI4622 |
| Kommentar | – |
| Position number | 1 |
| Short designation | WinCC RT Advanced |
| Description | Runtime software for PC-based visualization (requires WinCC Runtime Advanced) |
| Article number | 6AV2 104-0xxxx-xxxx (ausgegraut) |
| **Version** | **16.0.0.0** |

### 3.2 Information

| Parameter | Wert |
|---|---|
| **Number of used PowerTags** | **150** (26.09.2026; vorher 143) |
| Memory requirements in runtime | 202752 |
| Compilation build number | 21 |
| Date of last compilation | 9/26/2026 1:53 PM (Build 26) |
| Date of last download | – (leer) |

### 3.3 Connection resources

| Reserviert für | Verfügbar | Used offline |
|---|---|---|
| HMI communication | 16 | 1 |
| HTTP communication | 60 | 0 |
| Maximum number of used PLC resources per HMI connection | – | 2 |

→ Es ist **eine** HMI-Verbindung projektiert: **HMI_Connection_1** zu PLC_1 über MPI (Details `HMI_Runtime_Settings.md` 3).

---

## 4. Bemerkungen

- **Version 16.0.0.0** von WinCC RT Advanced – Projekt mit **TIA Portal V16** (bestätigt).
- **150 PowerTags** in Benutzung (26.09.2026). Für WinCC Runtime Advanced ist das mehr als 128 → zur Laufzeit ist eine Lizenz mit mindestens 512 PowerTags nötig *(Interpretation, siehe U-51)*.
- **Date of last download** ist leer → aus diesem Projekt wurde die Runtime noch nicht geladen, oder der Download erfolgte auf anderem Weg *(Interpretation)*.
- Auf der CPU sind 1 Verbindung für OP-Kommunikation und 1 für PG-Kommunikation reserviert (siehe `HW_PLC_1_Konfiguration.md` 7.11); das passt zur einen HMI-Verbindung.

---

## 5. Quelle

- Screenshots Properties CP 5711_1: MPI address, Assignment, Reserve LSAPs
- Screenshots Properties HMI_RT_1: General (inkl. Catalog information), Information, Connection resources
- HMI_Doku.pdf, Seite 2 – 3, 201, 229
- Screenshot Device overview HMI_PC (`Program-Modules(Print)_2026_09_25/06_HMI_Dvice configuration`)
