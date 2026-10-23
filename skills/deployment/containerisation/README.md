# Containerisation

**Invocation**: `/containerisation`
**Category**: Deployment
**Stage**: 6.2 — Containerisation (Preparing for Staging)

## Purpose
Specifies how to package a built application into secure, minimal, reproducible container images and deliver them to a production-mirroring staging environment — hardened base images and non-root users, multi-stage builds, SBOM, signing and provenance, vulnerability scanning and registry admission policy, resource limits and health probes, staging deployment, environment-parity matrix and go/no-go exit checklist. Use when the user types /containerisation or asks to containerise an application, harden images, define registry admission policy, set probes and resource limits, or prepare and verify a staging deployment.

## When to Use
- "containerisation"
- "Dockerfile"
- "container image"
- "multi-stage build"
- "distroless"
- "container security"
- "image scanning"

## Inputs
- Build artefacts (from `/building-app-from-source-code`)
- Application runtime requirements
- Security baseline (from `/risk-analysis-and-threat-modelling`)
- Deployment infrastructure (from `/deployment-infrastructure-and-configuration`)

## Outputs
- Container images with:
  - Multi-stage Dockerfile (build → test → runtime stages)
  - Minimal base images (distroless, scratch, alpine, wolfi)
  - Non-root user, read-only filesystem, dropped capabilities
  - Health checks, graceful shutdown, signal handling
  - Resource limits and requests defined
  - Security scanning (Trivy, Grype, Syft) in pipeline
  - Image signing (cosign, sigstore)
  - SBOM embedded/attached
  - Registry promotion (dev → staging → prod with gates)
  - Base image update automation (Dependabot, Renovate)

## Standards Alignment
- **ISO/IEC 27001** — Deployment security
- **NIST SP 800-190** — Container security
- **CIS Docker Benchmark** — Hardening
- **SLSA** — Build integrity
- **OWASP ASVS** — Deployment verification

## Example Invocation
```
/containerisation
```

## Related Skills
- `/building-app-from-source-code` — Prerequisite (artefacts)
- `/continuous-integration` — Pipeline integration
- `/pushing-app-to-source-repo` — Registry auth
- `/deployment-infrastructure-and-configuration` — Consumes images
- `/containerisation` — Security checks in pipeline