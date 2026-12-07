# Übungsblatt 6: Threat Modeling (DFD, Trust Boundaries & STRIDE)
**Modul 6: Angreifer-Profile, Datenflussdiagramme (DFD) mit Trust Boundaries, STRIDE-Mapping auf das Design & STRIDE-Schwachstellenanalyse am Code**

---

## Kontext & Problemstellung: Adas „B2B-Bodenlabor & Garantie-Erstattungs-Portal“

Vor dem Launch des neuen **B2B-Bodenlabor- & Garantie-Portals** von *Ada's Botanicals* führen Sie ein systematisches **Threat Modeling** nach den vier Leitfragen von Adam Shostack durch:
1. Im Portal können Unternehmenskunden vertrauliche **Boden- & Wasseranalyse-Gutachten** ihrer Bürostandorte abrufen (`GET /api/v1/soil-reports/{report_id}`).
2. Wenn teure Solitärpflanzen trotz Pflege eingehen, reichen Kunden über `POST /api/v1/warranty-claims` **Garantie-Erstattungsanträge** sowie digitale **Kulanz-Aufschlags-Tokens** ein, die direkt auf das Bankkonto ausgezahlt werden.
3. Ein **KI-Schadensgutachter-Agent** liest die vom Kunden eingereichten Freitext-Schadensbeschreibungen und schlägt automatische Bank-Auszahlungen vor.

---

## Aufgabe 1: Threat Actors, Datenflussdiagramm (DFD) & STRIDE-Mapping

### Teil A: Angreifer-Profile (Threat Actors)
Ordnen Sie den folgenden vier Angreifer-Kategorien jeweils ein konkretes, realistisches Angriffsziel im *Bodenlabor- & Garantie-Portal* zu und bewerten Sie deren Fähigkeiten:
1. **Opportunistischer Kunde / Manipulator (Fraudster)**
2. **Automatisierter API-Scraper / Botnet-Betreiber**
3. **Böswilliger Antragsteller mit KI-Kenntnissen (Prompt Injector)**
4. **Unzufriedener ehemaliger Labor-Mitarbeiter (Insider Threat)**

### Teil B: Datenflussdiagramm (DFD) mit 3 Trust Boundaries
Erstellen Sie ein **Mermaid-Datenflussdiagramm** (`flowchart`), das die vier DFD-Grundelemente (**Externe Entität**, **Prozess**, **Datenspeicher**, **Datenfluss**) nutzt und mindestens **drei explizite Vertrauensgrenzen (Trust Boundaries)** einzeichnet:
1. `Trust Boundary 1: Öffentliches Internet (Untrusted Zone)` – Browser des Antragstellers & eingereichte Schadensberichte.
2. `Trust Boundary 2: Application Tier (VPC App Subnet)` – FastAPI Garantie-Service & KI-Schadensgutachter-Agent.
3. `Trust Boundary 3: Isoliertes Data & Audit Tier (Private Subnet)` – PostgreSQL-Datenbank (Gutachten & Tarif-Tabellen) sowie unveränderlicher WORM-Audit-Log-Speicher.

### Teil C: STRIDE-Mapping auf das Design
Analysieren Sie anhand Ihres DFD aus Teil B (mit Hilfe des **STRIDE-Mappings auf Architekturelemente** aus der Vorlesung), **welche STRIDE-Risiken (S, T, R, I, D, E) welche Bestandteile des Designs betreffen**:
- Ordnen Sie jeder Elementgruppe im DFD (**Externe Entitäten**, **Datenflüsse**, **Prozesse** und **Datenspeicher**) die jeweils relevanten STRIDE-Kategorien zu.
- Benennen Sie für jeden konkreten Design-Bestandteil im Portal *(z. B. Kunden-Browser/Schadenstext, HTTPS-/SQL-Datenflüsse, FastAPI-Service, KI-Schadensgutachter, PostgreSQL-DB, Audit-Log)* mindestens ein passendes Risiko.

---

## Aufgabe 2: STRIDE-Schwachstellenanalyse am verwundbaren Code

Ein Entwickler hat folgenden Prototyp für das Garantie- und Labor-Backend vorgelegt:

```python
# WARNUNG: ABSICHTLICH VERWUNDBARER PROTOTYP-CODE!
@app.post("/api/v1/warranty-claims")
def submit_warranty_claim(request_json: dict):
    # 1. Antragsteller-ID wird ungeprüft aus dem JSON-Body übernommen:
    company_id = request_json["company_id"]
    plant_category = request_json["plant_category"]
    anzahl = request_json["anzahl"]
    # 2. Der Browser schickt den gewünschten Erstattungsbetrag in Cent direkt mit:
    erstattung_cent = request_json["erstattung_cent"]

    try:
        claim_id = db.speichere_auszahlung(company_id, plant_category, anzahl, erstattung_cent)
        # Kein Audit-Log für Auszahlungen vorhanden
        return {"status": "paid", "claim_id": claim_id}
    except Exception:
        # 3. Gibt bei Fehlern den kompletten Stacktrace samt Banking-API-Secret zurück:
        return {"error": traceback.format_exc(), "bank_secret": os.environ["SEPA_API_KEY"]}, 500

@app.get("/api/v1/soil-reports/{report_id}")
def get_soil_report(report_id: int, current_user: AuthenticatedUser):
    # 4. Lädt vertrauliche Laborberichte direkt per numerischer ID ohne Eigentümer-Prüfung
    # und ohne Rate-Limiting:
    return db.lade_laborbericht_nach_id(report_id)
```

Untersuchen Sie den obigen Code systematisch unter allen sechs **STRIDE**-Gesichtspunkten (**S**poofing, **T**ampering, **R**epudiation, **I**nformation Disclosure, **D**enial of Service, **E**levation of Privilege) auf Schwachstellen: Welches Angriffsszenario steckt jeweils im Code, welches Schutzziel wird verletzt und welche technische Gegenmaßnahme verhindert den Angriff?
