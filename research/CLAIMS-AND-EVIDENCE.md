# Claims and Evidence

**Series:** Structural Intelligence: Comparative Advantages and Research Outlook (SI-CARO)  
**Version:** v0.1.0  
**Date:** 2026-12-14  
**Status:** Candidate claim registry and evidence policy; no empirical certification.

## 1. Purpose

The comparative advantages of Structural Intelligence are research propositions, not consequences of naming a mechanism, publishing a DOI or assembling an architecture. This document converts selected propositions into bounded claims that can be challenged, tested, revised and inherited. It complements the [Research High-Water Marks](RESEARCH-HIGH-WATER-MARKS.md), [Research Guidance Principles](RESEARCH-GUIDANCE-PRINCIPLES.md) and [machine-readable registry](../registry/SI-RESEARCH-ASSETS.json). The registry identifies assets; this document identifies propositions about those assets. A relationship record is not evidence of a causal relationship.

> Evidence maturity belongs to claims, not repositories.

## 2. Claim types and evidence maturity

Distinguish definitions and organizational conventions, conceptual explanations, formal mathematical propositions, empirical mechanism hypotheses, comparative performance claims, and strategic outlooks. Definitions need semantic consistency; formal propositions need stated assumptions and proof; empirical claims need observations and reproducible tests. A strategic outlook needs explicit uncertainty and should not be presented as a prediction established by an experiment.

| Level | Meaning | Minimum artifact for assessment |
|---|---|---|
| E0 | Observation or hypothesis | Bounded proposition, assumptions and provenance |
| E1 | Conceptual framework | Explicit mechanism and counterarguments |
| E2 | Specification or experiment design | Versioned contract or discriminating protocol |
| E3 | Executable MVP | Code, environment, inputs, outputs and reproduction instructions |
| E4 | Comparative quantitative evidence | Appropriate baselines, held-out tests, uncertainty and costs |
| E5 | Scaled validation | Replication across relevant settings, longitudinal behavior and scaling limits |

These levels are a navigation convention, not a universal scientific ranking. An E3 implementation does not establish superiority. An E4 negative result is mature evidence against a proposition. Formal proof is recorded separately with its assumptions. Conceptual precision, specification completeness, engineering readiness and empirical support are distinct dimensions. Operational authorization is separate from all four. The candidate claims below have no assigned grade because the original evidence has not been audited. Their test sketches are not completed protocols or experiments.

## 3. Claim record contract

A claim has a persistent local identity, version, exact proposition, scope, mechanism references, chapter anchors, high-water-mark anchors, assumptions, candidate comparator, outcome measures, counterexample conditions, evidence references and review status. A change in meaning may require a new claim identity linked to its predecessor. A changed implementation or domain requires a new assessment, not automatic inheritance of the old grade.

For each candidate below, the default status is `candidate`, `evidence_level: null`, `evidence_ids: []`, and `authorization: not_assessed`. The scope is the proposed mechanism and test setting, not all SI systems. Chapter and asset links provide conceptual provenance only. The 28 selected claims are not an exhaustive inventory.

## 4. Candidate claim registry

### SI-CLAIM-001 — Comparative benchmarks

**Proposition.** Repeated-task evaluation including adaptation and production cost can distinguish systems that are indistinguishable on single-task accuracy.

**Navigation.** Chapters: [001](../papers/SI-CARO-001-Expanding-Digital-Computing-Benchmarks.md), [023](../papers/SI-CARO-023-Comparative-Computing-and-AI-Paradigms.md), [024](../papers/SI-CARO-024-Strategic-Transitions-of-Intelligence.md). High-water mark: `SI-HWM-001`. Assets: `SI-CONCEPT-SI`.

**Candidate qualification.** Single-task accuracy and total lifecycle cost measured separately.

**Counterevidence and boundary.** A broader benchmark rewards bookkeeping rather than useful output. A null or adverse result under the declared conditions must be retained, and the claim narrowed or rejected where warranted.

### SI-CLAIM-002 — Metric and CCC representation

**Proposition.** Perspective-qualified CCC representations can improve candidate retrieval under a fixed verification budget.

