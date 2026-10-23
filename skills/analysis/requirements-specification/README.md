# Requirements Specification

**Invocation**: `/requirements-specification`
**Category**: Analysis
**Stage**: 1.5 — Requirements Specification

## Purpose
Produces a technology-specific, ISO/IEC/IEEE 29148-structured Requirements Specification baseline (stakeholders, elicitation programme, functional and quantified non-functional requirements, data and interface requirements, SRS, traceability matrix, prioritisation and baselining) from the analysis documents. Use when the user types /requirements-specification or asks to write requirements, an SRS, use cases, user stories, NFR thresholds, a traceability matrix or a requirements baseline.

## When to Use
- "requirements specification"
- "requirements engineering"
- "functional requirements"
- "non-functional requirements"
- "acceptance criteria"
- "traceability matrix"

## Inputs
- Statement of the Problem (from `/statement-of-the-problem`)
- Proposal & Technical Blueprint (from `/proposal-and-technical-blueprint`)
- Stakeholder interviews and workshops
- Regulatory and compliance obligations

## Outputs
- `project_documents/analysis/requirements_specification.md` — Requirements spec with:
  - Functional requirements (use cases, user stories, business rules)
  - Non-functional requirements (ISO/IEC 25010 quantified: security, performance, reliability, maintainability, usability)
  - Interface requirements (APIs, UI, data, hardware)
  - Data requirements (entities, attributes, constraints, privacy)
  - Acceptance criteria per requirement (testable, measurable)
  - Traceability matrix (requirement ↔ source ↔ design ↔ test)
  - Prioritisation (MoSCoW, value/complexity)
  - Assumptions, dependencies, constraints register

## Standards Alignment
- **ISO/IEC/IEEE 29148** — Requirements engineering (primary)
- **ISO/IEC 25010** — Quality requirements model
- **ISO/IEC 27001** — Security requirements
- **IEEE 1016** — Design interface requirements
- **OWASP ASVS** — Security verification requirements

## Example Invocation
```
/requirements-specification
```

## Related Skills
- `/statement-of-the-problem` — Prerequisite
- `/proposal-and-technical-blueprint` — Prerequisite
- `/risk-analysis-and-threat-modelling` — Consumes security requirements
- `/design-principles` — Follows; design must satisfy requirements
- `/validation` — Validates requirements are met
- `/verification` — Verifies implementation meets requirements