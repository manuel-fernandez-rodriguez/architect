# Guidance: Repository-Name Lookup

Apply this guidance when attaching an internal or external artifact Source by
repository name instead of a location. Do not apply it to project-management
Source lookup; that flow has separate scope and access rules.

## Lookup procedure

Before asking the user for a location, organization or project:

1. Check the host's available native capabilities and already available optional
   tools for a suitable authenticated repository lookup. Use accessible
   workspace context, existing Source registrations and known host
   configuration to identify possible lookup scope without assuming ownership
   or identity.
2. Without asking for permission to perform the read-only check, use a suitable
   existing authenticated capability to search the scope it can safely
   determine. Check repository metadata and accessibility as permitted by the
   applicable attachment command. Do not inspect Source contents or modify,
   clone or execute the Source during attachment.
3. If the lookup yields one unambiguous accessible match, use its reusable
   location and continue with the attachment command.
4. If the capability is unavailable, the scope cannot be determined, no
   accessible match is found or multiple matches remain, report what was
   checked and ask only for the information needed to proceed.
5. Ask about ownership when it cannot be established. Never infer ownership
   from location or content type.

Follow `source-authentication.md` when authentication is needed. Do not install
tools, request secrets in chat, expose credentials, bypass access controls or
require a particular platform or executable. A user's own access alone does
not establish that the agent can access a repository.