**Navigation.** Chapters: [002](../papers/SI-CARO-002-Metric-Space-and-CCC-Intelligence.md), [004](../papers/SI-CARO-004-Multi-Channel-Localization-Intelligence.md). High-water mark: `SI-HWM-002`. Assets: `SI-STRUCT-CCC`.

**Candidate qualification.** Compare domain features, embeddings and CCC on held-out queries; report recall, distortion and latency.

**Counterevidence and boundary.** Distance may conceal semantic differences or causal ambiguity. A null or adverse result under the declared conditions must be retained, and the claim narrowed or rejected where warranted.

### SI-CLAIM-003 — Differential organization

**Proposition.** Incremental differential organization can reduce update and search cost while retaining relevant candidates.

**Navigation.** Chapters: [004](../papers/SI-CARO-004-Multi-Channel-Localization-Intelligence.md), [020](../papers/SI-CARO-020-Systemic-Mutual-Reinforcement.md). High-water mark: `SI-HWM-004`. Assets: `SI-STRUCT-DT`.

**Candidate qualification.** Compare flat scan, established indexes and differential trees on identical update streams.

**Counterevidence and boundary.** Rebalancing and rare-branch loss can erase savings. A null or adverse result under the declared conditions must be retained, and the claim narrowed or rejected where warranted.

### SI-CLAIM-004 — Multi-channel localization

**Proposition.** Complementary localization channels can improve recall at matched end-to-end cost.

**Navigation.** Chapters: [004](../papers/SI-CARO-004-Multi-Channel-Localization-Intelligence.md), [020](../papers/SI-CARO-020-Systemic-Mutual-Reinforcement.md). High-water mark: `SI-HWM-004`. Assets: `SI-METHOD-MES`, `SI-METHOD-2PHASE`.

**Candidate qualification.** Compare best single channel, hybrid retrieval and multi-channel search with original-evidence drilldown.

**Counterevidence and boundary.** Correlated errors and messaging overhead may dominate. A null or adverse result under the declared conditions must be retained, and the claim narrowed or rejected where warranted.

### SI-CLAIM-005 — Reverse CCC generation

**Proposition.** Reverse CCC search including Boolean combinations can generate useful feasible candidates for forward verification.

**Navigation.** Chapters: [002](../papers/SI-CARO-002-Metric-Space-and-CCC-Intelligence.md), [007](../papers/SI-CARO-007-Fundamental-Intelligence-Primitives.md). High-water mark: `SI-HWM-002`. Assets: `SI-METHOD-TWC`.

**Candidate qualification.** Compare constraint solvers, retrieval and reverse proposal on known feasible sets.

**Counterevidence and boundary.** Nonunique or infeasible inverse candidates increase verification burden. A null or adverse result under the declared conditions must be retained, and the claim narrowed or rejected where warranted.

### SI-CLAIM-006 — UTN organization

**Proposition.** Stable identities with versioned semantics can reduce asset localization and reuse errors across research sources.

**Navigation.** Chapters: [003](../papers/SI-CARO-003-UTN-and-Growing-Intelligence-Organization.md), [012](../papers/SI-CARO-012-Organization-Transfer-and-Inheritance.md), [030](../papers/SI-CARO-030-SI-for-SI-Research.md). High-water mark: `SI-HWM-003`. Assets: `SI-STRUCT-UTN`.

**Candidate qualification.** Compare metadata search and ontology-backed retrieval with UTN on renamed and split assets.

**Counterevidence and boundary.** Registry maintenance and false equivalence may outweigh benefits. A null or adverse result under the declared conditions must be retained, and the claim narrowed or rejected where warranted.

### SI-CLAIM-007 — Distributed intelligence

**Proposition.** Local node and link intelligence can reduce coordination cost without sacrificing global constraints.

**Navigation.** Chapters: [005](../papers/SI-CARO-005-Per-Node-and-Distributed-Intelligence.md), [018](../papers/SI-CARO-018-Per-Link-Intelligence-and-Growing-Interfaces.md), [019](../papers/SI-CARO-019-Structural-Unification-and-Specialization.md). High-water mark: `SI-HWM-005`. Assets: `SI-UNIT-NODE`, `SI-UNIT-LINK`.

**Candidate qualification.** Compare centralized, fixed distributed and adaptive distributed implementations.

