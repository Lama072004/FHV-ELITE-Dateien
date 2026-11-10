# Field Devices and Instrumentation – Prüfungszusammenfassung (Verständnis)

**Prüfung:** 19.10.2026 · 35 min · Moodle-Material erlaubt · keine KI
**Stoff:** Flow Control Manual Kap. 1–3, Valve Structures, Sizing-Assignment (LAA01AA202), FDM Manual Kap. 1, 2, 6

---

## 1. Strömung in Rohrleitungen (FCM Kap. 1)

### Laminar vs. turbulent
- In Regelventil-Anlagen ist die Strömung fast immer **turbulent** (laminar nur bei sehr zähen Medien oder sehr kleinen Geschwindigkeiten).
- Umschlag über die **Reynolds-Zahl** (kritisch ca. 3000 im geraden Rohr): Verhältnis Trägheit zu Zähigkeit.
- Turbulent = Energie geht in Wirbel → höhere Druckverluste, aber flacheres Geschwindigkeitsprofil.
- An der Wand ist die Geschwindigkeit immer 0.

### Strömungsablösung und Wirbel
- Nach plötzlicher Querschnittserweiterung steigt der Druck an der Wand in Strömungsrichtung → Grenzschicht kommt zum Stillstand und strömt zurück = **Ablösung**.
- Ablösung bedeutet Energieverlust. Im **Regelventil ist sie gewollt** (so entsteht der Differenzdruck), in Rohr/Bögen ist sie unnötiger Verlust.
- Wirbel hinter dem Ventilkegel haben eine Frequenz (Strouhal-Zahl 0,1–0,3), können Kapazität und Stabilität stören.

### Drosselung, Bernoulli, Vena contracta
- Kontinuität: Wird die Fläche kleiner, steigt die Geschwindigkeit.
- Bernoulli: Steigt die Geschwindigkeit, sinkt der statische Druck.
- **Vena contracta** = Stelle der kleinsten Strömungsfläche (etwas hinter der engsten Stelle): höchste Geschwindigkeit, **niedrigster Druck**.
- Danach teilweise **Druckrückgewinnung**; der bleibende Verlust (p₁ – p₂) entsteht durch Ablösung und Wirbel.

### Druckarten
- **Statisch:** Kraft pro Fläche, wirkt in alle Richtungen gleich.
- **Hydrostatisch:** ρ·g·H, hängt nur von der Tiefe ab, **nicht von Tankform oder Fläche**.
- **Dynamisch:** wächst mit v², hängt von der Relativgeschwindigkeit ab.

### Druckverlust der Komponenten
- **Pumpe:** Förderhöhe sinkt mit steigendem Durchfluss.
- **Rohr/Einbauten:** Verlust wächst mit Q² (Geschwindigkeit²).
- **Regelventil:** übernimmt bei Normaldurchfluss etwa **ein Drittel** des gesamten Druckverlusts.

### Dynamisches Drehmoment
- Entsteht durch unsymmetrische Druckverteilung am Drosselelement (Klappe, Kugel).
- Maximum meist **nahe voll offen**; wirkt bei Klappe/Kugelhahn **schließend**.
- Bei kleinen Ventilen vernachlässigbar (wächst mit DN³).

---

## 2. Ventilkennlinie, Gain, ΔPm (FCM Kap. 2)

### Ablauf einer Ventilauswahl
1. Mechanische Auswahl (Bauart, Werkstoff, Druckstufe)
2. Größe bestimmen (Lärm und Kavitation vermeiden)
3. Installiertes Verhalten prüfen (Pendeln, Geschwindigkeit, Genauigkeit)

### Inherent vs. installed
- **Inherent (eingebaute Kennlinie des Ventils allein):** gemessen bei **konstantem Δp** am Ventil. Zeigt nur, wie sich die wirksame Fläche mit dem Hub ändert.
- **Installed:** im echten System ändert sich Δp mit dem Durchfluss (Rohrverluste wachsen mit Q², Ventil-Δp sinkt) → die Kennlinie verformt sich.

