# SI-CARO-016 — Decoupling and Progressive Qualification of Intelligence

**Series:** Structural Intelligence: Comparative Advantages and Research Outlook (SI-CARO)  
**Part III:** Higher-Order Systemic Advantages  
**Version:** v0.1.0  
**Status:** Conceptual research framework and proposed validation design; not an empirical performance claim.

![Fig-011 — Decoupled Production and Progressive Qualification](../figures/Fig-011-Decoupled-Production-and-Progressive-Qualification.png)

*Figure 011. Proposed separation of intelligence generation, implementation, qualification and promotion. Each responsibility can itself become an object of method learning. Arrows represent proposed workflow relations, not demonstrated performance.*

## Abstract

Structural Intelligence (SI) investigates whether the production of intelligence can be organized as a growing system of specialized, independently learnable responsibilities. This chapter proposes Decoupling and Progressive Qualification (DPQ) as a research principle: an intelligence candidate need not satisfy every mature engineering requirement at the moment of generation, but it must have a credible route toward qualification and must never receive operational authority beyond its evidence. Proposal generation, implementation, execution, comparison, diagnosis, promotion and distribution are distinguished without treating them as isolated activities. Weak evidence may support exploration; independent, context-specific evidence governs adoption. CCC, Universal Type and Name (UTN), differential trees, Two-Ways CCC, residual intelligence, NCII, Flow Intelligence Units (FIUs) and the CDE Publication Gate provide candidate structural mechanisms for this division of labor. The chapter examines the historical rationale for stringent computing requirements, the potential advantages of redistributing qualification across stages and actors, and the risks of premature promotion, excessive bureaucracy and correlated verification failures. It proposes a comparative MVP and falsifiable hypotheses, rather than claiming that the architecture has already been validated.

**Keywords:** Structural Intelligence; progressive qualification; method learning; weak evidence; FIU; CDE; intelligence production; independent verification; evolutionary freedom; collective learning.

## 1. Research observation: maturity at birth is not the only production model

Digital computing has developed powerful traditions of mathematical correctness, numerical accuracy, convergence, complexity analysis, robustness and reproducibility. These traditions are indispensable where a computation is expected to provide a reliable answer. They also reflect a historical division of labor in which a method is often designed and analyzed before being incorporated into a production system.

A different research problem arises when the system is expected to discover methods rather than merely execute them. A newly proposed method may have uncertain applicability, an incomplete implementation or an unexplored failure boundary. Requiring all of these questions to be resolved before recording the candidate can eliminate promising research directions before inexpensive tests become possible.

This observation is not a criticism of mathematical rigor. It distinguishes the requirements for admission into an exploration process from those for admission into a trusted execution environment. A conjecture can be worth recording without being a theorem. A software prototype can be worth testing without being deployable. A candidate FIU can be worth examining without being an authorized production unit.

The SI research question is whether this familiar distinction can become an explicit computational organization principle, supported by independently growing methods for generating, implementing, qualifying and distributing intelligence.

> Intelligence does not have to be mature at birth. It needs a viable path to maturity.

A viable path is not a promise of success. It includes a testable objective, a plausible mechanism, known constraints, an affordable next experiment and explicit conditions for rejection or suspension.

## 2. Functional biomimicry and historical precedents

Human problem solving frequently separates imagining a solution from demonstrating that it works. Scientific collaboration distributes conjecture, experimentation, replication and criticism across people and institutions. Engineering separates design, implementation, testing and operational acceptance. Evolutionary computation separates variation from selection. Generator-verifier systems distinguish candidate production from evaluation, while software development uses continuous integration and staged release.

These precedents mean that decoupling itself is not a novel invention of SI. Nor does a biological analogy establish that a proposed computational architecture is effective. The distinctive research ambition is to organize these responsibilities as explicit intelligence assets that can be localized, composed, transferred, inherited and improved at multiple granularities.

A proposal method may learn from rejected proposals. An implementation method may learn from repeated translation failures. A qualification method may learn from false acceptances and false rejections. A distribution method may learn where a qualified asset is useful. The resulting system would learn not only solutions but also the division of labor that produces reliable solutions.

This is a functional biomimicry hypothesis, not a claim about the neural implementation of human creativity. Its engineering value must be assessed against existing workflows, including mature automated testing and search systems.

## 3. Decoupling responsibilities without fragmenting intelligence

