# Design-Template & Ausarbeitungsleitfaden

## Empfohlene Anteile der Kategorien (Richtwerte)

Basis: **ca. 15 Seiten pro Person** (exkl. Deckblatt, Verzeichnisse und Code-Anhang).

| Kapitel / Kategorie | Anteil (5 ECTS) | Anteil (6 ECTS) |
| :--- | :---: | :---: |
| **1. Analyse (inkl. Management Summary, OOA & Übergang OOD)** | ~25–30 % | ~20–25 % |
| **2. Systemdesign** | ~25 % | ~20 % |
| **3. Komponentendesign (OOP & Modularisierung)** | ~25 % | ~20 % |
| **4. Threat Model** | ~20 % | ~15–20 % |
| **5. Prototypische Implementierung** *(nur 6 ECTS)* | – | ~15–20 % + Code-Repo |
| **Gesamt (Hauptteil)** | **100 %** | **100 %** |

---

## 0. Vorspann (zählt nicht zum Seitenumfang)

- **Deckblatt:** Titel des Systems, gewähltes Thema, Namen & Matrikelnummern, ECTS-Zuordnung je Person (5 oder 6 ECTS), Vorlesung, Semester, Abgabedatum.
- **Inhaltsverzeichnis** (sowie ggf. Literaturverzeichnis im Anhang).
- **Autorschafts- und Beitragsverzeichnis (bei 2–3 Personen Pflicht):**

```markdown
| Kapitel / Abschnitt | Hauptverantwortlich | Mitwirkung / Review |
| :--- | :--- | :--- |
| 1.1 – 1.4 Analyse (Kern) | Person A | Person B |
| 1.5 – 1.7 Mockups, BDD, OOA→OOD | Person B | Person A |
| ... | ... | ... |
```

---

## Kategorie 1: Analyse (OOA & Übergang zum Design)
*Vorlesungsbezug: Modul 2*

### 1.1 Management Summary, Projektkontext & Scope-Abgrenzung
- **Management Summary (ca. 0,5–1 Seite, zählt regulär zum Seitenumfang):** Kompakte Zusammenfassung der Problemstellung, der gewählten Architektur, der zentralen Sicherheitsmaßnahmen und (bei 6 ECTS) des implementierten Vertikalschnitts.
- Kurze Beschreibung der fachlichen Problemstellung (Lastenheft-Perspektive) und der konkreten Systemlösung (Pflichtenheft-Perspektive).
- Explizite **In-Scope / Out-of-Scope-Tabelle** (passend zur Gruppengröße: MVP vs. Erweiterungsmodule).

### 1.2 Akteure, Rollen & Berechtigungsüberblick
- Tabellarische Übersicht aller menschlichen Akteure und externen Nachbarsysteme (Primär- vs. Sekundärakteure) inkl. Zielen und groben Berechtigungen.

### 1.3 Funktionale Anforderungen & UML Use-Case-Diagramm
- **UML Use-Case-Diagramm** mit Systemgrenze, Akteuren sowie sinnvollem Einsatz von `<<include>>` und `<<extend>>`.
- Nummerierte Liste der funktionalen Anforderungen (`FA-01`, `FA-02`, …) zur späteren Referenzierung (Traceability).

### 1.4 Detaillierte Use-Case-Spezifikation & Ablaufmodellierung
- Ausarbeitung zentraler Use Cases im **9-Punkte-Szenario-Format nach Cockburn**:

```markdown
| Feld | Inhalt |
| :--- | :--- |
| **1. Use Case ID & Name** | UC-01: ... |
| **2. Kurzbeschreibung** | ... |
| **3. Akteure** | Primär: ... / Sekundär: ... |
| **4. Vorbedingungen** | ... |
| **5. Nachbedingungen (Erfolg)** | ... |
| **6. Auslöser (Trigger)** | ... |
| **7. Hauptablauf (Standardfall)** | 1. ... 2. ... 3. ... |
| **8. Alternativ- & Fehlerabläufe** | 3a. ... 4b. ... |
| **9. Besondere Anforderungen / Geschäftsregeln** | Latenz < 500 ms, Idempotenz, ... |
```

