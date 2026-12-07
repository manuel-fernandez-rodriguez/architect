# architect

A technology-neutral, instruction-driven agent skill for creating and operating
Architecture Workspaces.

## Install

Place the `architect` directory in one of the skill locations supported by your
Copilot host.

Project skill:

- `.github/skills/architect`
- `.agents/skills/architect`
- `.claude/skills/architect`

Personal skill:

- `~/.copilot/skills/architect`
- `~/.agents/skills/architect`

The important final path is `<skills-directory>/architect/SKILL.md`.

## First test

Open an empty disposable repository or folder in a host that supports agent
skills, then ask Copilot to use Architect:

```text
Use the architect skill.

Command: Initialize Workspace
Name: Architecture Playground
```

After checking the generated artifacts:

```text
Use the architect skill.

Command: Attach Internal Source
Location: C:\myrepos\my-awesome-repo
```

Then:

```text
Use the architect skill.

Command: Analyze Source
Source: my-awesome-repo
```

Then review the committed Knowledge:

```text
Review the architecture.
```

This creates or updates the isolated `knowledge/reasoning.json` artifact. It
can backfill an existing workspace with partial Source analysis and does not
require reanalyzing Sources.

Initialization also creates one empty, workspace-owned conversational Source.
During normal Architect work, clear relevant human claims are captured
incrementally
and reported without requiring a command. An explicit request such as `Record
this
decision: ...` uses the same capture workflow. Claims retain provenance and
uncertainty; they are not automatically authoritative implementation facts. The
user
can request correction or removal. Credentials and sensitive personal
information
are not captured.

Attachment retains one verified, workspace-owned snapshot per artifact Source at
`knowledge/metadata/<source-id>/snapshot/`, with a sibling provenance manifest;
it
does not analyze the Source. Git snapshots are clean checkouts pinned to a
selected
commit. Non-Git snapshots use a verified content inventory. Analysis and
targeted
cross-Source questions use these copies, not presumed current deployments.
Refresh
stages a new snapshot and corresponding Knowledge with journaled recovery; it
does
not retain historical snapshots by default. Existing analyzed Sources missing
snapshots are recovered at recorded revisions, not refreshed silently.

Snapshots may contain sensitive or licensed material. Restrict access, respect
copying rights, avoid persisting credentials, and account for storage. Workspace
data may be ignored by the skill repository and is not automatically backed up;
arrange an appropriate private backup separately.

For any Source requiring authentication, Architect follows the shared [Source
authentication procedure](guidance/source-authentication.md). An optional
user-managed
protected credential can be used when the host can handle it safely; no
particular
provider, connector or credential mechanism is required. Do not share secrets in
chat.

Existing valid workspaces acquire the conversational Source idempotently when
Architect next operates. Its store is separate from derived graph Knowledge and
does not need an initial exhaustive analysis. Resetting Knowledge removes its
durable claims in both modes; `keep sources` retains an empty conversational
Source.
Local removal cannot erase chat history or external copies.

## Live project-management Sources

Explicitly attach a project-management Source as internal or external, giving
its
reusable service address and selected scope. The stored address must not contain
credentials or signed parameters; this does not imply anonymous access. The
agent
needs an authenticated read-only capability, and knowing Azure DevOps, Jira, or
another provider does not establish access.

If the host has no suitable connection or authentication has expired, the agent
can
guide you to configure or renew access through the host or provider's secure
interface. If the host supports a secure interactive sign-in, the agent may
initiate
it only after your explicit approval. Complete authentication outside chat; do
not
share passwords or tokens in the conversation. The agent verifies the selected
scope
and checks access again for later analysis or targeted retrieval. You may
explicitly
request deferred registration if access cannot yet be verified. No particular
provider tool or installation is required. Attachment registers the Source
without
analyzing work items or retaining a snapshot.

