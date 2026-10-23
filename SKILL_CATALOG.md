# Agentic Engineering Skills Catalog

Generated on: 2026-10-23
Total Skills: 33 across 6 categories

---

## Analysis

### `/concept-note-and-idea-validation`
**Stage**: 1.2 — Concept Note and Idea Validation
**Purpose**: Produces a technology-specific Concept Note and Idea Validation (value proposition, ranked assumption map, desirability-feasibility-viability triage, SWOT and Five Forces, feature comparison, evidence programme, kill-pivot-persevere criteria) from an existing statement of the problem. Use when the user types /concept-note-and-idea-validation or asks to validate an idea, write a concept note, test assumptions, run a go/no-go triage or define kill criteria, even if they do not name the document.

### `/feasibility-study`
**Stage**: 1.3 — Feasibility Study
**Purpose**: Produces a technology-specific Feasibility Study covering technical, economic (NPV, IRR, PI, payback, effort estimation, sensitivity), operational, legal and regulatory, and schedule (critical path, float, three-point) feasibility, ending in a weighted verdict with recorded dissent. Use when the user types /feasibility-study or asks for a feasibility assessment, business case appraisal, go/no-go funding instrument, cost-benefit analysis or critical-path schedule check for a software initiative.

### `/proposal-and-technical-blueprint`
**Stage**: 1.4 — Proposal and Technical Blueprint
**Purpose**: Produces a technology-specific Proposal and Technical Blueprint (solution vision and operating model, architecture-style decision record, build-buy-reuse-extend dispositions, weighted technology-selection criteria, three-instrument effort and cost estimation, delivery roadmap, five-year total cost of ownership). Use when the user types /proposal-and-technical-blueprint or asks for a technical proposal, architecture selection with an ADR, build vs buy analysis, effort estimate with function points and COCOMO, or a TCO and roadmap.

### `/requirements-specification`
**Stage**: 1.5 — Requirements Specification
**Purpose**: Produces a technology-specific, ISO/IEC/IEEE 29148-structured Requirements Specification baseline (stakeholders, elicitation programme, functional and quantified non-functional requirements, data and interface requirements, SRS, traceability matrix, prioritisation and baselining) from the analysis documents. Use when the user types /requirements-specification or asks to write requirements, an SRS, use cases, user stories, NFR thresholds, a traceability matrix or a requirements baseline.

### `/risk-analysis-and-threat-modelling`
**Stage**: 1.6 — Risk Analysis and Threat Modelling
**Purpose**: Produces a system-specific, technology-specific Risk Analysis and Threat Modelling document (data-flow decomposition with trust boundaries, per-element STRIDE, quantified DREAD or CVSS-reconciled risk rating with ALE and control cost-benefit, abuse cases, DPIA, supply-chain risk, traceability and gate exit checklist). Use when the user types /risk-analysis-and-threat-modelling or asks for a threat model, STRIDE analysis, risk register, abuse cases, DPIA, supply-chain or dependency risk assessment.

### `/statement-of-the-problem`
**Stage**: 1.1 — Statement of the Problem
**Purpose**: Produces a quantified, technology-specific Statement of the Problem (ideation, problem framing, root-cause analysis, baseline, impact quantification, solution boundary) from an idea file. Use when the user types /statement-of-the-problem or asks to write a problem statement, define the problem before building, quantify a deficiency, run a Five Whys / Ishikawa / Pareto analysis, or set a solution boundary, even if they do not name the document.

---

## Design

### `/backend-apis-dal-database`
**Stage**: 2.4 — Backend APIs, Data Access Layer, and Database
**Purpose**: Produces a technology-specific backend design artefact covering contract-first API design, authentication and authorisation, data access layer patterns, database design (conceptual to physical, normalisation, indexing, caching), migrations, data protection and auditability, with applied equations and a traceability table. Use when the user types /backend-apis-dal-database or asks for API design, a data access layer, database schema design, OAuth or access-control design, rate limiting, pagination or audit-trail design.

### `/cross-cutting-architecture`
**Stage**: 2.5 — Cross-Cutting Architecture
**Purpose**: Produces a technology-specific Cross-Cutting Architecture specification covering architecture style selection with ADR, integration topology, observability by design, SLI/SLO and error budgets, FMEA with graceful degradation, capacity and scalability model, zero-trust security architecture and disaster recovery tiers. Use when the user types /cross-cutting-architecture or asks for cross-cutting concerns, SLO and error budget design, FMEA, capacity sizing, resilience, observability or DR design for a system.

### `/design-documentation-and-review`
**Stage**: 2.6 — Design Documentation and Review
**Purpose**: Produces a technology-specific design baseline document (IEEE 1016 Software Design Description, C4 views and deployment topology, UML artefacts, Architecture Decision Records, Design Review Board pack, STRIDE and LINDDUN threat-model refresh, three-year cost-model refresh) from the project documents. Use when the user types /design-documentation-and-review or asks for an SDD, C4 diagrams, UML diagrams, ADRs, a design review board pack, a threat-model refresh or a design cost model.

