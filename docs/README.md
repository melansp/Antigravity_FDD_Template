# Documentation Protocol

This directory contains the artifacts used for Inter-Agent Communication.

## Directory Structure
- **`specs/`**: Implementation Plans and Requirements ([ARCHITECT] Write / [CODER] Read).
- **`reports/`**: Verification Reports and Walkthroughs ([QA] Write / [USER] Read).
- **`archive/`**: Old `task.md` and plans from previous features ([DEVOPS] Managed).

## Workflow
1. [ARCHITECT] writes a plan to `specs/feature_id_plan.md`.
2. [CODER] implements code based on `specs/`.
3. [QA] writes verification results to `reports/feature_id_report.md`.
4. [DEVOPS] archives old files to `archive/` after Feature Close.
