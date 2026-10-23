# Logic, Algorithms, Workflows & Data Structures

**Invocation**: `/logic-algorithms-workflows-data-structures`
**Category**: Design
**Stage**: 2.3 — Logic, Algorithms, Workflows, and Data Structures

## Purpose
Writes the design artefact "Logic: Algorithms, Workflows and Data Structures" for the system described in the project's project_documents folder, saving it to project_documents/design/algorithms_workflows_and_data_structures.md. Covers domain model and bounded contexts, BPMN workflow modelling, core-entity state machines, algorithm selection with a Big-O complexity budget, data structure selection, the concurrency model with a contested-resource race, transaction and saga design, error taxonomy and resilience, and layered validation mapped to OWASP Top Ten and ASVS, with numbered equations, tables and figures. Technology-specific (the approved stack is in idea.md) and case-agnostic. Use whenever the user asks for algorithm and workflow design, a state machine or transition table, a complexity budget, a saga or concurrency model, or this design artefact, even if they do not name the skill.

## When to Use
- "algorithm design"
- "workflow design"
- "data structure design"
- "business logic design"
- "complexity analysis"
- "computational design"

## Inputs
- Requirements specification (from `/requirements-specification`)
- Design principles (from `/design-principles`)
- Presentation layer wireframes (from `/presentation-layer-ui-ux-wireframes`) — for data display needs
- Non-functional requirements (performance, scalability)

## Outputs
- `project_documents/design/logic_algorithms_workflows_data_structures.md` — Logic specification with:
  - Algorithm catalogue (name, purpose, time/space complexity, invariants, edge cases)
  - Workflow definitions (states, transitions, guards, compensation actions)
  - Data structure specifications (ADTs, invariants, operations, persistence mapping)
  - Concurrency and synchronisation strategy
  - Error handling and retry policies
  - Performance budgets per operation
  - Traceability to functional requirements

## Standards Alignment
- **ISO/IEC 25010** — Performance efficiency, reliability
- **ISO/IEC/IEEE 12207** — Detailed design
- **IEEE 1016** — Design description (algorithmic)
- **OWASP ASVS** — Algorithmic security (timing attacks, resource exhaustion)

## Example Invocation
```
/logic-algorithms-workflows-data-structures
```

## Related Skills
- `/design-principles` — Prerequisite
- `/presentation-layer-ui-ux-wireframes` — Coordinates
- `/backend-apis-dal-database` — Consumes data structures for persistence
- `/coding-integration-and-debugging-standard` — Implements algorithms
- `/performance-checks` — Validates complexity bounds