### `/design-principles`
**Stage**: 2.1 — Design Principles and Constraints
**Purpose**: Produces a technology-specific Design Principles and Constraints reference covering separation of concerns, SOLID, DRY/KISS/YAGNI, measured coupling and cohesion, and cloud-native tenets, each with equations, thresholds, failure catalogue and a reusable prompt box, plus a constraints register and design exit criteria. Use when the user types /design-principles or asks for design principles, architecture doctrine, SOLID or coupling and cohesion thresholds, design constraints or a design standards reference.

### `/logic-algorithms-workflows-data-structures`
**Stage**: 2.3 — Logic, Algorithms, Workflows, and Data Structures
**Purpose**: Writes the design artefact "Logic: Algorithms, Workflows and Data Structures" for the system described in the project's project_documents folder, saving it to project_documents/design/algorithms_workflows_and_data_structures.md. Covers domain model and bounded contexts, BPMN workflow modelling, core-entity state machines, algorithm selection with a Big-O complexity budget, data structure selection, the concurrency model with a contested-resource race, transaction and saga design, error taxonomy and resilience, and layered validation mapped to OWASP Top Ten and ASVS, with numbered equations, tables and figures. Technology-specific (the approved stack is in idea.md) and case-agnostic. Use whenever the user asks for algorithm and workflow design, a state machine or transition table, a complexity budget, a saga or concurrency model, or this design artefact, even if they do not name the skill.

### `/phase-gate-design-exit-review`
**Stage**: 2.7 — Phase-Gate Design Exit Review
**Purpose**: Conducts an evidence-based, technology-specific Design Exit Review phase gate from the project documents, rating four exit criteria (requirements-to-design traceability, frozen API contracts, instrumented accessibility and performance budgets, current threat model) and issuing a GO, CONDITIONAL GO or NO-GO decision with an action register and sign-off block. Use when the user types /phase-gate-design-exit-review or asks for a design exit review, design gate check, readiness review before implementation or a go/no-go on design.

### `/presentation-layer-ui-ux-wireframes`
**Stage**: 2.2 — Presentation Layer: UI/UX Wireframes
**Purpose**: Produces a technology-specific Presentation Layer and UI/UX Wireframes design artefact (information architecture, user flows, fidelity ladder, design tokens, component library and states, WCAG 2.2 AA accessibility, responsive strategy, performance budget, internationalisation, heuristic evaluation, handoff spec, failure catalogue, exit gate). Use when the user types /presentation-layer-ui-ux-wireframes or asks for UI/UX design, wireframes, a design system, accessibility design, front-end performance budget or a design handoff specification.

---

## Development

### `/coding-integration-and-debugging-standard`
**Stage**: 3.3 — Coding, Integration, and Debugging Standard
**Purpose**: Produces a project-specific, technology-specific Coding, Integration and Debugging standard (clean-code rules, governed AI-assisted generation, complexity and Halstead control, TDD, incremental integration, debugging methodology and defect taxonomy, performance profiling, OWASP/ASVS secure coding, supply-chain security, code review policy, parallel-agent development) with enforceable gates. Use when the user types /coding-integration-and-debugging-standard or asks for coding standards, a secure development standard, code review policy, debugging and RCA procedure, or rules for AI coding assistants and parallel agents.

### `/continuous-integration`
**Stage**: 3.5 — Continuous Integration
**Purpose**: Designs and implements a technology-specific Continuous Integration capability (pipeline on every mainline commit, quality gates for coverage, complexity and zero critical vulnerabilities, artefact versioning, immutability and retention, trunk health monitoring and a broken-build policy) traced to the project documents and codebase. Use when the user types /continuous-integration or asks to set up CI, define quality gates, design a build pipeline, SBOM and signing, artefact retention, or a broken-build policy.

### `/debug`
**Stage**: 3.7 — Debugging
**Purpose**: Runs a hypothesis-driven, standards-based debugging campaign on an existing codebase and records it in an audit-grade report (reproduce, isolate by bisection and delta debugging, diagnose, classify against IEEE 1044 and CWE, write the failing regression test first, fix at root cause, verify, compute bad-fix ratio). Use when the user types /debug or asks to debug defects systematically, find root causes, do forensic debugging, review model-generated code for hidden defects, or produce a debugging record with regression tests.

### `/development-exit-review`
**Stage**: 3.6 — Development Exit Review
**Purpose**: Conducts an independent, evidence-based Development Exit Review phase gate on the mainline build, rating three mandatory criteria (all acceptance criteria demonstrably met, zero mock data / stubbed services / inert controls on production paths, static, dependency and secret scans clean at the agreed severity threshold) and issuing a GO, CONDITIONAL GO or NO-GO with traceability matrix and remediation plan. Use when the user types /development-exit-review or asks for a development gate review, release readiness assessment, acceptance-criteria verification, or an audit of mocks, stubs and scan results before moving on.

