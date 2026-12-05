# Procedure: Attach Project-Management Source

## Purpose and inputs

Register one explicitly identified live project-management Source without
inspecting work-item contents, analyzing it, modifying it, or retaining a Source
snapshot. Ownership remains `internal` or `external`; ask when it cannot be
established. This procedure is called by the corresponding attachment command
and participates in its sequential batch rules.

Require an unambiguous reusable Source address that contains no credentials,
tokens or signed query parameters, and a selected scope such as organization,
project and areas; ask for missing details rather than guessing. The stored
address identifies the Source, not anonymous access: authentication is provided
separately through the host or provider and will generally be required. Optional
inputs include a Source ID, name, provider, description, recent-completion
window and non-secret provider-specific query or access information. The
selection policy can be supplied later, before analysis. Do not treat a
repository name lookup as a project-management lookup merely because the same
provider offers both.

## Procedure

1.  Validate the workspace, registry and ontology version `1.0`. Confirm that
the
    user identified a project-management Source, and use only
    `contentTypes: ["project-management"]`. Reject an ambiguous mixture of live,
    conversational and artifact profiles; a missing profile never selects this
    procedure.

2.  Follow `project-management-access.md` to find or securely establish an
    authenticated read-only capability, and check only Source identity and
    accessibility, not ticket contents. Guide user-managed setup if needed;
    initiate a host-supported secure sign-in only with explicit approval as
    specified there. A user having access, or the agent knowing a provider, is
    not proof of agent access. If the capability, identity or scope is unclear,
    report the blocker and ask for the missing non-secret information. An
    inaccessible or unverified Source may be registered only on an explicit
    deferred-registration request with an unambiguous reusable location and
    scope; record `inaccessible` only when established, otherwise `unknown`.

3.  Prefer a supplied stable ID; otherwise derive a lowercase kebab-case
    candidate from the provider, location and scope. Check IDs and normalized
    location together with scope and provider identity against existing
    registrations. Preserve and report an equivalent Source; do not silently
    merge potentially overlapping scopes. If an ID conflicts with a different
    Source, ask for clarification or report it unresolved.

4.  Re-read the registry before writing. If it changed since validation,
    re-evaluate duplicates and merge against the current registry rather than
    overwriting concurrent changes; stop if safe reconciliation is uncertain.
    Append a schema-valid registration with `id`, `name`, selected `kind`,
    `location`, `accessibility`, `analysisStatus: "not-analyzed"`, and the sole
    `project-management` profile. Add `normalizedLocation`, `ownerOrProvider`,
    and `registeredUtc` only when known. Store Source-specific configuration in
    the optional `projectManagement` registry extension: `scope` is the agreed
    non-secret scope description; `recentCompletionWindow`, when supplied, is
    an unambiguous duration or date boundary; `accessDetails`, when supplied,
    contain only reusable non-secret query or mapping information. Do not infer
    values or store credentials, signed URLs or tokens.

5.  Re-read and validate the registry, ID uniqueness, location, ownership, sole
    profile and `projectManagement.scope`; verify unrelated registrations and
    the graph were preserved. Do not create analysis metadata, a snapshot or a
    snapshot manifest. Report whether registration is accessible, deferred,
    duplicate, unresolved or failed, and identify any uncertain persistence
    outcome. On success suggest `analyze source` and note that an unspecified
    selection policy must be agreed before analysis.

## Boundaries

Write only the Source registry, apart from the existing conversational
provisioning exception in `SKILL.md` and temporary credential handling
authorized
by `../guidance/source-authentication.md`. Do not modify the live Source, Work,
graph,
existing snapshots or other Sources. Do not download all work items, request
secrets in chat, expose secrets, bypass authorization or require a particular
provider tool. Do not create or run scripts.