**Counterevidence and boundary.** Local optimization can degrade whole-system outcomes. A null or adverse result under the declared conditions must be retained, and the claim narrowed or rejected where warranted.

### SI-CLAIM-008 — LLM-SI distillation

**Proposition.** Bidirectional distillation can improve reuse of explicit methods and expose transferable implicit LLM behavior.

**Navigation.** Chapters: [006](../papers/SI-CARO-006-LLM-SI-Co-Development.md), [008](../papers/SI-CARO-008-Method-Learning-and-Intelligence-Production.md). High-water mark: `SI-HWM-006`. Assets: `SI-METHOD-DISTILL`.

**Candidate qualification.** Compare prompt-only, retrieval, one-way and two-way distillation on held-out tasks.

**Counterevidence and boundary.** Fluent explanations may not faithfully represent actual computation. A null or adverse result under the declared conditions must be retained, and the claim narrowed or rejected where warranted.

### SI-CLAIM-009 — Primitive composition

**Proposition.** Reusable intelligence primitives can reduce effort for producing new qualified methods.

**Navigation.** Chapters: [007](../papers/SI-CARO-007-Fundamental-Intelligence-Primitives.md), [008](../papers/SI-CARO-008-Method-Learning-and-Intelligence-Production.md). High-water mark: `SI-HWM-007`. Assets: `SI-METHOD-PRIMITIVE`.

**Candidate qualification.** Compare direct generation and compositional generation at matched task success.

**Counterevidence and boundary.** Primitive boundaries may be too rigid or too expensive. A null or adverse result under the declared conditions must be retained, and the claim narrowed or rejected where warranted.

### SI-CLAIM-010 — Growing method learning

**Proposition.** Retaining qualified method assets can improve cumulative adaptation compared with fresh generation.

**Navigation.** Chapters: [008](../papers/SI-CARO-008-Method-Learning-and-Intelligence-Production.md), [011](../papers/SI-CARO-011-Evolutionary-and-Recursive-Intelligence.md), [024](../papers/SI-CARO-024-Strategic-Transitions-of-Intelligence.md). High-water mark: `SI-HWM-008`. Assets: `SI-METHOD-ML`.

**Candidate qualification.** Measure learning curves, total cost and success over chronological task sequences.

**Counterevidence and boundary.** A growing library may accumulate obsolete methods. A null or adverse result under the declared conditions must be retained, and the claim narrowed or rejected where warranted.

### SI-CLAIM-011 — FIU production

**Proposition.** Mother-child FIU organization can reduce the cost of producing qualified workflow variants.

**Navigation.** Chapters: [008](../papers/SI-CARO-008-Method-Learning-and-Intelligence-Production.md), [013](../papers/SI-CARO-013-Industrialization-of-Intelligence-Production.md). High-water mark: `SI-HWM-012`. Assets: `SI-UNIT-FIU`, `SI-METHOD-MOTHERFIU`.

**Candidate qualification.** Compare manually composed workflows, agent-generated workflows and reusable FIU families.

**Counterevidence and boundary.** Recursive generation may amplify defects and resource consumption. A null or adverse result under the declared conditions must be retained, and the claim narrowed or rejected where warranted.

### SI-CLAIM-012 — Perspective control

**Proposition.** Explicit perspectives and control planes can improve constraint handling in heterogeneous tasks.

**Navigation.** Chapters: [009](../papers/SI-CARO-009-Multi-Perspective-and-Scoring-Intelligence.md), [026](../papers/SI-CARO-026-Limitations-Risks-and-Challenges.md). High-water mark: `SI-HWM-009`. Assets: `SI-STRUCT-PERSPECTIVE`, `SI-STRUCT-CONTROL`.

**Candidate qualification.** Compare fixed policies and adaptive control with matched compute and independent constraint checks.

**Counterevidence and boundary.** Excessive control overhead or conflicting perspectives may reduce utility. A null or adverse result under the declared conditions must be retained, and the claim narrowed or rejected where warranted.

### SI-CLAIM-013 — Whole-structure scoring

**Proposition.** Contextual whole-structure scoring can improve decisions when local scores omit important dependencies.

**Navigation.** Chapters: [009](../papers/SI-CARO-009-Multi-Perspective-and-Scoring-Intelligence.md), [020](../papers/SI-CARO-020-Systemic-Mutual-Reinforcement.md). High-water mark: `SI-HWM-009`. Assets: `SI-METHOD-CWSSI`.