### Die drei Kennlinien
| Typ | Verhalten | Typischer Einsatz |
|---|---|---|
| Quick opening | schon bei kleinem Hub fast voller Fluss | Auf/Zu, kurzer Hub |
| Linear | Öffnung ∝ Durchfluss | wenn Δp wirklich konstant bleibt |
| Equal percentage | gleiche Hubschritte = gleiche *prozentuale* Durchflussänderung | wenn Δp mit der Öffnung abnimmt; **linearisiert die eingebaute Kennlinie** |

**Merke:** Equal percentage ist *inherent* nichtlinear, damit die *eingebaute* Kennlinie linearer wird.

### Process pressure ratio ΔPm
- Verhältnis: Ventil-Δp bei maximalem Fluss zu Ventil-Δp bei geschlossenem Ventil.
- Groß (nahe 1): Ventil trägt fast den ganzen Druckverlust, eingebaut ≈ inherent.
- Klein: viel Rohrverlust, eingebaute Kennlinie weicht stark vom Ideal ab.
- Faustwerte: **Flüssigkeit ca. 0,3**, **Gas/Dampf ca. 0,5**.

### Gain
- Gain = Änderung des Durchflusses pro Änderung der Ventilstellung (Gain 2: 1 % Hub → 2 % Durchfluss).
- **Hoher Gain** → schlechte Genauigkeit, Neigung zum **Pendeln (hunting)**.
- Ziel: Gain im Betriebsbereich **möglichst konstant**, dann bleibt die Reglereinstellung gültig. Richtwerte: G ≥ 0,5 und G_max/G_min < 2.
- **Zu großes Ventil** → hoher Gain bei kleinen Flüssen → schlechtere Regelung.
- Durchflussfehler = Gain × Stellungsfehler: Ein mechanischer Fehler des Ventils sagt allein nichts über die Genauigkeit des Durchflusses.

### Charakterisierung (Kennlinie nachträglich ändern)
Möglichkeiten: Reglerausgang, Signal im Stellungsregler, Drosselkörper/Kegel, Cam (Kurvenscheibe) bzw. digitale Kennlinie.
- **Reglerausgang (empfohlen):** Korrektur auf Signalebene, schnell, Stellungsregelkreis bleibt unverändert, stabil.
- **Cam im Stellungsregler:** Korrektur erst im mechanischen Feedback, nur für sehr langsame Regelkreise; Ventilgeschwindigkeit hängt vom Hub ab → kann instabil werden.

---

## 3. Flüssigkeiten: Dimensionierung, Kavitation, Flashing (FCM Kap. 3)

### Messpunkte und Modell
- p₁ wird 2 Rohrdurchmesser vor dem Ventil gemessen, p₂ 6 Durchmesser dahinter.
- Das Ventil wird wie eine Blende modelliert; kleinste Fläche = Vena contracta.
- **FL (Pressure recovery factor):** beschreibt die Druckrückgewinnung. FL nahe 1 = wenig Rückgewinnung (low recovery), FL klein = starke Rückgewinnung (Kavitation früher).

### Choked flow
- Ab dem **terminal pressure drop Δp_T** ist der Fluss **choked**: mehr Δp bringt bei konstantem p₁ keinen Mehrfluss mehr, weil Dampfblasen die Öffnung versperren.
- Sizing-Gleichung gilt nur bis Δp_T; darüber wird mit dem choked-Fluss gerechnet.
- FR (Reynolds-Faktor) meist 1; FP (Rohrgeometriefaktor) berücksichtigt Reduzierstücke.

### Kavitation vs. Flashing – das Wichtigste

| | Kavitation | Flashing |
|---|---|---|
| Bedingung | p_vc < p_v **< p₂** | **p₂ < p_v** |
| Was passiert | Blasen entstehen in der Vena contracta und **implodieren** bei Druckrückgewinnung | Blasen entstehen und **bleiben** (Zweiphasenströmung hinter dem Ventil) |
| Schaden | stark (Mikrojets an der Wand, rau, schwammig, Kavitationskorrosion) | deutlich weniger; Problem ist hohe Geschwindigkeit (Erosion, Vibration) |
| Klang | wie „Sand im Ventil“ | meist unter 85 dB(A) |

