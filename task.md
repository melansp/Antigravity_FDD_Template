# Feature Context: [FEATURE_ID] [FEATURE_NAME]

> **PROTOCOL**: 
> - **Active**: Only ONE feature at a time.
> - **History**: Do NOT delete completed lines. Mark `[x]` and add `<br>_Analysis: ..._` if needed.
> - **Archival**: [DEVOPS] will move this file to `docs/archive/` when the feature is released.

## 1. Design & Plan ([ARCHITECT])
- [ ] **Analyze Requirements**: Read User Story in Backlog.
- [ ] **Create Plan**: Write `docs/specs/[feature_id]_plan.md`.
- [ ] **Review**: Get User Validation on the Plan.

## 2. Implementation ([CODER])
- [ ] **Scaffold**: Create files/interfaces defined in Plan.
- [ ] **Logic**: Implement core functionality.
- [ ] **UI/Polish**: Apply styles (if applicable).
- [ ] **Self-Review**: Run lint/build locally.

## 3. Verification ([QA])
- [ ] **Test**: Verify against Acceptance Criteria.
- [ ] **Report**: Write `docs/reports/[feature_id]_report.md`.
- [ ] **Gate**: If failure, add new task below: `[ ] [CODER] Fix: ...`
- [ ] **Close**: Mark feature as Done in Backlog.