**Candidate qualification.** Compare local aggregation, graph models and contextual scoring with calibration and task metrics.

**Counterevidence and boundary.** Global scoring may overfit or obscure local failures. A null or adverse result under the declared conditions must be retained, and the claim narrowed or rejected where warranted.

### SI-CLAIM-014 — Residual localization

**Proposition.** Structured residual localization can reduce diagnostic and adaptation cost.

**Navigation.** Chapters: [010](../papers/SI-CARO-010-Residual-Inheritance-and-Proliferation.md), [011](../papers/SI-CARO-011-Evolutionary-and-Recursive-Intelligence.md). High-water mark: `SI-HWM-010`. Assets: `SI-METHOD-RDI`.

**Candidate qualification.** Compare random exploration, conventional error analysis and residual-directed probes.

**Counterevidence and boundary.** Noise or distribution shifts may be misdiagnosed as method defects. A null or adverse result under the declared conditions must be retained, and the claim narrowed or rejected where warranted.

### SI-CLAIM-015 — Weak inheritance

**Proposition.** Conditional inheritance and active gap support can improve adaptation with limited evidence.

**Navigation.** Chapters: [010](../papers/SI-CARO-010-Residual-Inheritance-and-Proliferation.md), [012](../papers/SI-CARO-012-Organization-Transfer-and-Inheritance.md). High-water mark: `SI-HWM-010`. Assets: `SI-METHOD-NCII`, `SI-METHOD-GAPS`.

**Candidate qualification.** Compare no transfer, unconditional transfer and qualified partial transfer on shifted tasks.

**Counterevidence and boundary.** Negative transfer and unsupported extrapolation may dominate. A null or adverse result under the declared conditions must be retained, and the claim narrowed or rejected where warranted.

### SI-CLAIM-016 — Controlled proliferation

**Proposition.** Qualification-gated proliferation can retain useful variants while limiting maintenance burden.

**Navigation.** Chapters: [010](../papers/SI-CARO-010-Residual-Inheritance-and-Proliferation.md), [011](../papers/SI-CARO-011-Evolutionary-and-Recursive-Intelligence.md), [013](../papers/SI-CARO-013-Industrialization-of-Intelligence-Production.md). High-water mark: `SI-HWM-010`. Assets: `SI-METHOD-PROLIFERATION`, `SI-METHOD-CDE`.

**Candidate qualification.** Compare fixed library, unrestricted growth and gated growth over repeated updates.

**Counterevidence and boundary.** Gate costs or premature rejection may suppress useful diversity. A null or adverse result under the declared conditions must be retained, and the claim narrowed or rejected where warranted.

### SI-CLAIM-017 — Recursive production learning

**Proposition.** Learning how to produce methods can improve later method-production efficiency.

**Navigation.** Chapters: [011](../papers/SI-CARO-011-Evolutionary-and-Recursive-Intelligence.md), [024](../papers/SI-CARO-024-Strategic-Transitions-of-Intelligence.md). High-water mark: `SI-HWM-011`. Assets: `SI-METHOD-EVOLUTION`.

**Candidate qualification.** Freeze task distribution and compare fixed production policy with learned production policy on future tasks.

**Counterevidence and boundary.** Meta-learning overhead and evaluator exploitation can mask regressions. A null or adverse result under the declared conditions must be retained, and the claim narrowed or rejected where warranted.

### SI-CLAIM-018 — In-situ computing

**Proposition.** In-situ hybrid computation can preserve evidence and reduce unnecessary data movement.

**Navigation.** Chapters: [015](../papers/SI-CARO-015-In-Situ-Computing-and-Asset-Inheritance.md), [029](../papers/SI-CARO-029-Integrated-Research-Systems.md). High-water mark: `SI-HWM-019`. Assets: `SI-METHOD-SISQL`.

**Candidate qualification.** Compare database-native, exported pipeline and hybrid implementations at matched correctness.

**Counterevidence and boundary.** Integration and security costs may offset transfer savings. A null or adverse result under the declared conditions must be retained, and the claim narrowed or rejected where warranted.

### SI-CLAIM-019 — Progressive qualification