- Verschleiß wächst mit v^n, bei Kavitationskorrosion bis n = 7 (sonst ca. 2,5). Edelstahl hält viel besser als Kohlenstoffstahl.
- **Flashing:** Ventil nahe am Behälter einbauen, nicht vertikal aufwärts leiten (Schwallströmung); Edelstahlgehäuse und -trim; Geschwindigkeit begrenzen (≤ 0,2 · Schallgeschwindigkeit dauernd).

### Lärm als Indikator
- Pegel steigt bei beginnender Kavitation steil an, erreicht sein Maximum nahe Δp_T und flacht danach ab, weil die Implosion in die Rohrleitung wandert. **Das Geräusch ist nicht weg.**
- Kriterium: Δp ≤ Δp_T **und** Lärm unter dem Grenzwert. Ein niedriger Pegel allein ist keine Garantie, wenn Δp > Δp_T.
- Lärmgrenzen nach Nennweite: DN ≤ 80: 80 dB(A) · DN 100–150: 85 · DN 200–350: 90 · DN ≥ 400: 95.
- Pegel werden **logarithmisch** addiert (nicht einfach summieren).

### Gegenmaßnahmen
**Quelle (bevorzugt, Trim-Maßnahmen):**
- *Geschwindigkeitskontrolle:* Druckabbau in Stufen (konstante Fläche = gleicher Abfall je Stufe; expandierende Fläche = gleicher Mindestdruck je Stufe, beste Kavitationsvermeidung)
- *Akustik/Blasengröße:* viele kleine Strahlen → kleinere Blasen, höhere Frequenz, weniger Abstrahlung
- *Ortskontrolle:* Implosion weg von festen Wänden lenken
- Q-Trim kombiniert alle drei.

**Pfad / Gegendruck (nur Lärmdämmung):**
- **Baffle plate** (viele Löcher): feste Drossel, wirkt **nur beim Auslegungsfluss**
- **Orifice plate** (ein Loch): auch zum Linearisieren der Kennlinie
- Kavitation im Ventil bleibt bestehen, nur Lärm nach außen wird reduziert.

### Empfohlene Eintrittsgeschwindigkeiten
- Segment, Kugel, Globe, Exzenter-Drehkegel, Q-Trim: ≤ 10 m/s (selten 12)
- Drosselklappe: ≤ 7 m/s (selten 8,5), wegen Instabilität des Trims
- Normale Rohrauslegung 2–3 m/s. Grenzen dienen der Erosionsvermeidung.

---

## 4. Ventile, Aktuatoren, Stellungsregler

### Wirkungskette
Regler → Stellungsregler (Positioner) → Aktuator → Ventil → Prozess.
Das Ventil ist das **Stellglied**; „Regelventil“ meint meist die ganze Baugruppe (Ventil + Antrieb + Positioner + Zubehör).

### Klassifizierung
- **Nach Zweck:** Absperrventil (auf/zu) vs. Regelventil (stetig)
- **Quarter-turn (90°):** Klappe, Kugel, Segment, Kegel
- **Linear:** Globe, Gate (Schieber)
- **Spezial:** Membran, Quetsch, Rückschlag, Sicherheitsventil

### Ventiltypen im Vergleich
| | Kugel | Klappe | Segment | Kegel (Plug) |
|---|---|---|---|---|
| Absperrung | ausgezeichnet | gut | gut | ausgezeichnet |
| Regelverhalten | gut | begrenzt | ausgezeichnet | gut (exzentrisch) |
| Regelbereich | weit | eng | sehr weit | mittel |
| Gewicht | schwer | leicht | mittel | mittel |
| Typisch | Allgemeinbetrieb | große Nennweiten, Auf/Zu | genaue Regelung | Absperren, Umlenken |

