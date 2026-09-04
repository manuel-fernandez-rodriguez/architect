# Command: Attach Internal Source

## Purpose

Register an Internal Source in an initialized Architecture Workspace without analyzing or modifying that Source.

## Inputs

Required:

- Source location

Optional:

- Source ID
- Display name
- Description

## Preconditions

1. Locate and read `architecture-workspace.json`.
2. Read `knowledge/sources.json`.
3. Validate that the workspace uses ontology version `1.0`.
4. Determine whether the supplied location is accessible to the host agent.
5. If inaccessible, do not claim successful attachment unless the user explicitly wants a deferred registration. Record accessibility accurately.

## Identity and duplicate detection

1. Prefer an explicitly supplied stable Source ID.
2. Otherwise derive a candidate ID from the Source folder, repository, document, or endpoint identity visible to the agent.
3. Normalize IDs to lowercase kebab-case.
4. Compare normalized location, Source ID, and visible repository identity with existing entries.
5. If an equivalent Source exists, preserve it and report the duplicate instead of adding another.

Do not infer that a Source contains one Component merely because its directory or repository has one name.

## Write set

This command may update only:

- `knowledge/sources.json`

It must not update `knowledge/graph.json` or create Source-derived metadata.

## Persistence

Append a record conforming to `schemas/sources.schema.json` with:

- `kind`: `internal`
- stable ID and display name;
- supplied and normalized location;
- accessibility status;
- optional description;
- registration timestamp when reliably available;
- `analysisStatus`: `not-analyzed`.

## Restrictions

- Do not copy Source files into the Architecture Workspace.
- Do not modify the Source.
- Do not execute Source code.
- Do not discover or persist Components, APIs, DTOs, Events, Concepts, or Dependencies yet.
- Do not create or run scripts.

## Validation

1. Re-read `knowledge/sources.json`.
2. Verify valid JSON and schema conformance.
3. Verify Source ID uniqueness.
4. Verify classification is `internal`.
5. Verify the graph was not changed.

## Response contract

Report:

- Source ID, name, classification, and normalized location;
- accessibility status;
- whether the Source may contain multiple Components, only when supported by visible evidence;
- whether a duplicate was detected;
- suggested next command: Analyze Source.