**Proposition.** Separating proposal, implementation and qualification can improve qualified yield per unit cost.

**Navigation.** Chapters: [016](../papers/SI-CARO-016-Decoupling-and-Progressive-Qualification.md), [022](../papers/SI-CARO-022-Decoupled-Responsibilities-and-Co-Evolution.md). High-water mark: `SI-HWM-013`. Assets: `SI-PRINCIPLE-DPQ`.

**Candidate qualification.** Compare integrated generation and staged qualification with independent final tests.

**Counterevidence and boundary.** Early filters may reject valuable unconventional candidates. A null or adverse result under the declared conditions must be retained, and the claim narrowed or rejected where warranted.

### SI-CLAIM-020 — Co-evolutionary familiarity

**Proposition.** Joint learning can accumulate reusable coordination assets beyond independent unit learning.

**Navigation.** Chapters: [017](../papers/SI-CARO-017-Co-Evolutionary-Familiarity-Intelligence.md), [021](../papers/SI-CARO-021-Complementarity-and-Co-Evolutionary-Capital.md), [022](../papers/SI-CARO-022-Decoupled-Responsibilities-and-Co-Evolution.md). High-water mark: `SI-HWM-014`. Assets: `SI-METHOD-CEFI`, `SI-STRUCT-CAPITAL`.

**Candidate qualification.** Compare independent and joint learning at matched resources; test unfamiliar partners.

**Counterevidence and boundary.** Private conventions and shared blind spots can impair transfer. A null or adverse result under the declared conditions must be retained, and the claim narrowed or rejected where warranted.

### SI-CLAIM-021 — Growing interfaces and recovery

**Proposition.** Learned interfaces and qualified path reorganization can improve recovery after component failure.

**Navigation.** Chapters: [018](../papers/SI-CARO-018-Per-Link-Intelligence-and-Growing-Interfaces.md), [021](../papers/SI-CARO-021-Complementarity-and-Co-Evolutionary-Capital.md). High-water mark: `SI-HWM-015`. Assets: `SI-METHOD-INTERFACE`, `SI-METHOD-RECOVERY`.

**Candidate qualification.** Inject held-out failures and compare fixed fallback, learned interfaces and path reorganization.

**Counterevidence and boundary.** Adaptation can violate contracts or conceal failures. A null or adverse result under the declared conditions must be retained, and the claim narrowed or rejected where warranted.

### SI-CLAIM-022 — Structural unification

**Proposition.** Separating structural role from mechanism and granularity can improve asset substitution and composition.

**Navigation.** Chapters: [019](../papers/SI-CARO-019-Structural-Unification-and-Specialization.md), [005](../papers/SI-CARO-005-Per-Node-and-Distributed-Intelligence.md). High-water mark: `SI-HWM-016`. Assets: `SI-STRUCT-GLINK`.

**Candidate qualification.** Compare role-based contracts with mechanism-specific integration on equivalent tasks.

**Counterevidence and boundary.** Overgeneralized contracts may hide critical semantics. A null or adverse result under the declared conditions must be retained, and the claim narrowed or rejected where warranted.

### SI-CLAIM-023 — Mutual reinforcement

**Proposition.** Selected mechanism pairs can yield positive interaction effects under matched budgets.

**Navigation.** Chapters: [020](../papers/SI-CARO-020-Systemic-Mutual-Reinforcement.md), [021](../papers/SI-CARO-021-Complementarity-and-Co-Evolutionary-Capital.md), [022](../papers/SI-CARO-022-Decoupled-Responsibilities-and-Co-Evolution.md). High-water mark: `SI-HWM-017`. Assets: `SI-METHOD-REINFORCE`.

**Candidate qualification.** Use four-arm factorial experiments and report interaction and absolute outcomes.

**Counterevidence and boundary.** Subadditivity, shared errors or integration costs may negate benefit. A null or adverse result under the declared conditions must be retained, and the claim narrowed or rejected where warranted.

### SI-CLAIM-024 — Open co-evolution

**Proposition.** Independent qualification with shared learning can preserve portability while improving coordination.