- **UML-Aktivitätsdiagramm** für einen zentralen Geschäftsprozess, das den konkreten Ablauf Schritt für Schritt abbildet:
  - Start- und Endknoten, einzelne Aktivitätsschritte (Aktionen),
  - **Entscheidungsknoten** (Rauten mit `[Bedingung]`) für reguläre Verzweigungen und **Fehler-/Abbruchpfade** (z. B. Validierungsfehler, Ablehnung, Timeout),
  - klare Zuordnung der Schritte zu den beteiligten Akteuren bzw. Systembereichen (z. B. durch nebeneinanderliegende Verantwortlichkeits-Spalten für *Nutzer:in*, *System* und *externes Nachbarsystem*),
  - optional parallele Abläufe (Fork/Join-Balken), falls mehrere Schritte gleichzeitig stattfinden.

### 1.5 UI-Mockups & Fehlervermeidung (Poka-Yoke)
- Aussagekräftige **UI-Wireframes / Mockups** der wichtigsten Masken.
- Kurze Begründung, wie durch **Poka-Yoke-Prinzipien** (z. B. Validierungen, eindeutige Zustandsanzeigen, Bestätigungsdialoge, deaktivierte Aktionen) Bedienfehler bereits an der Oberfläche verhindert werden.

### 1.6 User Stories & BDD-Akzeptanzkriterien (Gherkin)
- Zentrale **User Stories** (*„Als [Rolle] möchte ich [Funktion], damit [Nutzen].“*).
- Konkrete **Gherkin-Szenarien** (`Feature`, `Scenario`, `Given`, `When`, `Then`) inkl. Fehler-/Randfällen.

### 1.7 Systematischer Übergang OOA → OOD
- Anwendung der **Abbott-Methode** (Substantive → Klassen/Attribute, Verben → Operationen) auf einen Kern-Use-Case.
- Klassifikation der gefundenen Domänenkonzepte in **Entity**, **Value Object** und **Domain Service**.
- Zuordnung von Verantwortlichkeiten mittels **GRASP Information Expert** in einer **OOA-zu-OOD-Matrix** (welches Analyse-Artefakt mündet in welche Klasse/Methode?).

---

## Kategorie 2: Systemdesign
*Vorlesungsbezug: Modul 5*

### 2.1 Qualitätsziele, SLAs & Lastabschätzung
- Priorisierte **nicht-funktionale Anforderungen (`NFA-01`, …)** (z. B. Verfügbarkeit, Latenz, Skalierbarkeit, Konsistenz, Datenschutz).
- Konkrete **SLA-Rechnung** (z. B. Ausfallzeitbudget pro Jahr/Monat) und **Lastabschätzung** (Nutzerzahlen, Requests/Sekunde im Normal- und Peak-Betrieb, Datenvolumen).

### 2.2 C4-Modell (Kontext & Container)
- **C4 Level 1 – Systemkontextdiagramm:** Das eigene System als Blackbox mit Benutzergruppen und externen Nachbarsystemen.
- **C4 Level 2 – Container-Diagramm:** Zerlegung in deploybare Einheiten (z. B. Client, API-Gateway/Load Balancer, Backend-Services, Datenbank, Cache, Message Queue, Worker, Object Storage, KI-Service) inkl. Protokollen/Technologien.

### 2.3 Skalierungsarchitektur (Stufe 3/4) & Caching-Strategie
- Entwurf einer direkt produktionsfähigen, skalierbaren Zielarchitektur auf **Stufe 3 oder 4** (Containerisierung & horizontale Skalierung hinter Load Balancer, Caching mit Redis, Entkopplung über Message Queue und asynchrone Worker – je nach Lastprofil des Themas).
- Beschreibung der **Caching-Strategie** (z. B. Cache-Aside, TTL, Cache-Invalidierung bei Schreiboperationen).

### 2.4 Zentrale Abläufe als Sequenzdiagramme
- Darstellung der wichtigsten systemübergreifenden Abläufe als **UML-Sequenzdiagramme** (z. B. Lese-/Schreibpfade, Cache-Zugriffe, asynchrone Verarbeitung, Fehler- und Retry-Verhalten).

