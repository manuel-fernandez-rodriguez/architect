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

## Terminal command robustness

When terminal usage is optional, prefer native file read/write/update operations over shell commands.

When terminal usage is necessary, apply these rules across PowerShell and sh-like shells:

1. Keep commands short, single-purpose, and easy to parse.
2. Avoid large inline payloads and complex multiline constructions that require explicit closure.
3. Minimize nested quoting and escaping; prefer argument forms that reduce delimiter ambiguity.
4. Split complex operations into small sequential commands instead of one monolithic command.
5. Prefer direct file editing via agent capabilities; use shell redirection/heredoc-style input only when unavoidable.
6. If a command is canceled, hangs, or appears to be waiting for closure, stop and retry with a smaller/simpler command.
7. Validate outcomes at sensible checkpoints (after a small batch of related commands), not necessarily after every single command.
8. Do not emit commands that are likely to exceed practical terminal input limits.

## Temporary host stability workaround (Visual Studio)

This is a temporary mitigation and may be removed once a better approach is available.

When the host shows bulk file operation contention (for example `It is not allowed to run multiple bulk file operations at a time`):

1. Avoid concurrent bulk file operations.
2. Execute file-heavy operations sequentially.
3. Keep operations batched in small groups to reduce lock contention while limiting performance impact.
4. Reassess and relax this workaround when host behavior improves or a safer concurrent strategy is validated.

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
- `reset knowledge` -> `commands/reset-knowledge.md`

The user may express commands conversationally. Examples:

- `Initialize this as an Architecture Workspace named Claims Platform.`
- `Attach internal source C:\\repos\\claims-service.`
- `Attach external source using contracts/provider-openapi.yaml.`
- `Analyze source claims-service.`
- `Reset knowledge, but keep the Source registrations.`

A literal slash-command implementation is not required. If the host supports direct skill invocation, users may write forms such as `@architect /initialize` or `@architect /attach-internal <location>`.

## General operating rules

1. Determine the requested command or intent.
2. Read the applicable command definition before acting.
3. Validate command preconditions.
4. Restrict reads and writes to the boundaries defined by that command.
5. Preserve stable identifiers and existing confirmed Knowledge, except when an explicitly confirmed `reset knowledge` authorizes their removal within its defined scope.
6. Record evidence and confidence for Source-derived Knowledge.
7. Do not invent inaccessible Source content.
8. Re-read and validate every artifact changed by the command.
9. Report what changed, what was preserved, what could not be verified, and the recommended next action.

## Analyze Source defaults

When handling `analyze source`, apply these defaults unless the command definition or the user request overrides them:

1. First analysis of a Source defaults to exhaustive discovery.
2. Subsequent analyses default to incremental discovery.
3. If incremental scope method is not provided, infer increment in this order:
   - explicit user constraint (date range, file set, commit, area);
   - last analysis signals in workspace artifacts (`analysisStatus`, `lastAnalyzedUtc`, and existing Source metadata/graph evidence timestamps);
   - detectable file-change signals from accessible Source artifacts.
4. If no reliable increment boundary can be established, fall back to exhaustive and report why.
5. Never silently narrow first-time analysis when breadth is omitted.

When handling reconciliation during `analyze source`:

1. Keep analysis scope and reconciliation scope distinct.
2. For this command, analysis scope remains the selected Source.
3. Reconciliation scope defaults to `workspace` for both first and subsequent analyses in v1.
4. Workspace reconciliation compares new discoveries against existing workspace Knowledge and must not reinspect other Sources.
5. Reuse existing nodes only with sufficient identity evidence; do not merge from similar names alone.
6. Preserve typed, directed relationship semantics for cross-Source links and distinguish one-sided from corroborated evidence when supported by schema.

When handling outbound API-call discovery during `analyze source`:

1. Treat caller-side outbound API evidence extraction as mandatory when such evidence exists.
2. If outbound evidence exists, create `calls` relationships or one-sided provisional call relationships with explicit evidence.
3. If no outbound API-call evidence exists in the selected Source (for example event-only services), treat that as valid and report it explicitly.
4. Do not silently report successful exhaustive analysis when outbound evidence exists but no call relationships were produced.

## Process selection

Use a specialized Work Process when one clearly applies. When none applies with sufficient confidence, use `processes/general-architecture-investigation.md`.

Process selection must be visible in the response. Do not silently apply a specialized process based only on weak similarity.

## Safety against drift

- Do not treat filenames, names, or comments as sufficient proof of an architectural relationship.
- Prefer direct Source evidence such as references, registrations, calls, publications, subscriptions, schemas, or configuration.
- Distinguish discovered facts from interpretations and assumptions.
- Mark inaccessible or ambiguous findings as unresolved rather than guessing.
- For implementation and behavioral questions, verify Knowledge against the relevant Source.