- **Klappe:** einfach, leicht, günstig; Scheibe bleibt im Strom; nutzbarer Regelbereich oft nur ca. 25–50 % Öffnung.
- **Kugel:** hohe Kapazität, kleiner Verlust voll offen, dicht, aber massiv.
- **Segment:** weiter Regelbereich, lineare Kennlinie, selbstreinigend.
- **Globe:** genaue, stabile Drosselung, linear oder equal percentage, höherer Druckverlust.
- **Gate:** sehr geringer Verlust, aber nur voll offen oder zu (Drosseln → Vibration/Erosion).

### Aktuatoren
| Typ | Stärken | Grenzen |
|---|---|---|
| Pneumatisch | schnell, robust, einfach mit Federrückstellung (fail-safe) | braucht saubere trockene Luft |
| Elektrisch | kein Luftnetz, Rückmeldung, Diagnose | oft langsamer, fail-safe nur mit Zusatz |
| Hydraulisch | sehr hohe Kraft | Aggregat, Leckage, Wartung |

**Pneumatische Bauarten:**
- **Membran:** Linearhub, für Globe; begrenzte Kraft
- **Zylinder/Kolben:** Kugel, Klappe, Segment, große lineare Ventile
- **Rack and pinion:** kleine/mittlere Quarter-turn; geringes Moment in Endlagen
- **Scotch yoke:** große Armaturen, Notabschaltung; hohes Moment in den Endlagen

**Single-acting vs. double-acting:**
- Single-acting: Luft nur in eine Richtung, Feder/Prozess zurück → **definierter Sicherheitszustand (fail-safe)**.
- Double-acting: Luft in beide Richtungen, **kein eingebautes fail-safe** (braucht Feder, Speicher oder Lock-up).

**Fail-safe:** fail close (z. B. Brennstoff), fail open (z. B. Kühlwasser), fail last. Der sichere Zustand ist eine Prozessentscheidung aus der Gefahrenanalyse.

### Positioner und Zubehör
- **Positioner:** nimmt die Sollposition entgegen, misst die Istposition, steuert den Antriebsdruck, minimiert den Positionsfehler. Kommunikation: 4–20 mA + HART, Profibus PA, Foundation Fieldbus. Liefert Diagnoseinformationen.
- **Zubehör:** Position transmitter (Istposition melden), Limit switches (Endlagen), Solenoid valve (Auf/Zu, Notabschaltung), Manual override (Handbetrieb), AFR (Luft filtern, Druck einstellen), Volume booster (mehr Luftmenge, schneller bei großen Antrieben).

---

## 5. Sizing-Assignment (Ventil LAA01AA202)

### Aufgabe
Wasser 25 °C im geschlossenen Kreis (Drucktank → Pumpe → Ventil → Drucktank). Auslegungsfluss 0,85 l/s = 3,06 m³/h. Kandidaten: **RE-Serie (Segmentventil)** und **M1-Serie (Kugelhahn)**, DN 25 PN40.

### Rechenweg (Logik)
1. Pumpendruck am Auslegungsfluss ablesen (14 m ≈ 1,37 bar), Schließdruck als Δp₀ (≈ 1,39 bar).
2. Rohr- und Einbauverluste abziehen (sehr klein, ≈ 0,024 bar).
3. Ergibt Ventil-Δp ≈ **1,35 bar**.
4. ΔPm = 1,35 / 1,39 ≈ **0,97** (Ventil trägt fast den gesamten Druckverlust).
5. Cv ≈ **3,04** (Nelprof: 3,05).

### Ergebnis
| | RE-Serie (Segment) | M1-Serie (Kugel) |
|---|---|---|
| Hub am Betriebspunkt | 82,8 % | 31,1 % |
| Kapazitätsnutzung | ca. 60 % | ca. 3 % |
| Installed gain | ca. 1,07–1,44 (Verhältnis ≈ 1,35) | ca. 2,0–4,0 (Verhältnis ≈ 2,0) |
| Choked? | nein | nein |
| Fazit | **gewählt**: passende Kapazität, Gain nahe 1, nutzt den Hub | überdimensioniert, hoher Gain, flache Kennlinie ab ca. 36 % Hub |

