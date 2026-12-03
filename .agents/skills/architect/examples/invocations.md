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
Content types: source-code, documentation
```

## Attach an External Source

```text
Use the architect skill.

Command: Attach External Source
Location: contracts\provider-openapi.yaml
Provider: Example Provider
Contract version: 2026-09
Content types: api-contract
```

## Attach by repository name

```text
Use the architect skill.

Command: Attach Internal Source
Repository name: claims-service
Organization: Example Organization
Project: Claims
```

The host must have an appropriate authenticated lookup capability; otherwise provide a location. Repository access is not inferred from the user's access alone.

## Attach a batch

```text
Use the architect skill to attach these Sources:

- Internal: repository claims-service in organization Example Organization, project Claims; content types source-code and documentation.
- External: contracts/provider-openapi.yaml; content type api-contract.
```

Each item is processed separately. Attachment retrieves and verifies an owned snapshot but does not analyze Source contents or populate the graph. Explicit deferred registration can remain without a snapshot.

## Analyze

```text
Use the architect skill.

Command: Analyze Source
Source: my-awesome-repository
```

## Capture conversational evidence

```text
Use the architect skill.

Record this decision: The claims service must retain the original invoice currency.
```

The same capture procedure can recognize a clear relevant statement during normal conversation and reports what it records. For example, a user can later say `Correct the recorded decision: ...` or `Remove that recorded claim`. Ambiguous or sensitive statements require clarification or are not persisted. The claim is evidence of a human statement, not proof of deployed behavior.
