# Patent & Public Disclosure Gate — `mushin-cds-showcase`

**Current visibility posture:** **HOLD PRIVATE** until every box below is reviewed and signed off.

**Reason for hold:** Held PRIVATE pending Phase 5 Patent & Disclosure review for commercial CDS scoring and NIA challenge materials.

## Encapsulated Black Box (Must Remain Private)

- **Core Risk Engine (network drug-interaction scoring, longitudinal risk weighting, and clinical ranking logic)**
- Production infrastructure-as-code, credentials, deployment endpoints, and raw/production datasets live exclusively in the private core repository.

## Pre-Public Sign-Off Checklist

- [ ] Verified that `README.md`, `openapi.yaml`, diagrams, and any demo GIF/video do **not** disclose *how* the novel technical mechanism works (protecting U.S. disclosure clocks and foreign filing rights).
- [ ] Confirmed any novel step is abstracted into a labeled black box or held private until a provisional filing date is locked in.
- [ ] Verified `python scripts/hygiene_scan.py` exited `0` with zero findings.
- [ ] Verified `pytest -q` passed on synthetic fixtures.
- [ ] Completed manual fresh-eye check on `git log --stat` and any embedded screenshots/recordings (no background file paths, env vars, or private URLs).
