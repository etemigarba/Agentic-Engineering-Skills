# Alpha Testing

**Invocation**: `/alpha-testing`
**Category**: Testing & QA
**Stage**: 5.1 — Alpha Testing

## Purpose
Plans, designs, executes and reports internal alpha testing for security-first, performance-first software (entry-gate check, environment parity and tester independence, risk-based scoping, black-box and white-box test design including MC/DC and mutation testing, exploratory charters, OWASP ASVS and performance verification, automation and flakiness policy, full regression, IEEE 1044 defect management, exit gate and Go/No-Go for beta). Use when the user types /alpha-testing or asks for alpha testing, pre-release test design, boundary-value, decision-table, state-transition or MC/DC test cases, or an alpha test summary report.

## When to Use
- "alpha testing"
- "internal acceptance testing"
- "user acceptance testing"
- "usability testing"
- "internal beta"

## Inputs
- MVP or Production-Ready Application (from `/mvp-build` or `/production-ready-application`)
- Testing strategy (from `/testing-and-quality-assurance`)
- User personas and journey maps
- Internal test users (stakeholders, domain experts, team)

## Outputs
- `project_documents/testing/alpha_testing_report.md` — Alpha test report with:
  - Test participant demographics and selection rationale
  - Test scenarios and scripts (core journeys, edge cases)
  - Functional findings (defects, gaps, workarounds)
  - Usability metrics (task success, time, errors, SUS/NASA-TLX)
  - Performance observations (perceived latency, responsiveness)
  - User feedback (qualitative, feature requests, pain points)
  - Severity-classified defect list with reproduction steps
  - Release readiness assessment (go/no-go for beta/production)
  - Action items for remediation

## Standards Alignment
- **ISO/IEC/IEEE 29119** — Acceptance testing
- **ISO/IEC 25010** — Usability, quality in use
- **IEEE 829** — Test reporting

## Example Invocation
```
/alpha-testing
```

## Related Skills
- `/testing-and-quality-assurance` — Prerequisite
- `/mvp-build` — Prerequisite (what to test)
- `/production-ready-application` — Prerequisite (what to test)
- `/validation` — Consumes alpha results
- `/performance-checks` — Complements with measurements
- `/compliance-to-standards` — Consumes evidence