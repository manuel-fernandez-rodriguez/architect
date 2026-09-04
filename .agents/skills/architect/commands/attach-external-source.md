# Command: Attach External Source

## Purpose

Register an External Source in an initialized Architecture Workspace without assuming ownership or modifying it.

## Inputs

Required:

- Source location or accessible artifact reference

Optional:

- Source ID
- Display name
- Description
- Owner or provider
- Contract version

Examples include an OpenAPI document, externally owned event schema, provider SDK contract, or authoritative provider artifact available to the agent.

## Preconditions

1. Locate and read `architecture-workspace.json`.
2. Read `knowledge/sources.json`.
3. Validate ontology version `1.0`.
4. Determine whether the Source is accessible in the current host context.
5. Do not fetch credentials, bypass access controls, or invent inaccessible contract content.

## Identity and duplicate detection

1. Prefer an explicitly supplied stable Source ID.
2. Otherwise derive a candidate from provider, artifact, or contract identity.
3. Normalize IDs to lowercase kebab-case.
4. Compare Source ID, normalized location, provider, and visible contract identity with existing registrations.
5. Preserve an existing equivalent Source rather than duplicating it.

## Write set

This command may update only:

- `knowledge/sources.json`

It must not update the graph or create extracted metadata.

## Persistence

Append a record conforming to `schemas/sources.schema.json` with:

- `kind`: `external`
- stable ID and display name;
- supplied and normalized location or artifact reference;
- accessibility status;
- optional provider and contract version;
- registration timestamp when reliably available;
- `analysisStatus`: `not-analyzed`.

## Restrictions

- Do not modify the External Source.
- Do not copy the entire Source into workspace Knowledge.
- Do not infer provider behavior beyond supplied evidence.
- Do not analyze or populate graph Knowledge during attachment.
- Do not create or run scripts.

## Validation

1. Re-read `knowledge/sources.json`.
2. Verify valid JSON and schema conformance.
3. Verify Source ID uniqueness.
4. Verify classification is `external`.
5. Verify the graph was not changed.

## Response contract

Report:

- Source ID, name, provider when known, and normalized reference;
- accessibility and ownership classification;
- version when supplied or directly evidenced;
- duplicate status;
- suggested next command: Analyze Source.
