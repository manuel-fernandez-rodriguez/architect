# Architect Ontology v1

Ontology version: `1.0`

## 1. Asset

`Asset` is the umbrella term for items managed or referenced by Architect.

An Asset is classified as one of:

- `Source`
- `Knowledge`
- `Work`

## 2. Source

A Source supplies evidence about what defines, implements, configures,
constrains, or is
believed about the system. A Source observation can be mistaken, incomplete,
out of date, or
limited in scope; derived Knowledge can also be mistaken. Preserve both
provenance and
uncertainty.

### 2.1 Internal Source

An Internal Source is owned or controlled by the organization operating the
Architecture
Workspace.

Examples include:

- a microservice repository;
- a repository containing multiple NuGet packages;
- an OpenAPI specification owned by the organization;
- event contracts;
- SQL and infrastructure definitions.

### 2.2 External Source

An External Source is owned or controlled outside that organization but still
defines or
constrains system behavior.

Examples include:

- a provider OpenAPI specification;
- a vendor SDK or contract package;
- an externally owned event contract;
- authoritative provider documentation supplied for analysis.

Internal and External Sources differ in ownership and permitted operations, not
in the need to
evaluate their evidence.

### 2.3 Conversational Source

A conversational Source contains claims contributed by humans during
conversations. It is an
evidence modality, not a third ownership category: the workspace-owned claim
store is
registered as an internal Source. One such Source is provisioned automatically
per workspace.
It starts empty and grows incrementally; it does not require an initial
exhaustive analysis.
Individual claims can express observations, intent, decisions, or corrections.
Attribution does
not by itself establish expertise, authority, or truth.

Assess authority for the specific question and scope: a human may be
authoritative about an
explicitly made decision or desired behavior, while an inspected code revision
is stronger
evidence of what that revision implements. Neither establishes deployed
behavior alone.
Reconcile conflicting observations without silently discarding either, and do
not treat an
agent's interpretation as the human's statement.

### Project-management Source

A project-management Source is a live, selectively queried body of evidence
about Work,
intent, decisions, constraints, and other architecturally relevant information.
It is an
evidence modality independent of internal or external ownership and of provider
technology.
Explicit registration uses the sole content profile `project-management`; a
missing profile
never denotes this modality. A distinct artifact Source may still be attached
for exported
documents or repository content.

Its reusable, credential-free location, selected scope, query selection policy,
and any
provider-specific access information identify what may be queried; they are not
proof that
the agent has access. A user or agent may supply the information needed for any
provider,
but inspection requires an available authenticated read-only capability. Do not
retain an
entire copy of the tool as a Source snapshot. Store only authorized, minimal
evidence and
coverage, with item identity, provenance, scope, observation time, confidence
and
uncertainty.

Work items can provide evidence of business terminology, requirements,
decisions and their
rationale, constraints, planned changes, risks, defects, relationships and
other relevant
information. These examples do not limit discovery. Most items remain evidence
rather than
graph nodes; a relevant initiative may be referenced by a Task. Item status or
a link alone
does not establish implementation, deployment, runtime behavior, identity, or a
technical
dependency. Preserve conflicting evidence and distinguish intent from observed
implementation.

### Source snapshots

A snapshot is a workspace-owned, retained copy of an artifact Source at a
recorded revision
or content inventory. It is evidence, not the registered original Source or
derived
Knowledge. One current snapshot per artifact Source is retained; temporary
staging supports
safe updates, not a permanent history. The conversational Source uses its own
claim store.
A snapshot does not establish deployment or analysis completeness.

### 2.4 Source and Component are different

A Source is a location or body of evidence. A Source can contain zero, one, or
many
Components.

A repository containing several unrelated packages is one Internal Source with
multiple
Components. The repository is not itself assumed to be one Component.

### 2.5 Source content profiles

Optional `contentTypes` describe the contents of a Source independently of its
internal or
external ownership:

- `source-code`: implementation, configuration, and associated source artifacts;
- `documentation`: documentation or wiki pages describing concepts, intent, or
  implementation;
- `api-contract`: callable API specifications or equivalent contract artifacts;
- `conversation`: human-contributed claims captured incrementally in the
workspace-owned
  conversational Source;
- `project-management`: selectively queried live project-management evidence,
registered
  explicitly and independently of provider.

