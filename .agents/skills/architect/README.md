# architect

A tool-independent GitHub Copilot agent skill for creating and operating Architecture Workspaces.

## Install

Place the `architect` directory in one of the skill locations supported by your Copilot host.

Project skill:

- `.github/skills/architect`
- `.agents/skills/architect`
- `.claude/skills/architect`

Personal skill:

- `~/.copilot/skills/architect`
- `~/.agents/skills/architect`

The important final path is `<skills-directory>/architect/SKILL.md`.

## First test

Open an empty disposable repository or folder in a host that supports agent skills, then ask Copilot to use Architect:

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

Initialization also creates one empty, workspace-owned conversational Source. During normal Architect work, clear relevant human claims are captured incrementally and reported without requiring a command. An explicit request such as `Record this decision: ...` uses the same capture workflow. Claims retain provenance and uncertainty; they are not automatically authoritative implementation facts. The user can request correction or removal. Credentials and sensitive personal information are not captured.

Attachment retains one verified, workspace-owned snapshot per artifact Source at `knowledge/metadata/<source-id>/snapshot/`, with a sibling provenance manifest; it does not analyze the Source. Git snapshots are clean checkouts pinned to a selected commit. Non-Git snapshots use a verified content inventory. Analysis and targeted cross-Source questions use these copies, not presumed current deployments. Refresh stages a new snapshot and corresponding Knowledge with journaled recovery; it does not retain historical snapshots by default. Existing analyzed Sources missing snapshots are recovered at recorded revisions, not refreshed silently.

Snapshots may contain sensitive or licensed material. Restrict access, respect copying rights, avoid persisting credentials, and account for storage. Workspace data may be ignored by the skill repository and is not automatically backed up; arrange an appropriate private backup separately.

Existing valid workspaces acquire the conversational Source idempotently when Architect next operates. Its store is separate from derived graph Knowledge and does not need an initial exhaustive analysis. Resetting Knowledge removes its durable claims in both modes; `keep sources` retains an empty conversational Source. Local removal cannot erase chat history or external copies.

## Conversational Source validation

Use disposable workspaces and fictional, non-sensitive claims. Check behavior rather than running scripts as part of skill commands:

- Initialize a new workspace: verify exactly one registered conversational Source and an empty schema-valid store, with no sample claims or graph nodes. Run Architect in a valid older workspace twice; verify one Source and store, existing claims and unrelated Knowledge preserved, and provisioning reported only when it changes artifacts.
- Simulate interrupted provisioning with only a valid registration or only a valid store. Verify only the missing counterpart is created. For mismatched identity, an unsafe path, duplicate IDs, or a conflicting file, verify no overwrite and an explicit blocker.
- Provide a clear business rule during ordinary chat and an explicit `record claim` request. Verify both use the same schema, stable locator, attribution when known, scope, type, confidence and verification status; notify the user. Repeating an exact same-scope claim must not create a duplicate.
- Provide an ambiguous statement, speculative question, unrelated instruction, credential, or sensitive personal information. Verify no automatic persistence, clarify when appropriate, and never write secrets. Verify a request not to retain information is respected.
- Correct and retract a claim, and separately request removal. Verify provenance and supported contradictory evidence remain for corrections; removed text and its derived references are cleaned up without deleting independently supported Knowledge. Simulate an interrupted write and verify an accurate report and idempotent recovery.
- Compare conflicting human claims and verified code evidence in different scopes. Verify neither is silently discarded, status reflects uncertainty, and no deployment or provider relationship is invented. Confirm reconciliation does not inspect unrelated underlying Sources.
- Validate old registries without `conversation` and existing Git Source workflows against the updated schemas and checkout rules. Use the reset scenarios below for both modes and path safety.

## Source attachment and analysis validation

Use a disposable workspace and disposable Source fixtures. No fixture needs to be modified by Architect.

