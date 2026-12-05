# Command: Reset Knowledge

## Purpose

Reset the current Architecture Workspace's Knowledge to start over. This is a
destructive development command and must not run as part of another command.

This command is instruction-driven. Do not run or create scripts.

## Inputs

Optional reset mode:

- `all` (default): remove all Source registrations and Knowledge.
- `keep sources`: retain all Source registrations while removing their analysis
  results and all other Knowledge.

For example, `reset knowledge` selects `all`; `reset knowledge, keep sources`
selects `keep sources`. Resetting individual Sources is not supported. If the
requested scope is ambiguous or unsupported, ask the user to clarify before
proceeding.

Removing an artifact or repository Source registration never means deleting or
modifying the actual Source at its registered location. The workspace-owned
conversational claim store is the explicit exception described below: both modes
remove its claims.

## Preconditions and boundaries

1. Determine the current workspace root using the host agent's native workspace
   context. Locate and validate `architecture-workspace.json` and its declared
   paths; require ontology version `1.0` and valid Source registry and graph
   artifacts.
2. Resolve the declared Source registry, graph, metadata, tasks, and reports
paths
   relative to the workspace root. Before previewing or changing anything,
   verify the registry and graph are distinct files, the metadata path is a
   directory that contains neither file, and every reset target is inside the
   workspace root.
3. Identify the conversational store only when the unique `human-conversation`
   registration and its location match `capture-conversational-claim.md`; also
   identify an orphan store at the designated path from an interrupted
   provisioning
   operation. Validate its identity and schema before treating it as
   workspace-owned. Protect `architecture-workspace.json`, the declared Work
   paths
   and their contents, skill resources, and all other registered Source
   locations.
   Refuse to proceed if a reset target overlaps a protected path, if a local
   Source
   location cannot be resolved safely, or if path containment or ownership is
   ambiguous. Do not traverse symbolic links, junctions, or other redirects into
   protected or external locations; stop if their safety cannot be established.
4. Restrict changes to the confirmed registry, graph, metadata, and identified
   conversational store. Never modify or delete other attached Source content,
   Work, the workspace descriptor, or skill resources. Do not inspect other
   content
   at Source locations. Do not provision a missing conversational Source before
   reset preview.
5. For `keep sources`, if an orphan conversational store exists without its
   registration, stop before preview or writes and report the incomplete
   provisioning state. If required artifacts cannot be read, paths cannot be
   safely enumerated, or these preconditions cannot be verified, stop without
   making changes and explain the blocker.
6. Identify and validate each owned snapshot and manifest against its registered
   Source and safe containment. Refuse reset when a refresh journal is
   incomplete,
   ownership is ambiguous, or a redirect could lead outside the owned area. For
   `keep sources`, preserve registered snapshots and their manifests, including
   their parent directories; for `all`, include owned snapshots and manifests in
   the removal inventory. Never treat a registered original Source as an owned
   snapshot.
7. A registered sole `project-management` profile has no required snapshot or
   manifest. Identify its owned analysis metadata and checkpoint for the
   preview;
   never treat its remote location as a local reset target. Safely check all
   immediate Source-ID directories in metadata for a
   `live-analysis-journal.json`,
   including directories without a current registration. Refuse reset for an
   incomplete, orphaned or ambiguous journal and follow
   `analyze-project-management-
   source.md` recovery only when ownership and the intended outcome are
   unambiguous. For `keep sources`, preserve its registration and all
   `projectManagement` scope and selection configuration, including a recent
   window
   agreed during analysis; these are registration configuration, not
   analysis-derived
   signals. Remove only confirmed analysis metadata and checkpoint after
   confirmation. The remote Source is never modified.

## Preview and confirmation

Before any deletion, replacement, or other write:

1. Enumerate the complete reset inventory, including every metadata file and
   directory to delete, and identify the metadata directory that will remain.
   Identify the registry, graph, and conversational store to be replaced or
   removed, list registered Source IDs and locations, claim IDs and counts
   without exposing sensitive claim text, and graph node IDs and names and
   relationship IDs, types, and endpoints, with counts. State which
   registrations,
   claims, and analysis signals will be removed or reset for the selected mode.
2. Present the workspace root, selected mode, exact affected paths and
operations,
   and inventory to the user. Separately identify the workspace descriptor,
   Work,
   skill resources, and actual Source locations as preserved. Warn that
   preserved
   Work may contain references to Knowledge IDs that will no longer exist.
