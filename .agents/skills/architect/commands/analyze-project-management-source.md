# Procedure: Analyze Project-Management Source

## Routing and boundaries

Use this procedure only for a registered Source whose sole `contentTypes` value
is
`project-management`. It is a live selective observation, not an artifact
snapshot or an
exhaustive historical import. Do not apply artifact snapshot retrieval,
verification or refresh
to it; do not change those procedures for other Sources. Reconciliation scope
defaults to
`workspace`: compare with existing Knowledge but do not inspect other attached
Sources. Work
and the selected Source are read-only; the existing conversational provisioning
exception
remains separate.

Validate the workspace, registry, graph, selected Source identity, safe
metadata path and
`projectManagement.scope`. Apply `project-management-access.md` and recheck
current authenticated
access to the selected scope; a prior successful attachment or analysis does
not prove current
access. A missing or ambiguous location, scope, profile, access capability or
item identity is
a blocker; do not invent content. If `projectManagement.recentCompletionWindow`
is absent,
ask for a duration or date boundary before a baseline; do not invent a default.
Persist the
agreed window in the selected registration as part of the validated analysis
update. Explicit
narrower or targeted requests are permitted, but record their scope and do not
claim a
complete baseline or advance the general incremental checkpoint. A changed
Source scope or
selection policy requires an explicitly agreed new baseline; never reuse an old
checkpoint as
if it covered the new scope.

Use a reliably available host clock or verified provider clock for observation
and boundary
times. Never invent or estimate a current timestamp from the model's date, a
previous run,
item dates or conversation context. Record unavailable observation times as
`null`; do not
calculate a relative completion window or establish a timestamp checkpoint
without a reliable
current boundary. If the necessary boundary cannot be obtained, ask for an
explicit date
boundary or report partial coverage rather than guessing.

## Select and retrieve

1. Record the effective location, scope, selection policy, query or equivalent
criteria, date
   boundaries, provider mapping, access restrictions, requested breadth and
   observation time
   when reliably known. The default first analysis is a bounded baseline, not
   whole-Source
   exhaustive analysis: select active items, items completed within the agreed
   window,
   explicitly referenced items, and known architecturally significant decisions
   or
   constraints irrespective of age. Use explicit known references or supported
   queries for
   older decisions; if discovery is unavailable, report the gap rather than
   claiming all were
   found. Include other relevant information when evidenced, not just these
   examples. Honor
   explicit user constraints and report narrowing.
2. Retrieve selected item fields, relevant discussion and links only as needed
and authorized.
   Follow all pages or continuation tokens, account for provider result limits,
   deduplicate by
   Source identity and stable item ID, and record counts, errors and
   inaccessible fields or
   scopes. A partial page, permission denial, timeout, rate limit, unstable
   pagination or
   unsupported query is incomplete coverage, not an empty result. Never
   bulk-download entire
   tool history.
3. For a subsequent general analysis, use a reliable provider change feed or
update-time query
   from the last successfully committed checkpoint. With timestamps, define a
   bounded overlap
   appropriate to the provider's precision, clock and indexing behavior, record
   it,
   deduplicate overlapping versions and use a reliable upper boundary captured
   before querying.
   Query all changes in scope, including previously observed items that may
   have left the
   active or recent selection; re-evaluate their significance. Do not assume a
   timestamp,
   ordering or watermark is reliable without evidence. If a valid boundary or
   complete change
   query cannot be established, perform a new bounded baseline if feasible, or
   stop and
   report the gap. A bounded baseline cannot prove complete changes to older,
   previously
   observed items; mark affected coverage uncertain and do not claim an
   incremental feed
   succeeded.
4. Compare retrieved items by stable identity and observed version or
last-update signal. A
   missing item may be out of scope, inaccessible, moved, deleted or filtered:
   never delete
   its evidence or infer why solely from absence. When a relevant previously
   observed item is
   known to have changed but cannot be inspected, mark affected observations
   review-needed or
   stale without discarding independent evidence. Follow explicit supersession
   only when
   evidenced.
5. Record per-run scope, start and end bounds, selection, pages and item
counts, retrieval
   time, source capabilities, unresolved access, partial coverage and any
   usable continuation
   or checkpoint without storing secrets. A targeted, explicitly narrowed,
   interrupted or
   incomplete run must not advance the general checkpoint. A baseline can
   establish a boundary
   only for later changes in the selected scope, not for unexamined history,
   and only if its
   queries and the provider's future change signal are reliable. Advance a
   checkpoint only
   after all required baseline pages or incremental changes through the
   recorded upper
   boundary are retrieved, reconciled, persisted and validated; if that cannot
   be
   established, retain the previous checkpoint and report the gap.

