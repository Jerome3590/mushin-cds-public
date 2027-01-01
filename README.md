        # Mushin Clinical Decision Support — Public Showcase

        > **Boundary notice:** This repository is a **sanitized public-ready showcase** built with zero shared Git history from its private core repository. All fixtures are 100% synthetic, and proprietary algorithms are abstracted as a labeled black box. See [`PATENT_DISCLOSURE_GATE.md`](PATENT_DISCLOSURE_GATE.md) before flipping visibility to Public.

        ---

        ## 1. Problem & Impact Summary

        Geriatric polypharmacy and drug-gene interactions drive preventable adverse drug events and emergency visits, yet clinicians lack concise, explainable point-of-care decision support integrated cleanly into EHR workflows. This platform surfaces concise, evidence-grounded risk summaries and safer alternative prompts directly through a standards-based FHIR launch flow.

        **Key outcomes:**
        - Standards-aligned SMART on FHIR launch workflow isolated inside a closed serverless boundary
- Explainable risk summary cards with verbatim, verifiable literature citations
- Zero-PHI synthetic sandbox for safe demonstration and third-party contract validation

        ---

        ## 2. High-Level Architecture (Black-Box View)

        ```mermaid
        flowchart LR
  EHR["EHR / Sandbox App<br/>(SMART on FHIR Launch)"] --> AUTH["OAuth2 / PKCE Gate<br/>(Rate-Limited)"]
  AUTH --> API["API Gateway<br/>(Strict CORS)"]
  API --> ENG["Black-Box:<br/>Core Risk Engine"]
  ENG --> OUT["Explainable Risk Summary<br/>& Verifiable Citations"]
        ```

        *Encapsulated private component:* **Core Risk Engine (network drug-interaction scoring, longitudinal risk weighting, and clinical ranking logic)**.

        ---

        ## 3. 60–90 Second Demo Walkthrough (Synthetic Data)

        1. Launch the synthetic patient profile in the interactive decision-support viewer.
2. Toggle a simulated medication swap and observe updated risk summary bands.
3. Open a citation drawer showing synthetic reference excerpts (no IDE, raw tokens, or EHR tenant URLs).

        *(Screen recordings and screenshots added here must use synthetic data only, skipping IDE views, config files, and raw payload/header tabs.)*

        ---

        ## 4. General Engineering Trade-offs

        - **SMART on FHIR standards layer vs. proprietary EHR plugin:** Reduces integration friction across clinical environments while enforcing OAuth2 security boundaries.
- **Client-side synthetic what-if previews vs. server-side persistence:** Eliminates unnecessary PHI storage for educational and demo sessions.
- **Closed-boundary scoring service:** Protects proprietary interaction-network weighting while exposing predictable JSON inputs and outputs.

        ---

        ## 5. Sandbox Contract & Quickstart

        - **API Contract (I/O only):** [`openapi.yaml`](openapi.yaml)
        - **Synthetic Fixture:** [`fixtures/synthetic_sample.json`](fixtures/synthetic_sample.json)
        - **Runnable Sandbox Demo:** [`examples/sandbox_demo.py`](examples/sandbox_demo.py)
        - **Domain-Agnostic Engineering Sample:** [`examples/resilient_client.py`](examples/resilient_client.py)
        - **Automated Hygiene Gate:** [`scripts/hygiene_scan.py`](scripts/hygiene_scan.py) + [`.github/workflows/hygiene-gate.yml`](.github/workflows/hygiene-gate.yml)

        ```bash
        # Run synthetic sandbox contract demo
        python examples/sandbox_demo.py

        # Run hygiene leak scanner (must exit 0)
        python scripts/hygiene_scan.py

        # Run unit & contract tests
        pytest -q
        ```
