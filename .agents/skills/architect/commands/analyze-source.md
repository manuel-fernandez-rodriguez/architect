# Command: Analyze Source

## Purpose

Use the AI agent's native inspection and search abilities to derive or refresh Knowledge from one registered Source, then reconcile that extracted Knowledge with existing workspace Knowledge.

No language-specific extractor or particular external tool is required. Git Source analysis requires an available capability to obtain or verify a local checkout.

## Inputs

Required:

- Registered Source ID

Optional:

- Analysis scope
- Areas to prioritize
- Maximum desired breadth
- reconciliationScope
- Repository revision or explicit request to analyze local changes

Supported `reconciliationScope` values in v1:

- `workspace`

Meaning of `workspace`:

- compare discoveries from the selected Source against all existing Knowledge in the Architecture Workspace;
- reuse or connect existing graph nodes when sufficiently supported;
- do not inspect the underlying Source of those existing nodes unless separately requested or required by a future command.

Default behavior when `Maximum desired breadth` is omitted:

- First analysis for an artifact or repository Source: `exhaustive`
- Subsequent analyses for the same Source: `incremental`

The workspace-owned conversational Source is populated incrementally through `capture-conversational-claim.md`, not an initial exhaustive analysis. For an explicit request to analyze it, report its incremental lifecycle and route new claims or corrections to that command; do not mark it exhaustively analyzed or change its status merely because it is empty.

Default behavior when `reconciliationScope` is omitted:

1. If the selected Source has never been analyzed: `workspace`
2. If the selected Source has already been analyzed: `workspace`

Note: rule 2 is a temporary v1 default and may evolve in later versions.

## Preconditions

1. Validate the Architecture Workspace.
2. Read `knowledge/sources.json` and resolve the Source ID.
3. Confirm that the Source is accessible.
4. Read `ontology/ontology-v1.md`.
5. Read existing metadata for this Source, if present.
6. Read existing graph nodes and relationships linked to this Source.
7. Resolve effective `reconciliationScope`.
8. For a repository Source, resolve and prepare the analysis revision as described below before inspecting Source contents.

If the Source is inaccessible, stop without fabricating results. Report what access or artifact is missing.

## Read and write boundaries

- Skill resources: read-only.
- Current Architecture Workspace: read and write only as described here.
- Target Source: read-only.
- Other attached Sources: do not inspect during this command's reconciliation phase. Reconciliation uses existing workspace Knowledge only.

## Repository revision selection and preparation

This procedure applies to Git repository Sources; non-Git Sources use their available version or revision mechanism instead. Attachment remains registration-only and does not prepare or analyze a checkout. Analyze Git Source contents only from a local checkout with a working tree; a remote file API or Git object view alone is not a checkout.

1. Honor an explicitly requested branch, tag, commit, or local working tree. Resolve an explicit branch or tag to its commit before inspection; if the requested revision cannot be resolved or accessed, report the failure and ask the user rather than substituting another revision. An explicit local-changes request is not a claim about a remote commit: record its base commit and that working-tree changes were included.
2. Otherwise, resolve the configured remote default branch and its latest commit using an available authenticated repository capability. If the default branch or its tip cannot be resolved, try remote `master`, then remote `main`, in that order. Do not select a local branch or assume its upstream matches the registered Source. If none can be resolved, report the attempts and ask the user for a usable revision or Source; stop without changing analysis artifacts until resolved. Never ask for credentials, initiate sign-in, or bypass access controls.
3. Pin the resolved commit for the entire analysis. Confirm the repository identity and inspect only content from that commit through a local checkout. A matching existing checkout may be used only after verifying its identity, commit, and clean status for the inspected content, including relevant untracked or ignored files. If cleanliness cannot be established, the checkout is dirty, or its commit differs, do not inspect it as the pinned revision. For an explicit local-changes request, use the requested local working tree and record its base commit and included changes instead of claiming a clean pinned snapshot.
4. If no suitable existing checkout is available, prepare an isolated local checkout with a working tree at the pinned commit in a safe location outside the user's existing checkout and the Architecture Workspace. Verify its repository identity, commit, and clean inspected content before analysis. Do not modify the remote Source or switch, reset, clean, overwrite, or otherwise alter the user's checkout. A separate checkout is preparation for this analysis, not a change to the registered Source. Use host capabilities or already available optional tools; do not install tools, require a particular executable, or create helper scripts.
5. If the selected commit cannot be accessed or a suitable local checkout cannot be prepared or verified, stop before inspecting Source contents or changing analysis artifacts and report the exact blocker and attempted methods; do not fall back to remote content inspection, silently substitute another revision, or claim successful analysis. If the branch advances during analysis, retain the pinned commit and report the observed change when known. Resuming a partial analysis must either continue at the recorded commit or explicitly resolve and report a new revision before refreshing affected findings.