## Evidence and projection

Assess architecturally relevant content beyond any fixed list. Business terms
and
requirements may support existing or candidate `concept` nodes. Decisions,
constraints,
rationale, known risks, defects and limitations may supply evidence or review
context for
existing Knowledge. Planned features and migrations may inform an existing Work
Task or its
links to affected Knowledge, but this command does not create or modify Work.
References to
repositories, contracts and other items support navigation and identity only
when their
semantics are evidenced. Other relevant discoveries may be recorded as Source
observations
without inventing a graph node kind. Most items do not become graph nodes; do
not make a
ticket, decision or business process node solely because an item exists.

For every retained observation record Source ID, stable item ID,
credential-free item locator
and specific field or comment locator when available; minimal authorized
excerpt or faithful
summary; claim type and scope; item status; item version or update time when
reliably
supplied; retrieval time when known; and confidence appropriate to the
proposition. Use
`null` or an explicit unknown when unavailable. Preserve the observed claim
separately from
agent interpretation and retain evidence of explicit supersession. An item or
link does not
itself prove implementation, runtime or deployment, or a component identity or
technical
relationship. A closed item is not proof of implementation or architectural
irrelevance.
`confirmed` requires direct unambiguous evidence of the specific proposition,
not just an
existing item or named author.

Store minimal Source observations in
`knowledge/metadata/<source-id>/project-management-
observations.json` and run coverage, selection, capabilities and committed
checkpoint in
`source-summary.json`. Use stable observation identifiers derived from Source,
item and claim
location; repeated retrieval must update or reuse the same observation rather
than duplicate
it. Preserve prior evidence and distinguish changed, superseded and uncertain
claims. Restrict
retained data according to access, privacy and retention policy; do not retain
entire
discussions, secrets or unnecessary personal data. These files are
selected-Source
projections, not snapshots of the tool.

Each projection is a JSON object with `sourceId` matching the selected
registration. The
observations file has an `observations` array containing unique stable
observation IDs and
the evidence fields above. Every observation object must also contain its own
nonempty
`sourceId`, exactly matching both the enclosing projection's `sourceId` and the
selected
registration's ID. The enclosing `sourceId` alone does not satisfy this
requirement. An empty
`observations` array is valid when no observations are retained. The summary
records the
effective `selection`, `coverage`, provider capabilities and a `checkpoint`
object or
`null`. A missing summary or `null` checkpoint means no committed incremental
boundary,
regardless of `analysisStatus`; the next general run uses a bounded baseline. A
checkpoint
identifies its scope, selection policy, signal type and committed boundary;
reject it for a
changed scope or policy. No artifact-snapshot schema applies to these
projections.

For an existing observations projection, first verify its ownership, the
selected registration
and the enclosing `sourceId`. Inspect each observation's JSON object for the
`sourceId`
property itself, not just whether its value is truthy. Only when the property
is absent and
ownership, registration and enclosing ID unambiguously identify the same Source
may the
missing property be added to a staged copy; preserve its stable ID and other
evidence and
include the repair in the journaled analysis update. A present property whose
value is
`null`, an empty string, a non-string or a different Source ID is invalid, not
missing and not
eligible for automatic repair. Do not adopt a projection with a missing or
mismatched enclosing
ID or infer ownership from a directory name alone. For any present invalid or
conflicting
observation `sourceId`, or unresolved ownership or enclosing identity, stop
before any
workspace mutation: do not change the existing projection, graph, registry or
checkpoint, and
report the blocker.

Compare findings with existing graph nodes and relationships, reusing an
identity only when
sufficiently evidenced, not from similar names or links alone. Add an
existing-kind node or
typed directed relationship only when the claim actually supports it; planned
relationships
must not be presented as existing technical dependencies. Attach an evidence
object to each
projected node or relationship with `sourceId`, `locator`, `discoveryMethod:
"agent-inspection"`, claim type, observation time when known and
proposition-appropriate
confidence. Preserve contributing Source IDs and existing evidence. Record
unresolved matches,
contradictions, supersession and stale or review-needed status through
compatible graph
properties. Never regenerate the graph from this Source or overwrite
conflicting code or
documentation evidence.

## Persistence and interruption