### `/mvp-build`
**Stage**: 3.4.iii — MVP Build
**Purpose**: Builds a technology-specific Minimum Viable Product vertical slice (real interface, real logic, real contracts, durable persistence, provisional seeded data) with security and performance controls, and proves it with a golden-path transaction that survives a restart. Use when the user types /mvp-build or asks to build an MVP, implement a working vertical slice, create real persistence with seed data, or prove an end-to-end transaction through interface, logic and backend.

### `/production-ready-application`
**Stage**: 3.4.iv — Production-Ready Application
**Purpose**: Hardens an existing codebase into a production-ready, security-first, performance-first, SOLID-modular application by eradicating mock data, wiring every interface element to live services, retiring dead UX, applying defensive programming and OWASP ASVS controls, meeting performance budgets, and issuing an evidence-based production-readiness audit report. Use when the user types /production-ready-application or asks to make the app production-ready, remove mock data and stubs, wire up all controls, harden security and performance, or run a production-readiness audit.

### `/project-creation-and-structure`
**Stage**: 3.2 — Project Creation and Structure
**Purpose**: Produces a technology-specific Project Creation and Structure standard (hardened baseline, monorepo vs polyrepo decision with ADR, enforced module boundaries, build/lint/static-analysis harness, coverage-from-first-commit test harness, CI skeleton, health/readiness/liveness contracts, externalised configuration and secrets) from the project documents. Use when the user types /project-creation-and-structure or asks to set up a new project foundation, decide repository strategy, define project layout and module boundaries, or specify CI, health endpoints and secrets management before feature work.

### `/proof-of-concept`
**Stage**: 3.4.i — Proof of Concept (UI Wireframes)
**Purpose**: Produces a technology-specific navigable wireframe shell for a proof of concept (user journeys, information architecture, page templates, per-screen wireframes with states, navigation map, security/performance/accessibility annotations, unaided stakeholder walkthrough script, traceability and exit-test checklist) from the project documents. Use when the user types /proof-of-concept or asks for a PoC, clickable wireframes, a navigable UI shell, primary user journeys or a stakeholder walkthrough to validate layout and information hierarchy.

### `/prototype`
**Stage**: 3.4.ii — Prototype
**Purpose**: Builds a technology-specific interactive prototype (interface plus client-side logic on centralised, clearly marked placeholder data) that implements every documented workflow, state transition, validation rule and business rule, with a traceability matrix, business-rule demonstration catalogue, automated tests and exit-test results. Use when the user types /prototype or asks to build a prototype, a clickable front end with business rules on fake data, to demonstrate business rules to stakeholders, or to validate workflows before back-end work.

---

## Validation & Verification

### `/validation`
**Stage**: 4.1 — Validation
**Purpose**: Performs independent software validation ("are we building the right system?") across six dimensions (functional, operational, usability, security, business-outcome, stakeholder sign-off) and produces an evidence-based Validation Report with traceability matrix, defect and exception register, Go/Conditional Go/No-Go recommendation and sign-off sheet. Use when the user types /validation or asks for validation, fitness-for-purpose assessment, user acceptance validation, business-outcome or benefits validation, or a release sign-off pack.

### `/verification`
**Stage**: 4.2 — Verification
**Purpose**: Performs independent software verification ("are we building the system right?") against the approved specification and design, covering a traceability audit, Fagan inspections and static analysis, unit and component contract verification, consumer-provider contract verification, standards conformance (coding, API, WCAG 2.2 AA, schemas, ASVS) and non-functional budget conformance, producing a Verification Report with defect register and verdict. Use when the user types /verification or asks for verification, a conformance audit of code against spec, a traceability audit, code inspections, or contract testing coverage.

---

## Testing & QA

### `/alpha-testing`
**Stage**: 5.1 — Alpha Testing
**Purpose**: Plans, designs, executes and reports internal alpha testing for security-first, performance-first software (entry-gate check, environment parity and tester independence, risk-based scoping, black-box and white-box test design including MC/DC and mutation testing, exploratory charters, OWASP ASVS and performance verification, automation and flakiness policy, full regression, IEEE 1044 defect management, exit gate and Go/No-Go for beta). Use when the user types /alpha-testing or asks for alpha testing, pre-release test design, boundary-value, decision-table, state-transition or MC/DC test cases, or an alpha test summary report.