**Weitere Punkte:**
- Kein Flashing: Druck hinter dem Ventil liegt weit über dem Dampfdruck (0,0317 bar abs.).
- Newsletter: Ventil auf den **Betriebspunkt** auslegen, nicht auf Maximalfluss; typischer Betrieb bei **50–80 % Öffnung**.
- **Offener Punkt:** Nelprof rechnete mit Standard-ΔPm ≈ 0,30, die eigene Rechnung ergibt 0,97. Diese Abweichung erklären können: Das Ventil trägt fast den ganzen Δp, weil die Rohrverluste (0,022 bar) gegen 1,39 bar klein sind.

---

## 6. Field Device Manager, FDT und DTM

### Kernidee
**FDT/DTM funktioniert wie ein Druckertreiber:** Das Gerät kommt mit seinem Treiber (DTM) mit standardisierter Schnittstelle; jede FDT-fähige Anwendung (Frame) kann ihn nutzen. Der Frame verwaltet Instanzen und Daten, hat aber **kein Gerätewissen**, das steckt im Device DTM.

### FDM Grundlagen (Kap. 1)
- Funktionen: Konfiguration, Parametrierung, Inbetriebnahme, Diagnose, Wartung, Condition Monitoring.
- Zwei Produkte: **Field Device Manager** (Konfiguration) und **Field Device Condition Monitoring**.
- Zugriff auf **PROFIBUS- und HART-Geräte** über FDT Server und FBC mit Communication DTMs; Teil des DNA Explorer.
- **Virtual project:** DTMs werden nur bei Bedarf instanziiert.
- **DTM dataset:** Konfigurationsdaten in der Engineering-DB, nur vom DTM lesbar.
- **Device placeholder:** Gerät ohne DTM, nur für Condition Monitoring nutzbar.
- **NAMUR NE 107:** Selbstüberwachung und Diagnose von Feldgeräten.
- DTM *update* = Korrekturen, DTM *upgrade* = zusätzlich neue Funktionen.

### Drei DTM-Arten (Kap. 2)
- **Communication DTM:** Gerät mit direktem Zugang zur Kommunikation
- **Gateway DTM:** Routing zwischen Protokollen (z. B. PROFIBUS → HART)
- **Device DTM:** repräsentiert das Feldgerät, vom Hersteller; nicht eigenständig lauffähig, braucht einen Frame

### Offline vs. online Parametrierung
- **Offline:** Gerät nicht erreichbar (disconnected), ändert **nur das DTM dataset in der Datenbank**.
- **Online:** Gerät muss **connected** sein. *Direct:* sofort ins Gerät. *Indirect:* erst ins Dataset, nach Bestätigung ins Gerät. Welche Variante gilt, bestimmt der DTM-Hersteller.

### Arbeitsablauf (Kap. 6)
Network Scan → Scan Results → DTM-Matching → Create (Geräteobjekt) → Parametrieren → Upload/Download

**Scan-Status:**
| Status | Bedeutung | Aktion |
|---|---|---|
| New | an der Adresse noch kein Gerät in der DB | neues Objekt anlegen |
| Existing | gleiche Seriennummer | nichts |
| Changed Similar Type | gleicher Typ, andere Seriennummer (Gerät getauscht) | Objekt neu anlegen |
| Changed New Type | anderer Typ und Seriennummer | Objekt neu anlegen |
| Unknown | Vergleichsdaten fehlen | keine |

**DTM-Matching:** Scan-Daten werden mit dem lokalen DTM-Katalog verglichen (neue DTMs erst nach Katalog-Update). *Exact* = automatische Auswahl; *uncertain* = manuell, Standard ist die neueste Version. Ohne passenden DTM: **Generic HART DTM** (nur Standard-HART-Funktionen).

**Upload vs. Download:**
- **Upload:** Gerät → DTM → DB (meist bei neu angeschlossenem Gerät); danach sind Offline- und Online-Konfiguration synchron.
- **Download:** DB → Gerät (meist beim **Tausch** eines defekten Geräts); ersetzt die aktuelle Gerätekonfiguration. **Achtung: nie bei laufendem Prozess**, kann schwere Folgen haben.
- Während Upload/Download ist das Gerät busy, nur Abbrechen ist möglich.

