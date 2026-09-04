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

## Development boundary

Keep skill development and workspace testing separate:

- The installed `architect` directory contains ontology and behavior.
- The disposable Playground contains generated Knowledge and Work.
- Attached Sources remain read-only during attachment and analysis.

The skill contains no scripts and has no required runtime or shell dependency.
