# Command: Attach Internal Source

## Purpose

Register an Internal Source and retain a verified workspace snapshot without analyzing or modifying the original Source.

When the user explicitly identifies a live project-management Source, use `attach-project-management-source.md` instead of this artifact procedure, retaining `internal` ownership. Do not select the live path from a missing content profile or apply snapshot retrieval to it. The batch rules below still apply per item.

## Inputs

Required:

- Source location or repository name

Optional:

- Source ID
- Display name
- Description
- Content types: one or more of `source-code`, `documentation`, `api-contract`
- Repository lookup context, such as organization or project
- Repository branch, tag or commit

## Preconditions

1. Locate and read `architecture-workspace.json`.
2. Read `knowledge/sources.json`.
3. Validate that the workspace uses ontology version `1.0`.
4. Resolve a repository name as described below, if supplied instead of a location. Determine whether the resolved or supplied location is accessible to the host agent; when authentication is needed, follow `source-authentication.md`.
5. If inaccessible, do not claim successful attachment unless the user explicitly wants a deferred registration. Record accessibility accurately.

## Optional repository-name resolution

When given a repository name without a location, use a suitable authenticated capability already available to the host, if any, to locate matching repositories. A user's own access does not establish that the agent can access a repository. Use provided organization, project, or equivalent context to narrow the lookup; if more than one candidate remains, present the candidates and ask the user to select or clarify. Never guess a match.

Record an unambiguous resolved location or artifact reference that the host can use again; do not store credentials or temporary access tokens. If lookup is unavailable, no match is accessible, or a usable reference cannot be determined, ask for a location or clarification and do not register the bare name as a resolved location. A deferred registration is possible only when the user explicitly requests it and supplies an unambiguous location; report its accessibility accurately. Follow `source-authentication.md` for authorized credential use; do not bypass access controls or require a platform-specific tool.

## Identity and duplicate detection

1. Prefer an explicitly supplied stable Source ID.
2. Otherwise derive a candidate ID from the Source folder, repository, document, or endpoint identity visible to the agent.
3. Normalize IDs to lowercase kebab-case.
4. Compare normalized location, Source ID, and visible repository identity with existing entries.
5. If an equivalent Source exists, preserve it and report the duplicate instead of adding another.

Do not infer that a Source contains one Component merely because its directory or repository has one name.

## Batch attachment

For a request containing multiple Sources, apply the single-Source procedure sequentially to each item, using its own location or name, ownership, context, ID, and other supplied metadata. Route external items through `attach-external-source.md`; never infer ownership from content type or location. Do not analyze Sources as part of the batch.

Validate the workspace and registry before processing. For each item, resolve identity and check for duplicates against the current registry, including successful earlier items in this batch. If an ID conflicts with a different Source, do not overwrite or treat it as an equivalent duplicate; request clarification or report it unresolved. If an item is ambiguous, inaccessible without an explicitly requested deferred registration, invalid, or otherwise fails individually, report its outcome and continue with other independent items when safe. If clarification is unavailable, mark the item unresolved.

Persist and validate successful registrations sequentially. Stop on workspace-wide validation or registry write failure; do not overwrite the registry with stale state or roll back earlier successful registrations. Report each item as attached, duplicate, unresolved, or failed, and identify any remaining items as not processed. Report any uncertain persistence outcome rather than claiming success.

## Write set

This command may update only:

- `knowledge/sources.json`
- the selected Source's owned metadata directory, snapshot and manifest, and safely owned retrieval staging

It must not update `knowledge/graph.json` or create extracted analysis metadata.

## Persistence

Append a record conforming to `schemas/sources.schema.json` with:

- `kind`: `internal`
- stable ID and display name;
- supplied and normalized location;
- accessibility status;
- optional description;
- optional user-supplied `contentTypes`; omit the field when unspecified;
- registration timestamp when reliably available;
- `analysisStatus`: `not-analyzed`.

After registration, invoke `retrieve-source-snapshot.md` for an accessible Source and report the verified revision or capture inventory. A failed retrieval leaves the registration `not-analyzed`; report the missing snapshot and blocker, without claiming complete attachment. Explicit deferred registration of an inaccessible Source does not fabricate a snapshot. A duplicate registration is not permission to replace its snapshot.

## Restrictions

- Copy Source files only into the authorized owned snapshot or staging described by the retrieval procedure.
- Do not modify the Source.
- Do not execute Source code.
- Do not inspect Source contents to infer content types during attachment; defer detection to Analyze Source.
- Do not discover or persist Components, APIs, DTOs, Events, Concepts, or Dependencies yet.
- Do not create or run scripts.

## Validation

1. Re-read `knowledge/sources.json`.
2. Verify valid JSON and schema conformance.
3. Verify Source ID uniqueness.
4. Verify the newly registered item's classification is `internal`.
5. Verify the graph was not changed.
6. When retrieval succeeds, verify the installed snapshot and its manifest against the registered identity and selected revision or inventory; otherwise report that retrieval is incomplete.

## Response contract

Report:

- Source ID, name, classification, and normalized location;
- supplied content types, or that they are unspecified;
- accessibility status;
- whether the Source may contain multiple Components, only when supported by visible evidence;
- whether a duplicate was detected;
- for a batch, each item's outcome, reason, and any unprocessed items;
- suggested next command: Analyze Source.
