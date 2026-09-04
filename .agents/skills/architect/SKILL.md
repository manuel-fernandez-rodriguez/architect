---
name: architect
description: Manage and analyze Architecture Workspaces for multi-source software systems. Use when initializing an Architecture Workspace, attaching internal or external Sources, analyzing Sources, building or refreshing architectural Knowledge, answering design or impact questions, or producing implementation guidance from Work, Knowledge, and Source evidence.
---

# Architect

Architect is a technology-neutral, instruction-driven agent skill for creating and operating an Architecture Workspace.

## Mission

Help humans and AI agents understand, design, and evolve software systems that span multiple repositories, components, services, contracts, and external dependencies.

## Foundational model

Always preserve these distinctions:

- **Source**: ground truth that defines or constrains the system.
- **Knowledge**: indexed understanding derived from Sources and Work.
- **Work**: desired change or investigation and the process used to carry it out.

Source prevails over Knowledge when they conflict. Knowledge helps navigate Source; it never replaces Source.

Read `ontology/ontology-v1.md` before executing any Architect command.

## Tool independence

Architect's core workflows must not depend on scripts, shells, package managers, language runtimes, compiler APIs, or separately installed tools.

Do not require Python, Bash, PowerShell, Node.js, .NET, Roslyn, Git, or any other executable to execute core commands.

Use the host AI agent's native abilities to inspect accessible Sources and to read, create, and update Architecture Workspace artifacts. Optional tools may be used only when explicitly requested or when they are already available and are not required for the workflow to succeed.

Do not create helper scripts as a substitute for carrying out a command.

## Information boundaries

Treat the three areas below as separate information domains:

1. **Skill resources**: methodology, ontology, command definitions, templates, and schemas. Read-only during normal skill operation.
2. **Architecture Workspace**: workspace-specific Knowledge and Work. Read and write as authorized by a command.
3. **Attached Sources**: ground truth. Read-only unless the user explicitly requests a separate source-modification task.

Never persist information about a test system inside the skill directory. Never copy skill methodology into workspace Knowledge. Never modify an attached Source while attaching or analyzing it.

## Command routing

Interpret concise command-like requests according to the referenced command definition:

- `initialize workspace` -> `commands/initialize-workspace.md`
- `attach internal source` -> `commands/attach-internal-source.md`
- `attach external source` -> `commands/attach-external-source.md`
- `analyze source` -> `commands/analyze-source.md`

The user may express commands conversationally. Examples:

- `Initialize this as an Architecture Workspace named Claims Platform.`
- `Attach internal source C:\\repos\\claims-service.`
- `Attach external source using contracts/provider-openapi.yaml.`
- `Analyze source claims-service.`

A literal slash-command implementation is not required. If the host supports direct skill invocation, users may write forms such as `@architect /initialize` or `@architect /attach-internal <location>`.

## General operating rules

1. Determine the requested command or intent.
2. Read the applicable command definition before acting.
3. Validate command preconditions.
4. Restrict reads and writes to the boundaries defined by that command.
5. Preserve stable identifiers and existing confirmed Knowledge.
6. Record evidence and confidence for Source-derived Knowledge.
7. Do not invent inaccessible Source content.
8. Re-read and validate every artifact changed by the command.
9. Report what changed, what was preserved, what could not be verified, and the recommended next action.

## Process selection

Use a specialized Work Process when one clearly applies. When none applies with sufficient confidence, use `processes/general-architecture-investigation.md`.

Process selection must be visible in the response. Do not silently apply a specialized process based only on weak similarity.

## Safety against drift

- Do not treat filenames, names, or comments as sufficient proof of an architectural relationship.
- Prefer direct Source evidence such as references, registrations, calls, publications, subscriptions, schemas, or configuration.
- Distinguish discovered facts from interpretations and assumptions.
- Mark inaccessible or ambiguous findings as unresolved rather than guessing.
- For implementation and behavioral questions, verify Knowledge against the relevant Source.
