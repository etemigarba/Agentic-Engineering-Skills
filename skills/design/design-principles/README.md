# Design Principles

**Invocation**: `/design-principles`
**Category**: Design
**Stage**: 2.1 — Design Principles and Constraints

## Purpose
Produces a technology-specific Design Principles and Constraints reference covering separation of concerns, SOLID, DRY/KISS/YAGNI, measured coupling and cohesion, and cloud-native tenets, each with equations, thresholds, failure catalogue and a reusable prompt box, plus a constraints register and design exit criteria. Use when the user types /design-principles or asks for design principles, architecture doctrine, SOLID or coupling and cohesion thresholds, design constraints or a design standards reference.

## When to Use
- "design principles"
- "design governance"
- "SOLID principles"
- "coupling cohesion"
- "separation of concerns"
- "design standards"
- "architecture principles"

## Inputs
- Requirements specification (from `/requirements-specification`)
- Risk analysis & threat model (from `/risk-analysis-and-threat-modelling`)
- Running case study from `project_documents/`

## Outputs
- `project_documents/design/design_principles_and_constraints.md` — Reference chapter with:
  - Economic justification (defect cost escalation, maintenance share)
  - Five principle families (each: definition, rationale, formal apparatus, techniques, tools, quantified threshold, failure catalogue, standard mapping)
  - Constraints register (principles vs binding constraints with approvers)
  - Five Six-Protocol prompt boxes (one per family)
  - Quantified Design exit gate criteria table
  - Consolidated references

## Standards Alignment
- **ISO/IEC 25010** — Product quality (maintainability, reliability, security)
- **ISO/IEC/IEEE 12207** — Design process
- **ISO/IEC/IEEE 29148** — Requirements-to-design traceability
- **IEEE 1016** — Design description
- **ISO/IEC 27001/27002** — Security by design
- **OWASP Top 10 / ASVS** — Secure design principles

## Key Requirements
- Technology-agnostic (no vendor, language, framework names)
- Every quantitative claim sourced; unsourced claims omitted
- Metrics with measurement methods and tolerance bands
- British orthography, academic/technical register
- Roman numeral enumeration, full-stop terminated entries

## Example Invocation
```
/design-principles
```

## Related Skills
- `/requirements-specification` — Prerequisite
- `/risk-analysis-and-threat-modelling` — Prerequisite
- All subsequent Design skills — Consume these principles
- `/design-documentation-and-review` — Documents adherence
- `/phase-gate-design-exit-review` — Validates against exit criteria