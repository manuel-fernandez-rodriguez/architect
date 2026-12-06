# Command: Review the Architecture

## Purpose

Review the architecture by deriving evidence-linked architectural insights from
committed Knowledge, its evidence, Work, and human-contributed claims. This is a
Knowledge-level operation, not a second exhaustive Source analysis.

The user-facing intents are:

- `Review the architecture.`
- `Generate architectural insights.`
- `Review the architecture using the current Knowledge.`

The isolated reasoning artifact is stored at `knowledge/reasoning.json`. It is
not a replacement for `knowledge/graph.json`, and reasoning is not evidence.

## Process

Use the **General Architecture Investigation** process unless a more specific
review process is explicitly introduced later. State the selected process in the
response.

## Inputs

Required:

- the current Architecture Workspace.

Optional:

- Source IDs, Knowledge node IDs, or a narrower architecture area;
- areas to prioritize;
- desired breadth;
- minimum materiality to generate or report;
- whether Work and conversational claims are included;
- whether focused Source verification is allowed;
- an explicit mode: `initial`, `backfill`, `incremental`, or `rebuild`.

## Mode selection

If mode is omitted, select it from committed artifacts:

1. `initial` when no Knowledge and no reasoning artifact exist;
2. `backfill` when Knowledge exists and the reasoning artifact is absent;
3. `incremental` when reasoning exists and its recorded Knowledge revision
   differs from the current Knowledge revision;
4. no-op or a report-only result when reasoning exists and its input revision is
   unchanged, unless the user requests a refresh.

`rebuild` is used only when explicitly requested. It may regenerate
agent-produced reasoning from current Knowledge, but it must preserve
human-authored, accepted, reviewed, and otherwise protected items unless their
removal is explicitly authorized.

## Preconditions

1. Determine and validate the current Architecture Workspace.
2. Read `ontology/ontology-v1.md` and
   `ontology/reasoning-ontology-v1.md`.
3. Resolve the declared workspace paths safely beneath the workspace root.
4. Before reading or writing workspace metadata, inspect the immediate Source-ID
   directories under the declared metadata path for incomplete
   `live-analysis-journal.json` files. An ambiguous or incomplete journal blocks
   the operation; do not delete or adopt it automatically.
5. Read and validate `knowledge/graph.json`.
6. Read and validate `knowledge/sources.json`.
7. Read relevant Source metadata and summaries to establish analysis coverage.
8. Read `knowledge/reasoning.json` if it exists and validate it against
   `schemas/reasoning.schema.json`.
9. Read Work and conversational claims when requested or when they are relevant
   and accessible.
10. Validate all selected Source, Knowledge, Work, claim, and reasoning
    references before synthesis.

If the factual graph is absent, invalid, or internally inconsistent, stop before
writing and report the blocker. If the graph is valid but empty, create or
preserve a valid empty reasoning artifact and report that no architectural
insights could be derived.

A missing reasoning artifact is valid and means that no review has yet been
performed. Create it lazily for existing workspaces. New workspace
initialization may create it eagerly.

## Read boundary

This command may read:

- the factual Knowledge graph and its evidence;
- Source registrations and Source metadata;
- the existing reasoning artifact;
- Work and conversational claims;
- retained Source evidence only for explicitly selected, targeted verification.

Do not reread every Source as part of this command. Retrieval metadata alone is
not evidence for architectural reasoning. Do not modify attached Sources or
retained snapshots.

## Write boundary

The command may write only:

- `knowledge/reasoning.json`;
- owned staging, backup, and operation-journal material required to promote it
  safely;
- an explicitly requested review report under the configured reports path.

Do not rewrite `knowledge/graph.json`, Source registrations, Source metadata,
Source checkpoints, Source snapshots, Work, or the conversational claim store.
Human review outcomes must use the conversational claim procedure or another
explicitly authorized write operation.

## Synthesis procedure

### 1. Establish the input revision

Identify a stable revision of the committed inputs. A timestamp alone is not a
revision. Record, when available:

- a graph content fingerprint or graph revision;
- included Source IDs;
- each Source analysis status and last analyzed time;
- Knowledge coverage and reconciliation status;
- relevant Work and claim revisions;
- the review run ID and reliable UTC time.

The reasoning artifact provenance must identify the scope and coverage used by
the run.

### 2. Establish coverage

