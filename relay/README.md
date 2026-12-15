# SI-CARO — Open Research Relay

**Structural Intelligence: Comparative Advantages and Research Outlook**  
*From Structural Computing to Growing, Collective, and Evolutionary Intelligence*  
Version: v0.1.0 | Status: Research framework and invitation

## 1. Purpose

This directory is the entry point for incremental research extending, testing, criticizing or specializing SI-CARO. A Relay is not merely a continuation of a discussion or a redistribution of a document. It is a contribution that makes an existing research understanding available for independent investigation, conditional inheritance and further evolution.

The central objective is to accumulate reusable research intelligence without requiring every contributor to adopt the same architecture, vocabulary or research conclusions. A counterexample, a simpler competing method, a failed experiment and a well-localized residual can be as valuable as a successful implementation.

Start with the [open invitation](../RELAY-INVITATION.md), the [research compass](../AUTHORS-RESEARCH-COMPASS.md) and the [open residuals](../research/OPEN-RESIDUALS-AND-RELAY.md). The [repository contents](../CONTENTS.md) provide the complete research navigation.

## 2. Eight complementary forms of Relay

| Form | Typical contribution |
| --- | --- |
| Critical | Counterexample, conceptual correction, boundary clarification or refutation. |
| Comparative | Strong external baseline, alternative representation, ablation or lifecycle comparison. |
| Structural | New CCC representation, localization mechanism, intelligence primitive or organizational structure. |
| Experimental | Reproducible experiment with explicit hypotheses, controls and observations. |
| Engineering | Executable MVP, interface contract, implementation improvement or failure diagnosis. |
| UTN | Identity alignment, alias clarification, type evolution, lineage or registry tooling. |
| Collective Learning | Interface learning, functional recovery, familiarity, coordination or open co-evolution. |
| Cross-Domain | Conditional transfer, specialization or independent validation in a new domain. |

These forms are complementary rather than mutually exclusive. A contribution may begin as a critical Relay and subsequently develop into an experimental or engineering Relay. Classification should help localization, not constrain exploration.

## 3. Research entry points

The three foundational axes provide a first organizational projection:

- **Structural Computation:** CCC, metric spaces, differential trees, multi-channel localization, Two-Ways CCC and intelligence primitives.
- **Intelligence Organization:** UTN, stable identity and evolvable semantics, distributed intelligence, growing interfaces, multi-perspective control and structural unification with mechanism specialization.
- **Growing Intelligence:** method learning, FIU, residual intelligence, NCII, progressive qualification, controlled proliferation and recursive intelligence production.

Cross-axis Relays may investigate LLM-SI bidirectional distillation, collective learning, co-evolutionary familiarity, systemic reinforcement or the evolution of research methods themselves. The [research priorities](../research/RESEARCH-PRIORITIES.md) are suggested starting points, not restrictions on independent research.

Use the [DOI research map](../registry/SI-DOI-RESEARCH-MAP.md) to identify possible donor research. A shared name or structural resemblance is a localization clue, not proof of transferability. Preserve the donor's assumptions, version and evidence scope.

## 4. Modular Relay Piece convention

A substantial contribution may be organized as an independent Relay Piece (RP):

```text
relay/
└── RP-XXX-Short-Title/
    ├── README.md
    ├── papers/
    ├── specs/
    ├── examples/
    ├── research/
    └── figures/
```

The tree is a suggested convention, not a mandatory inventory. A small contribution can be a single Markdown file. A larger contribution may include executable code, test data, environment specifications and experimental records, or become an independent DOI repository linked from this directory.

Each RP README should identify its research question, parent assets and versions, inherited understanding, proposed delta, evidence status, limitations, reproduction instructions where applicable and remaining residuals. Assign a unique RP identifier when a contribution is registered; do not silently reuse an identifier for an unrelated contribution. External repositories retain their own identity and governance.

No empty RP directories or completed Relay Pieces are implied by this initial README.

## 5. Minimal Relay Packet

The following illustrative YAML packet can accompany a contribution. It is a human-readable convention, not a validated machine schema. Null values indicate information not yet assigned; example identifiers are not new registry entries.

```yaml
relay_id: null
title: "Short research title"
status: proposed
relay_types: [experimental]
contributors: []
source_assets:
  - identifier: "SI-CARO"
    version: "0.1.0"
    locator: null
related_hwm_ids: []
related_residual_ids: []
related_claim_ids: []
related_hypothesis_ids: []
research_question: "What is being investigated?"
retained_understanding: []
proposed_delta: []
inheritance:
  extent: not_assessed
  applicability: not_assessed
  assumptions: []
  exclusions: []
qualification:
  evidence_level: null
  protocol: null
  baselines: []
  resource_budget: null
  metrics: []
  results: []
  limitations: []
  disposition: not_assessed
  operational_authorization: not_assessed
artifacts: []
open_residuals: []
next_discriminating_test: null
license: null
```

A packet should be sufficient for another researcher to understand what is inherited, what is new, what remains uncertain and how the contribution can be challenged. Record provenance for code, data, figures and AI-assisted outputs. Do not publish private source material, credentials or data without appropriate permission.

## 6. Recovering and extending research high-water marks

A Relay should not need to rediscover every earlier argument. Consult the [research high-water marks](../research/RESEARCH-HIGH-WATER-MARKS.md) and recover the relevant retained understanding, its scope, counterevidence and open residuals. Use [EX-003](../examples/EX-003-Research-High-Water-Mark-Recovery.md) as a worked research navigation example.

A proposed recovery procedure is:

1. Frame the new question and its perspective.
2. Localize relevant assets through multiple channels, including UTN identity, terminology, structural relations and residuals.
3. Recover the relevant high-water mark and its evidence boundaries.
4. Criticize the recovered understanding against the new problem.
5. Determine which parts can be inherited, which require adaptation and which should be excluded.
6. Propose a discriminating experiment or a clearly scoped conceptual extension.
7. Record the delta, qualification outcome and next residual.