The proposed responsibilities are logically distinct, although a single person, model or program may perform several of them in a small MVP.

| Responsibility | Principal output | Typical failure |
|---|---|---|
| Localization | Relevant evidence, methods and constraints | Missing a useful precedent |
| Proposal generation | Candidate method and applicability conjecture | Plausible but invalid proposal |
| Implementation | Executable realization and interface contract | Incorrect translation of intent |
| Execution | Observations and reproducible traces | Invalid environment or measurement |
| Qualification | Scoped evidence and acceptance decision | False acceptance or rejection |
| Diagnosis | Localized residuals and repair hypotheses | Misattributed failure |
| Promotion and distribution | Versioned asset and authorized scope | Uncontrolled reuse outside scope |

Decoupling concerns responsibility, evidence and authority, not necessarily physical separation. Separate processes that share the same unexamined assumptions may still fail together. Conversely, a compact implementation may provide adequate logical separation through independent tests, immutable traces and explicit acceptance rules.

Each responsibility needs a contract specifying inputs, outputs, provenance, resource limits and failure semantics. UTN can identify the responsible asset and its version; CCC can characterize applicability and observed behavior; a Calling Graph or FIU can organize the sequence and branches. Shared evidence is valuable, but a proposal's confidence must not be mistaken for its qualification result.

## 4. Progressive qualification as a staged funnel

The following stages are a proposed operational design, not a canonical maturity standard.

| Stage | Required evidence | Permitted use |
|---|---|---|
| G0 — Seed generation | Identifiable objective, rationale and provenance | Record and compare candidates |
| G1 — Pre-qualification | Basic feasibility, constraints and inexpensive exclusion tests | Bounded investigation |
| G2 — Implementation and testing | Executable artifact, reproducible test conditions and traces | Isolated experiments |
| G3 — Qualification | Independent evidence against declared baselines and acceptance criteria | Scoped approval recommendation |
| G4 — CDE promotion | Reviewed evidence, version, limitations and rollback conditions | Authorized reuse within declared scope |

A candidate may be rejected, suspended, repaired or branched at any stage. A negative result is retained when it can inform future localization or exclusion. The funnel is not necessarily linear: implementation may expose a missing assumption that returns the candidate to G0 or G1. A change in context may invalidate a previous qualification without invalidating the original evidence.

Wide entry does not imply unlimited entry. Minimum rationality, provenance, resource budgets and safety constraints apply from the beginning. Experiments involving consequential actions require authorization before execution, not merely before promotion. Qualification requirements are proportional to risk, reversibility and intended use.

The G0–G4 workflow labels describe process states; the E0–E5 evidence grades in SI-CARO-025 describe evidential maturity of individual claims. They are not interchangeable. A promoted asset may contain both well-supported operational claims and explicitly untested extensions.

## 5. Weak evidence, strong qualification and low-cost exclusion

Weak evidence may consist of structural resemblance, partial CCC compatibility, a related Calling Path, an analogous method or a suggestive residual. Such evidence can help rank candidates without establishing their correctness. NCII offers a research framework for partial, conditional and complete inheritance; these categories describe the scope of proposed inheritance, not automatic permission to use an inherited method.

Two-Ways CCC may support both forward assessment of candidate properties and reverse generation of candidates satisfying desired properties. Reverse generation may involve Boolean combinations of several CCC constraints. A candidate satisfying an approximate characterization can still fail an essential requirement. Hard constraints therefore remain separate from soft scores.

Low-cost exclusion is especially important when proposal production becomes inexpensive. Rejecting an incompatible interface, impossible resource requirement or contradicted assumption before full implementation can preserve resources for more promising candidates. However, a cheap filter can also eliminate unconventional solutions. Its false-negative rate should be investigated through sampled review of rejected candidates and periodic comparison with broader search.

Gaps Cantilever Engineering provides a complementary research metaphor: weakly supported extensions may be explored while active support is sought through additional observations, tests or inherited methods. The unsupported portion must remain visible. Evidence cannot be manufactured by repeatedly restating the same weak premise through different representations.

## 6. Structural mechanisms and candidate asset contracts

CCC provides a representation for comparing candidate behavior and applicability under declared perspectives. Differential trees can organize related proposals, failure modes and qualified method families. UTN provides stable identity, type, aliases, versions and lineage. FIUs provide a candidate representation for composing the responsibilities into executable and recursively reusable flows.

