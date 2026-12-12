# Themenkatalog für die Abschlussarbeit

Wählen Sie **eines der fünf folgenden Themen** aus. Alle Themen sind so konzipiert, dass sie alle Module der Vorlesung (OOA, OOD, Modularisierung/Hexagonale Architektur, Patterns/AOP/FP, Systemdesign inkl. Skalierung & KI-Baustein sowie Threat Modeling) abdecken und sich sauber für **1, 2 oder 3 Personen** skalieren lassen.

> **Eigenes Thema:** Ein eigenes Thema aus Beruf, Praxisprojekt oder persönlichem Interesse ist nach kurzer vorheriger Abstimmung mit dem Dozenten möglich, sofern es eine vergleichbare fachliche, architektonische und sicherheitstechnische Tiefe bietet.

---

## Übersicht der Themen

| Nr. | Projektname | Domäne | Besonderer Reiz |
| :-: | :--- | :--- | :--- |
| **1** | **VoltShare** | E-Mobilität & Smart Energy | IoT-Schnittstellen, dynamische Tarife, Lade-Peak-Skalierung, Zahlungs- & Hardware-Sicherheit |
| **2** | **MediTriage** | Digital Health & Telemedizin | Sensible Gesundheitsdaten, KI-Symptom-Assistent mit Guardrails, strenge Rollen & DSGVO |
| **3** | **FoodBridge** | Smart Logistics & Nachhaltigkeit | Zeitkritische Matching-Logik, Event-driven Architektur, Kühlketten-/Manipulationsschutz |
| **4** | **SafeCampus** | EdTech & Hochschulbetrieb | Extreme Lastspitzen (Anmeldesturm), Idempotenz, Rollen/Rechte (Noten- & Laborintegrität) |
| **5** | **ClaimFlow** | InsurTech & Schadensregulierung | Klare Finanz-/Zustandslogik, asynchrone KI-Belegprüfung, Audit-Logging & Betrugsabwehr |

---

## Thema 1: „VoltShare“ – Plattform für geteilte E-Ladeinfrastruktur & dynamisches Lastmanagement

### Ausgangssituation & Zielbild
Private Wallbox-Besitzer:innen, Arbeitgeber und kleine Parkhausbetreiber möchten ihre ungenutzten E-Auto-Ladepunkte zeitweise öffentlich zugänglich machen. **VoltShare** vermittelt Ladepunkte, steuert Ladevorgänge über eine zentrale Plattform, berechnet dynamische Preise (z. B. abhängig von Tageszeit, Ökostrom-Anteil und Auslastung) und rechnet minutengenau bzw. kWh-genau ab.

### Skalierung nach Gruppengröße
- **Kern-System (MVP – 1 Person):**
  - Verwaltung von Ladepunkten (Standort, Steckertyp, Leistung, Verfügbarkeitszeitfenster) und Fahrer:innen-Konten.
  - Suche & Buchung/Reservierung eines Ladepunkts sowie Starten/Beenden eines Ladevorgangs (mit Status-Übergängen und Abrechnungsberechnung).
- **Erweiterungsmodul A (+1 Person → 2 Personen):**
  - **Dynamisches Tarif- & Lastmanagement:** Preisstrategien (zeitbasiert, börsenstrompreisbasiert, Stammkunden-Tarif) sowie Lastdrosselung bei Netzengpässen (z. B. mehrere Wallboxen an einem Hausanschluss).
- **Erweiterungsmodul B (+1 Person → 3 Personen):**
  - **KI-gestützte Auslastungsprognose & Ladeempfehlung:** Asynchroner Prediction-Service, der freie Ladefenster prognostiziert und bei belegter Station Alternativen in der Nähe vorschlägt, inkl. Event-Benachrichtigung bei Ladeabbruch oder Blockiergebühr.

### Schwerpunkte für Systemdesign & Threat Modeling
- **Systemdesign:** Hohe Lese-Last bei Kartensuche (Geo-Caching/Redis), strikte Idempotenz bei Start/Stop-Kommandos und Abrechnung (`Idempotency-Key`), asynchrone Verarbeitung von Zählerstand-Events (Message Queue), SLA für Ladefreigabe (z. B. 99,9 %).
- **Threat Modeling:** Manipulation von kWh-Messwerten (Tampering), unbefugtes Starten fremder Ladevorgänge (Spoofing / Elevation of Privilege), DoS auf Ladepunkt-Freigabe, Offenlegung von Bewegungsprofilen (Information Disclosure).

---

## Thema 2: „MediTriage“ – Telemedizinische Ersteinschätzung & Terminvermittlung mit KI-Assistent

### Ausgangssituation & Zielbild
Hausarztpraxen und Bereitschaftsdienste sind telefonisch oft überlastet. **MediTriage** ermöglicht Patient:innen, ihre Symptome strukturiert (über geführten Fragebogen + optionalen KI-Vorab-Assistenten) zu erfassen. Das System ordnet eine Dringlichkeitsstufe (Triage-Kategorie) zu, warnt bei akuten Notfällen sofort („112 rufen“) und vermittelt passende Vor-Ort- oder Videosprechstunden-Termine bei teilnehmenden Praxen.