Analysis selects active items, a user-agreed recent-completion window, explicit
references and known architecturally significant decisions or constraints, and
reports scope and coverage. Older items can be retrieved when relevant. Evidence
may include terminology, requirements, decisions, rationale, risks, planned
changes
and other relevant information. Items do not automatically become graph nodes,
and
intent is not proof of implementation or deployment. Incremental analysis
requires a
reliable change boundary; partial or targeted results do not advance the general
checkpoint.

## Updating an existing workspace

1. Before relying on the updated skill, run the compatibility and provider
   scenarios below against a disposable representative workspace, preferably a
   sanitized copy of the actual workspace. Do not treat schema validation alone
   as
   proof that an in-progress analysis can safely continue.
2. Reach a safe checkpoint between agent operations and stop workspace writers.
   Resolve incomplete refresh or live-analysis journals before upgrading; do not
   replace skill instructions during an active operation.
3. Make and verify a private, consistent backup of the entire Architecture
Workspace
   and the prior skill copy. Include ignored or untracked Knowledge, Work,
   metadata,
   owned snapshot checkouts, manifests and any relevant recovery material; a Git
   commit of tracked files alone may be incomplete. Verify a restore into an
   isolated
   location, including snapshot identities and revisions, before relying on the
   backup. Protect sensitive and licensed data.
4. Update the skill copy, validate the existing workspace, and resume the
selected
   Git/wiki analysis at its recorded revision. The upgrade itself does not
   migrate or
   reanalyze Sources. Review reported changes and preserve existing evidence.
   Then
   explicitly attach and analyze a project-management Source if desired.
5. If verification fails, stop workspace writers and investigate before further
   changes. Do not blindly restore a backup over newer or concurrent work. The
   previous skill may not understand a registry containing the new profile;
   reverting
   the skill after attaching a live Source may require a deliberate, verified
   workspace recovery that preserves later work.

## Conversational Source validation

Use disposable workspaces and fictional, non-sensitive claims. Check behavior
rather than running scripts as part of skill commands:

- Initialize a new workspace: verify exactly one registered conversational
Source
  and an empty schema-valid store, with no sample claims or graph nodes. Run
  Architect in a valid older workspace twice; verify one Source and store,
  existing
  claims and unrelated Knowledge preserved, and provisioning reported only when
  it
  changes artifacts.
- Simulate interrupted provisioning with only a valid registration or only a
valid
  store. Verify only the missing counterpart is created. For mismatched
  identity, an
  unsafe path, duplicate IDs, or a conflicting file, verify no overwrite and an
  explicit blocker.
- Provide a clear business rule during ordinary chat and an explicit `record
claim`
  request. Verify both use the same schema, stable locator, attribution when
  known,
  scope, type, confidence and verification status; notify the user. Repeating
  an exact
  same-scope claim must not create a duplicate.
- Provide an ambiguous statement, speculative question, unrelated instruction,
  credential, or sensitive personal information. Verify no automatic
  persistence,
  clarify when appropriate, and never write secrets. Verify a request not to
  retain
  information is respected.
- Correct and retract a claim, and separately request removal. Verify
provenance and
  supported contradictory evidence remain for corrections; removed text and its
  derived
  references are cleaned up without deleting independently supported Knowledge.
  Simulate
  an interrupted write and verify an accurate report and idempotent recovery.
- Compare conflicting human claims and verified code evidence in different
scopes.
  Verify neither is silently discarded, status reflects uncertainty, and no
  deployment
  or provider relationship is invented. Confirm reconciliation does not inspect
  unrelated
  underlying Sources.
- Validate old registries without `conversation` and existing Git Source
workflows
  against the updated schemas and checkout rules. Use the reset scenarios below
  for
  both modes and path safety.

## Source attachment and analysis validation

Use a disposable workspace and disposable Source fixtures. No fixture needs to
be
modified by Architect.

### Context-bounded analysis validation

Use a disposable workspace with a large graph and multiple unrelated Sources.
Analyze one selected Source through multiple batches and compare behavior and
persisted artifacts, not only schema validation. Verify that:

1. The selected Source is analyzed through multiple bounded batches.
2. Unrelated graph records are not loaded into an active batch working set.
3. Unrelated Source metadata is not loaded into ordinary batches.
4. An interruption after a committed batch resumes from `analysisCursor`.
5. Resume does not replay the valid committed batch.
6. Stable IDs, evidence locators, confidence, and review status survive across
   batches.
