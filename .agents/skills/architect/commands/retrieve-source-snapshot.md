# Procedure: Retrieve Source Snapshot

Use this shared procedure from attachment, analysis of an existing
registration, or an
explicit snapshot recovery request. It prepares evidence, not graph Knowledge.
Read
`SKILL.md` and the ontology; enforce their path, ownership, security and
verification rules.
Do not apply it to the conversational Source or a live `project-management`
Source.

## Revision and retrieval

1.  Resolve the registered Source identity and the safe metadata directory. For
an existing
    analyzed Source missing its snapshot, use the recorded analysis revision
    and original
    repository identity, including a wiki's backing repository, not the current
    branch tip. If
    provenance is ambiguous or missing, stop and report it; never guess or
    silently refresh. A
    previously analyzed Source whose observations span different revisions
    requires
    reconciliation before claiming one snapshot supports all of them.
2.  For a new Git Source, honor an explicitly requested branch, tag or commit;
resolve
    branches and tags to a commit. Otherwise resolve the remote's configured
    default branch
    and its tip, then try remote `master`, then `main`. If none resolves,
    report attempts and
    ask the user. An inaccessible explicit revision is a blocker, not
    permission to substitute.
    Pin and record the commit, selection, branch and resolution time when
    known. When
    authentication is needed, follow `../guidance/source-authentication.md`; do
    not request
    secrets in
    chat, record credentials, install tools, modify an original checkout or
    remote, or use a
    remote file API or Git object view as a checkout.
3.  Prepare an independently owned local checkout with a working tree at the
exact commit in
    a safely owned staging location. Verify the origin identifies the
    registered repository,
    HEAD equals the selected commit, tracked content is clean, and untracked
    and ignored
    content is examined. Exclude only clearly identified generated IDE or build
    outputs from
    source evidence, record the exclusion, and reject unexpected files that
    could affect
    inspection. Never switch, clean or reset an existing user checkout. A
    verified isolated
    checkout can be used as a retrieval source only if the resulting owned
    checkout retains
    the same verified origin and commit without dependency on the original
    checkout. Handle
    nested repositories, submodules, LFS, symlinks and missing content
    explicitly: do not
    claim a complete snapshot when necessary content was not materialized or
    safety is
    uncertain.
4.  For a non-Git artifact, copy the complete accessible content to owned
staging without
    following unsafe redirects; capture a complete source-relative inventory
    with a
    collision-resistant content digest for every file and verify the copy
    against it. Include a
    version or capture time only when known, and report when the source cannot
    be captured
    consistently. Do not treat timestamps as content verification. Respect
    access,
    redistribution and licensing constraints; if copying is not authorized or
    verification is
    unavailable, stop and report the blocker.
5.  Create a manifest conforming to `schemas/source-snapshot.schema.json` with
    credential-free origin, exact source ID, `path` `snapshot`, kind, revision
    where
    applicable, verification method and state `verified`; record times and
    branch selection
    when known. For an artifact include the complete inventory. Do not store
    credentials,
    tokens or sensitive contents in the manifest.
6.  Reverify staging and target safety. On first installation, promote the
verified snapshot
    and manifest into the Source metadata directory without replacing existing
    content. If
    either target exists and ownership, integrity, or a recoverable operation
    cannot be
    established, stop without overwriting. Verify the installed content and
    manifest again. For
    replacement, follow the refresh procedure in `analyze-source.md`; never
    replace a
    current snapshot as a side effect of attachment or ordinary inspection.

If a step fails, do not claim a verified snapshot. Preserve the existing
registration and
Knowledge and any previous verified snapshot. Report the exact outcome, missing
content and
remaining staging; only remove explicitly owned staging when safe. Do not claim
cross-file
promotion is atomic without an available atomic transaction; use the recovery
protocol for
interrupted replacement.
