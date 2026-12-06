# Architect Reasoning Ontology v1

Ontology version: `1.0`

## 1. Purpose

The Reasoning layer contains architectural interpretations derived from
committed Knowledge, Source evidence, Work, and human-contributed claims. It is
additive: it does not replace factual Knowledge or become evidence itself.

Factual Knowledge remains the authoritative representation of observed
components, services, APIs, events, DTOs, dependencies, concepts, and their
relationships. Reasoning explains possible architectural significance,
concerns, decisions, risks, and actions associated with that Knowledge.

## 2. Boundaries

Preserve these distinctions:

- **Evidence** is an observation or claim supplied by a Source.
- **Knowledge** is a reconciled, evidence-linked representation of system facts.
- **Reasoning** is an interpretation, proposition, judgment, or proposed action
  derived from Knowledge and its evidence.
- **Work** is the desired change or investigation and the process used to carry
  it out.

Reasoning must not be promoted into factual Knowledge merely because an agent
created it. A reasoning item can be useful while uncertain, but uncertainty,
coverage, and provenance must remain visible.

## 3. Reasoning kinds

The reasoning graph supports the following kinds:

| Kind | Meaning |
| --- | --- |
| `observation` | An interpreted architectural observation derived from facts. |
| `concern` | An unresolved issue requiring attention or clarification. |
| `hypothesis` | A plausible but intentionally unconfirmed proposition. |
| `decision` | A selected architectural direction and its rationale. |
| `recommendation` | A proposed action that has not necessarily been accepted. |
| `debt` | An existing architectural weakness or deferred cost. |
| `risk` | A possible future adverse outcome with likelihood and impact. |
| `opportunity` | A possible beneficial improvement or strategic option. |

The first synthesis milestone generates `observation`, `risk`,
`recommendation`, and `decision`. The other kinds are valid in the contract and
may be introduced by later synthesis or human review.

## 4. Reasoning item

Every item has a stable identifier, a proposition, lifecycle state, scope,
provenance, evidence references, and review metadata.

The following fields have separate meanings and must not be collapsed:

- `confidence`: confidence that the proposition is correct;
- `evidenceSupport`: quality and coverage of the available support;
- `materiality`: importance if the proposition is true;
- `reviewStatus`: whether human attention is needed;
- `status`: lifecycle state of the item.

### 4.1 Confidence

Confidence uses the existing Knowledge vocabulary:

- `confirmed`
- `high`
- `medium`
- `low`

`confirmed` means the proposition is directly supported for its stated scope;
it does not mean that the proposition describes deployed behavior.

### 4.2 Evidence support

Evidence support describes the support available to the reasoning proposition:

- `none`: no supporting reference is currently available;
- `weak`: a weak, indirect, or incomplete reference is available;
- `one-sided`: evidence exists, but relevant corroboration is absent;
- `corroborated`: independent or complementary evidence supports the
  proposition;
- `strong`: multiple high-quality references support it for the stated scope.

A low-confidence item with no evidence may be retained as a useful hypothesis,
but it must be marked for review and include an unresolved reason.

### 4.3 Materiality

Materiality describes the importance if the proposition is true:

- `low`
- `medium`
- `high`
- `critical`

Materiality does not increase confidence. A low-confidence, critical item should
be prioritized for focused verification.

### 4.4 Review status

Review status describes human attention, independently of lifecycle:

- `none`
- `needed`
- `in-review`
- `resolved`

Review is normally needed for low-confidence or high-materiality items,
conflicting evidence, proposed decisions, boundary or public-contract changes,
security, compliance, availability or data-loss implications, and items with no
direct evidence.

## 5. Lifecycle

The common lifecycle states are:

- `proposed`
- `under-review`
- `accepted`
- `rejected`
- `superseded`
- `expired`

The following type-specific states are also valid:

- observations: `active`, `stale`, `resolved`, `contradicted`;
- hypotheses: `testing`, `confirmed`, `refuted`, `indeterminate`;
- decisions: `reversed`;
- recommendations: `implemented`;
- debt: `identified`, `planned`, `in-progress`, `resolved`, `waived`;
- risks: `open`, `mitigated`, `materialized`, `closed`;
- opportunities: `identified`, `evaluating`, `pursued`, `declined`, `realized`.