### 2.5 REST-API-Spezifikation
- Übersicht der wichtigsten REST-Endpunkte (Methode, Pfad, Zweck, Authentifizierung, Statuscodes) sowie exemplarische Detail-Spezifikation (JSON Request/Response, Fehlerformat, Einsatz von **`Idempotency-Key`** bei schreibenden/kritischen Operationen).

### 2.6 Datenhaltung & Speicheralternativen
- Vergleich geeigneter Speichertechnologien (z. B. Relational, NoSQL, Cache, Object Storage) anhand der Zugriffs- und Konsistenzmuster des Systems und begründete Auswahl.

### 2.7 KI-Baustein / AI-Inference-Service *(falls im Thema enthalten)*
- Einbindung eines AI-Inference-/Agent-Services inkl. Latenz-/Kostenkontrolle, Timeout, Caching und deterministischem Fallback bei Nichtverfügbarkeit oder niedriger Konfidenz.

---

## Kategorie 3: Komponentendesign (OOP & Modul-/Architekturstruktur)
*Vorlesungsbezug: Module 1, 3 und 4*

> **Gestaltungsfreiheit beim Modulaufbau:** Wie Sie Ihre Anwendung intern in Module, Pakete oder Schichten strukturieren (z. B. fachlicher Schnitt nach Bounded Contexts, Hexagonale Architektur / Ports & Adapters, klassische Schichtenarchitektur oder eine andere begründete Paketstruktur), ist **Ihnen freigestellt**. Entscheidend sind ein sauberes objektorientiertes Design (OOP), hohe Kohäsion, lose Kopplung, keine zirkulären Abhängigkeiten und eine nachvollziehbare Begründung Ihrer Strukturwahl.

### 3.1 Modul- & Architekturstruktur
- Zerlegung der Anwendung in kohärente fachliche/technische Module.
- Paket- bzw. Komponentendiagramm mit Abhängigkeitsrichtungen (hohe Kohäsion, lose Kopplung, keine zirkulären Abhängigkeiten).
- Kurze Begründung des gewählten Architekturstils (z. B. Trennung von Domänenlogik und Infrastruktur über Interfaces, Ports & Adapters, Dependency Injection oder Schichtung).

### 3.2 Objektorientiertes Design (OOP) & UML-Klassendiagramm
- Detailliertes **UML-Klassendiagramm** der zentralen Komponenten:
  - **Objektorientierte Modellierung:** Klassen, Objekte, Kapselung / Information Hiding, Vererbung vs. **Composition over Inheritance**, Polymorphie über Interfaces/`Protocol`.
  - **UML-Notation:** Assoziation, Aggregation, Komposition, Vererbung/Realisierung, Multiplizitäten, Attributtypen und Sichtbarkeiten.
  - **Entwurfsprinzipien:** **SOLID**, **„Fail early, fail fast“** (Guard Clauses, Validierung), unveränderliche Value Objects (z. B. `Geldbetrag` in Cent) und Domänen-Invarianten.

### 3.3 Querschneidende Belange (AOP), Entwurfsmuster & Funktionale Anteile
- **AOP / Cross-Cutting Concerns:** Modellierung (z. B. mit `<<aspect>>`) und Einbindung querschneidender Belange (wie Audit-Logging, Retry, Caching oder Autorisierung) als Decorators/Middleware.
- **Entwurfsmuster (GoF):** Sinnvoller Einsatz relevanter Muster aus der Vorlesung (z. B. **Strategy**, **Factory**, **Observer / EventBus**).
- **Funktionale Programmierung:** Identifikation passender Bereiche für **Pure Functions**, **Immutability** oder **Daten-Pipelines** (z. B. Tarif-/Preisberechnung, Reporting, Validierungsketten).

### 3.4 Architekturentscheidungen (ADRs)
- Dokumentation der wichtigsten Entwurfsentscheidungen im kompakten **ADR-Format**:

```markdown
### ADR-01: [Titel der Entscheidung]
- **Kontext:** Welche technische oder fachliche Fragestellung liegt vor?
- **Betrachtete Optionen:** Option A, Option B, Option C
- **Entscheidung:** Gewählte Option + knappe, objektive Begründung
- **Konsequenzen (Trade-offs):** Vorteile, Nachteile / Risiken und Gegenmaßnahmen
```

---

## Kategorie 4: Threat Model & Security by Design
*Vorlesungsbezug: Modul 6*