7. A relationship needing direct-neighbor expansion is reconciled correctly.
8. A relationship needing transitive expansion is loaded only when required.
9. Omitted findings are not deleted or marked absent.
10. Final full structural validation checks graph references and metadata.
11. Full-workspace loading is reported only when an exception justifies it.
12. The cursor contains no raw Source contents, credentials, or complete graph
    serialization.
13. A revision change or stale cursor requires safe reinspection.
14. An incomplete journal blocks ordinary analysis before any bounded batch is
    loaded.
15. The final artifacts retain the selected Source's evidence and cursor state.

Schema validation alone is insufficient; scenarios must compare behavior and
persisted artifacts, including bounded loading and resume behavior.

- Attach internal and external Sources with supplied `contentTypes`; verify
attachment
  creates verified snapshots without analyzing content or changing the graph.
  Verify
  deferred registration has no invented snapshot and an existing registration
  with no
  `contentTypes` remains valid.
- Analyze untyped code, documentation, and API contract fixtures with clear
evidence;
  verify inferred profiles and evidence are recorded. Analyze a mixed fixture
  and verify
  all relevant profiles are applied.
- Use an ambiguous or inaccessible fixture: verify classification is not
guessed,
  clarification is requested when appropriate, and no analysis artifacts change
  if
  clarification is unavailable.
- Analyze documentation containing concepts and an outdated implementation claim
  alongside previously analyzed code evidence. Verify page-level evidence,
  retained
  concept and intent, a recorded discrepancy, and preference for verified code
  when
  reporting current implementation. Confirm other Sources are not reinspected.
- Resolve a name with an available authenticated host capability; test
ambiguous names
  and missing or inaccessible lookup and verify no repository is guessed or
  credentials
  stored.
- Attach a mixed internal/external batch with a duplicate within the batch, a
registry
  duplicate, an ID conflict, an inaccessible item, and valid items. Verify
  per-item
  outcomes and sequential persistence. Simulate a registry failure and verify
  later
  items are not processed and earlier successes are reported.
- For documentation-only analysis, verify outbound implementation-call coverage
is not
  claimed complete; confirm Source files and unrelated Knowledge and Work remain
  untouched.
- Analyze repository fixtures with default branches named `master`, `main`, and
  another name. Verify the configured remote default takes precedence, with
  `master`
  and then `main` tried only when the default cannot be resolved. If all
  attempts
  fail, verify the agent reports them, asks the user, and does not change
  analysis
  artifacts.
- Verify an explicit branch, tag, or commit overrides the default and is
pinned; an
  inaccessible explicit revision must not silently fall back. Verify an explicit
  local-changes request is labeled as such and its base commit is recorded.
- Test clean, dirty, stale and identity-mismatched checkouts and relevant
untracked or
  ignored files. Verify retained checkout identity and commit; original
  checkouts and
  remote Sources remain untouched.
- Make checkout preparation or verification unavailable while remote file or
Git object
  access remains available. Verify retrieval and analysis report a blocker
  without
  claiming a verified snapshot; explicit deferred registration remains
  possible. Verify
  local changes are separately identified.
- Advance the remote and resume a partial analysis: verify it remains pinned
until
  explicit refresh. Refresh with changed, removed and renamed files and
  unchanged
  consumers; verify affected findings are revalidated or stale, provenance is
  retained
  and unrelated Knowledge survives. Interrupt each promotion phase and verify
  journal
  recovery or safe blocking without presenting an inconsistent pair.
- Test non-Git snapshots with changed content preserving timestamps, additions
and
  deletions; verify complete digest inventories detect changes. Test unsafe
  links,
  unowned targets, unavailable revisions and interrupted staging. Verify
  targeted
  multi-Source questions cite each snapshot revision and missing coverage.

## Project-management Source and compatibility validation