**Navigation.** Chapters: [014](../papers/SI-CARO-014-Open-Collective-Intelligence-Ecology.md), [022](../papers/SI-CARO-022-Decoupled-Responsibilities-and-Co-Evolution.md). High-water mark: `SI-HWM-014`. Assets: `SI-PRINCIPLE-OCE`, `SI-PRINCIPLE-DCE`.

**Candidate qualification.** Compare isolated, tightly coupled and open co-evolving units on partner replacement.

**Counterevidence and boundary.** Shared artifacts can leak errors or create hidden dependencies. A null or adverse result under the declared conditions must be retained, and the claim narrowed or rejected where warranted.

### SI-CLAIM-025 — Task intelligence

**Proposition.** Separating task, calling and action graphs may reduce replanning cost under changing constraints.

**Navigation.** Chapters: [027](../papers/SI-CARO-027-Task-Graph-and-Task-Intelligence.md), [028](../papers/SI-CARO-028-Hypotheses-Baselines-and-MVP-Roadmap.md). High-water mark: `SI-HWM-018`. Assets: `SI-STRUCT-TASKGRAPH`, `SI-STRUCT-CALLGRAPH`, `SI-STRUCT-ACTIONGRAPH`.

**Candidate qualification.** Compare conventional planning, LLM planning and explicit graph revision in simulation.

**Counterevidence and boundary.** Graph maintenance and inconsistent mappings may outweigh local revision savings. A null or adverse result under the declared conditions must be retained, and the claim narrowed or rejected where warranted.

### SI-CLAIM-026 — Cross-domain integration

**Proposition.** Shared contracts may enable qualified transfer among market, geospatial and research workflows.

**Navigation.** Chapters: [029](../papers/SI-CARO-029-Integrated-Research-Systems.md). High-water mark: `SI-HWM-019`. Assets: `SI-STRUCT-UTN`, `SI-UNIT-FIU`, `SI-METHOD-RDI`.

**Candidate qualification.** Compare independent domain implementations with conditional transfer on held-out domain tasks.

**Counterevidence and boundary.** Domain-specific semantics may make transfer invalid. A null or adverse result under the declared conditions must be retained, and the claim narrowed or rejected where warranted.

### SI-CLAIM-027 — High-water-mark recovery

**Proposition.** Structured recovery can improve research continuity without increasing unsupported assertions.

**Navigation.** Chapters: [030](../papers/SI-CARO-030-SI-for-SI-Research.md), [025](../papers/SI-CARO-025-Pre-Research-and-Evidence-Maturity.md). High-water mark: `SI-HWM-020`. Assets: `SI-METHOD-HWM`.

**Candidate qualification.** Compare hybrid retrieval with HWM recovery on blinded research questions.

**Counterevidence and boundary.** Anchoring to prior conclusions may suppress correction. A null or adverse result under the declared conditions must be retained, and the claim narrowed or rejected where warranted.

### SI-CLAIM-028 — SI for SI Research

**Proposition.** Residual-driven research method learning may reduce repeated research effort while preserving independent criticism.

**Navigation.** Chapters: [030](../papers/SI-CARO-030-SI-for-SI-Research.md). High-water mark: `SI-HWM-020`. Assets: `SI-METHOD-SIRESEARCH`.

**Candidate qualification.** Compare fixed research workflow and growing research FIU on held-out research tasks.

**Counterevidence and boundary.** Self-evaluation and circular citations may inflate apparent improvement. A null or adverse result under the declared conditions must be retained, and the claim narrowed or rejected where warranted.

## 5. Evidence records and independent qualification

Evidence must be attached to a claim version, not merely to an asset name. A proposed evidence record contains an immutable evidence ID, claim ID and version, artifact URI and digest, source version, protocol version, data split and provenance, implementation configuration, comparator configuration, resource budget, metrics, uncertainty, observed results, limitations, reviewer identity or role, and disposition. A source citation is a provenance pointer; it becomes supporting evidence only after its relevant passage or artifact has been assessed. Missing values remain null rather than being inferred from publication status.

A future machine-readable record could take this form (illustrative only, not an actual experiment):

```json
{
  "claim_id": "SI-CLAIM-004",
  "claim_version": "0.1.0",
  "evidence_level": null,
  "status": "candidate",
  "evidence_ids": [],
  "authorization": "not_assessed"
}
```

