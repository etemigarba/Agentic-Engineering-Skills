# Building Application from Source Code

**Invocation**: `/building-app-from-source-code`
**Category**: Deployment
**Stage**: 6.1 — Building the Application from Source Code

## Purpose
Builds an application from source as a reproducible, deterministic, signed and traceable release — baseline analysis of build tooling and non-determinism, tagged-commit builds with pinned and hashed dependencies and toolchain, immutable digest-addressed artefacts promoted rather than rebuilt, signing and provenance attestation, SBOM generation and scanning, hardened pipeline controls, executed build report and standards traceability. Use when the user types /building-app-from-source-code or asks for a reproducible build, release build, artefact signing, SBOM generation, build provenance or supply-chain integrity.

## When to Use
- "build from source"
- "reproducible build"
- "build pipeline"
- "artefact generation"
- "SBOM"
- "supply chain security"

## Inputs
- Development exit review approval (from `/development-exit-review`)
- CI/CD pipeline (from `/continuous-integration`)
- Containerisation config (from `/containerisation`)
- Source repository (from `/pushing-app-to-source-repo`)

## Outputs
- Build system with:
  - Reproducible build process (hermetic, deterministic, cached)
  - Dependency resolution (lockfiles, verified checksums, provenance)
  - Compilation and packaging (optimised, stripped, versioned)
  - Artefact signing (cosign, sigstore, keyless signing)
  - SBOM generation (SPDX, CycloneDX, Syft)
  - Provenance attestation (SLSA Level 3 target)
  - Vulnerability scanning (artefact, dependencies, base images)
  - Build attestation (GitHub Actions, GitLab CI, etc.)
  - Artefact promotion (dev → staging → prod gates)

## Standards Alignment
- **ISO/IEC/IEEE 12207** — Integration and build process
- **SLSA** — Supply chain Levels for Software Artifacts
- **SPDX / CycloneDX** — SBOM formats
- **Sigstore / cosign** — Signing and verification
- **OWASP ASVS** — Build security

## Example Invocation
```
/building-app-from-source-code
```

## Related Skills
- `/development-exit-review` — Prerequisite
- `/continuous-integration` — Prerequisite (pipeline)
- `/containerisation` — Coordinates (build → image)
- `/pushing-app-to-source-repo` — Prerequisite (source)
- `/deployment-infrastructure-and-configuration` — Consumes artefacts