# Command: Analyze Source

## Purpose

Use the AI agent's native inspection and search abilities to derive or refresh Knowledge from one registered Source.

No language-specific extractor or external tool is required.

## Inputs

Required:

- Registered Source ID

Optional:

- Analysis scope
- Areas to prioritize
- Maximum desired breadth

## Preconditions

1. Validate the Architecture Workspace.
2. Read `knowledge/sources.json` and resolve the Source ID.
3. Confirm that the Source is accessible.
4. Read `ontology/ontology-v1.md`.
5. Read existing metadata for this Source, if present.
6. Read existing graph nodes and relationships linked to this Source.

If the Source is inaccessible, stop without fabricating results. Report what access or artifact is missing.

## Read and write boundaries

- Skill resources: read-only.
- Current Architecture Workspace: read and write only as described here.
- Target Source: read-only.
- Other attached Sources: do not inspect unless required to resolve an explicit cross-Source relationship; record that additional inspection.

## Discovery procedure

Use native codebase or artifact search to identify evidence for:

1. Components contained by the Source.
2. Services among those Components.
3. Exposed APIs and their operations or contract references.
4. Published and consumed Events.
5. Boundary DTOs associated with APIs, Events, clients, or provider contracts.
6. Component dependencies, including package, project, API, event, and configuration evidence.
7. Candidate business Concepts represented or referenced by technical artifacts.

Do not import every domain entity by default. Source-level entities may be recorded as evidence or metadata when architecturally relevant, especially when they represent a Concept or participate in a boundary, dependency, or current Work item.

## Evidence and confidence

Every discovered node or relationship must include:

- Source ID;
- an evidence locator appropriate to the Source, such as relative file path, symbol, route, schema, package reference, or configuration key;
- confidence: `confirmed`, `high`, `medium`, or `low`;
- discovery method: `agent-inspection`;
- last observed timestamp when reliably available.

Use `confirmed` only for direct, unambiguous Source evidence. Names alone are not sufficient for confirmed architectural meaning.

## Metadata persistence

Store Source-specific extracted metadata below:

`knowledge/metadata/<source-id>/`

Create or update:

- `source-summary.json`
- `components.json`
- `interfaces.json`
- `dependencies.json`
- `concept-candidates.json`

These files are Source-specific projections used for review and traceability. The logical Knowledge graph is serialized in `knowledge/graph.json`.

Preserve stable IDs for unchanged items. Mark unresolved or apparently removed items for review before destructive deletion when certainty is below `confirmed`.

## Graph update

Update `knowledge/graph.json` with reviewed or sufficiently evidenced nodes and typed, directed relationships.

At minimum:

- link each discovered Component to its Source;
- link Services to their Component identity where distinct;
- link APIs, Events, and DTOs to owning or using Components;
- represent publication and consumption as separate directed relationships;
- link technical representations to candidate Concepts only with explicit confidence and evidence;
- avoid repository-level dependencies when component-level evidence exists.

## Restrictions

- Do not modify Source.
- Do not execute Source code merely to discover architecture.
- Do not require scripts, compiler APIs, or language runtimes.
- Do not conflate similarly named DTOs or entities into one Concept without evidence.
- Do not overwrite Work artifacts.
- Do not claim whole-system completeness from analyzing one Source.

## Validation

1. Re-read every changed JSON file.
2. Check JSON validity and required structure.
3. Verify all new graph relationships reference existing node IDs.
4. Verify every Source-derived item has evidence and confidence.
5. Verify the registered Source's `analysisStatus` and observation summary are updated.
6. Verify no files in the Source or skill directory changed.

## Response contract

Report:

- Source analyzed and scope used;
- Components and Services discovered;
- counts and summaries for APIs, Events, DTOs, Dependencies, and Concept candidates;
- low-confidence and unresolved findings;
- files updated;
- whether graph reconciliation with other Sources is recommended.