### Skalierung nach Gruppengröße
- **Kern-System (MVP – 1 Person):**
  - Geführte Symptomerfassung, regelbasierte Dringlichkeits-Einstufung (inkl. Red-Flag-Notfallerkennung) und Terminbuchung bei Praxen.
  - Rollen: Patient:in, Praxisteam (MFA/Ärzt:in).
- **Erweiterungsmodul A (+1 Person → 2 Personen):**
  - **KI-Symptom-Assistent & Zusammenfassung für Ärzt:innen:** Ein LLM-basierter Service strukturiert Freitext-Angaben der Patient:innen in eine kompakte ärztliche Kurzanamnese – mit strikten Guardrails (keine Diagnose, sofortiger Eskalations-Fallback bei Red Flags).
- **Erweiterungsmodul B (+1 Person → 3 Personen):**
  - **Videosprechstunden-Koordination & Rezept-/Folgetermin-Workflow:** Warteraum-Management, Benachrichtigungen bei Verspätungen sowie sichere Übergabe von Behandlungsnotizen an externe Praxisverwaltungssysteme (PVS-Adapter).

### Schwerpunkte für Systemdesign & Threat Modeling
- **Systemdesign:** Strikte Trennung von synchronem Notfall-Check (niedrige Latenz, deterministisch, ohne LLM-Abhängigkeit) und asynchroner KI-Zusammenfassung (Queue + Timeout + Fallback), Verschlüsselung at rest/in transit, Verfügbarkeits-SLA während Sprechstundenzeiten.
- **Threat Modeling:** Hochsensible Gesundheitsdaten (Art. 9 DSGVO -> Information Disclosure), Prompt Injection gegen den KI-Assistenten (z. B. Umgehung der Notfall-Warnung oder Extraktion fremder Patientendaten), unberechtigte Einsicht durch falsche Praxis (Elevation of Privilege), fehlende Nachweisbarkeit von Triage-Entscheidungen (Repudiation).

---

## Thema 3: „FoodBridge“ – B2B-Plattform zur Rettung & Umverteilung von Lebensmittelüberschüssen

### Ausgangssituation & Zielbild
Supermärkte, Bäckereien und Großküchen haben täglich einwandfreie Lebensmittel mit kurzem Mindesthaltbarkeitsdatum (MHD) übrig, während soziale Einrichtungen (Tafeln, Kantinen) und Zweitverwerter Bedarf haben. **FoodBridge** vernetzt Spenderbetriebe, Abnehmer und freiwillige bzw. gewerbliche Kuriere in Echtzeit, koordiniert zeitkritische Abholfenster und dokumentiert Kühlkette sowie Spendenbelege.

### Skalierung nach Gruppengröße
- **Kern-System (MVP – 1 Person):**
  - Erfassung von Lebensmittel-Chargen (Kategorie, Menge, MHD, Kühlpflicht, Abholfenster) durch Spenderbetriebe.
  - Matching/Reservierung durch Abnehmer und Übergabe-Bestätigung (inkl. Statuswechsel bis zur Abholung).
- **Erweiterungsmodul A (+1 Person → 2 Personen):**
  - **Kurier- & Routen-Koordination mit Kühlketten-Überwachung:** Zuweisung von Abholaufträgen an Kuriere, Erfassung von Temperatur-Checkpoints und automatische Eskalation/Stornierung bei drohendem Ablauf des Abholfensters oder Kühlkettenbruch.
- **Erweiterungsmodul B (+1 Person → 3 Personen):**
  - **Impact-Reporting, Spendenquittungen & KI-Überschuss-Prognose:** Automatische Erstellung steuerfähiger Spendenbescheinigungen (CO₂- und Warenwert-Bilanz) sowie KI-gestützte Prognose wiederkehrender Überschüsse zur proaktiven Kapazitätsplanung.

### Schwerpunkte für Systemdesign & Threat Modeling
- **Systemdesign:** Starke Zeitfenster-Spitzen (z. B. 18:00–20:00 Uhr kurz vor Ladenschluss), Nebenläufigkeit bei begrenzten Chargen (keine Doppelreservierung -> Optimistic Locking / Idempotency), Event-driven Benachrichtigungen (Observer/EventBus + Queue), Geo-Suche mit Cache.
- **Threat Modeling:** Falsche MHD- oder Kühlkettenangaben (Tampering -> Gesundheitsrisiko), systematische Ausnutzung/Horten durch unberechtigte Accounts (Spoofing / DoS gegen bedürftige Abnehmer), Fälschung von Spendenquittungen (Repudiation / Tampering).

---

## Thema 4: „SafeCampus“ – Prüfungs-, Raum- und Laborverwaltungsplattform mit KI-Betreuungsassistenz