Evidence dispositions include supporting, contradicting, mixed, inconclusive and out-of-scope. Preserve raw outcomes and failed runs, not just selected successes. Record whether evidence is direct, indirect or inherited. A result inherited through NCII requires an explicit scope mapping, compatibility check and new qualification wherever the mapping is uncertain. Do not count multiple reports of the same experiment as independent replication.

## 6. Comparative experimental discipline

Predeclare the primary endpoint, comparison budget, practical effect threshold, data partitions, stopping criteria and analysis plan. Tune baselines fairly and report their configurations. Include strong external alternatives, not only weakened SI variants. Separate training, method selection and final evaluation; use temporal holdouts for market data, spatial holdouts for geospatial data and independent research questions for SI for SI Research. Account for model calls, indexing, qualification, maintenance and human review in lifecycle cost. Report uncertainty and repeated runs where meaningful; do not interpret an absence of statistical significance as equivalence.

For mechanism interaction, define a higher-is-better outcome Q on a declared scale and compare four matched arms: baseline Q0, mechanism A alone QA, mechanism B alone QB, and both QAB. The interaction contrast is I_AB = QAB - QA - QB + Q0. A positive contrast suggests superadditivity on that scale; it does not establish that the combined system beats the baseline or that the effect transfers to other domains. Report all four outcomes, uncertainty and resource consumption. If budgets cannot be matched, report a cost-performance frontier instead of a misleading single contrast.

For co-evolution, distinguish initial complementarity from accumulated familiarity. Match initial capability and learning exposure, compare independent and joint learning, and evaluate unfamiliar partners and held-out failures. For recursive method learning, freeze the independent evaluation protocol while the production policy evolves. Changes to the evaluator require separate qualification and a new comparison series.

## 7. Progressive qualification and promotion

Use a staged process: register candidate; inspect assumptions and provenance; conduct low-cost exclusion and probing; implement and test; independently compare; decide promotion, restriction, revision or rejection; monitor subsequent behavior. The CDE gate records the decision and its scope, not an automatic certificate of correctness. Proposal agents may learn from evaluation feedback but must not control the final held-out test or unilaterally approve their own methods. A failed candidate can remain a valuable research asset without being authorized for operational use.

When evidence conflicts, localize the disagreement by version, perspective, domain, metric, implementation and comparator. Preserve the competing records. Use a discriminating experiment rather than averaging incompatible results. Reopen a promoted claim after material distribution shift, implementation change, failed replication or newly discovered leakage. Keep a rollback path and retain historical decisions.

## 8. Evidence gaps as research intelligence

An evidence gap is a research residual: missing source provenance, unclear assumptions, missing executable implementation, weak baseline, unmeasured cost, missing replication or unknown transfer boundary. Localize the gap before commissioning expensive experiments. Rank candidate tests by expected ability to distinguish competing explanations, feasibility, risk and cost; this ranking is itself a hypothesis subject to evaluation. A cheap counterexample may be more valuable than a large confirmatory experiment.

The future Claims and Evidence Registry can connect claim versions to UTN assets, source records, relation IDs, high-water marks and test protocols. Keep this document separate from the existing JSON snapshot until a reviewed schema migration is performed. Empty evidence collections indicate missing assessed evidence, not proof that no evidence exists anywhere in the wider research program.

## 9. Open Relay and research governance

Invite independent researchers to challenge definitions, reproduce results, propose stronger baselines, expose negative transfer, investigate scoring failures and contribute null results. Record contributions with provenance and applicable permissions. Do not infer publication rights from a registry entry. The forthcoming hypotheses and MVP roadmap should map each test to one or more claim IDs without conflating a test design with its result. Maintain a change log for claim revisions and evidence decisions.

## 10. Conclusion

Research continuity requires preserving developed understanding; scientific rigor requires preserving the possibility that it is wrong. SI-CARO should improve both the production of intelligence and the production of trustworthy evidence about intelligence. Register the proposition, test its boundaries, retain counterevidence, and evolve the claim independently of enthusiasm for the architecture.

> Freedom in generation, rigor in qualification, and continuity in evolution.

**Editorial note:** Claim selection, identifiers and test sketches are initial synthesis decisions. No external DOI audit, empirical experiment or formal proof was performed for this document. The existing machine-readable registry is unchanged.