### 4.1 Schutzziele, Assets & Threat Actors
- Identifikation der wichtigsten **Assets** (z. B. Gesundheits-/Zahlungsdaten, Noten, API-Keys, Zählerstände, Systemverfügbarkeit) und ihrer Schutzziele (Vertraulichkeit, Integrität, Verfügbarkeit, Nachvollziehbarkeit).
- **Threat Actor Profiling:** Relevante Angreifertypen (z. B. opportunistischer Angreifer, betrügerischer Endnutzer, Insider, automatisierte Bots) inkl. Motivation und Fähigkeiten.

### 4.2 Datenflussdiagramm (DFD) mit Trust Boundaries
- Ein zum C4-Container-Diagramm konsistentes **Datenflussdiagramm (DFD)** mit External Entities, Prozessen, Data Stores, nummerierten Datenflüssen (`DF-01`, `DF-02`, …) und klar eingezeichneten **Trust Boundaries**.

### 4.3 Systematische STRIDE-Analyse im Doppelpack
- Analyse über alle 6 STRIDE-Kategorien (**S**poofing, **T**ampering, **R**epudiation, **I**nformation Disclosure, **D**enial of Service, **E**levation of Privilege) – jeweils **im Doppelpack (konkretes Angriffsszenario am eigenen DFD + konkrete Gegenmaßnahme)**:

```markdown
| ID | DFD-Element / Grenze | STRIDE | Konkretes Bedrohungsszenario | Gegenmaßnahme (Security by Design) |
| :-: | :--- | :---: | :--- | :--- |
| T-01 | DF-03 (API-Gateway) | **S** | ... | OIDC/JWT mit Signaturprüfung, kurze TTL, ... |
```

### 4.4 Risikobewertung & Priorisierung (DREAD)
- Bewertung der identifizierten Bedrohungen mittels **DREAD** (**D**amage, **R**eproducibility, **E**xploitability, **A**ffected Users, **D**iscoverability) in einer sortierten Risiko-Matrix inkl. Ableitung der wichtigsten Sofortmaßnahmen.

### 4.5 AI-/LLM-Bedrohungen & Security Guardrails *(falls KI-Komponente vorhanden)*
- Analyse KI-spezifischer Risiken (z. B. Prompt Injection, Data Leakage, Halluzination, Token-Exhaustion) sowie konkreter **Security Guardrails** (Input-Validierung, Output-Schema-Prüfung, Least Privilege, Fallback). *(Ohne KI-Baustein stattdessen API-/Secrets-Härtung.)*

---

## Kategorie 5: Prototypische Implementierung *(Pflicht bei 6 ECTS)*
*Vorlesungsbezug: Module 1–6 (Modern Python)*

> **Hinweis:** Diese Kategorie ist für Studierende mit **6 ECTS verpflichtend** und für Studierende mit **5 ECTS optional**. Ziel ist ein lauffähiger **Vertikalschnitt** ausgewählter Use Cases, der die Tragfähigkeit Ihres Designs zeigt. **KI-Agents dürfen zur Implementierung eingesetzt werden** – nutzen Sie hierfür **Spec-Driven Development** in Kombination mit den Agents, sodass Ihre Design-Spezifikation direkt als Grundlage für den generierten Code dient.

### 5.1 Abgrenzung des Vertikalschnitts & Design-to-Code-Mapping
- Angabe der implementierten Use Cases aus Kapitel 1 sowie der umgesetzten Komponenten aus Kapitel 3.
- **Traceability-Tabelle:** Zuordnung zwischen Klassen, Schnittstellen, Mustern und Sicherheitsmaßnahmen aus dem Design und den konkreten Python-Dateien im Repository.

### 5.2 Umsetzung & Projektstruktur (Modern Python)
- Saubere, zur eigenen Modulstruktur aus Kapitel 3 passende Package-Struktur ohne zirkuläre Importe inkl. kurzer Startanleitung (`README.md`).
- Umsetzung der zentralen Design-Konzepte in **Modern Python** (Type Hints, `dataclasses`, `Protocol`/Interfaces, OOP-Prinzipien, Entwurfsmuster/AOP und Sicherheitsmaßnahmen aus dem Threat Model).