Run these behavioral scenarios in an isolated disposable agent host with
fictional,
non-sensitive data and a read-only test capability. The capability may simulate
provider
responses; none of these scenarios authorizes querying or modifying a real
workspace or
provider. Compare complete pre/post artifacts, not just counts, and validate
JSON against
the schemas. The examples below are not an exhaustive list of Knowledge
contributions.

- Start from a legacy `1.0` workspace with an untyped registration, a completed
Git
  Source, a partial Git-backed wiki Source, verified manifests and pinned
  checkouts,
  graph nodes with evidence from both Sources, and Work. Include a permitted
  arbitrary
  registry extension. Validate it before and after the skill update. Verify
  update alone
  changes no workspace artifacts and normal continuation of the partial wiki
  remains at
  its pinned revision. Compare existing IDs, evidence, registry fields,
  snapshots,
  manifests and Work; account separately for the existing conversational
  provisioning rule.
- Provide three differently shaped read-only fixtures: Azure DevOps-style
organization/project
  with work-item IDs, Jira-style site/project with issue keys, and a third
  user-described
  system with unrelated field names and opaque item IDs. Supply mappings and
  scope;
  attach and analyze each through the same procedure without a provider-specific
  executable. Verify equivalent item identity, evidence and coverage semantics,
  not
  identical provider fields. Repeat with the capability unavailable,
  inaccessible, or
  only partially authorized and verify accurate blockers or partial coverage
  and no
  fabricated results.
- Exercise existing authenticated access, absent or expired authentication
followed by
  user-managed setup, and host-supported interactive sign-in with explicit
  approval.
  Repeat with approval declined, sign-in canceled or unavailable, a denied
  selected
  scope, and an authenticated capability whose reported identity or scope is
  unknown or
  mismatched; verify no sign-in occurs without approval, no failure is reported
  as an
  empty Source, and only an explicit deferred-registration request can register
  an
  unverified Source. Recheck access for analysis and targeted retrieval after
  attachment. Use fictional credentials or markers only: verify no secrets,
  signed
  URLs or authentication output appear in workspace artifacts, chat or logs,
  and no
  provider writes occur.
- Exercise the shared authentication procedure for both artifact and live
Sources using
  fictional credentials: existing capability, authorized protected temporary
  credential,
  unsafe or unverifiable logging and redirect behavior, wrong identity or
  scope, canceled
  prompt, and denied or unavailable access. Verify the agent stops when safe
  handling
  cannot be established, keeps credentials out of arguments and artifacts,
  cleans up
  only explicitly designated owned temporary material, reports cleanup failures
  and leaves
  user-managed stores untouched. Check that authentication remains provider- and
  tool-neutral.
- Attach an internal and an external live Source. Verify sole
`project-management`
  profile, scope, optional recent window and status, no graph change, snapshot
  or manifest.
  Try duplicate identity, different overlapping scopes, conflicting IDs, mixed
  profiles and
  an explicit deferred registration. Verify no existing registration is
  overwritten and
  missing profiles do not select the live path.
- In each provider fixture, include an active requirement, recently completed
migration,
  explicitly referenced old item, an old architectural decision, conflicting
  claims, a
  risk, an unrelated operational ticket and an architecturally relevant
  observation
  outside those examples. Verify selective discovery and explicit coverage
  gaps, stable
  item/field locators and confidence, minimal evidence, and no fabricated
  technical
  relationship, deployment or implementation. Verify a closed ticket alone
  proves none
  of those and unrelated tickets do not become nodes.
- Validate every staged and promoted observation individually: its nonempty
`sourceId`
  must match the projection and selected registration, and its other required
  evidence
  fields and stable ID must be present. Exercise valid and empty arrays,
  missing, empty
  and conflicting observation IDs, and missing or mismatched enclosing IDs. A
  legacy
  observation missing `sourceId` may be repaired only when ownership and the
  enclosing
  identity unambiguously match; verify the repair is journaled and preserves
  its other
  evidence. Conflicts or unverifiable ownership must block without changing
  existing
  artifacts or advancing a checkpoint. Force validation failure before and
  after promotion
  and verify safe cleanup or rollback; repeat analysis to verify stable IDs and
  no
  duplicates.
