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

## Reset Knowledge validation

Use only a disposable Architecture Workspace and disposable Source fixtures. Check that the preview appears before any changes and confirm only when exercising a reset:

- With populated Knowledge, `reset knowledge` previews and removes registrations, graph contents, and metadata while preserving the descriptor, Work, skill resources, and Source files.
- With populated Knowledge, `reset knowledge, keep sources` retains registrations and clears analysis signals, graph contents, and metadata. The next analysis of a retained Source defaults to exhaustive.
- In an empty workspace, both modes still preview their operations, require confirmation, and leave valid empty artifacts.
- Cancel, give an ambiguous answer, or make confirmation unavailable: nothing changes. Switching modes requires a new preview and confirmation.
- Change a target path or artifact contents after preview: execution requires an updated preview and confirmation, even when counts remain unchanged.
- Use an inaccessible artifact, unsafe or overlapping path, or unsafe redirect: the command stops without changes.
- Simulate an operation failure in the disposable workspace: the command reports completed, failed, and unverified actions without claiming a complete reset.
- Retain Work that refers to removed Knowledge: the preview warns about stale references and the Work remains untouched.

## Development boundary

Keep skill development and workspace testing separate:

- The installed `architect` directory contains ontology and behavior.
- The disposable Playground contains generated Knowledge and Work.
- Attached Sources remain read-only during attachment and analysis.

The skill contains no scripts and has no required runtime or shell dependency.
