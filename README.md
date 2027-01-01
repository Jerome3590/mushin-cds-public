# Mushin Clinical Decision Support (PGx + SMART on FHIR) — Public

> **Boundary notice:** This repository is a **sanitized public repository** built with zero shared Git history from its private core repository. Publicly published prototypes, SMART on FHIR launch flows, peer-reviewed publications, and synthetic API contracts are documented openly; proprietary network drug-interaction scoring, longitudinal risk weighting, clinical ranking logic, EHR tenant credentials, and production serverless IaC remain encapsulated in the private core repository. See [`PATENT_DISCLOSURE_GATE.md`](PATENT_DISCLOSURE_GATE.md) for ongoing disclosure guardrails.

---

## 1. Problem & Impact Summary

Geriatric polypharmacy and drug-gene (pharmacogenomic, PGx) interactions drive preventable adverse drug events (ADEs) and emergency department visits, yet clinicians rarely receive concise, explainable decision support inside routine EHR workflows.

This platform integrates a standards-based **SMART on FHIR R4** launch flow with an **explainable PGx + polypharmacy Clinical Decision Support (CDS)** dashboard—featuring interactive **Care-Continuity What-If** medication comparisons, longitudinal dynamics presets, and verbatim, verifiable evidence citations—while keeping proprietary scoring inside a closed serverless boundary.

**Key outcomes:**
- Standards-aligned **SMART on FHIR R4 / OAuth2 PKCE** launch architecture isolated inside a closed serverless boundary
- Zero-PHI browser-side **Care-Continuity What-If** and temporal dynamics exploration (zero unnecessary patient-date persistence)
- Explainable risk summary bands backed by verbatim, verifiable evidence citations and published peer-reviewed methods (*CTS*, 2026)
- 100% synthetic patient contract fixtures enabling safe third-party validation without Protected Health Information (PHI)

---

## 2. High-Level Architecture & Clinical CDS Workflow

```mermaid
flowchart TD
  subgraph P1["1 · SMART on FHIR R4 Launch & Auth"]
    A1["EHR / Sandbox Launcher<br/>(Patient Context)"] --> A2["OAuth2 / PKCE Gate<br/>(Scoped Read-Only FHIR R4)"]
    A2 --> A3["API Gateway<br/>(Rate Limiting & Strict CORS)"]
  end

  subgraph P2["2 · Clinical Medication & PGx Context"]
    A3 --> B1["Active Medication List &<br/>CPIC PGx Phenotype Context"]
    B1 --> B2["Zero-PHI Browser Controls<br/>(Longitudinal Presets & Date Offsets)"]
  end

  subgraph P3["3 · Black-Box Core Risk Engine (Private Core)"]
    B2 --> C1["Proprietary CDS Risk Engine<br/>(network interaction scoring,<br/>longitudinal weighting & clinical ranking)"]
  end

  subgraph P4["4 · Explainable Point-of-Care CDS Output"]
    C1 --> D1["Risk Summary Band<br/>(Low / Moderate / Elevated)"]
    C1 --> D2["Care-Continuity What-If<br/>(Replace / Swap Medication Delta)"]
    C1 --> D3["Verbatim Citation Drawer<br/>(Traceable Evidence Excerpts)"]
  end

  subgraph P5["5 · Live Prototypes, Publications & QA"]
    D1 --> E1["Published Prototypes &<br/>2026 CTS Research"]
    D2 --> E1
    D3 --> E1
    E1 --> E2["OpenAPI Contract Validation<br/>+ Hygiene Gate (pytest)"]
  end

  style P1 fill:#eef4ff,stroke:#3b5b92
  style P2 fill:#fff6ea,stroke:#c27803
  style P3 fill:#f3f4f6,stroke:#6b7280,stroke-dasharray: 5 5
  style P4 fill:#eefaf4,stroke:#2e7d5b
  style P5 fill:#f5efff,stroke:#6b3fa0
```

*Encapsulated private component:* **Core Risk Engine** (proprietary clinical risk scoring, network drug-interaction weighting, longitudinal risk models, EHR tenant configurations, and production IaC).

---

## 3. Public Stack vs. Private Core Boundary