### `/compliance-to-standards`
**Stage**: 5.6 — Compliance to Standards
**Purpose**: Produces an audit-ready conformance assessment of a system against the standards it has committed to — security compliance (SAST/DAST/IAST, SCA and SBOM, penetration-test governance, OWASP Top Ten and ASVS attestation), WCAG 2.2 AA accessibility, engineering standards, compatibility and interoperability, in-scope regulatory controls, ISO/IEC 25010 quality attestation, ISO/IEC/IEEE 29119 process conformance, an audit evidence pack and a non-conformance register. Use when the user types /compliance-to-standards or asks for a compliance assessment, conformance audit, accessibility or ASVS attestation, or an audit evidence pack.

### `/performance-checks`
**Stage**: 5.4 — Performance Checks
**Purpose**: Carries out audit-grade performance and resilience checks on a built system — twelve checks (load, stress, soak and spike profiles, baseline and breakpoint, p50/p95/p99 latency, Little's law throughput, scalability, capacity headroom, resource profiling and pool sizing, data-tier, frontend, chaos, disaster-recovery rehearsal, regression gate), a seventeen-row defect walkthrough and a Ready / Ready with Conditions / Not Ready verdict. Use when the user types /performance-checks or asks for performance testing, load or stress testing, latency percentiles, capacity or scalability verification, or a release performance report.

### `/security-checks`
**Stage**: 5.5 — Security Checks
**Purpose**: Performs and reports threat-model-driven security testing of a release candidate — automated SAST, DAST, IAST, SCA, SBOM and full-history secret scanning, fuzzing, OWASP Top Ten catalogue testing, API, authentication, client-side, business-logic, file-handling and infrastructure tests, independent penetration-test tracking, CVSS v4.0 rated findings, risk exposure and annualised loss expectancy, security regression suite and a Pass / Conditional Pass / Fail verdict. Use when the user types /security-checks or asks for a security assessment, vulnerability testing, penetration-test report, OWASP testing or security release gate.

### `/testing-and-quality-assurance`
**Stage**: 5.0 — Testing and Quality Assurance
**Purpose**: Produces a codebase-grounded, technology-specific Testing and Quality Assurance document governing five testing activities (A to E) through fifteen quality controls (QA vs QC, quality plan, GQM metrics, pipeline gates, maturity, independence, master test strategy per ISO/IEC/IEEE 29119, test levels, environments, test data, risk-based prioritisation, defect lifecycle, defect metrics, cost of quality, coverage and test summary). Use when the user types /testing-and-quality-assurance or asks for a test strategy, test plan, QA framework, quality gates, defect management process or a gap analysis of existing tests.

---

## Deployment

### `/building-app-from-source-code`
**Stage**: 6.1 — Building the Application from Source Code
**Purpose**: Builds an application from source as a reproducible, deterministic, signed and traceable release — baseline analysis of build tooling and non-determinism, tagged-commit builds with pinned and hashed dependencies and toolchain, immutable digest-addressed artefacts promoted rather than rebuilt, signing and provenance attestation, SBOM generation and scanning, hardened pipeline controls, executed build report and standards traceability. Use when the user types /building-app-from-source-code or asks for a reproducible build, release build, artefact signing, SBOM generation, build provenance or supply-chain integrity.

### `/containerisation`
**Stage**: 6.2 — Containerisation (Preparing for Staging)
**Purpose**: Specifies how to package a built application into secure, minimal, reproducible container images and deliver them to a production-mirroring staging environment — hardened base images and non-root users, multi-stage builds, SBOM, signing and provenance, vulnerability scanning and registry admission policy, resource limits and health probes, staging deployment, environment-parity matrix and go/no-go exit checklist. Use when the user types /containerisation or asks to containerise an application, harden images, define registry admission policy, set probes and resource limits, or prepare and verify a staging deployment.

### `/deployment-infrastructure-and-configuration`
**Stage**: 6.4 — Deployment Infrastructure and Configuration
**Purpose**: Designs the governed deployment platform for a full-stack application — infrastructure inventory and target topology, Infrastructure as Code architecture, drift detection and automated reconciliation, environment configuration, secrets and certificate lifecycle management, Policy as Code gating every plan, pipeline and release strategies, observability and disaster recovery runbooks, traceability, standards mapping and decision records. Use when the user types /deployment-infrastructure-and-configuration or asks for infrastructure as code design, drift detection, GitOps reconciliation, certificate lifecycle, policy as code or deployment platform architecture.

### `/pushing-app-to-source-repo`
**Stage**: 6.3 — Pushing the Application to the Source Repository
**Purpose**: Specifies source repository governance and the initial push of an application — protected mainline, required reviews and status checks, branching model decision record, signed commits and tags, layered secret scanning with leak-response runbook and history remediation, initial push readiness checklist, controls traceability matrix and RACI. Use when the user types /pushing-app-to-source-repo or asks to set up repository governance, branch protection, commit signing, secret scanning, a branching strategy decision, or the first push of an application to a repository.

---

**Total Skills: 33**