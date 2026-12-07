# Guidance: Context-Bounded Analysis

## Applicability

Apply this guidance whenever Architect analyzes an artifact, repository, live
project-management Source, or performs a Knowledge-oriented architecture
investigation.

This guidance governs how the agent loads and carries information in its active
reasoning context. It does not reduce the required analysis scope, evidence
standard, reconciliation scope, or validation requirements.

## Core policy

Architect must use a bounded working set instead of repeatedly loading the
complete Knowledge graph, complete Source metadata, or unrelated Source files.
Bounded loading is a context-management policy, not permission to narrow the
requested analysis.

Full-Source exhaustive analysis may still be completed through multiple bounded
batches. Incremental analysis must still inspect all relevant changes within
the reliable increment boundary.

Omission from a batch is not evidence of deletion, absence, invalidity, or
supersession. A bounded batch must retain enough durable evidence to resume
later. Summarization must never discard Source IDs, revisions, evidence
locators, confidence, stable IDs, relationship direction, or unresolved status.

## Initial control-plane loading

The initial working set contains only:

- the Architecture Workspace descriptor;
- the selected Source registration;
- the ontology invariants needed for the command;
- the selected Source's verified snapshot manifest or live Source access state;
- the selected Source's compact analysis-control fields;
- the current `analysisCursor`, if present;
- only the command and guidance documents applicable to the operation.

The initial context must not include:

- the complete `knowledge/graph.json`;
- complete metadata files for unrelated Sources;
- all Source-specific metadata sections;
- all Source files;
- all Work artifacts;
- raw content from unrelated Sources.

For live project-management Sources, the control plane additionally includes
only the selected scope, selection policy, reliable change boundary, and access
status required by the live-source procedure.

## Selective Knowledge orientation

Retrieve only:

- nodes owned by or contributing to the selected Source;
- relationships whose evidence cites the selected Source;
- direct identity candidates matching the current batch's component, package,
  project, API route, event, DTO, symbol, configuration key, or contract;
- direct neighbors needed to understand a discovered relationship;
- transitive neighbors only when necessary for the current question or
  reconciliation decision.

Preserving unrelated Knowledge does not require loading unrelated records into
active context. Unrelated records remain in the persisted graph and must not be
regenerated or deleted.

## Bounded batch definition

A batch is a coherent, Source-relative architectural slice that can be
inspected, reconciled, persisted, and validated independently.

Typical batches include:

- one project or component;
- one API/controller family;
- one event publication or consumption area;
- one outbound client and its registrations or call sites;
- one persistence or configuration subsystem;
- one DTO or contract family;
- one domain concept and its directly evidenced representations;
- one changed-file cluster during incremental analysis.

A batch has:

- a stable batch ID;
- a declared Source revision or live observation boundary;
- a Source-relative file or item scope;
- explicit inclusion and exclusion boundaries;
- expected evidence types;
- pending follow-up questions;
- a reconciliation target set.

A batch must not claim whole-Source completeness unless all required batches
have completed and final validation has succeeded.

## Batch lifecycle

For each batch:

1. Determine the batch ID and scope.
2. Reopen only the relevant cursor and prior checkpoint data.
3. Identify the Source-relative files or live items needed.
4. Load the smallest coherent set of Source content needed to inspect them.
5. Load only graph nodes, relationships, and metadata needed for exact identity
   matching and direct reconciliation.
6. Extract Components, Services, APIs, Events, DTOs, Dependencies, Concepts,
   calls, publications, consumptions, and contradictions as applicable.
7. Attach Source ID, revision or observation boundary, locator, confidence, and
   discovery method to every finding.
8. Reconcile exact identities first, then direct neighbors, then transitive
   neighbors only when justified.
9. Persist Source-specific projections and graph changes through the command's
   normal safe-write procedure.
10. Persist the compact batch checkpoint before beginning another batch.
11. Validate changed artifacts and graph references.
12. Release raw batch material from the active reasoning context.

A previous batch's raw Source content must not substitute for reopening the
cited locator when verification is required.

## Progressive expansion

Use three evidence-driven levels:

- **Level 1 — exact identity:** same package identity, project reference,
  fully qualified type, route plus provider, event contract, registration, or
  other direct identity evidence;
- **Level 2 — direct neighborhood:** immediate owner, caller, provider,
  consumer, publisher, referenced DTO, or directly connected Concept;
- **Level 3 — transitive neighborhood:** dependencies of dependencies, indirect
  consumers, or broader impact paths, loaded only when the current request
  requires them.

Similar names alone do not justify expansion or merging.

Distinguish between:

- an uninspected neighbor;
- a neighbor inspected and found unrelated;
- a neighbor with provisional identity;
- a contradicted relationship;
- a relationship absent only from the current batch and therefore unresolved.

## Durable checkpoint policy

Require a compact `analysisCursor` in the selected Source's
`source-summary.json`, unless the command already has a more authoritative
Source-specific cursor location. Adapt the following shape to the existing
metadata style without inventing a timestamp when a reliable clock is
unavailable:

```json
{
  "analysisCursor": {
    "revision": "<pinned-revision-or-null>",
    "strategy": "bounded-batches",
    "breadth": "exhaustive",
    "lastCompletedBatch": "api-bnpl-002",
    "completedBatches": ["components-001", "api-bnpl-001"],
    "completedAreas": ["components", "api"],
    "pendingAreas": ["events", "outbound-integrations", "deployment"],
    "nextSuggestedBatch": "outbound-integrations-001",
    "lastBatchStableIds": [
      "component:example-api",
      "api:example-orders"
    ],
    "unresolvedQuestions": [
      "Provider identity remains one-sided"
    ],
    "outboundCallCoverage": "partial",
    "updatedUtc": "<reliable-timestamp-or-null>"
  }
}
```

The cursor remains compact:

- store IDs, scopes, locators, statuses, and counts;
- do not copy Source contents into it;
- do not copy the full graph into it;
- do not store credentials, tokens, or sensitive excerpts;
- do not duplicate every graph finding if Source-specific projections retain it.

A cursor update is not a successful analysis commit by itself. It may advance
only after the corresponding metadata and graph changes are validated.

## Resume and interruption behavior

Resumed analysis must:

- verify the selected Source identity and revision again;
- verify the current cursor and any active journal;
- skip already committed batches when revision and scope still match;
- reopen a batch when its commit is incomplete, ambiguous, stale, or affected
  by a revision change;
- preserve stable IDs and prior evidence;
- never treat an omitted batch as deleted;
- report pending and unresolved batches explicitly.

If a checkpoint says it completed but the corresponding metadata or graph cannot
be verified, do not trust the cursor blindly. Reconcile it against actual
artifacts before resuming.

## Full-workspace exceptions

Permit full-workspace loading only when required by:

- an explicitly requested whole-system question;
- reset or recovery procedures;
- final graph structural validation;
- a schema or reference audit that cannot be performed safely by selective
  lookup;
- a promotion or rollback procedure requiring complete consistency checks.

State in the response when a full load occurred and why.
