# Debug

**Invocation**: `/debug`
**Category**: Development
**Stage**: 3.7 — Debugging

## Purpose
Runs a hypothesis-driven, standards-based debugging campaign on an existing codebase and records it in an audit-grade report (reproduce, isolate by bisection and delta debugging, diagnose, classify against IEEE 1044 and CWE, write the failing regression test first, fix at root cause, verify, compute bad-fix ratio). Use when the user types /debug or asks to debug defects systematically, find root causes, do forensic debugging, review model-generated code for hidden defects, or produce a debugging record with regression tests.

## When to Use
- "debug"
- "debugging"
- "troubleshooting"
- "root cause analysis"
- "incident response"
- "bug investigation"

## Inputs
- Coding standards (from `/coding-integration-and-debugging-standard`)
- Cross-cutting architecture (from `/cross-cutting-architecture`) — observability
- Incident reports, error logs, user reports
- Production/application access

## Outputs
- Debugging session record with:
  - Problem statement (symptoms, impact, severity)
  - Reproduction steps (minimal, reliable)
  - Hypothesis list (prioritised by likelihood and impact)
  - Investigation log (queries, traces, logs examined, experiments)
  - Root cause identification (with evidence)
  - Fix implementation (minimal, targeted, tested)
  - Verification (reproduction fails, regression tests pass)
  - Prevention (test added, monitor/alert added, process change)
  - Post-mortem (if production incident)

## Standards Alignment
- **ISO/IEC 25010** — Reliability, maintainability
- **ISO/IEC/IEEE 12207** — Maintenance process
- **ISO/IEC 27001** — Incident management
- **IEEE 1044** — Defect classification

## Example Invocation
```
/debug
```

## Related Skills
- `/coding-integration-and-debugging-standard` — Prerequisite (procedures)
- `/cross-cutting-architecture` — Prerequisite (observability)
- `/verification` — Validates fix correctness
- `/continuous-integration` — Runs regression tests