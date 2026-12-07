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

## Phase 1: Focused Knowledge orientation

Start with a focused slice containing only target Concepts, target Components,
target APIs, Events and DTOs, direct relationships and their evidence, likely
affected Sources, and current Work references relevant to the question.

Treat this as navigation, not final proof. Expand progressively only when the
question requires impact analysis. Do not load the complete graph by default;
unrelated persisted Knowledge remains preserved without entering active context.

## Phase 2: Focused Source verification

Use the focused slice to choose relevant Internal and External Sources,
including multiple Sources when the question requires it. For artifact Sources,
inspect only the verified snapshot files needed for the current question and
evidence chain. Verify each manifest, identity and revision or inventory before
use. Bounded loading does not weaken revision, ownership, cleanliness, or
authentication verification.

Cite source-relative paths and revision, distinguish missing or partial
coverage, and do not infer deployed or latest remote behavior from a snapshot.
If a snapshot is missing or unverifiable, report the gap or recover its recorded
revision through `commands/retrieve-source-snapshot.md`; never substitute a
newer revision silently.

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

## Phase 3: Progressive impact analysis

Inspect direct dependencies first, then expand transitively only where they
affect the requested answer. Trace typed, directed relationships from affected
Concepts and technical artifacts to Components and Sources.

Preserve the distinction between an uninspected neighbor and a disproven
relationship. Record expansion decisions and unresolved boundaries. Avoid
loading unrelated Source metadata merely to preserve it.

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
schemas, or configuration evidence. State the initial Knowledge slice,
expansions performed and why, Sources inspected, Sources intentionally not
inspected, unresolved boundaries caused by bounded scope, and whether any
full-workspace validation was required.

## Learning loop

When Work reveals reusable architectural facts, update Knowledge separately
from Task-specific
conclusions. Do not promote temporary assumptions into general Knowledge
without an explicit
confidence level and evidence.
