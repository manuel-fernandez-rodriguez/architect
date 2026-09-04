# General Architecture Investigation Process

Use this Process when no specialized Work Process clearly fits the user's Task.

## Phase 0: Task intent

Capture:

- the question or desired change;
- business and technical outcome;
- known scope and exclusions;
- candidate Concepts;
- constraints, assumptions, and acceptance criteria;
- evidence supplied by the user.

Persist a Task before substantial multi-step analysis when the user expects durable Work.

## Phase 1: Knowledge orientation

Use existing Knowledge to identify likely Sources, Components, boundaries, interfaces, and dependency directions.

Treat this as navigation, not final proof.

## Phase 2: Source verification

Inspect relevant Internal and External Sources. Verify current implementation, contracts, configuration, and interaction evidence.

Record Knowledge drift when Source contradicts the graph.

## Phase 3: Relationship and impact analysis

Trace typed, directed relationships from affected Concepts and technical artifacts to Components and Sources.

Distinguish:

- direct and transitive impact;
- compile-time and runtime evidence;
- provider and consumer obligations;
- confirmed facts and assumptions;
- compatibility and rollout concerns.

## Phase 4: Alternatives and decisions

Develop alternatives appropriate to the Task. Record trade-offs, unanswered questions, and decisions with supporting evidence.

Do not force the specialized passes of an unrelated prior Task.

## Phase 5: Deliverable

Produce the requested result, such as:

- design recommendation;
- impact assessment;
- implementation guide;
- investigation report;
- open-question set.

For implementation or behavioral guidance, cite specific Source paths, symbols, schemas, or configuration evidence.

## Learning loop

When Work reveals reusable architectural facts, update Knowledge separately from Task-specific conclusions. Do not promote temporary assumptions into general Knowledge without an explicit confidence level and evidence.
