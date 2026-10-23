# Testing & Quality Assurance

**Invocation**: `/testing-and-quality-assurance`
**Category**: Testing & QA
**Stage**: 5.0 — Testing and Quality Assurance

## Purpose
Produces a codebase-grounded, technology-specific Testing and Quality Assurance document governing five testing activities (A to E) through fifteen quality controls (QA vs QC, quality plan, GQM metrics, pipeline gates, maturity, independence, master test strategy per ISO/IEC/IEEE 29119, test levels, environments, test data, risk-based prioritisation, defect lifecycle, defect metrics, cost of quality, coverage and test summary). Use when the user types /testing-and-quality-assurance or asks for a test strategy, test plan, QA framework, quality gates, defect management process or a gap analysis of existing tests.

## When to Use
- "test strategy"
- "quality assurance"
- "test planning"
- "test pyramid"
- "quality gates"
- "defect management"

## Inputs
- Requirements specification (from `/requirements-specification`)
- Risk analysis & threat model (from `/risk-analysis-and-threat-modelling`)
- All Development stage outputs

## Outputs
- `project_documents/testing/testing_and_quality_assurance.md` — Test strategy with:
  - Test pyramid definition (unit, integration, contract, E2E, performance, security)
  - Test data strategy (generation, masking, privacy, environments)
  - Quality gates per pipeline stage (entry/exit criteria, thresholds)
  - Defect lifecycle (classification, prioritisation, SLA, root cause)
  - Release criteria (coverage, critical defects, performance, security)
  - Test environment strategy (provisioning, isolation, teardown)
  - Automation strategy (what, when, how, maintenance)
  - Metrics and reporting (dashboards, trends, retrospectives)

## Standards Alignment
- **ISO/IEC/IEEE 29119** — Software testing (primary)
- **IEEE 829** — Test documentation
- **ISO/IEC 25010** — Quality characteristics testing
- **ISO/IEC 27001** — Security testing
- **OWASP ASVS** — Security test requirements

## Example Invocation
```
/testing-and-quality-assurance
```

## Related Skills
- `/risk-analysis-and-threat-modelling` — Prerequisite (risk-based testing)
- `/alpha-testing` — Follows; user acceptance
- `/performance-checks` — Follows; non-functional
- `/security-checks` — Follows; security testing
- `/compliance-to-standards` — Consumes test evidence
- `/validation` — Consumes test results
- `/verification` — Consumes test results