A minimal candidate record might contain the following fields. This is an illustrative contract, not an adopted schema.

```yaml
candidate_id: example-method-001
version: 0.1.0
parent_assets: []
objective: declared-task-family
applicability: candidate-conditions
proposal_rationale: recorded-hypothesis
hard_constraints: []
implementation_ref: null
evidence_refs: []
qualification_scope: none
workflow_stage: G0
execution_authority: none
residual_refs: []
next_test: bounded-feasibility-test
```

The separation between workflow stage, evidence and execution authority is deliberate. A candidate can be implemented without being qualified; it can be qualified for a narrow laboratory setting without being approved for broader deployment. A new version inherits provenance but does not automatically inherit all permissions.

A CDE Publication Gate can govern promotion into a growing method repository. The gate should preserve negative evidence and explicitly distinguish supersession from deletion. A failed branch may remain useful as a counterexample, provided that retrieval cannot confuse it with an approved method.

## 7. Three levels of learning in intelligence production

**Level A — Learning task-solving methods.** The system improves methods for solving a declared problem. Examples include localization, classification, curve normalization and task planning.

**Level B — Learning production and qualification methods.** The system improves how candidates are generated, implemented, tested, diagnosed and selected. A repeated failure in curve alignment might motivate a new proposal heuristic or a more discriminating test rather than another adjustment of the curve itself.

**Level C — Learning the organization of intelligence production.** The system investigates when to invoke different responsibilities, how to allocate testing resources, which interfaces to adapt and how to distribute qualified methods across tasks or actors.

The three levels are mutually reinforcing but must not collapse into a single unrestricted optimization loop. A change to a qualification method should be evaluated against independent reference tests before it can govern promotion. A change to the production organization should preserve auditability and the ability to restore the previous organization.

This leads to the research direction of **Learning How to Qualify Intelligence**. Qualification is itself an intelligence capability. It can learn better evidence acquisition, test selection, calibration, failure localization and context boundaries. It must not learn merely to increase the number of accepted candidates.

## 8. FIU specialization, collective learning and open Relay

A production flow may be represented as a composition of FIUs: a localization FIU, a proposal FIU, an implementation FIU, a testing FIU and a qualification FIU. Each may contain smaller FIUs and may be replaced or adapted under a declared interface contract. Mother-child FIU relationships provide a research mechanism for inheritance of reusable production structures and their generation methods.

Delta-Aware Reuse can reduce unnecessary repetition by identifying which portions of a prior method remain applicable and which changes require new evidence. For example, a new numerical implementation may preserve the mathematical specification while requiring new numerical stability tests. An inherited test suite is useful but does not prove that every new failure mode is covered.

Open Relay extends the division of labor across research actors. One actor may propose a method, another may implement it, and a third may challenge its assumptions. UTN and evidence records allow these contributions to remain traceable even when they reside in independent repositories.

Collective learning becomes stronger when actors can learn each other's interfaces and failure patterns without losing independent critical judgment. Decoupling and co-evolution are therefore complementary: specialization supports freedom of exploration, while growing familiarity may reduce coordination costs. Chapters 017, 018 and 022 develop this relationship further.

## 9. LLM-SI co-development and an illustrative engineering case

LLMs may be useful proposal generators, implementation assistants, test designers and diagnostic partners. Their language-mediated ability to produce alternative methods makes them relevant to the proposed funnel. However, a model's ability to explain a method is not evidence that the method is correct. A second response from the same model is not automatically an independent verification.

Consider a curve normalization laboratory inspired by MCN-MLP. An LLM proposes aligning curves using peak and valley anchors, while a retrieved method suggests an alternative based on local derivative segments. The proposal stage records both candidates and their assumptions. Pre-qualification excludes cases with insufficient observations or incompatible sampling. Implementation creates two bounded, reproducible algorithms. Qualification compares them against held-out curve families, known transformations and failure cases, including ambiguous extrema and noisy derivatives.

A failed candidate may reveal a residual associated with cliff-like changes. This residual can trigger a new candidate anchor rule, but the rule remains unqualified until independently tested. If a method is promoted, its applicability conditions and failure boundaries travel with it. If a later task violates those conditions, the system reopens qualification rather than silently extending the claim.

The example illustrates a proposed research workflow, not a reported experiment. The same architecture could be investigated in AI Coding and RDI-based spatial localization. Existing deterministic checks and domain experts should remain available as independent evidence channels.