### Ausgangssituation & Zielbild
Hochschulen kämpfen regelmäßig mit überlasteten Anmeldeportalen („Anmeldesturm“ um 08:00 Uhr), unübersichtlicher Laborplatz-Vergabe und hohem Betreuungsaufwand bei Prüfungsordnungsfragen. **SafeCampus** vereint Prüfungs- und Laboranmeldung (inkl. Sicherheitsunterweisungs-Nachweis), Raum-/Kapazitätsplanung und einen regelkonformen KI-Assistenten für Prüfungsordnungsfragen.

### Skalierung nach Gruppengröße
- **Kern-System (MVP – 1 Person):**
  - Verwaltung von Modulen, Prüfungsterminen, Kapazitäten und verbindlichen An-/Abmeldungen (inkl. Fristen- und Vorbedingungsprüfung).
  - Rollen: Studierende, Dozierende, Prüfungsamt.
- **Erweiterungsmodul A (+1 Person → 2 Personen):**
  - **Labor- & Sicherheitsunterweisungs-Management:** Buchung von Laborplätzen nur bei gültigem Sicherheitszertifikat, Wartelisten-Nachrückverfahren (automatische Vergabe bei Absage) und Raumkonflikt-Prüfung.
- **Erweiterungsmodul B (+1 Person → 3 Personen):**
  - **Notenverbuchung & KI-Prüfungsordnungs-Assistent:** Vier-Augen-Freigabeprozess für Noten (revisionssicher) sowie ein RAG-/KI-Assistent, der Fragen zur Prüfungsordnung mit Quellenangabe beantwortet (ohne verbindliche Rechtsauskunft zu ersetzen).

### Schwerpunkte für Systemdesign & Threat Modeling
- **Systemdesign:** Extreme Lastspitzen bei Anmeldestart (5-Stufen-Skalierung: Load Balancer, Redis-Cache für Modulkatalog, Queue-basiertes Waiting-Room/Anmelde-Handling, Idempotency-Key gegen Doppelklicks), Konsistenz bei begrenzten Laborplätzen.
- **Threat Modeling:** Unbefugte Notenmanipulation (Tampering / Elevation of Privilege), Umgehung der Sicherheitsunterweisung, Bot-Angriffe beim Anmeldestart (Denial of Service), Abstreiten einer fristgerechten Abmeldung (Repudiation -> signierte Quittungen/Audit-Log), Prompt Injection im Prüfungsordnungs-Assistenten.

---

## Thema 5: „ClaimFlow“ – Automatisierte Schadensmeldung & -regulierung mit KI-Belegprüfung

### Ausgangssituation & Zielbild
Bei Sachversicherungen (z. B. Fahrrad-, Elektronik- oder Hausratschäden) dauert die Bearbeitung einfacher Kleinschäden oft Wochen, während komplexe Fälle Experten erfordern. **ClaimFlow** ermöglicht Versicherten die digitale Schadensmeldung inkl. Foto- und Beleg-Upload. Ein automatisierter Workflow prüft Deckungsumfang und Plausibilität (u. a. mittels KI-Dokumenten-/Bildanalyse), reguliert eindeutige Kleinschäden automatisch und eskaliert unklare oder betrugsverdächtige Fälle an Sachbearbeiter:innen.

### Skalierung nach Gruppengröße
- **Kern-System (MVP – 1 Person):**
  - Policen- und Schadensfall-Verwaltung (Meldung, Statusautomat: *Gemeldet → Geprüft → Genehmigt/Abgelehnt → Ausgezahlt*), Deckungsprüfung (Selbstbeteiligung, Höchstgrenze) und Auszahlungsberechnung.
- **Erweiterungsmodul A (+1 Person → 2 Personen):**
  - **Asynchrone KI-Beleg- & Bildprüfung + Regel-Engine:** Extraktion von Rechnungsbeträgen und Schadenstyp aus Uploads über einen externen AI-Inference-Service (inkl. Konfidenzschwelle, Fallback auf manuelle Prüfung bei Unsicherheit) sowie konfigurierbare Betrugs-Heuristiken.
- **Erweiterungsmodul B (+1 Person → 3 Personen):**
  - **Gutachter-Portal & Revisionssichere Auszahlungsabwicklung:** Einbindung externer Gutachter:innen für Großschäden, Vier-Augen-Prinzip ab einem Schwellenwert, idempotente Zahlungsanweisung an ein externes Banking-System und lückenloses Audit-Trail.

### Schwerpunkte für Systemdesign & Threat Modeling
- **Systemdesign:** Entkopplung von Datei-Upload (Object Storage + Pre-Signed URLs) und asynchroner KI-Analyse (Message Queue + Worker + Retry/Dead-Letter-Queue), strikte Idempotenz bei Auszahlungen (`Idempotency-Key`), hohe Anforderungen an Datenintegrität und Nachvollziehbarkeit.
- **Threat Modeling:** Gefälschte Rechnungen / KI-generierte Schadensfotos (Tampering / Spoofing), doppelte Auszahlungsanforderung (Replay / Race Condition), Malware im Dokumenten-Upload, Manipulation der KI-Auswertung durch versteckte Anweisungen in PDFs (Indirect Prompt Injection), unberechtigte Genehmigung eigener Schäden (Elevation of Privilege / Insider Threat).
