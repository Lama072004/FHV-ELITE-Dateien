# HMI_Runtime_Settings – HMI_RT_1, Runtime-Einstellungen und Verbindung

> **Grundlage:** `Program-Modules(Print)_2026_09_25/HMI_Doku.pdf`, Seite 1 – 5, 201, 229.
> Hardware des HMI-PCs: `HW_HMI_PC.md`. Offene Punkte zusätzlich in `Unklar.md`.

---

## 1. Gerät

| Punkt | Wert |
|---|---|
| PC-Station | HMI_PC, Autor AI4622, „Computer name identical to PC station name“ = No |
| XDB | S7RTM installiert: No, XDB-Datei erzeugen: No |
| Runtime | HMI_RT_1 – WinCC RT Advanced **V16.0.0.0** |
| PowerTags | 143 (Speicherbedarf 202 752, Build 21, zuletzt kompiliert 24.09.2026 19:55, noch kein Download) |

---

## 2. Runtime settings

| Bereich | Parameter | Wert |
|---|---|---|
| General | Startbild | **Overview** |
| | Bildauflösung | 1920 × 1080 |
| | Vollbild | **Enabled** (seit 26.09.2026) |
| | Task-Umschaltung sperren | Disabled |
| | Stil | WinCC Dark V 1.0.1, Default style of the project Enabled |
| Services | Sm@rtServer / HTTP / Web service / HTML pages | alle Disabled |
| | OPC-Server | **Disabled** (Typ OPC UA, Port 4870, ohne Security enabled) |
| | SMTP | nicht konfiguriert (Port 25) |
| Screens | Grenzwerte als Tooltip | Enabled |
| Keyboard | Bildschirmtastatur | Disabled |
| GMP | | Disabled |
| Language | Runtime-Sprache | English (United States), Schrift Tahoma 13 px |
| Tag settings | Namensbildung | „.“ → „_“, „[ ]“ → „{ }“, kein PLC-Präfix |

### 2.1 Ergänzungen aus den Screenshots (`07_HMI_Runntime settings`)

Die 10 Screenshots bestätigen alle Werte aus dem Druck. Zusätzlich sichtbar:

| Bereich | Parameter | Wert |
|---|---|---|
| General | Default template | leer |
| | Style of the HMI device | WinCC Dark |
| | Adapt font size to device size / Load names | ✔ / ✔ |
| | Project ID / Logging language | 0 / Startup language |
| | Transport password | nicht gesetzt |
| Services | Sm@rtServer, OPC-Server, HTTP channel server, Web service SOAP, HTML pages | alle ☐ |
| | SMTP | nicht konfiguriert (Port 25, SSL ☐) |
| Screens | Bit selection für Text-/Grafiklisten und Erscheinungsbild | ☐ / ☐ |
| | Grenzwerte als Tooltip / Skriptkommentare anzeigen | ✔ / ✔ |
| | Scrollmodus | Scroll bar |
| Keyboard | Bildschirmtastatur / Release button on exit / Funktionstasten in Dialogen sperren | ☐ / ☐ / ☐ |
| GMP | Configuration conforms to GMP | ☐ |
| Alarms | Buffer clearance bei Überlauf / Quittiergruppentext | 10 % / QGR |
| | Report / Alarm class colors / Download S7 diagnostics help texts | ✔ / ☐ / ✔ |
| | System events: Anzeigedauer / S7-Diagnosemeldungen / SIMOTION | 2 s / ☐ / ☐ |
| | Controller alarms | HMI_Connection_1, Display classes 0-16, PLC_1, Automatic update ☐, System diagnostics ✔ |
| | Criteria analysis | Extend text: None |
| User administration | Initialpasswort ändern / Abmeldezeit ändern / Anmeldeversuche begrenzen | ☐ / ✔ / ✔ (3) |
| | Logon only with password / Group-specific rights | ☐ / ☐ |
| | Passwortalterung / Komplexität | ☐ / min. 3 Zeichen, keine Sonderzeichen/Zahlen |
| | SIMATIC Logon | ☐ |
| Language & font | Runtime-Sprache | English (United States), Tahoma 13 px |
| | Font download | u. a. Arial, Arial Black aktiviert |
| OPC settings | OPC UA Port / URL | 4870 / opc.tcp://[HostName]:4870 (Server selbst deaktiviert) |
| | Security policies | None (Mode None) ✔, Basic128Rsa15 (Sign and encrypt) ✔ |
| Tag settings | Namensbildung | „.“ → „_“, „[ ]“ → „{ }“, PLC-Präfix ☐ |

Meldungseinstellungen siehe `HMI_Alarms.md` 4, Benutzerverwaltung siehe `HMI_Textlisten_Benutzer.md` 2.

---

## 3. Verbindung HMI_Connection_1

| Parameter | Wert |
|---|---|
| Kommunikationstreiber | SIMATIC S7 300/400 |
| Online | Enabled |
| Partner | PLC_1 – CPU 314C-2 DP, **MPI interface (R0/S2)** |
| Station | S7300/ET200M station_1 |
| HMI-Schnittstelle | MPI/DP, Typ SIMATIC, **187 500 Baud**, Adresse **0**, Access point **S7ONLINE**, „Only master on the bus“ = **Off** (seit 26.09.2026) |
| Netz | Profil **MPI**, HSA 31, Anzahl Master 1 |
| PLC | Adresse **2**, Rack 0, Expansion slot 2, Cyclic operation On |

Passt zu `HW_Netzwerk.md` 1.2 / 3.2 (MPI_1, CPU Adresse 2, CP 5711 Adresse 0).

---

## 4. CP 5711_1 (lokales Modul)

Siehe `HW_HMI_PC.md` – dort ergänzt um Catalog information aus diesem Ausdruck.

---

## 5. Bemerkungen / offene Punkte

- **U-50:** Access point S7ONLINE / Schnittstellenparametrierung CP5711(PROFIBUS) – am Zielrechner muss S7ONLINE auf den CP 5711 (MPI) zeigen *(Hinweis)*.
- „Only master on the bus“ ausgeschaltet (U-111 erledigt, Screenshot `_HMI_Screenshots/HMI_Connection_Parameters.png`).
- Vollbild eingeschaltet, Task-Umschaltsperre weiterhin aus; keine Benutzerverwaltung (U-110, Screenshot `_HMI_Screenshots/HMI_Runtime-settings_General.png`).

---

## 6. Quelle

- HMI_Doku.pdf, Seite 1 – 5, 201, 229
- 10 Screenshots Runtime settings (`Program-Modules(Print)_2026_09_25/07_HMI_Runntime settings`)