A high-water mark is a retained research understanding, not an obligation to defend it. It can be revised, specialized, superseded or rejected. Recovery quality must be assessed independently of agreement with the original authors.

## 7. Conditional inheritance and UTN organization

Consult the [core concepts registry](../registry/SI-CORE-CONCEPTS-REGISTRY.md), [structures and algorithms registry](../registry/SI-STRUCTURES-AND-ALGORITHMS-REGISTRY.md), [terminology and aliases](../registry/SI-TERMINOLOGY-AND-ALIASES.md) and [machine-readable assets](../registry/SI-RESEARCH-ASSETS.json).

Keep stable identity separate from mutable labels, contextual roles and computational mechanisms. Preserve parent-child lineage when an asset is split, merged, specialized or deprecated. Propose registry changes as explicit deltas rather than silently rewriting established meanings.

Inheritance extent (complete, partial or none) and applicability (including conditional applicability) are distinct. A complete transfer of an artifact does not establish its suitability for a new task. NCII and Gaps Cantilever Engineering offer candidate mechanisms for using weak evidence and actively supporting missing knowledge; such support does not establish that a gap has been resolved.

The [cross-DOI inheritance example](../examples/EX-002-Cross-DOI-Intelligence-Inheritance.md) and [growing UTN example](../examples/EX-006-Growing-UTN-for-SI-Research.md) provide concrete entry points.

## 8. Progressive qualification and independent evidence

Freedom in proposal generation should coexist with rigor in qualification. Separate the responsibilities of proposing, implementing, testing and promoting intelligence. Each responsibility may itself become an object of method learning.

Follow [claims and evidence](../research/CLAIMS-AND-EVIDENCE.md), [testable hypotheses](../research/TESTABLE-HYPOTHESES.md) and [baselines and related work](../research/BASELINES-AND-RELATED-WORK.md). The evidence vocabulary is E0–E5, from observation or hypothesis through conceptual framework, specification, executable MVP, comparative quantitative evidence and scaled validation. Assign maturity to a specific claim, version and scope, not to a whole repository. Negative findings can constitute mature evidence. Operational authorization is separate.

The P0–P6 [validation roadmap](../research/MVP-VALIDATION-ROADMAP.md) describes engineering progression, not evidence grades. A contribution can advance a local implementation while leaving its comparative claim unresolved.

For comparative experiments, predeclare the comparator, data split, resource budget, endpoints, uncertainty analysis and stopping criteria. Preserve negative and inconclusive outcomes. A proposed CDE promotion should identify the evidence supporting its scope; publication alone does not authorize execution. See [EX-005](../examples/EX-005-Progressive-Method-Qualification.md).

## 9. Open collective learning and co-evolution

Relay creates opportunities for intelligence to grow within units, between units and through collective evolution. Candidate shared assets include interface contracts, adapters, failure cases, method-selection experience, calling paths and complementary capabilities.

Co-evolutionary familiarity should be investigated as an accumulable asset, not assumed from repeated collaboration. Compare independently developed units, jointly trained units, learning interfaces and reorganizable calling paths under matched budgets. Test unfamiliar partners, version changes, failure recovery and transfer to new tasks. The [interface laboratory example](../examples/EX-004-Co-Evolutionary-Interface-Lab.md) provides an initial controlled illustration.

Maintain independent qualification and the ability to replace a partner or revert an interface. Open co-evolution should not become lock-in, correlated error amplification or a private protocol that prevents new contributors from participating. Decoupled responsibilities and shared learning can coexist.

## 10. SI for SI Research and integrated research systems

Relay is itself a candidate research object. A lightweight research FIU could localize existing assets, recover understanding, propose a research method, organize execution and collect qualification outcomes. A subsequent research FIU could learn how to improve that process. Such recursive production requires held-out evaluation to avoid circular self-validation.

Three integrated systems provide complementary research settings: MI-SESI for market informetrics, RDI-based AI Geometrics for spatial and in-situ computation, and SI for SI Research for research intelligence organization and growth. Build and qualify each locally before transferring shared mechanisms. Cross-domain success is a separate claim, not a consequence of shared terminology.

See the [implementation guide](../implementation/README.md) and [future directions](../FUTURE-DIRECTIONS.md). A portable research recovery packet may also support an AI Messenger without requiring access to a particular historical assistant instance.

## 11. Contribution, review and lineage

A proposed contribution can be discussed through repository issues or submitted as a pull request, where those channels are enabled. Independent publications and repositories are equally welcome. Link to their original sources, identify versions and preserve attribution. Confirm applicable licenses before incorporating external material.

Suggested review dispositions are: retain as candidate, request clarification, request independent qualification, restrict scope, promote with evidence, reject with reasons, or supersede. These are proposed research stewardship practices, not an implemented automated review service. Record significant accepted changes in the [changelog](../CHANGELOG.md), including their source and evidence boundaries.

### Relay Piece index

No Relay Piece is registered in this index at the initial preparation stage. Future entries should record RP identifier, title, version, source location, related assets and residuals, and qualification status. The absence of an entry does not imply that external research is absent.

## 12. Closing invitation

> Build independently, qualify locally, inherit conditionally, and co-evolve openly.

> Freedom in generation, rigor in qualification, and continuity in evolution.

The purpose of Relay is not to preserve every earlier proposition unchanged. It is to make research intelligence available for criticism, specialization, inheritance and growth. The most valuable continuation may be a new mechanism, a simpler explanation, a decisive counterexample or a better way of conducting the research itself.

SI-CARO invites all of these forms of continuation.
