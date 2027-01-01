# Patent & Public Disclosure Gate — `mushin-cds-public`

**Current visibility posture:** **PUBLIC REPOSITORY** (updated **2027-01-01** with 5-stage SMART on FHIR CDS diagram, public prototype/publication links, and synthetic `/v1/cds/assess` contract).

## Publicly Documented (Standards & Published Research)

- SMART on FHIR R4 / OAuth2 PKCE launch boundary and zero-PHI client-side What-If UI patterns
- Links to live public prototype, dissertation web defense, `pgx-analysis` companion repo, and 2026 *CTS* DOIs
- Sanitized `/v1/cds/assess` OpenAPI contract and 100% synthetic fixture

## Encapsulated Private Core (Must Remain Private)

- **Core Risk Engine** (proprietary clinical risk scoring, network drug-interaction weighting, longitudinal risk models)
- EHR tenant configurations, credentials, commercial challenge packages, production IaC, and private walkthrough recordings

## Pre-Merge Sign-Off Checklist (Required for Every Future PR)

- [x] Verified that `README.md`, `openapi.yaml`, diagrams, and fixtures do **not** disclose proprietary scoring formulas, EHR tenant configs, or PHI.
- [x] Confirmed Core Risk Engine logic remains encapsulated inside the private core repository.
- [x] Verified `python scripts/hygiene_scan.py` exited `0` with zero findings.
- [x] Verified `pytest -q` passed on synthetic fixtures.
- [x] Completed manual fresh-eye check on `git log --stat` and any newly added screenshots/recordings.
