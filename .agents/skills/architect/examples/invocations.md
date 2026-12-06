# Example invocations

The exact UI syntax depends on the Copilot host. These examples express the
stable Architect command vocabulary.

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

The host must have an appropriate authenticated lookup capability; otherwise
provide a location. Repository access is not inferred from the user's access
alone.

## Attach a project-management Source

```text
Use the architect skill.

Command: Attach Internal Source
Source type: project-management
Location: https://projects.example.test/organization
Scope: Example project, delivery area
Recent completion window: 90 days
```

Provide ownership and enough non-secret provider-specific access information
when
needed. The address identifies the Source and must not contain credentials;
authentication is separate and generally required. If no suitable read-only
connection exists, configure one through the host or provider's secure
interface.
The agent may initiate a supported secure sign-in only with your explicit
approval; do not provide passwords or tokens in chat. Access is verified again
for later operations. You may explicitly request deferred registration if access
is not yet available. The Source is not downloaded as a snapshot, and attachment
does not analyze items. Azure DevOps, Jira, and other accessible tools use the
same Source model.

## Attach a batch

```text
Use the architect skill to attach these Sources:

- Internal: repository claims-service in organization Example Organization,
  project Claims; content types source-code and documentation.
- External: contracts/provider-openapi.yaml; content type api-contract.
```

Each item is processed separately. Attachment retrieves and verifies an owned
snapshot but does not analyze Source contents or populate the graph. Explicit
deferred registration can remain without a snapshot.

## Analyze

```text
Use the architect skill.

Command: Analyze Source
Source: my-awesome-repository
```

## Review the architecture

```text
Use the architect skill.

Command: Review the Architecture
Scope: Current Knowledge
Priority: Risks, public contracts, and unresolved dependencies
```

Equivalent concise phrasing:

```text
Generate architectural insights from the existing Knowledge.
```

For an existing workspace with partially analyzed Sources, this performs a
backfill from committed Knowledge. It does not require Source reanalysis. For a
fresh workspace, analyze the attached Sources first, then review the
architecture. Retrieval alone does not provide evidence for reasoning.

## Capture conversational evidence

```text
Use the architect skill.

Record this decision: The claims service must retain the original invoice
currency.
```

The same capture procedure can recognize a clear relevant statement during
normal
conversation and reports what it records. For example, a user can later say
`Correct the recorded decision: ...` or `Remove that recorded claim`. Ambiguous
or
sensitive statements require clarification or are not persisted. The claim is
evidence of a human statement, not proof of deployed behavior.
