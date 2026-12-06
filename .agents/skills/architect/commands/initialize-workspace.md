# Command: Initialize Workspace

## Purpose

Initialize the current repository or folder as an empty Architecture Workspace.

This command is instruction-driven. Do not run or create scripts.

## Inputs

Required:

- Workspace name

Optional:

- Workspace description

## Preconditions

1. Determine the current workspace root using the host agent's native workspace
context.
2. Check for `architecture-workspace.json` at that root.
3. If it exists, do not overwrite or reinitialize. Validate and report the
existing
   workspace instead.
4. Do not initialize an attached Source folder unless the user explicitly
selected it
   as the Architecture Workspace.

## Write set

This command may create only:

- `architecture-workspace.json`
- `knowledge/sources.json`
- `knowledge/graph.json`
- `knowledge/reasoning.json`
- `knowledge/conversational-claims.json`
- `knowledge/metadata/`
- `work/tasks/`
- `work/reports/`

Use the files under `templates/` as structural templates.

## Procedure

1. Create the listed directories if absent.
2. Create `architecture-workspace.json` using
`templates/architecture-workspace.json`.
3. Set the requested name and optional description.
4. Set `ontologyVersion` to `1.0`.
5. Set a current UTC timestamp when the host reliably provides it; otherwise use
   `null` and report that omission.
6. Create `knowledge/sources.json` from `templates/sources.json`, with the
single
   conversational registration specified by `capture-conversational-claim.md`.
7. Create `knowledge/graph.json` from `templates/graph.json`.
8. Create the empty reasoning artifact from `templates/reasoning.json`.
9. Create the empty conversational claim store from
`templates/conversational-claims.json`.
   Do not add samples, placeholder claims, Components, Concepts, reasoning
   items, or domain Knowledge.

## Invariants

- Skill files remain unchanged.
- Attached Source content is not read or modified.
- `sources` contains only the workspace-owned conversational Source; its claim
store is
  empty.
- Graph `nodes` and `relationships` are empty.
- Reasoning `items` and `relationships` are empty.
- The graph and reasoning ontology versions are `1.0`.

## Validation

After writing:

1. Re-read every created JSON file.
2. Verify syntactically valid JSON.
3. Verify all required properties from the corresponding schemas.
4. Verify the relative paths declared in `architecture-workspace.json` exist.
5. Verify no domain or sample Knowledge was introduced.
6. Verify the empty reasoning artifact conforms to
   `schemas/reasoning.schema.json`.
7. Verify the conversational registration and empty claim store conform to
   their schemas and point to the same Source ID.

## Response contract

Report:

- workspace root and name;
- files and directories created;
- artifacts preserved;
- validation results;
- whether the workspace is ready for Source attachment.