## Content profile selection

1. If the registration has `contentTypes`, use those profiles; do not silently override an explicit classification. If accessible evidence suggests another profile or contradicts the supplied classification, report it and ask the user to confirm any change.
2. If `contentTypes` is absent, inspect the accessible contents of the selected Source for concrete evidence. Implementation files and project definitions can support `source-code`; substantive pages describing concepts or architecture can support `documentation`; operations and schemas in an API specification can support `api-contract`. A name or file extension alone is not sufficient. Examine enough of the selected Source to identify mixed content without treating incidental files as necessarily defining another profile.
3. Infer each applicable profile only when supported by direct evidence with high confidence. If the evidence is insufficient, contradictory, inaccessible, or leaves relevant profiles uncertain, describe the evidence and ask the user to categorize the Source using one or more supported profiles. Do not silently assume source code or omit a plausible profile.
4. If clarification is unavailable, stop before changing the registry, metadata, or graph; report the classification blocker and missing information. Do not claim successful analysis.
5. Once classification is resolved, record the effective profiles in the selected registration's `contentTypes` during the normal analysis update. In `source-summary.json`, record the classification origin (`user-supplied`, `user-confirmed`, `inferred`, or `unknown`), confidence, and concrete Source-relative evidence locators and rationale for each inferred profile. Retain a known prior origin and its evidence on subsequent analyses; use `unknown` when its provenance cannot be established, including after metadata was reset. A user-supplied or confirmed profile is not proof of the truth of Source claims. Preserve registration identity and unrelated properties.

## Discovery procedure

Determine effective breadth before discovery:

1. If `Maximum desired breadth` is explicitly provided, use it.
2. If omitted and the Source has no prior analysis timestamp/status (for example `lastAnalyzedUtc` is null or `analysisStatus` is `not-analyzed`), use `exhaustive`.
3. If omitted and the Source has prior analysis, use `incremental`.

Breadth expectations:

- `exhaustive`: attempt full-Source architectural coverage within this command's boundaries, including applicable DTO/event/API/dependency/concept discovery with evidence.
- `incremental`: prioritize changes since the last analysis signal (timestamps, metadata deltas, or explicitly provided commit/range when available) and refresh affected Knowledge while preserving stable IDs.

Analyze Source consists of these logical phases:

1. Extract Source-local Knowledge.
2. Reconcile extracted Knowledge with existing workspace Knowledge according to effective `reconciliationScope`.
3. Update Source-specific metadata.
4. Update the logical Knowledge graph.
5. Validate resulting metadata and graph.
6. Report discoveries, reconciliations, ambiguities, and contradictions.

Phase 1: Extract Source-local Knowledge

Apply all effective content profiles to the relevant artifacts, including multiple profiles in mixed Sources:

- `source-code`: inspect implementation, project and configuration evidence for Components, Services, APIs, Events, boundary DTOs, dependencies, and Concepts. Treat source-level implementation as evidence of implemented behavior within its observed scope, not as proof of deployment or runtime behavior.
- `documentation`: inspect substantive wiki and documentation pages, headings, links, diagrams, and examples for concepts, intent, architectural claims, and described implementation. Record page and section locators, the nature of each claim, and confidence. Concepts and intent may be useful even when implementation details are outdated, but do not assume any claim is correct solely because it is documented. Mark documented implementation claims as potentially stale and unverified unless supported by relevant verified implementation evidence; do not fabricate code artifacts or code-level relationships.
- `api-contract`: inspect applicable specifications and contract artifacts for declared APIs, operations, schemas, DTOs, and evidenced dependencies. A contract describes a declared interface, not proof of current implementation or deployment.

When documentation and implementation evidence conflict, preserve both with their respective locators, confidence, and a review-needed contradiction. Distinguish documented intent from observed implementation; prefer relevant verified code evidence when answering what is currently implemented, without asserting runtime behavior beyond the evidence. Reconciliation may use existing Knowledge from other Sources but must not silently inspect those Sources; if implementation evidence is missing or stale, report the claim as unverified and recommend targeted analysis of the relevant Source.

