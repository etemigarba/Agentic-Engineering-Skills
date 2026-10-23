# Phase-Gate Design Exit Review

**Invocation**: `/phase-gate-design-exit-review`
**Category**: Design
**Stage**: 2.7 — Phase-Gate Design Exit Review

## Purpose
Conducts an evidence-based, technology-specific Design Exit Review phase gate from the project documents, rating four exit criteria (requirements-to-design traceability, frozen API contracts, instrumented accessibility and performance budgets, current threat model) and issuing a GO, CONDITIONAL GO or NO-GO decision with an action register and sign-off block. Use when the user types /phase-gate-design-exit-review or asks for a design exit review, design gate check, readiness review before implementation or a go/no-go on design.

## When to Use
- "design exit review"
- "design gate"
- "phase gate"
- "design sign-off"
- "stage gate review"

## Inputs
- All Design stage outputs (2.1 through 2.6)
- Requirements specification (from `/requirements-specification`)
- Design Principles exit criteria (from `/design-principles`)

## Outputs
- `project_documents/design/phase_gate_design_exit_review.md` — Exit review record with:
  - Completeness checklist (all design artefacts present)
  - Traceability verification (100% requirements → design, design → test)
  - Threshold compliance (coupling, cohesion, complexity, security, performance)
  - Review evidence (reviewers, findings, resolutions)
  - Risk acceptance register (residual risks with owners)
  - Go/No-Go decision with rationale
  - Sign-off by Design Authority and stakeholders
  - Conditions for Development stage entry

## Standards Alignment
- **ISO/IEC/IEEE 12207** — Stage gate process
- **ISO/IEC/IEEE 29148** — Requirements satisfaction
- **ISO/IEC 25010** — Quality thresholds
- **IEEE 1016** — Design completeness
- **ISO/IEC 27001** — Security design verification

## Example Invocation
```
/phase-gate-design-exit-review
```

## Related Skills
- `/design-documentation-and-review` — Prerequisite
- `/design-principles` — Provides exit criteria thresholds
- All Design skills (2.1–2.5) — Validated by this gate
- `/project-creation-and-structure` — Follows if gate passes