- Attach internal and external Sources with supplied `contentTypes`; verify attachment creates verified snapshots without analyzing content or changing the graph. Verify deferred registration has no invented snapshot and an existing registration with no `contentTypes` remains valid.
- Analyze untyped code, documentation, and API contract fixtures with clear evidence; verify inferred profiles and evidence are recorded. Analyze a mixed fixture and verify all relevant profiles are applied.
- Use an ambiguous or inaccessible fixture: verify classification is not guessed, clarification is requested when appropriate, and no analysis artifacts change if clarification is unavailable.
- Analyze documentation containing concepts and an outdated implementation claim alongside previously analyzed code evidence. Verify page-level evidence, retained concept and intent, a recorded discrepancy, and preference for verified code when reporting current implementation. Confirm other Sources are not reinspected.
- Resolve a name with an available authenticated host capability; test ambiguous names and missing or inaccessible lookup and verify no repository is guessed or credentials stored.
- Attach a mixed internal/external batch with a duplicate within the batch, a registry duplicate, an ID conflict, an inaccessible item, and valid items. Verify per-item outcomes and sequential persistence. Simulate a registry failure and verify later items are not processed and earlier successes are reported.
- For documentation-only analysis, verify outbound implementation-call coverage is not claimed complete; confirm Source files and unrelated Knowledge and Work remain untouched.
- Analyze repository fixtures with default branches named `master`, `main`, and another name. Verify the configured remote default takes precedence, with `master` and then `main` tried only when the default cannot be resolved. If all attempts fail, verify the agent reports them, asks the user, and does not change analysis artifacts.
- Verify an explicit branch, tag, or commit overrides the default and is pinned; an inaccessible explicit revision must not silently fall back. Verify an explicit local-changes request is labeled as such and its base commit is recorded.
- Test clean, dirty, stale and identity-mismatched checkouts and relevant untracked or ignored files. Verify retained checkout identity and commit; original checkouts and remote Sources remain untouched.
- Make checkout preparation or verification unavailable while remote file or Git object access remains available. Verify retrieval and analysis report a blocker without claiming a verified snapshot; explicit deferred registration remains possible. Verify local changes are separately identified.
- Advance the remote and resume a partial analysis: verify it remains pinned until explicit refresh. Refresh with changed, removed and renamed files and unchanged consumers; verify affected findings are revalidated or stale, provenance is retained and unrelated Knowledge survives. Interrupt each promotion phase and verify journal recovery or safe blocking without presenting an inconsistent pair.
- Test non-Git snapshots with changed content preserving timestamps, additions and deletions; verify complete digest inventories detect changes. Test unsafe links, unowned targets, unavailable revisions and interrupted staging. Verify targeted multi-Source questions cite each snapshot revision and missing coverage.

## Reset Knowledge validation

Use only a disposable Architecture Workspace and disposable Source fixtures. Check that the preview appears before any changes and confirm only when exercising a reset:

- With populated Knowledge and conversational claims, `reset knowledge` previews and removes registrations, graph contents, metadata and the claim store while preserving the descriptor, Work, skill resources, and other Source files.
- With populated Knowledge and conversational claims, `reset knowledge, keep sources` retains registrations and verified snapshots, empties the claim store, and clears analysis signals, graph contents, and extracted metadata. The next analysis of a retained artifact Source defaults to exhaustive; the conversational Source remains incremental.
- In a workspace without claims or graph entries, both modes still preview their operations and require confirmation. A subsequent Architect operation may provision the empty conversational Source.
- Cancel, give an ambiguous answer, or make confirmation unavailable: nothing changes. Switching modes requires a new preview and confirmation.
- Change a target path or artifact contents after preview: execution requires an updated preview and confirmation, even when counts remain unchanged.
- Use an inaccessible artifact, unsafe or overlapping path, or unsafe redirect: the command stops without changes.
- Simulate an operation failure in the disposable workspace: the command reports completed, failed, and unverified actions without claiming a complete reset.
- Retain Work that refers to removed Knowledge: the preview warns about stale references and the Work remains untouched.

## Development boundary

Keep skill development and workspace testing separate:

- The installed `architect` directory contains ontology and behavior.
- The disposable Playground contains generated Knowledge and Work.
- Attached artifact and repository Sources remain read-only during attachment and analysis; the workspace-owned conversational store is writable only under its capture and reset procedures.

The skill contains no scripts and has no required runtime, shell, or specific Git executable. Git Source analysis requires an available capability to obtain or verify a local checkout.
