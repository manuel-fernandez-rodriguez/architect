# Architecture Workspace Skill Starter

This package contains an initial, portable Agent Skill for creating and
maintaining an AI-assisted architecture knowledge workspace.

## Important

The command-like phrases in this starter, such as `attach source`, are **skill
intents**, not guaranteed IDE slash commands. Ask the agent naturally, for
example:

- `Use the architecture skill to initialize this workspace.`
- `Use the architecture skill to attach the source at C:\repos\Billing.`
- `Create a design task for multi-currency billing using the architecture
  skill.`
- `Resume design task FEATURE-123.`

The skill instructs a compatible agent how to perform the workflow and persist
its state.

## First run

1. Copy `.agents/skills/architecture` into the root of your architecture
   workspace
   repository.
2. Open that workspace in an Agent Skills-compatible IDE.
3. Ask the agent: `Use the architecture-workspace skill to initialize this
   workspace.`
4. Then attach a source with an explicit path.
5. Analyze the attached Source to create factual Knowledge.
6. Ask the agent to `Review the architecture` or `Generate architectural
   insights` to create the isolated reasoning artifact at
   `knowledge/reasoning.json`.

The review operation can also backfill an existing workspace from its committed
Knowledge without reanalyzing Sources.

