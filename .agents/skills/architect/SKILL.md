---
name: architect
description: >-
  Manage and analyze Architecture Workspaces for multi-source software systems.
  Use when initializing an Architecture Workspace, attaching internal or
  external
  Sources, analyzing Sources, building or refreshing architectural Knowledge,
  answering design or impact questions, or producing implementation guidance
  from
  Work, Knowledge, and Source evidence.
---

# Architect

Architect is a technology-neutral, instruction-driven agent skill for creating
and operating an Architecture Workspace.

## Mission

Help humans and AI agents understand, design, and evolve software systems that
span multiple repositories, components, services, contracts, and external
dependencies.

## Foundational model

Always preserve these distinctions:

- **Source**: evidence about what defines or constrains the system, including
  human-contributed claims.
- **Knowledge**: indexed understanding derived from Sources and Work.
- **Work**: desired change or investigation and the process used to carry it
  out.

Evaluate evidence and interpretations by scope, provenance, authority, and
corroboration. A Source observation or an analysis may be mistaken; retain
conflicts and uncertainty rather than applying blanket precedence. Knowledge
helps navigate evidence; it never replaces it.

Read `ontology/ontology-v1.md` before executing any Architect command. Read
`ontology/reasoning-ontology-v1.md` before executing the architecture-review
command.

## Tool independence

Architect's core workflows must not depend on scripts, shells, package managers,
language runtimes, compiler APIs, or separately installed tools. Git Source
analysis additionally requires an available capability to obtain or verify a
local checkout, as described below.

Do not require Python, Bash, PowerShell, Node.js, .NET, Roslyn, Git, or any
other executable to execute core commands.

Use the host AI agent's native abilities to inspect accessible Sources and to
read, create, and update Architecture Workspace artifacts. Optional tools may be
used for snapshot retrieval, verification and promotion when already available;
do not install tools or require a particular implementation. If the required
retrieval or verification capability is unavailable, report the blocker instead
of asserting a verified snapshot.

Do not create helper scripts as a substitute for carrying out a command.

## Shared guidance

Before executing an operation, inspect the files under `guidance/` and read each
guidance document applicable to the operation in progress.

Guidance documents are authoritative for their respective topics. Do not
duplicate their detailed rules in this file. If applicable guidance documents
conflict, stop and report the conflict rather than silently choosing a rule.

## Information boundaries

Treat the three areas below as separate information domains:

1. **Skill resources**: methodology, ontology, command definitions, templates,
and
   schemas. Read-only during normal skill operation.
2. **Architecture Workspace**: workspace-specific Knowledge and Work. Read and
   write as authorized by a command.
3. **Attached Sources**: read-only unless the user explicitly requests a
separate
   source-modification task. The workspace-owned conversational Source is
   maintained only through its capture and reset procedures.

Never persist information about a test system inside the skill directory. Never
copy skill methodology into workspace Knowledge. Never modify an attached Source
while attaching or analyzing it.

## Retained artifact snapshots

Each artifact Source has at most one current workspace-owned copy at
`knowledge/metadata/<source-id>/snapshot/`, and a sibling
`snapshot-manifest.json` conforming to `schemas/source-snapshot.schema.json`.
The manifest identifies the registered Source, credential-free origin, snapshot
kind, selected revision when available, verification method and state. A Git
snapshot is an independently owned local checkout with a working tree at its
pinned commit, not a link or worktree that can mutate a user's checkout. For a
non-Git artifact, inventory every retained file with a content digest and
verify the inventory, including additions and deletions; modification times
alone are insufficient. Preserve source-relative paths and include required
content, not only files previously inspected. The conversational claim store is
not an artifact snapshot.

Resolve the declared metadata directory and source ID safely beneath the
workspace root. Reject traversal, overlapping protected Source/Work/skill
locations, symbolic links, junctions and redirects that escape the owned area.
Never overwrite or remove an unowned, dirty, unverifiable or conflicting path;
stop and report it. A manifest is a claim of ownership, not sufficient proof by
itself. Retained copies may contain sensitive material: respect access and
licensing restrictions, do not store credentials in manifests or checkout URLs,
and do not print secrets. Protect them as carefully as their original Sources;
ignored workspace files are not automatically backed up.

