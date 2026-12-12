# Abschlussarbeit – Objektorientierte Analyse und Design (OOAD)

## 1. Ziel der Abschlussarbeit

In der Abschlussarbeit entwerfen Sie ein vollständiges, in sich konsistentes **Softwaredesign** für ein realitätsnahes Softwaresystem. Dabei wenden Sie die Methoden, Notationen und Architekturprinzipien aus allen sechs Modulen der Vorlesung durchgängig an – von der Anforderungsanalyse über System- und Komponentendesign bis hin zum Threat Modeling und (bei 6 ECTS) einer prototypischen Implementierung.

> **Wichtigstes Qualitätsmerkmal ist der rote Faden (Traceability):** Anforderungen aus der Analyse müssen im Systemdesign und im Komponentendesign wiederzufinden sein, und genau diese Komponenten, Datenflüsse und Schnittstellen bilden die Grundlage für das Threat Model (und ggf. die Implementierung).

---

## 2. Gruppengröße, Umfang & Abgabeformat

- **Gruppengröße:** 1 bis 3 Personen.
- **Richtwert für den Umfang:** **ca. 15 Seiten pro Person** (1 Person: ca. 15 Seiten, 2 Personen: ca. 30 Seiten, 3 Personen: ca. 45 Seiten).
- **Zählweise:** Deckblatt, Inhalts- und Literaturverzeichnis sowie umfangreiche Code-Listings im Anhang zählen **nicht** zum Seitenumfang. Aussagekräftige Diagramme (UML, C4, DFD, Mockups) im Hauptteil zählen regulär mit, sollten aber stets textlich erläutert und begründet werden.
- **Abgabeformat:** Verpflichtend als **PDF** (bei 6 ECTS zusätzlich als **Git-Repository oder ZIP-Archiv** mit ausführbarem Code).
- **Individuelle Kennzeichnung (bei 2–3 Personen):** In einem kurzen **Autorschafts- und Beitragsverzeichnis** (direkt nach dem Inhaltsverzeichnis) sowie in den Kapitelüberschriften bzw. Fußzeilen muss eindeutig ausgewiesen sein, welche Person für welche Abschnitte hauptverantwortlich ist.

---

## 3. Differenzierung: 5 ECTS vs. 6 ECTS

Die Abschlussarbeit gliedert sich in **fünf inhaltliche Kategorien**. Studierende mit **6 ECTS** bearbeiten **eine Kategorie mehr** als Studierende mit **5 ECTS**:

| Kategorie | Inhalt / Vorlesungsbezug | 5 ECTS | 6 ECTS |
| :--- | :--- | :---: | :---: |
| **1. Analyse (OOA & Übergang OOD)** | Modul 2 (Management Summary, Anforderungen, Use Cases, Szenarien, Aktivitätsdiagramm, Mockups, BDD, Abbott/GRASP) | **Pflicht** | **Pflicht** |
| **2. Systemdesign** | Modul 5 (Qualitätsziele/SLAs, C4, Skalierung/Caching, Sequenzdiagramme, REST-API, Speicherwahl, ggf. KI-Baustein) | **Pflicht** | **Pflicht** |
| **3. Komponentendesign** | Module 1, 3, 4 (OOP, UML-Klassen, SOLID, freie Modul-/Architekturwahl, Patterns, AOP/FP, ADRs) | **Pflicht** | **Pflicht** |
| **4. Threat Model** | Modul 6 (Assets, Threat Actors, DFD mit Trust Boundaries, STRIDE im Doppelpack, DREAD, Guardrails) | **Pflicht** | **Pflicht** |
| **5. Prototypische Implementierung** | Module 1–6 (Lauffähiger Vertikalschnitt ausgewählter Use Cases in Modern Python, Design-Code-Mapping) | *Optional* | **Pflicht** |

> **Hinweis zur Implementierung (6 ECTS):** Für die Umsetzung dürfen **KI-Agents** verwendet werden. Nutzen Sie hierfür gezielt **Spec-Driven Development** in Kombination mit den Agents, sodass die Spezifikation aus Ihrem Design direkt die Implementierung steuert.

---

## 4. Skalierung nach Gruppengröße (Richtwerte)

Die **fachliche Breite** skaliert mit der Gruppengröße:

| Element | 1 Person | 2 Personen | 3 Personen |
| :--- | :--- | :--- | :--- |
| **Fachliche Ausbaustufe** | Kern-System (MVP) | Kern-System + 1 Erweiterungsmodul | Kern-System + 2 Erweiterungsmodule |
| **Fachliche Module / Komponenten (im Detail)** | ca. 1 Modul | 1–2 Module | ca. 2 Module |
| **9-Punkte-Szenarien (Cockburn)** | ca. 2 zentrale Use Cases | ca. 4 zentrale Use Cases | ca. 6 zentrale Use Cases |
| **Detaillierte Sequenzdiagramme** | ca. 2 Abläufe | ca. 3 Abläufe | ca. 4 Abläufe |
| **Architekturentscheidungen (ADRs)** | ca. 3 ADRs | ca. 5 ADRs | ca. 7 ADRs |
| **STRIDE-Bedrohungen (Doppelpack)** | mind. 6 (1 je Buchstabe) | ca. 10 (alle 6 Buchstaben abgedeckt) | ca. 12 (ca. 2 je Buchstabe) |
| **Implementierung (nur 6 ECTS)** | ca. 1 Kern-Use-Case | ca. 2 Use Cases | ca. 3 Use Cases |
