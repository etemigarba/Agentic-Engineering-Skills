# Coding, Integration & Debugging Standard

**Invocation**: `/coding-integration-and-debugging-standard`
**Category**: Development
**Stage**: 3.3 — Coding, Integration, and Debugging Standard

## Purpose
Produces a project-specific, technology-specific Coding, Integration and Debugging standard (clean-code rules, governed AI-assisted generation, complexity and Halstead control, TDD, incremental integration, debugging methodology and defect taxonomy, performance profiling, OWASP/ASVS secure coding, supply-chain security, code review policy, parallel-agent development) with enforceable gates. Use when the user types /coding-integration-and-debugging-standard or asks for coding standards, a secure development standard, code review policy, debugging and RCA procedure, or rules for AI coding assistants and parallel agents.

## When to Use
- "coding standards"
- "code style"
- "integration patterns"
- "debugging workflow"
- "code review checklist"
- "error handling patterns"
- "logging standards"

## Inputs
- Project structure (from `/project-creation-and-structure`)
- All Design stage outputs (especially `/cross-cutting-architecture`)
- Team conventions and preferences

## Outputs
- `project_documents/development/coding_integration_debugging_standard.md` — Standards document with:
  - Coding conventions (naming, formatting, organisation, patterns)
  - Integration patterns (API client, event-driven, message queues, sync/async)
  - Error handling taxonomy (categories, wrapping, context, user-facing messages)
  - Logging standards (structured, levels, correlation IDs, PII handling)
  - Debugging procedures (hypothesis-driven, reproducible, tooling)
  - Code review checklist (security, performance, correctness, style)
  - Refactoring guidelines (when, how, verification)
  - Tooling enforcement (linters, formatters, type checkers, SAST)

## Standards Alignment
- **ISO/IEC 25010** — Maintainability, reliability, security
- **ISO/IEC/IEEE 12207** — Implementation process
- **OWASP ASVS** — Secure coding practices
- **OWASP Top 10** — Mitigation patterns

## Example Invocation
```
/coding-integration-and-debugging-standard
```

## Related Skills
- `/project-creation-and-structure` — Prerequisite
- `/cross-cutting-architecture` — Prerequisite (patterns defined there)
- `/proof-of-concept` — Applies standards early
- `/prototype` — Enforces standards
- `/mvp-build` — Full enforcement
- `/development-exit-review` — Validates adherence