- Simulate a decision superseded by an explicit later decision, and a
similar-name
  component with no identity evidence. Verify supersession is recorded without
  discarding
  independent evidence and the components are not silently merged. Ensure
  planned
  relationships remain intent, contradictions remain visible and other Sources
  are not
  reinspected.
- Exercise multiple pages, duplicate items, changed previously observed items
that left
  the selection, equal update timestamps, overlap, an inaccessible field, a
  failed page
  and targeted older-item retrieval. Verify deduplication and reported
  coverage, retained
  previous checkpoint on partial or targeted runs, and no deletion from query
  absence.
  Remove reliable change signals and verify bounded-baseline fallback or a
  blocker, not
  a fabricated incremental result.
- Interrupt before and after every journaled registry, graph and metadata
promotion,
  and simulate concurrent edits or unavailable exclusive coordination. Include
  an orphan
  journal whose Source is no longer registered and an unsafe metadata redirect.
  Verify
  normal operations do not use an inconsistent graph, ambiguous journals or
  unsafe
  enumeration block without deletion, recovery does not overwrite concurrent
  changes,
  retries do not duplicate observations, and no checkpoint advances until a
  verified
  commit. Inspect owned staging and backups for accidental secrets.
- For an originally absent target, test both a current file whose bytes match
the recorded
  promoted identity and a current file whose bytes differ while the staged file
  still
  matches. Independently hash the target before and after recovery: the
  matching file
  may be removed during an authorized rollback; the mismatching file, journal
  and staged
  recovery material must remain unchanged. Repeat with identity computation
  unavailable
  and verify recovery blocks without mutation. A single current writer does not
  establish
  that no earlier concurrent edit occurred.
- With both legacy artifacts and a live Source registered, inspect live
evidence in a
  targeted investigation without a snapshot or checkpoint update. Preview both
  reset
  modes: `keep sources` preserves live registration and selection
  configuration, removes
  its analysis metadata only after confirmation, and retains artifact
  snapshots; `all`
  never modifies the remote Source. An incomplete live journal blocks reset.

## Reset Knowledge validation

Use only a disposable Architecture Workspace and disposable Source fixtures.
Check
that the preview appears before any changes and confirm only when exercising a
reset:

- With populated Knowledge and conversational claims, `reset knowledge`
previews and
  removes registrations, graph contents, metadata and the claim store while
  preserving
  the descriptor, Work, skill resources, and other Source files.
- With populated Knowledge and conversational claims, `reset knowledge, keep
sources`
  retains registrations and verified snapshots, empties the claim store, and
  clears
  analysis signals, graph contents, and extracted metadata. The next analysis
  of a
  retained artifact Source defaults to exhaustive; the conversational Source
  remains
  incremental.
- In a workspace without claims or graph entries, both modes still preview their
  operations and require confirmation. A subsequent Architect operation may
  provision
  the empty conversational Source.
- Cancel, give an ambiguous answer, or make confirmation unavailable: nothing
  changes. Switching modes requires a new preview and confirmation.
- Change a target path or artifact contents after preview: execution requires an
  updated preview and confirmation, even when counts remain unchanged.
- Use an inaccessible artifact, unsafe or overlapping path, or unsafe redirect:
the
  command stops without changes.
- Simulate an operation failure in the disposable workspace: the command reports
  completed, failed, and unverified actions without claiming a complete reset.
- Retain Work that refers to removed Knowledge: the preview warns about stale
references
  and the Work remains untouched.

## Development boundary

Keep skill development and workspace testing separate:

- The installed `architect` directory contains ontology and behavior.
- The disposable Playground contains generated Knowledge and Work.
- Attached artifact and repository Sources remain read-only during attachment
and
  analysis; the workspace-owned conversational store is writable only under its
  capture
  and reset procedures.

The skill contains no scripts and has no required runtime, shell, or specific
Git
executable. Git Source analysis requires an available capability to obtain or
verify a
local checkout.