**Weiteres:**
- *Change Device Type:* Konfiguration wird übernommen, wenn alter Typ ein gespeichertes Dataset hat, gleicher Identifier und beide Typen Import/Export unterstützen.
- *Export/Import Device Data:* Konfiguration auf ein anderes Gerät übertragen, ohne Tag und Adresse.
- Lizenz nach Anzahl Geräteobjekte in der DB.

### Aus der Vorlesung (Newsletter)
Diagnose von Ventilen und Aktuatoren (Klemmen, Versorgungsdruckverlust, Sensorfehler), Fernkalibrierung, HART ermöglicht Smart-Device-Zugriff über das 4–20-mA-Signal, Feldbus vs. mA-Kommunikation. Dazu die Slides im Moodle ansehen.

---

## 7. Typische Prüfungsfallen

- **Kavitation (p₂ > p_v) und Flashing (p₂ < p_v) nicht verwechseln.** Flashing ist weniger schädlich.
- **Hoher Gain ist schlecht** (Pendeln); ideal ist ein *konstanter* Gain.
- Equal percentage ist *inherent* nichtlinear, damit die *eingebaute* Kennlinie linearer wird.
- Inherent = konstantes Δp; eingebaut = Δp ändert sich mit Q².
- Hydrostatischer Druck ist unabhängig von der Tankform.
- Dynamisches Drehmoment: Maximum nahe voll offen, schließend bei Klappe/Kugel.
- Baffle plate wirkt nur beim Auslegungsfluss.
- Source-Treatment (Trim) ist besser als Path-Treatment (Dämmen).
- Pegel unter dem Lärmlimit ist keine Garantie, wenn Δp > Δp_T.
- Offline ändert nur die DB, online das Gerät.
- Single-acting hat Federrückstellung (fail-safe), double-acting nicht.
- Download nie bei laufendem Prozess.
- ΔPm: Abweichung Nelprof (0,30) vs. eigene Rechnung (0,97) erklären können.

---

## 8. Minimal-Formelsammlung (nur zum Verständnis)

- Re = V·d/ν → Laminar/turbulent (kritisch ca. 3000)
- q = N₁·Cv·√(Δp/Gf) → Durchfluss aus Cv und Δp (N₁ = 0,865 für m³/h und bar)
- ΔPm = Δpm/Δp₀ → Anteil des Ventils am Druckverlust (Flüssigkeit 0,3, Gas 0,5)
- Gain G = dQ/dh → Empfindlichkeit; G_max/G_min < 2, G ≥ 0,5
- FL = (p₁−p₂)/(p₁−p_vc) → Druckrückgewinnung (FL hoch = wenig Rückgewinnung)

---

## 9. Wo nachschlagen (Moodle erlaubt, 35 min)

| Thema | Quelle | Seite |
|---|---|---|
| Laminar/turbulent, Profile | Flow Control Manual | S. 8–10 |
| Ablösung, Strouhal | Flow Control Manual | S. 10–13 |
| Bernoulli, Vena contracta | Flow Control Manual | S. 13–14 |
| Drehmoment | Flow Control Manual | S. 17–18 |
| Inherent / Installed / Gain | Flow Control Manual | S. 20–27 |
| ΔPm | Flow Control Manual | S. 28–31 |
| Charakterisierung | Flow Control Manual | S. 32–38 |
| Sizing-Gleichungen, Δp_T | Flow Control Manual | S. 43–47 |
| Kavitation, Flashing | Flow Control Manual | S. 47–55 |
| Lärm, Gegenmaßnahmen, Geschwindigkeiten | Flow Control Manual | S. 51–65 |
| Ventiltypen, Aktuatoren, Positioner | ValveStructures1eng | Slides |
| FDT, DTM | FDM Manual | Kap. 2, S. 4–8 |
| Scan, Matching, Up/Download | FDM Manual | Kap. 6, S. 31–44 |