Persist only the minimal authorized Source-specific observations and coverage
in the selected
owned metadata directory, and any justified updates to `knowledge/graph.json`
and the
selected registry record. Do not create a retained snapshot or manifest.
Preserve existing
stable IDs, unrelated graph evidence, other Source metadata, snapshots and Work.

Before writing, validate safe path ownership and read the registry, graph and
affected
metadata. Require exclusive workspace write coordination or a host capability
that can
conditionally promote each affected file only if its recorded identity is
unchanged; if safe
coordination cannot be established, stop before promotion. Prepare proposed
changes and
recoverable prior versions in safely owned staging, recording
`live-analysis-journal.json`
under the selected Source metadata with Source ID, safe paths, pre-write
identities,
intended checkpoint and phase, but no credentials or Source contents. Protect
staged
observations and backups as sensitive workspace data. Before each promotion,
recheck
affected files against the identities expected for the current phase, including
this
operation's already verified writes; if concurrent changes occur, stop without
overwriting
them. Record the phase before and after each mutation; do not assume multiple
writes are
atomic.

Before promoting any target, validate the staged projections and registry
together: check JSON
structures, projection and registered Source IDs, every observation's required
evidence fields
and individual `sourceId`, unique stable observation IDs, summary coverage and
checkpoint
correspondence, and graph endpoints and evidence. Check each observation
individually; do not
infer validity from the enclosing ID, a count or a sample. An explicitly
unknown value is
allowed only for a field whose value is unavailable under the evidence rules
above;
`sourceId` must always be present, nonempty and matching. If any check fails or
cannot be
performed, do not promote any target or advance the checkpoint; report the
failure and clean
up only safely owned staging and journal material when the unchanged pre-write
state has
been verified. After promotion, re-read all affected artifacts and repeat these
checks before
committing the checkpoint. If post-promotion validation fails, do not mark the
outcome or
checkpoint committed; follow the safe rollback and recovery rules below,
retaining the journal
and backups when recovery cannot be verified. Update `analysisStatus` and
`lastAnalyzedUtc`
only to reflect the verified outcome and reliable time; do not mark partial
coverage fully
analyzed. Do not replace old artifacts if ownership or verification is
uncertain.

For each target, record whether its pre-write state was absent or present and,
if present, its
content identity and backup path; record staged and promoted identities
separately. During
rollback, an originally absent target may be removed only when its current
identity is exactly
the one installed by this operation and safe ownership is verified. Record
phase transitions
durably, including verified commit or verified rollback. A journal remains
incomplete until
the complete outcome has been verified; a committed or rolled-back journal left
during cleanup
must be checked against the recorded identities before safely completing
cleanup. Treat
malformed, unowned or ambiguous journals as blockers, not permission to delete
files.

If interrupted, an incomplete journal blocks normal workspace operations that
read or write
the affected registry, graph or metadata until recovery; do not present a
partially promoted
graph as consistent. Before any recovery mutation, independently establish each
target's
actual current state and compute its content identity from the current file
bytes using the
same algorithm recorded in the journal. Compare that value with the recorded
identity allowed
for the intended action and phase; also verify the bytes of any staged file or
backup against
its recorded identity. A staged file matching the journal does not prove that
the current
target matches. A sole current writer, a phase label, file name, timestamp or
similar content
is not proof of identity. If the algorithm, file bytes or required comparison
cannot be
verified, or any target differs from every identity allowed for the intended
action, stop
without modifying any target, journal, staging or backup and report the blocker.

For rollback of a target that was absent before the operation, remove it only
if its
independently computed current identity exactly equals the recorded promoted
identity. If it
is already absent, verify that state and do not infer that a mismatching file
was safely
removed. For a previously present target, restore its backup only after
verifying both the
backup and the current target against their recorded identities for the
intended rollback;
never replace a concurrent edit. Recheck the relevant current identities
immediately before
each mutation, and stop if they changed. Complete verification or restore prior
versions only
when ownership and the intended outcome are unambiguous and no concurrent
changes would be
overwritten. On validation or promotion failure, restore and verify prior
affected artifacts
only when safe; retain the journal and backups if recovery cannot be verified.
After a
verified commit or rollback, remove only safely owned staging and backups and
then the journal.
Never claim atomicity or a completed checkpoint when recovery is uncertain.

## Report

Report the Source, provider mapping and scope, selection policy,
baseline/incremental/targeted
mode, coverage, query boundaries and checkpoint outcome, relevant discoveries
and
reconciliation, unsupported mappings, missing access, partial or failed work,
and recommended
next action. Do not claim a retained snapshot, whole-system completeness or
deployed behavior.