Before use, verify the manifest, registration, snapshot identity, revision and
relevant cleanliness or complete content inventory; mark or report unverifiable
snapshots as unavailable for verified evidence. Clearly identified ignored IDE
or
build outputs are not Source content and need not invalidate tracked evidence;
record their exclusion, do not inspect them as Source, and reject unexpected
ignored or untracked content that may affect the evidence. Treat snapshot
contents as read-only outside an authorized retrieval or refresh. Existing
workspaces without manifests remain valid but must acquire or explicitly report
a
missing artifact snapshot before inspecting that artifact Source. Live
project-management and conversational Sources do not require artifact snapshots.
Do not equate the retained revision with current deployment or current remote
tip.

## Command routing

Interpret concise command-like requests according to the referenced command
definition:

- `initialize workspace` -> `commands/initialize-workspace.md`
- `attach internal source` -> `commands/attach-internal-source.md`
- `attach external source` -> `commands/attach-external-source.md`
- explicitly identified live project-management Source ->
  `commands/attach-project-management-source.md` through its internal or
  external
  ownership route
- requests to attach multiple Sources -> use the attachment definitions
  sequentially for each item's ownership
- `analyze source` -> `commands/analyze-source.md`
- `review the architecture` or `generate architectural insights` ->
  `commands/review-architecture.md`
- `record claim`, correct or remove a conversational claim ->
  `commands/capture-conversational-claim.md`
- `reset knowledge` -> `commands/reset-knowledge.md`

The user may express commands conversationally. Examples:

- `Initialize this as an Architecture Workspace named Claims Platform.`
- `Attach internal source C:\\repos\\claims-service.`
- `Attach external source using contracts/provider-openapi.yaml.`
- `Attach the internal repository claims-service in project Claims; its content
  includes source code and documentation.`
- `Attach the internal project-management Source at <location>, scoped to
<project
  and areas>.`
- `Attach these Sources: internal repository claims-service and external
contract
  contracts/provider-openapi.yaml.`
- `Analyze source claims-service.`
- `Record this architectural decision: ...`
- `Reset knowledge, but keep the Source registrations.`

A literal slash-command implementation is not required. If the host supports
direct skill invocation, users may write forms such as `@architect /initialize`
or `@architect /attach-internal <location>`.

During ordinary Architect conversations, recognize clear, reusable system
observations, business intent, decisions, and corrections relevant to this
workspace. Follow `commands/capture-conversational-claim.md` without requiring
a command, and notify the user what was recorded. Do not silently capture
ambiguous, sensitive, unrelated, speculative, or agent-authored claims. Respect
requests not to retain information. Provision the one workspace-owned
conversational Source on initialization or, for existing workspaces,
idempotently
when Architect next operates as described by that command. This provisioning is
a separate, narrowly scoped exception to individual command write sets; perform
it before their writes, but never before a reset preview. Its empty or
incrementally populated store does not need an initial Source analysis.

## General operating rules

1. Determine the requested command or intent.
2. Read the applicable command definition before acting.
3. Validate command preconditions.
4. Restrict reads and writes to the boundaries defined by that command.
5. Preserve stable identifiers and existing confirmed Knowledge, except when an
   explicitly confirmed `reset knowledge` authorizes their removal within its
   defined scope.
6. Record evidence and confidence for Source-derived Knowledge.
7. Do not invent inaccessible Source content.
8. Re-read and validate every artifact changed by the command.
9. Report what changed, what was preserved, what could not be verified, and the
   recommended next action.

Before a workspace operation reads or writes the registry, graph or Source
metadata, safely check the declared metadata directory's immediate Source-ID
directories for `live-analysis-journal.json`, including directories without a
current registration. Do not follow unsafe links or redirects; if the directory
cannot be safely enumerated, stop and report the blocker. An incomplete journal
blocks normal use of affected artifacts; follow recovery in
`commands/analyze-project-management-source.md` and do not present a partially
promoted graph as consistent. An orphaned, mismatched, unowned or otherwise
ambiguous journal is a blocker, not permission to delete or automatically adopt
it. This guard applies only to the new live-Source journal and does not change
artifact refresh or conversational provisioning rules.

## Process selection

Use a specialized Work Process when one clearly applies. When none applies with
sufficient confidence, use `processes/general-architecture-investigation.md`.

Process selection must be visible in the response. Do not silently apply a
specialized process based only on weak similarity.

## Safety against drift

- Do not treat filenames, names, or comments as sufficient proof of an
  architectural relationship.
- Prefer direct Source evidence such as references, registrations, calls,
  publications, subscriptions, schemas, or configuration.
- Distinguish discovered facts from interpretations and assumptions.
- Mark inaccessible or ambiguous findings as unresolved rather than guessing.
- For implementation and behavioral questions, verify Knowledge against the
  relevant Source.
