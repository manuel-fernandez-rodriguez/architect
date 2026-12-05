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

Persist a Task before substantial multi-step analysis when the user expects
durable Work.

## Phase 1: Knowledge orientation

Use existing Knowledge to identify likely Sources, Components, boundaries,
interfaces, and
dependency directions.

Treat this as navigation, not final proof.

## Phase 2: Source verification

Use the graph to choose relevant Internal and External Sources, including
multiple Sources
when the question requires it. For artifact Sources, inspect verified retained
snapshots as
needed. Verify each manifest, identity and revision or inventory before use.
Cite the
source-relative paths and revision, distinguish missing or partial coverage,
and do not infer
deployed or latest remote behavior from a snapshot. If a snapshot is missing or
unverifiable,
report the gap or recover its recorded revision through
`commands/retrieve-source-snapshot.md`;
never substitute a newer revision silently.

For a live `project-management` Source, do not request or imply a snapshot. Use
`commands/project-management-access.md` to recheck current authenticated access
to the
selected scope before targeted, authorized read-only retrieval when the
question requires
current evidence; prior attachment or analysis does not prove current access.
Cite item and
field locators, observed version or update time and retrieval time when
available, scope,
coverage and uncertainty. Existing metadata is a prior observation, not proof
of current
provider state. A targeted investigation does not advance the general analysis
checkpoint or
update Source metadata or graph unless a separate authorized analysis is
requested. Report
inaccessible items and gaps. Use the conversational claim store for
conversational Source
evidence rather than a snapshot.

Record Knowledge drift when Source contradicts the graph.

## Phase 3: Relationship and impact analysis

Trace typed, directed relationships from affected Concepts and technical
artifacts to
Components and Sources.

Distinguish:

- direct and transitive impact;
- compile-time and runtime evidence;
- provider and consumer obligations;
- confirmed facts and assumptions;
- compatibility and rollout concerns.

## Phase 4: Alternatives and decisions

Develop alternatives appropriate to the Task. Record trade-offs, unanswered
questions, and
decisions with supporting evidence.

Do not force the specialized passes of an unrelated prior Task.

## Phase 5: Deliverable

Produce the requested result, such as:

- design recommendation;
- impact assessment;
- implementation guide;
- investigation report;
- open-question set.

For implementation or behavioral guidance, cite specific Source paths, symbols,
schemas, or
configuration evidence.

## Learning loop

When Work reveals reusable architectural facts, update Knowledge separately
from Task-specific
conclusions. Do not promote temporary assumptions into general Knowledge
without an explicit
confidence level and evidence.