Use native codebase or artifact search to identify evidence for:

1. Components contained by the Source.
2. Services among those Components.
3. Exposed APIs and their operations or contract references.
4. Published and consumed Events.
5. Boundary DTOs associated with APIs, Events, clients, or provider contracts.
6. Component dependencies, including package, project, API, event, and configuration evidence.
7. Candidate business Concepts represented or referenced by technical artifacts.

Outbound API-call extraction is required when applicable to accessible implementation evidence. Documentation-only or contract-only Sources must not be reported as having no outbound calls merely because implementation was not inspected:

1. Inspect caller-side evidence such as explicit clients, typed clients, HTTP adapters/gateways, DI registrations, endpoint/base URL configuration, and direct call sites.
2. Derive caller-to-provider obligations as typed directed relationships (for example `calls` or `implements-contract`) when sufficiently evidenced.
3. If caller-side evidence exists but provider-side ownership cannot be confirmed from existing Knowledge, record one-sided provisional relationships with explicit evidence and review-needed status.
4. If implementation evidence was inspected and no outbound API-call evidence exists, record that finding explicitly; this is valid (for example event-only services). Otherwise report the extraction as not applicable or unverified, as appropriate.

Do not import every domain entity by default. Source-level entities may be recorded as evidence or metadata when architecturally relevant, especially when they represent a Concept or participate in a boundary, dependency, or current Work item.

Phase 2: Reconcile with existing workspace Knowledge

For this command, keep scope concepts distinct:

- Analysis scope: always the selected Source.
- Reconciliation scope: existing Knowledge set used to resolve identities and add connections.

When reconciling:

1. Compare selected-Source discoveries with existing nodes and relationships already present in workspace Knowledge.
2. Reuse existing nodes only when identity is supported by sufficient evidence.
3. Preserve stable node IDs when reusing existing nodes.
4. Do not merge nodes from similar names alone.

Identity evidence may include, as appropriate:

- exact package identity;
- project reference;
- package reference and version;
- fully qualified contract or type identity;
- API route plus provider identity;
- OpenAPI operation or schema identity;
- event contract identity;
- namespace and assembly identity;
- explicit client registration;
- endpoint configuration;
- publisher or consumer registration;
- source-controlled contract reference;
- other direct Source evidence.

Duplicate candidates:

1. If two nodes might match but evidence is insufficient, do not merge automatically.
2. Preserve both observations.
3. Record possible identity match and merge uncertainty in metadata or graph properties without introducing a new ontology node kind.
4. Include evidence for and against merging and an explicit confidence level.

Cross-Source relationships:

- Detect and persist typed, directed cross-Source relationships at Component/interface level when supported by evidence.
- Prefer precise semantics (`references`, `calls`, `publishes`, `consumes`, `defined-by`, `represents-concept`) over generic dependency labels.
- Preserve direction; do not represent APIs as `bidirectional`.
- For events, model publication and consumption as distinct directed relationships.
- For API interactions, persist caller-side `calls` relationships when outbound evidence exists, even if the provider match remains one-sided.

One-sided evidence:

1. If a cross-Source relationship is visible only from the selected Source, record that observation with exact selected-Source evidence.
2. Do not fabricate confirmed ownership in other Sources.
3. Mark ownership/match as unresolved or provisional through compatible metadata or graph properties.
4. Recommend targeted reanalysis of the related Source.

Contradictions and drift:

1. Retain the selected Source's observation and provenance; assess its scope and reliability rather than assuming it or the prior analysis is infallible.
2. Do not silently overwrite or discard conflicting existing Knowledge.
3. Record contradiction/drift in compatible metadata or graph properties with evidence.
4. Identify affected nodes/relationships and update confidence or review status as appropriate.

Graph preservation:

- Never regenerate the graph solely from the currently analyzed Source.
- Preserve unrelated Knowledge from other Sources.
- Absence from the current analysis is not proof of removal.

## Evidence and confidence

Every discovered node or relationship must include:

- Source ID;
- an evidence locator appropriate to the Source, such as relative file path, symbol, route, schema, package reference, or configuration key;
- confidence: `confirmed`, `high`, `medium`, or `low`;
- discovery method: `agent-inspection`;
- last observed timestamp when reliably available.

For reconciled cross-Source updates, retain contributing Source IDs and evidence per contributing observation when available.