A changed decision or materially changed proposition creates a new item. The
new item links to the old item through `supersedes`; the old item is retained
with status `superseded`. Generated items must not silently overwrite prior
statements or human-authored history.

## 6. Scope and provenance

Scope identifies the Sources and Knowledge affected by an item. A reasoning
item may refer to Knowledge nodes, Knowledge relationships, Source evidence,
conversational claims, Work, or other reasoning items.

`createdBy` identifies the origin of the item:

- `agent` for generated reasoning;
- `human` for a human-authored reasoning item or review outcome;
- `system` for a deterministic lifecycle or reconciliation operation.

A generated item records the review run that created or reconciled it. Human
review must be attributed separately and must not be represented as agent
certainty.

The reasoning artifact records the Knowledge revision, included Sources,
analysis coverage, and run metadata used for synthesis. Retrieved but unanalyzed
Sources are not evidence for reasoning and must be reported as unavailable for
synthesis.

## 7. Evidence references

Evidence references reuse existing Source locators where possible instead of
copying evidence text. Each reference has a role:

- `observed-fact`
- `supports`
- `contradicts`
- `rationale`
- `alternative-rejected`
- `validation`
- `human-assertion`
- `implementation-result`

A reference identifies its target kind and stable ID. A Source-evidence
reference uses the Source ID and its existing locator. A Knowledge reference
points to an existing node or relationship and may also retain the Source ID and
locator that explain the relevant fact.

Do not fabricate support. If an item has no evidence, use `confidence: low`,
`evidenceSupport: none`, `reviewStatus: needed`, and explain the gap in
`unresolvedReason`.

## 8. Reasoning relationships

Reasoning relationships are first-class records because their provenance,
confidence, review state, and lifecycle can matter independently of the items
at either endpoint.

The initial relationship vocabulary is:

- `about`
- `derived-from`
- `supported-by`
- `contradicted-by`
- `concerns`
- `affects`
- `depends-on`
- `motivates`
- `addresses`
- `mitigates`
- `creates-risk`
- `enables-opportunity`
- `recommends`
- `decides`
- `implements`
- `validates`
- `supersedes`
- `duplicates`

An endpoint can be a factual Knowledge node or relationship, a reasoning item,
a Source, a claim, or a Work item. Validation must resolve every endpoint in the
available artifacts before promotion.

## 9. Coverage and incompleteness

Reasoning is scoped to the committed Knowledge used by a run. It must not claim
whole-system completeness merely because multiple Sources are registered.

Coverage distinguishes Sources that are:

- retrieved but not analyzed;
- analyzed exhaustively;
- analyzed incrementally;
- partially or selectively analyzed;
- unavailable or unverifiable.

Reasoning derived from partial Knowledge is valid as scoped, provisional
reasoning, but its artifact provenance and report must identify the missing or
incomplete coverage.

## 10. Reconciliation and rebuilding

Reasoning synthesis is idempotent for a stable Knowledge revision:

1. Reuse an existing item when its identity and proposition remain stable.
2. Refresh provenance and coverage without changing its stable identity.
3. Create a new item when the proposition materially changes.
4. Link the new item with `supersedes` when appropriate.
5. Preserve contradictions and mark affected items for review.
6. Mark unsupported or stale items rather than deleting them silently.

A rebuild is explicit. It may regenerate agent-produced reasoning from current
Knowledge, but must preserve human-authored, accepted, reviewed, or otherwise
protected items unless the user explicitly authorizes removal.

## 11. Storage

The first implementation stores reasoning separately from the factual graph at:

```text
knowledge/reasoning.json
```

The factual graph schema and node-kind vocabulary remain unchanged. A missing
reasoning artifact means that no reasoning has been generated yet; it is not a
workspace-corruption condition. Existing workspaces adopt the artifact lazily
when the architecture-review command first runs.