| Layer | Publicly Documented | Private Core Boundary |
| :--- | :--- | :--- |
| **SMART on FHIR Integration** | Standards-based OAuth2 / PKCE launch pattern, read-only FHIR R4 scope boundary, API throttling & CORS | Live EHR sandbox/production client IDs, redirect configs, tenant tokens, and launch automation scripts |
| **Point-of-Care CDS UI** | Explainable risk summary bands, 5-preset longitudinal dynamics strip, single-row Action Bar (`Replace/Swap`), saved `Care-Continuity What-If` scenarios, zero-PHI browser date calculator | Commercial deployment pipeline, private API backends, and unreleased clinical evaluation workflows |
| **Risk Scoring & Evidence** | Verbatim, verifiable citation contract and published dissertation/journal companion code ([`pgx-analysis`](https://github.com/Jerome3590/pgx-analysis)) | Proprietary commercial scoring formulas, network interaction weighting, ranking heuristics, and challenge submission packages |

---

## 4. Training Tutorials, Live Prototypes & Publications

| Category | Resource | Link / Reference |
| :--- | :--- | :--- |
| **Corporate Overview** | Mushin Solutions LLC | [mushinsolutions.com](https://mushinsolutions.com/) |
| **Live CDS Prototype** | Interactive PGx Risk Assessment Dashboard | [pgx.jerome-dixon.io](https://pgx.jerome-dixon.io/) |
| **Dissertation Web Defense** | Interactive Defense Walkthrough & Slides | [pgx.jerome-dixon.io/23NOV_defense](https://pgx.jerome-dixon.io/23NOV_defense/) |
| **Published Companion Code** | Dissertation Research Repository (`CTS` 2026) | [github.com/Jerome3590/pgx-analysis](https://github.com/Jerome3590/pgx-analysis) |
| **Publications & ORCID** | Complete Bibliography & Journal Covers | [jerome3590.github.io](https://jerome3590.github.io/) |
| **Peer-Reviewed *CTS* Articles** | 2026 *Clinical and Translational Science* Trio | DOIs: `10.1111/cts.70690` · `10.1111/cts.70718` · `10.1111/cts.70697` |

*(Private EHR setup notes, commercial challenge filings, and internal recorded walkthroughs remain strictly inside the private core repository.)*

### 60–90 Second Synthetic Demo Walkthrough

1. Launch the live prototype ([pgx.jerome-dixon.io](https://pgx.jerome-dixon.io/)) on synthetic example inputs or run `python examples/sandbox_demo.py`.
2. Toggle a simulated medication replacement and review the risk-band summary delta plus synthetic citation verification flag.
3. Inspect the OpenAPI contract (`POST /v1/cds/assess`) confirming zero PHI and strict required-field validation (no IDE views, EHR tokens, or private URLs).

---

## 5. General Engineering Trade-offs

- **SMART on FHIR standards layer vs. proprietary EHR plugin:** Reduces integration friction across clinical sites while enforcing strict OAuth2/PKCE boundaries.
- **Zero-PHI client-side What-If previews vs. server-side persistence:** Lets clinicians explore longitudinal timing and medication swaps without storing sensitive dates on backend servers.
- **Closed-boundary scoring service:** Protects proprietary clinical weighting while returning predictable, auditable JSON response schemas.

---

## 6. Sandbox Contract & Quickstart

- **API Contract (I/O only):** [`openapi.yaml`](openapi.yaml) (`POST /v1/cds/assess`)
- **Synthetic Fixture:** [`fixtures/synthetic_sample.json`](fixtures/synthetic_sample.json)
- **Runnable Sandbox Demo:** [`examples/sandbox_demo.py`](examples/sandbox_demo.py)
- **Domain-Agnostic Engineering Sample:** [`examples/resilient_client.py`](examples/resilient_client.py)
- **Automated Hygiene Gate:** [`scripts/hygiene_scan.py`](scripts/hygiene_scan.py) + [`.github/workflows/hygiene-gate.yml`](.github/workflows/hygiene-gate.yml)

```bash
# Run synthetic SMART on FHIR CDS contract demo
python examples/sandbox_demo.py

# Run hygiene leak scanner (must exit 0)
python scripts/hygiene_scan.py

# Run unit & contract tests
pytest -q
```
