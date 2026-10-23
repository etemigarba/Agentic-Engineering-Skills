# Feasibility Study

**Invocation**: `/feasibility-study`
**Category**: Analysis
**Stage**: 1.3 — Feasibility Study

## Purpose
Produces a technology-specific Feasibility Study covering technical, economic (NPV, IRR, PI, payback, effort estimation, sensitivity), operational, legal and regulatory, and schedule (critical path, float, three-point) feasibility, ending in a weighted verdict with recorded dissent. Use when the user types /feasibility-study or asks for a feasibility assessment, business case appraisal, go/no-go funding instrument, cost-benefit analysis or critical-path schedule check for a software initiative.

## When to Use
- "feasibility study"
- "feasibility analysis"
- "technical feasibility"
- "economic feasibility"
- "business case"

## Inputs
- Validated concept note (from `/concept-note-and-idea-validation`)
- Statement of the Problem (from `/statement-of-the-problem`)
- Organisational constraints and priorities

## Outputs
- `project_documents/analysis/feasibility_study.md` — Feasibility report with:
  - Technical feasibility (architecture, technology, integration, scalability)
  - Economic feasibility (cost model, NPV, IRR, payback, sensitivity)
  - Legal/regulatory feasibility (compliance, data protection, contracts)
  - Operational feasibility (org change, skills, processes, culture)
  - Schedule feasibility (critical path, resource loading, risk buffers)
  - Consolidated risk-adjusted recommendation

## Standards Alignment
- **ISO/IEC/IEEE 12207** — Feasibility assessment process
- **ISO/IEC 25010** — Quality in use characteristics
- **ISO/IEC 27001** — Risk treatment feasibility

## Example Invocation
```
/feasibility-study
```

## Related Skills
- `/statement-of-the-problem` — Prerequisite
- `/concept-note-and-idea-validation` — Prerequisite
- `/proposal-and-technical-blueprint` — Follows if feasible
- `/risk-analysis-and-threat-modelling` — Informs risk assessment