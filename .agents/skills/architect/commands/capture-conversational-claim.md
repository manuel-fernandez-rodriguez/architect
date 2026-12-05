# Command: Capture Conversational Claim

## Purpose and triggers

Capture relevant human-contributed system evidence in the workspace-owned
conversational
Source, explicitly on request or automatically during normal Architect
conversation.
Automatic capture is enabled by default; notify the user of each recorded claim
or concise
batch. This procedure also handles user-requested correction, retraction, and
removal. It
does not analyze a repository or require a user command for an eligible
statement.

## Provisioning

A workspace has exactly one conversational Source: ID `human-conversation`,
name `Human
conversation`, kind `internal`, content type `conversation`, location
`knowledge/conversational-claims.json`, accessibility `accessible`, and
analysis status
`not-analyzed`. Its source record is the claim store, not `knowledge/metadata`
or the
graph. Use `templates/conversational-claims.json` for an empty store and
`schemas/conversational-claims.schema.json` for validation. Its local claim ID
is a
durable locator even when the host cannot provide a conversation link.

On workspace initialization create the registration and empty store. For an
existing valid
workspace, provision them on the next Architect operation, before capture or
other
workspace writes, without asking for a separate command. Do not initialize a
missing or
invalid workspace automatically. For reset, use the reset-specific procedure
and preview
instead of provisioning before the preview. Creation is idempotent: if both
compatible
artifacts already exist, preserve them, including all claims. If one exists,
verify its
identity and contents before creating the missing counterpart. Never overwrite
an
existing store or registration. Stop and report an ID, location, content-type,
path,
schema, duplicate, or ownership conflict; do not adopt an unrelated file. If a
prior
interruption left one valid artifact, resume by creating only the missing
counterpart.
Do not fabricate timestamps. Notify the user when provisioning changes an
existing
workspace. Do not treat provisioning as permission to inspect or alter attached
Sources.

## Eligibility and privacy

Capture a clear, relevant, reusable human statement about this workspace's
system: an
observation, business intent, architectural decision, or correction. Preserve
the
smallest faithful statement or excerpt necessary. An explicit request to record
is not a
license to store secrets or unrelated sensitive content. Never capture
credentials, access
tokens, private keys, or sensitive personal information; do not save entire
transcripts.
Avoid capturing casual speculation, questions, temporary task instructions,
skill-development
discussions, agent conclusions, or unrelated conversation as system facts.
Respect a
request not to retain information. Ask for clarification when meaning, scope,
attribution,
relevance, or permission to retain sensitive material is uncertain; if
clarification is
unavailable, do not persist it. Inform the user when a requested claim cannot
safely be
stored.

## Capture and reconciliation

1.  Validate the workspace, registry, graph, and existing claim store.
Provision the
    Source if necessary. Reject unsafe paths, redirects, incompatible
    artifacts, or
    duplicate IDs before changing anything.
2.  Select a unique stable `claim:` ID, using a local non-sensitive identifier.
Preserve
    the human statement separately from any agent interpretation; record known
    attribution, scope, type, reliable UTC time, and an accessible conversation
    reference
    only when actually available, otherwise use `null`. The claim ID and store
    path form
    the durable evidence locator. Never infer identity, authority, timestamps,
    or
    verification from a name or from the user being present.
3.  Set confidence for the specific proposition, not the mere fact that a
person spoke.
    Use `unverified` unless relevant independent evidence supports another
    verification
    status; `confirmed` must be justified by direct evidence of the
    proposition, not
    attribution alone. Keep facts, intent, decisions, and corrections distinct.
    Treat
    questions and hypotheses as such, not as confirmed facts.
4.  Compare the candidate with existing claims and workspace Knowledge only.
Reuse an
    existing claim for an exact, same-scope duplicate and report it rather than
    creating
    another. A materially different statement or scope requires a separate
    claim. Record
    explicit conflicting or supersession links only when supported, retaining
    both
    statements. A correction does not automatically override independently
    sourced
    observations. Mark affected Knowledge and contradictions review-needed where
    appropriate; do not inspect other attached Sources during reconciliation
    unless
    separately authorized.
5.  Save the claim in the store, then update existing graph nodes or
relationships only
    when a clear typed projection is supported. Preserve unrelated evidence and
    stable
    IDs, attach evidence with source ID `human-conversation`, locator
    `knowledge/conversational-claims.json#<claim-id>`, method
    `human-statement`, and
    proposition-appropriate confidence. Do not create a new ontology node kind
    solely for
    a claim or force every claim into the graph. Do not assert provider
    ownership,
    runtime behavior, or a relationship merely because a human or agent used a
    similar
    name.
6.  Re-read changed artifacts, validate their schemas, unique IDs, claim links,
graph
    endpoints and evidence locators, and report the claim and any
    reconciliations,
    unresolved conflict, or validation failure. If a write fails, stop and
    report exactly
    what persisted; never claim atomicity. A subsequent run must check for the
    stored
    claim and repair or report missing derived updates without duplicating it.
    Preserve
    all unrelated Knowledge and Work.

## Correction and removal

For a correction, capture a new claim and link it to the old claim when that
relationship
is clear. Mark the old claim superseded or retracted only when the user has
actually
withdrawn or replaced it; otherwise retain both as a possible conflict.
Preserve other
Sources' evidence and mark conclusions needing review. A retracted or
superseded claim
must not support an active derived assertion by itself.

For an explicit removal request, identify the requested claim unambiguously;
ask if
necessary. Remove the claim's text and its links from the store, remove its
evidence
and references from the graph and any other workspace projections created by
this
workflow, and remove or downgrade assertions that no longer have independent
support.
Preserve unrelated evidence and do not modify Work or other Sources. If a safe
removal
cannot be established, stop and report the blocker rather than deleting
unrelated
information. Acknowledge that removing local records cannot erase chat history,
backups,
logs, or information outside this write set; report any known remaining
references or
unverified cleanup. Re-read and validate changed files and do not claim
complete removal
when cleanup fails.

## Boundaries

The write set is the registry and `knowledge/conversational-claims.json` for
provisioning, the claim store for capture, and evidence-backed Knowledge graph
or
Source-specific projections affected by reconciliation. Never rewrite a
repository
Source, another person's statement, Work, or skill resources as part of this
command. A
conversational Source does not have a first exhaustive analysis; `analyze
source` must
route claim capture here rather than marking it exhaustively analyzed.
Subsequent
statements are assessed incrementally.
