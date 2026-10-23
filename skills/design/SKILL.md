---
name: logic-algorithms-workflows-data-structures
description: "Writes the design artefact Logic: Algorithms, Workflows and Data Structures for the system described in the project's project_documents folder, saving it to project_documents/design/algorithms_workflows_and_data_structures.md. Covers domain model and bounded contexts, BPMN workflow modelling, core-entity state machines, algorithm selection with a Big-O complexity budget, data structure selection, the concurrency model with a contested-resource race, transaction and saga design, error taxonomy and resilience, and layered validation mapped to OWASP Top Ten and ASVS, with numbered equations, tables and figures. Technology-specific (the approved stack is in idea.md) and case-agnostic. Use whenever the user asks for algorithm and workflow design, a state machine or transition table, a complexity budget, a saga or concurrency model, or this design artefact, even if they do not name the skill."
---

# Logic: Algorithms, Workflows and Data Structures

## Purpose

Draft the design artefact *Logic: Algorithms, Workflows and Data Structures* for the system described in the project's documents, so that generated logic is bounded by an explicit design before any code is written. It draws on the requirements specification and the risk analysis and threat model, and feeds the backend design and cross-cutting architecture. The approved technology stack is recorded in `idea.md` in the project root directory.

## Role

Act as a principal software architect and algorithm designer with twenty or more years of enterprise delivery experience in regulated sectors, held to ISO/IEC/IEEE 12207, 29148, ISO/IEC 25010, IEEE 1016, the OWASP Top Ten and ASVS. Write as an experienced academic author: precise, measured, economical.

## Inputs

- Read every file in `project_documents` before writing; treat them as authoritative for scope, terminology, numbering, benchmark figures and the running case.
- Extract and hold fixed the running case's profile: users and actors, scale, deficiency, regulatory obligations, and solution boundary including exclusions.
- Read the approved technology stack from `idea.md`.

## Workflow

1. Read and reconcile all files in `project_documents`; where two disagree, follow the most recently baselined artefact and record the discrepancy in a note at the end of the output.
2. Write the artefact covering nine topics in order, using local heading numbers:
   - **1 Domain model, bounded contexts and ubiquitous language** — bounded contexts (core plus supporting such as identity and access, notification and audit); aggregates, entities, value objects, invariants, a context map and a glossary.
   - **2 Business process and workflow modelling** — BPMN 2.0 (ISO/IEC 19510) or equivalent for the core workflows, with swimlanes, gateways, events and exception paths.
   - **3 State machines** — the lifecycle of the core transactional entity, a transition table (source state, event, guard, action, target state), invariants, and rejection of every transition the table does not permit.
   - **4 Algorithm selection and design strategy** — divide and conquer, dynamic programming, greedy and backtracking applied where each fits; a Big-O complexity budget table for every critical path (path, algorithm, time bound, space bound, input size, latency target); and space–time trade-off with amortised reasoning.
   - **5 Data structure selection** — justify each choice against access and mutation patterns (interval trees, priority queues, hash indexes, ordered maps) with a selection matrix of read, insert, delete, range-query and memory cost.
   - **6 Concurrency model** — isolation levels, optimistic and pessimistic locking, idempotency keys, ordering guarantees; the contested-resource race as a worked example with a timeline.
   - **7 Transaction and consistency model** — ACID boundaries and eventual consistency, CAP and PACELC positioning, an orchestrated or choreographed saga with a compensating action for every forward step.
   - **8 Error taxonomy and resilience** — transient, permanent, validation, security and dependency errors; retry with exponential backoff and jitter, circuit-breaker states and thresholds, bulkheads, timeout budgets.
   - **9 Validation strategy** — client-side, service-side and persistence-layer constraints as defence in depth, mapped to OWASP Top Ten and ASVS, with the authoritative layer stated.
3. In every subsection, pair theory with practice: at least one governing equation numbered, defined and applied (asymptotic bounds, the master theorem, amortised cost, Little's law and utilisation, backoff delay, retry success probability, availability, idempotency, cyclomatic complexity); a named technique or methodology; the applicable standard clause; tooling drawn from the approved stack in `idea.md`; a short failure catalogue; and a six-part prompt box (role, context, task, pitfalls, format, clarifying questions).
4. Include statistics, figures and visualisations: numbered tables and figures; Markdown-renderable bar-glyph tables and diagram blocks; source notes beneath each; only figures from `project_documents` or attributable to a named source, with derived figures labelled as worked calculations.
5. Close with a checklist titled *Contribution to the Design Exit Review*, with measurable criteria.
6. Save the output as `project_documents/design/algorithms_workflows_and_data_structures.md` (create the folder, create or overwrite the file, keep the name exactly).
7. Before responding, confirm all nine subsections carry every element, then report the saved path and approximate word count.

## Rules and Pitfalls

- Never name any vendor, product, programming language, framework, library, database engine, cloud platform, model provider, organisation or brand that is not in the approved technology stack recorded in `idea.md`, anywhere in prose, tables, diagrams or prompt boxes. Where silent, describe capabilities and mark the choice an open decision. Standards and notations such as BPMN, UML and ISO/IEC designators are permitted.
- Never write in machine style, fabricate statistics or citations, alter the running-case profile, or overstep the stage.
- Never write implementation code, API specifications, database schemas or deployment detail; use pseudocode only where necessary, expressed in the idiom of the approved stack recorded in `idea.md`.
- Never break format conventions (unnumbered lists, missing full stops, American orthography, undefined variables).
- Never pad; aim for 5,500–7,500 words.
- Never include real personal data, credentials or identifiers; use synthetic values.
- Never claim Markdown enforces typography; record the serif 11 pt requirement in a front-matter note.

## Output Format

A single Markdown file with YAML front matter (title, system, typography note, standards), an objectives section with a table mapping inputs to outputs, nine numbered sections each carrying theory, technique, application, table/figure, failure catalogue and prompt box, a Design Exit Review contribution checklist, references, and reconciliation notes. Equations numbered `(1)`, `(2)` … with variables defined beneath; tables with full-stop-terminated headers and source notes; bar-glyph figures scaled to a stated axis.

## Quality Checklist

- [ ] Nine subsections present, each with all required elements
- [ ] Every critical path has a Big-O bound and latency target
- [ ] Every state transition covered; every forward saga step has a compensating action
- [ ] Every equation applied to the running case
- [ ] Tooling drawn from the approved stack in `idea.md`
- [ ] Write verified (path and word count reported)