3. Explain that both modes remove the durable conversational claims. `reset
   knowledge, keep sources` retains registrations and empties the conversational
   store or creates the missing empty store for a retained registration; `reset
   knowledge` removes registrations and the store. A later Architect operation
   may
   automatically provision the empty conversational Source. If the user chooses
   the
   other mode, prepare and present a new preview for that mode; individual
   Source
   selection is not supported.
   Explicitly list each snapshot and manifest retained or removed, including
   revision and ownership verification, and warn that full reset removes
   workspace
   copies but not originals.
4. Ask for explicit affirmative confirmation of the displayed mode and
inventory. A
   prior request to reset, silence, cancellation, or an ambiguous response is
   not
   confirmation. If confirmation is unavailable, stop without changing anything.
5. Before execution, recheck the preconditions and inventory, including the
   contents of the registry, graph, conversational store, and metadata files,
   not
   just paths and counts. If the selected mode, targets, or contents have
   changed
   since the preview, do not act on the earlier confirmation: present an updated
   preview and obtain a new explicit confirmation. If the inventory cannot be
   checked reliably, stop without changing anything.

## Reset procedure

Only after confirmation and the final precondition and inventory checks:

1. For `all`, replace the registry contents with the empty structure from
   `templates/sources.json`. This removes registrations, not the registered
   Sources themselves.
2. For `keep sources`, retain each registration and its identity, location,
   accessibility, and registration details. Set `analysisStatus` to
   `not-analyzed`
   and set `lastAnalyzedUtc` to `null` when present. Remove or reset only other
   fields established to be analysis-derived, and include each such field and
   action in the preview; preserve other registration properties.
3. Replace the graph contents with the empty structure from
`templates/graph.json`,
   including ontology version `1.0` and empty `nodes` and `relationships`
   arrays.
4. For `all`, delete confirmed metadata contents including owned snapshots and
   manifests; for `keep sources`, delete confirmed analysis metadata while
   preserving each registered Source's snapshot, manifest and parent
   directories.
   Retain the metadata directory. Do not follow redirects or remove anything
   outside
   the confirmed write set.
5. For `all`, remove the confirmed conversational store if present. For `keep
   sources`, if the registration exists, replace the confirmed store with the
   empty conversational template or create the missing empty store when that
   creation was included in the confirmed preview; retain the registration. If
   an
   existing workspace has neither, do not create them during reset. If an orphan
   store exists without its registration, stop and report the incomplete
   provisioning state rather than leaving a retained but unreachable store.
6. If any operation fails or the confirmed scope can no longer be guaranteed,
stop.
   Do not claim a complete reset or attempt unconfirmed cleanup; report which
   operations succeeded, failed, or remain unverified.

## Validation

After execution:

1. Re-read every changed JSON file and verify valid JSON and conformance to the
   corresponding schemas.
2. Verify the graph has ontology version `1.0` and no nodes or relationships,
and
   the metadata directory exists. For `all` it is empty; for `keep sources` only
   preserved snapshot directories and manifests remain.
3. For `all`, verify the registry has no Sources. For `keep sources`, verify all
   original registrations and their non-analysis properties remain, their
   analysis
   status is `not-analyzed`, and prior analysis timestamps and other identified
   analysis-derived signals are cleared.
4. Verify the conversational store is absent for `all` or, for `keep sources`,
   contains no claims and matches its schema if it existed. Report any
   incomplete
   provisioning state.
5. Verify the workspace descriptor, Work, skill resources, and other attached
   Sources were not modified to the extent the host can reliably establish.
   Report
   anything that cannot be verified. Local reset cannot erase chat history,
   backups, logs, or copies outside the confirmed write set.
6. For each live project-management Source, verify its confirmed observations,
   coverage metadata and checkpoint were removed; for `keep sources`, verify its
   scope and selection configuration were retained. Do not require a snapshot or
   inspect or modify its remote location.

## Response contract

Report:

- workspace root, selected mode, and whether confirmation was received;
- registrations, graph contents, metadata, and paths removed or reset;
- artifacts preserved and any Work references that may now be stale;
- validation results, completed and failed actions, and anything unverified;
- next action: attach Sources after `all`, or analyze retained Sources after
  `keep sources`.

If canceled, blocked, or only partially completed, report that outcome
accurately
instead of claiming a clean reset.
