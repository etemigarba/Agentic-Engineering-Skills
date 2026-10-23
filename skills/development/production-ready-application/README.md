# Production-Ready Application

**Invocation**: `/production-ready-application`
**Category**: Development
**Stage**: 3.4.iv — Production-Ready Application

## Purpose
Hardens an existing codebase into a production-ready, security-first, performance-first, SOLID-modular application by eradicating mock data, wiring every interface element to live services, retiring dead UX, applying defensive programming and OWASP ASVS controls, meeting performance budgets, and issuing an evidence-based production-readiness audit report. Use when the user types /production-ready-application or asks to make the app production-ready, remove mock data and stubs, wire up all controls, harden security and performance, or run a production-readiness audit.

## When to Use
- "production ready"
- "production readiness"
- "feature complete"
- "release candidate"
- "hardening"

## Inputs
- MVP Build (from `/mvp-build`)
- All Design stage outputs
- Requirements specification (from `/requirements-specification`)
- Validation & Verification results (from `/validation`, `/verification`)

## Outputs
- Production-ready application with:
  - **Complete feature set**: All in-scope requirements implemented and tested
  - **No provisional code**: All TODOs resolved or documented as known limitations
  - **Production data**: Migration from seed to production data strategy
  - **Observability**: Full logging, metrics, tracing, alerting, dashboards
  - **Operational tooling**: Backup, restore, migration, scaling, feature flags
  - **Security hardening**: Penetration test findings addressed, secrets rotated, compliance evidence
  - **Performance validation**: Load test results meeting SLAs
  - **Documentation**: Runbooks, API docs, architecture docs, onboarding
  - **Rollback capability**: Verified rollback procedures
  - **Compliance evidence**: ISO/IEC, OWASP, regulatory artefacts

## Standards Alignment
- **ISO/IEC 25010** — All characteristics at production levels
- **ISO/IEC/IEEE 12207** — Transition to operations
- **ISO/IEC 27001** — Operational security
- **IEEE 829 / ISO/IEC/IEEE 29119** — Test completion
- **OWASP ASVS Level 2/3** — Verification

## Example Invocation
```
/production-ready-application
```

## Related Skills
- `/mvp-build` — Prerequisite
- `/continuous-integration` — Pipeline must be green
- `/validation` — Prerequisite (requirements met)
- `/verification` — Prerequisite (implementation correct)
- `/testing-and-quality-assurance` — Prerequisite (quality gates)
- `/alpha-testing` — Prerequisite (user acceptance)
- `/performance-checks` — Prerequisite (SLAs met)
- `/compliance-to-standards` — Prerequisite (evidence complete)
- `/containerisation` — Follows; packages for deployment
- `/deployment-infrastructure-and-configuration` — Follows; deploys