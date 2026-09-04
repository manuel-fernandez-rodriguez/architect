# Example invocations

The exact UI syntax depends on the Copilot host. These examples express the stable Architect command vocabulary.

## Initialize

```text
Use the architect skill.

Command: Initialize Workspace
Name: Architecture Playground
Description: Disposable workspace used to test Architect.
```

Possible concise form when the host supports direct skill invocation:

```text
@architect /initialize Architecture Playground
```

## Attach an Internal Source

```text
Use the architect skill.

Command: Attach Internal Source
Location: C:\myrepos\my-awesome-repo
Display name: My Awesome Repository
```

## Attach an External Source

```text
Use the architect skill.

Command: Attach External Source
Location: contracts\provider-openapi.yaml
Provider: Example Provider
Contract version: 2026-09
```

## Analyze

```text
Use the architect skill.

Command: Analyze Source
Source: my-awesome-repository
```