One-sided evidence must be distinguishable from corroborated evidence when the schema supports it.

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

Record reconciliation outcomes (for example reused identities, possible duplicates, one-sided links, contradictions, and review-needed items) in these Source-specific metadata files and/or compatible graph properties.

For a Git Source, record in `source-summary.json` the requested revision or default/fallback selection, resolved branch or tag when applicable, pinned commit, resolution time when reliably available, and inspection method (matching clean checkout or isolated local checkout). For explicit local-changes analysis, record the base commit and the inclusion of local changes rather than implying a clean remote snapshot. Preserve prior evidence and flag findings requiring refresh if a resumed analysis changes revision.

Include extraction/reconciliation coverage counters in `source-summary.json` when possible, such as:

- outbound client registrations found;
- outbound call-site candidates found;
- `calls` relationships created;
- one-sided call relationships created.

## Graph update

Update `knowledge/graph.json` with reviewed or sufficiently evidenced nodes and typed, directed relationships.

At minimum:

- link each discovered Component to its Source;
- link Services to their Component identity where distinct;
- link APIs, Events, and DTOs to owning or using Components;
- represent publication and consumption as separate directed relationships;
- link technical representations to candidate Concepts only with explicit confidence and evidence;
- avoid repository-level dependencies when component-level evidence exists.

During reconciliation, graph updates may:

- add new nodes/relationships;
- reuse existing nodes;
- add evidence to existing nodes/relationships;
- adjust confidence;
- mark provisional/contradicted/review-needed status using compatible properties.

When outbound API-call evidence exists, graph updates should include caller-side `calls` relationships or explicit one-sided provisional alternatives with evidence.

Do not add new ontology node kinds for reconciliation metadata.

## Restrictions

- Do not modify Source.
- Do not execute Source code merely to discover architecture.
- Do not require scripts, compiler APIs, or language runtimes.
- Do not conflate similarly named DTOs or entities into one Concept without evidence.
- Do not overwrite Work artifacts.
- Do not claim whole-system completeness from analyzing one Source.
- Do not silently downgrade first-time analysis below `exhaustive` when breadth is omitted.
- Do not inspect other Sources during `workspace` reconciliation for this command.
- Do not merge similarly named items without sufficient identity evidence.

## Validation

1. Re-read every changed JSON file.
2. Check JSON validity and required structure.
3. Verify all new graph relationships reference existing node IDs.
4. Verify every Source-derived item has evidence and confidence.
5. Verify the registered Source's `analysisStatus` and observation summary are updated.
   - Verify `contentTypes` and the classification origin and evidence in `source-summary.json` match the effective profiles; inferred profiles must have high-confidence evidence.
6. Verify unrelated existing Knowledge was preserved.
7. Verify cross-Source relationships remain typed and directed.
8. Verify reconciliation defaults and effective scope were applied and recorded.
9. Verify outbound call evidence and `calls` relationship outcomes are consistent:
   - if outbound call evidence exists, `calls` edges or one-sided provisional call edges must exist;
   - if inspected implementation has no outbound call evidence, do not fail for missing `calls` edges and report that absence explicitly;
   - if implementation was not inspected, report outbound call coverage as not applicable or unverified rather than claiming there are no calls.
10. Verify no files in the Source or skill directory changed.
11. For repository Sources, verify the recorded revision and inspection method match the content actually inspected; verify the existing checkout was not modified and any local-changes override is explicitly recorded. Report unresolved revision or access blockers rather than marking analysis successful.

## Response contract

Report:

- selected Source;
- selected repository revision, branch selection or explicit override, pinned commit, inspection method, and any revision or access limitation;
- effective content profiles, classification origin, evidence and any uncertainty or user confirmation;
- effective analysis scope;
- effective breadth used (`exhaustive` or `incremental`) and why;
- requested or defaulted `reconciliationScope` and effective value;
- whether the Source was previously analyzed;
- Components and Services discovered;
- counts and summaries for APIs, Events, DTOs, Dependencies, and Concept candidates;
- newly discovered nodes and relationships;
- cross-Source dependencies discovered;
- existing nodes reused and identities reconciled;
- possible duplicates requiring review;
- relationships with corroborated cross-Source evidence;
- relationships with one-sided evidence;
- contradictions or drift;
- low-confidence and unresolved findings;
- outbound-call extraction coverage and outcomes;
- files updated;
- recommended targeted reanalysis.