Classify every registered Source in scope as retrieved but not analyzed,
exhaustively analyzed, incrementally analyzed, partially or selectively
analyzed, unavailable, or unverifiable. Human conversation is a separate
modality and does not establish implementation behavior by itself.

Reasoning may be generated from partial Knowledge, but the result must say so.
Never claim whole-system completeness merely because multiple Sources are
registered.

### 3. Detect reasoning signals

Inspect committed Knowledge and its evidence for signals such as:

- cross-component coupling or boundary leakage;
- contradictory Source observations;
- weak, one-sided, stale, or review-needed relationships;
- unresolved dependencies;
- public API or external contract exposure;
- explicit architectural decisions or rejected alternatives;
- possible single points of failure;
- likely architectural debt;
- repeated patterns that expose an improvement opportunity.

This is graph-level synthesis. It must not be treated as an exhaustive second
pass over Source contents.

### 4. Generate candidates

Generate provisional candidates with:

- a stable identity proposal;
- one supported reasoning kind;
- a concise statement;
- affected Knowledge node and relationship IDs;
- supporting and contradicting evidence references;
- confidence, evidence support, and materiality;
- review status and unresolved questions;
- provenance and creator attribution;
- relationships to Knowledge or other reasoning items.

The first milestone generates `observation`, `risk`, `recommendation`, and
`decision`. The schema supports `concern`, `hypothesis`, `debt`, and
`opportunity` for later expansion or human-authored items.

A candidate without evidence is allowed only when it is explicitly provisional:
use low confidence, no evidence support, review-needed, and an unresolved
reason. Never invent evidence.

### 5. Reconcile with existing reasoning

For each candidate:

- reuse an existing item when its identity and proposition remain stable;
- refresh provenance and coverage without changing its stable identity;
- create a new item when the proposition materially changes;
- link a replacement with `supersedes` and retain the prior item;
- preserve contradictory evidence and mark the item review-needed;
- mark stale or affected items for review when their supporting Knowledge
  changes;
- avoid duplicates using stable identity and semantic comparison.

Do not silently overwrite a statement, decision, human review, or protected
item. A changed decision is a new decision that supersedes the earlier one.

### 6. Prioritize human review

Set `reviewStatus` to `needed` for low-confidence, high-materiality,
conflicting, boundary-changing, security, compliance, availability, data-loss,
public-contract, proposed-decision, or unsupported items. Do not require human
review for every low-risk, well-supported observation.

The report should show each review item with its statement, affected Knowledge,
supporting and contradicting evidence, confidence, materiality, unresolved
questions, and suggested next action.

### 7. Validate and promote

Before promotion, verify:

- JSON and reasoning-schema validity;
- unique item and relationship IDs;
- supported kinds, statuses, relationship types, and evidence roles;
- every scope, evidence, Source, Knowledge, claim, Work, and relationship
  reference is resolvable or explicitly marked unresolved;
- reasoning relationships have valid endpoints;
- provenance matches the graph and selected Source coverage;
- existing reasoning and protected human history are preserved;
- no factual Knowledge or Source artifact was changed.

Prepare the candidate artifact in owned staging, keep a recoverable prior copy,
and record an operation journal before each mutation. Promote only after
rechecking that the expected inputs have not changed. Re-read and validate the
promoted artifact. If ownership, concurrency, or recovery is ambiguous, stop
with the journal and backups in place; do not claim success or clean up evidence
needed for recovery.

## Coverage and reporting

Report:

- the selected process and review mode;
- Knowledge revision and scope;
- included and excluded Sources;
- retrieval and analysis coverage;
- generated, reused, superseded, stale, contradicted, and review-needed items;
- unresolved references and questions;
- whether focused Source verification was used;
- files changed and files explicitly preserved;
- recommended next action.

A retrieval-only Source contributes no architectural evidence. An existing
workspace with partial analysis can be backfilled without reanalyzing Sources,
but the report must identify that the reasoning is scoped to the available
Knowledge.

## Integration with Source analysis

`analyze source` remains an independent factual operation. A combined request
may orchestrate both operations, but the order is always:

```text
Source analysis -> factual Knowledge validation -> architecture review
```

The initial implementation should not automatically invoke this command after
every Source analysis. Keep the explicit review command available for fresh
synthesis, existing-workspace backfill, incremental refresh, and controlled
rebuilds.