An artifact Source may have multiple artifact profiles. The conversational and
project-management modalities use their respective sole profiles and distinct
lifecycles;
do not infer either from a missing field or combine them with artifact
profiles. A missing
`contentTypes` field means unspecified, not source code or an empty Source.
Existing
registrations remain valid. Profiles select analysis guidance; they do not
establish the
accuracy or authority of every claim in the Source.

Documentation may describe concepts and intent even when its implementation
details are
outdated. A documented implementation claim is not proof of current behavior;
use relevant
verified implementation evidence for current behavior when available and record
conflicts
and uncertainty.

## 3. Knowledge

Knowledge is indexed understanding derived from Sources and Work. It supports
navigation and
reasoning but can drift from Source.

V1 Knowledge node kinds are:

- `Concept`
- `Component`
- `Service`
- `API`
- `Event`
- `DTO`
- `Dependency`

Knowledge also contains typed, directed Relationships between nodes and links
back to Source
evidence.

### 3.1 Concept

A Concept is a business-level semantic anchor such as Debtor, Policy, Invoice,
Document, or
Claim.

A Concept is not a canonical domain entity and is not owned by one bounded
context.
Different Components may contain different Source-level representations of the
same Concept.

Example: `DocumentManagement.Document`, `Policy.DocumentSummary`, and an
external
`DocumentPayload` may all represent or reference the Concept `Document` without
sharing
one definition.

### 3.2 Component

A Component is the architectural unit of analysis and dependency.

Examples include:

- a microservice;
- a NuGet package;
- a shared contract package;
- an independently meaningful library;
- an externally supplied API or SDK component.

Dependencies should normally connect Components or connect a Component to a
contract-level
Knowledge node. Do not use repository-level dependency edges when
component-level evidence
is available.

### 3.3 Service

A Service is a Component that exposes behavior through one or more interaction
mechanisms,
such as APIs or messaging.

### 3.4 API

An API is an exposed callable contract owned by a Component. Its operations and
schemas may
be derived from OpenAPI or implementation evidence.

### 3.5 Event

An Event is a message contract published or consumed by Components.

Publication and consumption direction matters. A consumer depends on the
published
contract. The publisher does not automatically depend on every consumer.

### 3.6 DTO

A DTO is a transport representation used by an API, event, client, provider
contract, or
other boundary.

A DTO may be a partial or enriched representation of a Concept. It is not
assumed to be
the global definition of that Concept.

### 3.7 Dependency

A Dependency records that one architectural item relies upon another.

Dependencies must preserve direction and interaction semantics. Examples
include:

- `references`
- `calls`
- `publishes`
- `consumes`
- `implements-contract`
- `defined-by`
- `represents-concept`

Do not label an API relationship simply `bidirectional`. Record the actual
directed
obligations, such as caller depends on provider contract and provider promises
that
contract to callers.

## 4. Work

Work expresses desired change, investigation, or analysis.

V1 Work kinds are:

- `Task`
- `Process`

### 4.1 Task

A Task is a concrete initiative or question, such as a ticket, feature,
migration,
performance investigation, or implementation-guide request.

Tasks express intent and may reference Concepts, Knowledge, and Sources.

### 4.2 Process

A Process defines how Architect performs a category of Work.

Processes may be specialized. When no specialized Process is a confident fit,
Architect
uses the general architecture investigation Process.

Do not confuse a Work Process with a future business process model. Business
processes and
business rules are intentionally deferred beyond ontology v1, while the model
leaves room
to add them later.

## 5. Core invariants

1. Sources provide evidence; evaluate each observation's authority, scope,
provenance, and
   uncertainty for the question at hand.
2. Knowledge is indexed understanding, not a replacement for Source.
3. Work expresses desired change or investigation.
4. A Source may contain multiple unrelated Components.
5. A Concept may be represented differently by multiple Components.
6. Relationships are typed and directed.
7. Source-derived Knowledge must retain evidence and confidence.
8. Skill methodology and workspace-specific Knowledge must not be mixed.
9. Attached artifact and repository Sources are read-only during attachment and
analysis.
   The workspace-owned conversational claim store is writable only through its
   capture and
   reset procedures.
10. The logical Knowledge graph is authoritative Knowledge; `graph.json` is its
v1
    serialization.
