# Project 01 Lab Kit — Small Office Network Infrastructure

This is a **build-and-evidence kit**, not a completed project. The topology illustration is a design diagram; it is not a screenshot from Packet Tracer. The evidence folder intentionally contains no fabricated lab screenshots.

## Start here
1. Open `PROJECT_01_LAB_GUIDE.docx` and follow the build sequence.
2. Create the Packet Tracer lab using the device and port map in the guide.
3. Use the sample configurations in `config/`. Replace lab-only secret placeholders before enabling SSH.
4. Complete `TESTING_MATRIX.csv` using actual output from your lab.
5. Capture each required item listed in `EVIDENCE_CHECKLIST.csv`.
6. Fill `portfolio/PROJECT_01_CASE_STUDY_TEMPLATE.md` using real outcomes and export it to PDF.
7. Save your final Packet Tracer file as `SmallOfficeNetwork_Final.pkt`.

## Files
- `PROJECT_01_LAB_GUIDE.docx` — detailed implementation playbook.
- `topology-design.png` — logical design illustration (not lab evidence).
- `IP_ADDRESSING_PLAN.csv` — VLAN and IP plan.
- `TESTING_MATRIX.csv` — test procedures and actual-results columns.
- `EVIDENCE_CHECKLIST.csv` — screenshot/artifact capture checklist.
- `config/` — sample router, switch, and ISP-SIM configurations.
- `portfolio/PROJECT_01_CASE_STUDY_TEMPLATE.md` — copy-ready case-study structure.
- `evidence/` — store genuine screenshots captured from your Packet Tracer lab.

## Important lab scope
All addresses are fictional lab/documentation ranges. `198.51.100.1` is an ISP-SIM loopback for testing only, not the public Internet. Run this lab in Packet Tracer or another isolated environment. Do not connect this configuration to a school, employer, or public network without written authorization and an approved change plan.

## Evidence naming
Use the exact suggested names from `EVIDENCE_CHECKLIST.csv` (E01...E26). Keep original, uncropped screenshots in `evidence/raw/`; use cropped/annotated copies only for the final case-study layout. Never edit CLI output to change results. Mask secrets before sharing.

## Completion rule
A test is `PASS` only when it actually passes and the evidence file is saved. Use `FAIL`, `NOT RUN`, or `BLOCKED` honestly. Never mark the project completed while critical tests or the `.pkt` file are missing.