## 10. Representative SI research assets

The following map identifies thematic relationships, not verified empirical results or a complete bibliographic registry.

| Research asset | Contribution to DPQ |
|---|---|
| [MET](https://github.com/sizhet/Method-Evolution-and-Transfer) | Method learning and transfer across learning levels |
| [DGML-IFL](https://github.com/sizhet/Dynamic-Growing-Method-Learning-and-Iterative-Localization) | Counterexample-driven method growth and iterative localization |
| [IBMT](https://github.com/sizhet/Imitation-Based-Method-Transfer) | Imitation as a source of candidate methods |
| [GRMI](https://github.com/sizhet/Growing-Rule-and-Method-Intelligence) | Growing rules, confidence scoring and active transfer |
| [LMSI](https://github.com/sizhet/Language-Mediated-Structural-Intelligence) | Language-mediated proposals and structural expression |
| [MES-SI](https://github.com/sizhet/Mountain-Echo-Search-and-Structural-Intelligence) | Multi-channel localization and weak-evidence accumulation |
| [RDI](https://github.com/sizhet/Residual-and-Directional-Intelligence) | Residual localization and direction for repair |
| [TCI](https://github.com/sizhet/Trajectory-Channel-Intelligence) | Channel selection, switching and residual-driven evolution |
| [MCN-MLP](https://github.com/sizhet/Market-Curve-Normalization-and-Method-Learning-Proliferation) | Controlled method proliferation and comparative experiments |
| FIU | Recursive production flows and generational inheritance |
| NCII | Weak-evidence inheritance and active support of gaps |
| EFI | Evolutionary freedom and its research boundaries |
| GSTFI | Contextual whole-structure scoring as a candidate qualification mechanism |
| RP-002 — Generative Method Control Engineering | Organization of generative method control responsibilities |

The exact release versions, DOI identifiers and public availability of these assets must be reconciled with the series registry before publication. The links above are research navigation references, not independently checked bibliographic citations.

## 11. Potential comparative advantages and critical boundaries

The potential advantage is a reduction in the cost of discovering useful methods without reducing the standard of evidence for their adoption. Specialization may make repeated implementation and verification work reusable. Early exclusion may reduce expensive experiments. Explicit lineage may make inherited intelligence easier to audit. Progressive qualification may preserve unconventional ideas that would otherwise be discarded prematurely.

These benefits are conditional. A mature conventional workflow may already provide equivalent separation through automated tests, code review and release management. A small deterministic problem may be solved more efficiently by a direct algorithm than by a multi-stage intelligence-production architecture. Additional registries and FIU interfaces may introduce overhead exceeding the value of reuse.

Important risks include correlated generator-verifier errors, score gaming, qualification criteria that favor familiar methods, hidden dependence among evidence sources, excessive candidate proliferation, bureaucratic delay, and promotion beyond the tested scope. A further risk is recursive degradation: a system may modify its own tests to make its methods appear more successful.

Minimum Sufficient Control is therefore a complementary principle. Control should be strong enough to preserve evidence, safety and accountability, but no more elaborate than needed for the task. High-risk operations require stronger independent controls; reversible laboratory experiments may use lighter procedures. Neither freedom nor rigor is a fixed quantity independent of context.

## 12. Testable hypotheses and comparative MVP

The following hypotheses are proposed for empirical investigation.

- **H1 — Exploration efficiency:** staged admission and inexpensive exclusion increase independently qualified useful methods per unit of total resource cost relative to immediate full qualification.
- **H2 — Responsibility specialization:** explicit proposal, implementation and qualification contracts reduce repeated work and improve failure localization relative to an otherwise comparable monolithic workflow.
- **H3 — Inheritance efficiency:** conditional reuse of qualified method and test assets reduces adaptation cost without increasing out-of-scope failures.
- **H4 — Qualification learning:** learning test-selection and diagnostic methods improves detection of held-out failure modes at matched testing budgets.
- **H5 — Recursive production learning:** learning the organization of the production flow improves performance on new task families without weakening independent acceptance criteria.

A four-group MVP can use a reproducible curve normalization or bounded software-method benchmark.

| Group | Architecture |
|---|---|
| A | Conventional integrated proposal, implementation and testing with fixed acceptance criteria |
| B | Decoupled responsibilities with fixed staged qualification |
| C | B plus residual-driven candidate repair and conditional asset inheritance |
| D | C plus learning of proposal, qualification and production-organization methods |

All groups should have access to the same initial assets, task distributions, models, tools and total resource budgets. Group A should include competent conventional testing rather than an artificially weak baseline. Hold out entire task families and failure patterns to test transfer. Use an external reference evaluator that is not modified by any group. Randomize task order and repeat trials with recorded seeds where applicable.

Primary measures include independently qualified useful methods per total cost, false acceptance and false rejection rates, held-out task performance, time to qualification, adaptation cost and reproducibility. Secondary measures include candidate diversity, diagnostic accuracy, reuse rate, registry overhead and rollback success. Report absolute counts and uncertainty, not only ratios. A useful method should meet predeclared correctness, scope and resource criteria; duplicate variants should not inflate the count.

Ablate early exclusion, inheritance, independent qualification and meta-level learning separately. Inspect rejected candidates to estimate missed opportunities. Negative outcomes include no improvement over a conventional baseline, excessive overhead, reduced diversity or degraded independent test performance. No numerical outcome is asserted in this chapter.

## 13. Research guidance and open Relay

A practical first step is to implement the smallest auditable candidate lifecycle: stable candidate identity, proposal rationale, bounded implementation, independent test result, residual record and explicit promotion decision. Avoid building a universal qualification engine before demonstrating value on a small task family.

Subsequent work can investigate adaptive test selection, cross-perspective scoring, inherited qualification evidence, FIU-based production specialization and cross-repository Relay. Open questions include how to quantify evidence independence, how to calibrate weak-evidence filters, when to reopen qualification, and how to evaluate changes to the qualification process itself.

Contributions are welcome from software verification, scientific methodology, evolutionary computation, automated algorithm design, agent engineering and domain specialists. A counterexample showing that decoupling adds cost without benefit is a valuable Relay contribution. So is a simpler architecture that achieves the same qualification reliability.

The proposed design should be compared with established generator-verifier, continuous integration, search and selection, AutoML and experimental-design practices. The research claim is not priority over these traditions but the possibility of integrating their responsibilities into a growing, transferable, recursively learnable structural intelligence ecology.

## 14. Conclusion

Decoupling and Progressive Qualification offers a candidate bridge between exploratory freedom and engineering rigor. It redistributes responsibilities across stages, intelligence units and research actors without transferring trust automatically between them. Weak evidence can initiate investigation; independent qualification determines the scope of adoption. Residuals and counterexamples can feed method learning, while qualified assets can be inherited under explicit conditions.

The higher-order research opportunity is to learn how intelligence is produced and how it is qualified, not merely to produce more candidates. This opportunity remains a hypothesis requiring comparative validation.

> Freedom in generation, rigor in qualification, and continuity in evolution.

## Cross-chapter navigation

- [SI-CARO-008 — Method Learning and Intelligence Production](SI-CARO-008-Method-Learning-and-Intelligence-Production.md)
- [SI-CARO-009 — Multi-Perspective and Scoring Intelligence](SI-CARO-009-Multi-Perspective-and-Scoring-Intelligence.md)
- [SI-CARO-010 — Residual, Inheritance and Proliferation](SI-CARO-010-Residual-Inheritance-and-Proliferation.md)
- [SI-CARO-013 — Industrialization of Intelligence Production](SI-CARO-013-Industrialization-of-Intelligence-Production.md)
- [SI-CARO-017 — Co-Evolutionary Familiarity Intelligence](SI-CARO-017-Co-Evolutionary-Familiarity-Intelligence.md)
- [SI-CARO-022 — Decoupled Responsibilities and Co-Evolution](SI-CARO-022-Decoupled-Responsibilities-and-Co-Evolution.md)
- [SI-CARO-025 — Pre-Research and Evidence Maturity](SI-CARO-025-Pre-Research-and-Evidence-Maturity.md)
- [SI-CARO-028 — Hypotheses, Baselines and MVP Roadmap](SI-CARO-028-Hypotheses-Baselines-and-MVP-Roadmap.md)
- [Fig-017 — Research Maturity and Comparative Validation Roadmap](../figures/Fig-017-Research-Maturity-and-Comparative-Validation-Roadmap.png)

**Editorial note:** The staged funnel, asset contract, hypotheses and MVP are proposed research designs. Figure and forward chapter references follow the planned repository structure and require release-time link checks. No empirical validation, formal DOI identifier or unverified publication status is asserted.
