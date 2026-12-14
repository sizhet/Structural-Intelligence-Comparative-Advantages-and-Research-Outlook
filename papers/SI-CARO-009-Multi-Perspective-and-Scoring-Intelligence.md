# SI-CARO-009 — Multi-Perspective and Scoring Intelligence

**Series:** Structural Intelligence: Comparative Advantages and Research Outlook (SI-CARO)  
**Version:** v0.1.0  
**Date:** 2026-12-14  
**Part II:** Growing and Evolutionary Intelligence  
**Status:** Strategic research synthesis; proposed architecture and comparative experiments

<figure>
<img src="../figures/Fig-009-Multi-Perspective-Control-and-Scoring-Intelligence.png" alt="Fig-009 — Multi-Perspective Control and Scoring Intelligence" />
<figcaption aria-hidden="true">Fig-009 — Multi-Perspective Control and Scoring Intelligence</figcaption>
</figure>

*Fig-009. Subject-SOS role trees, multiple control planes, scoring trees and forests, and contextual whole-structure scoring. Conceptual research framework, not a validated integrated system.*

## Abstract

Structural Intelligence (SI) investigates how the same intelligence asset can be represented, localized, evaluated and controlled under multiple Perspectives without losing its identity. This chapter synthesizes a research architecture connecting Subject-SOS role trees, Universal Type and Name (UTN), CCC-based comparison, multiple control planes, confidence scoring trees and forests, and Transformer-based contextual scoring. The central proposal is that scoring is not merely a numerical operation attached to a fixed decision procedure: it is an intelligence capability whose representations, evidence aggregation, applicability and production methods can themselves be learned. Local scoring and contextual whole-structure scoring are complementary, while independent qualification remains necessary for consequential decisions. A Minimum Sufficient Control principle constrains the cost and complexity of control mechanisms. The chapter develops potential comparative advantages, identifies failure modes, and proposes resource-matched experiments for evaluating the contribution of Perspective organization, structured scoring and learned contextual coordination.

**Keywords:** Structural Intelligence; Perspective; Subject-SOS; UTN; CCC; control plane; confidence scoring tree; scoring forest; Transformer; CWSSI; Method Learning; Minimum Sufficient Control.

## 1. Research Observation: Intelligence Depends on the Perspective of Its Application

A method may be accurate but too expensive, inexpensive but unreliable under distribution shift, or useful for generating candidates but unsuitable for authorizing their execution. A node may be a useful local decision maker in one Calling Path and a source of misleading evidence in another. These differences are not necessarily contradictions. They may arise because the same asset is being evaluated against different purposes, constraints, observation granularities or evidence requirements.

SI treats such differences as computationally meaningful. Rather than requiring a universal score or a single representation to serve every purpose, it investigates how multiple Perspectives can coexist, be aligned, and be selected or combined when needed. The identity of an asset should remain distinguishable from its current representation, structural role and evaluation state.

The potential advantage is not the mere existence of multiple views. Database views, multi-objective optimization, ensemble learning, probabilistic inference and context-dependent decision systems already address related problems. The research opportunity lies in connecting view organization to localization, callable intelligence assets, residual-driven Method Learning, qualification and controlled structural evolution.

A useful Perspective must change a meaningful computational decision or reveal evidence that would otherwise be missed. Adding views without a demonstrable function is organizational overhead, not intelligence growth.

## 2. Perspective as a Qualified Computational Asset

A Perspective is treated here as a context-bound way of observing, organizing or evaluating an intelligence object. It may determine relevant CCC attributes, distances, admissible operations, evidence requirements and the granularity at which a structure is examined. It is not simply a visual presentation or an arbitrary label.

A candidate Perspective contract may include:

| Field                                | Research purpose                                                     |
|--------------------------------------|----------------------------------------------------------------------|
| UTN identity and version             | Preserve identity across revisions and representations               |
| Subject and SOS role-tree references | Specify whose observation or operation is being organized            |
| Purpose and applicability            | Explain the decision or computation the view supports                |
| CCC and metric references            | Identify relevant commonality, differences and comparison mechanisms |
| Granularity and projection           | Define what is folded, unfolded, included or omitted                 |
| Evidence and constraints             | Identify required observations and non-negotiable conditions         |
| Scoring and decision methods         | Reference callable mechanisms rather than conflate view and score    |
| Lifecycle and residuals              | Preserve qualification, failure, revision and retirement information |

This contract is a proposed supplement to existing SI conventions, not a replacement for the canonical definition of Perspective. In particular, the role-tree organization is the Subject-SOS organization, not four generic trees named Type, Operation, Constraints and Procedure. The fields above are metadata and computational references, not substitutes for the role trees.

An MVP may begin with manually established, version-fixed Perspectives. Candidate Perspectives discovered from residuals or proposed by an LLM should remain distinct from qualified Perspectives. Dynamic creation, selection, merging and retirement are later research capabilities, each requiring its own evidence.

## 3. Subject-SOS Role Trees and Multi-Granularity Organization

Subject-SOS organization provides a way to distinguish the observing or acting Subject from the structural roles represented in an SOS expression. A generalized operation or Link may occupy the O role between structures; its internal mechanism may be unfolded into a graph, rule composition, solver or FIU. The same asset may participate in different roles under different Perspectives without acquiring a new identity for every appearance.

Consider a trajectory channel used in a market-curve research task. Under a geometric Perspective, the channel is evaluated by shape, cross-section and distance. Under a method-selection Perspective, it is a candidate applicability region for a normalization method. Under a control Perspective, its use may depend on data availability, uncertainty and resource constraints. These views can reference the same channel identity while exposing different structural relationships and measurements.

Differential trees can organize relevant distinctions within a Perspective. Cross-Perspective links can record alignments, conflicts and partial correspondence. A branch in one tree need not map one-to-one to a branch in another. Forced alignment can destroy information about why the views differ.

UTN supports stable references, aliases, versions and role assignments; CCC supports the actual comparison of relevant properties. Neither naming nor tree membership alone proves equivalence or applicability. See [SI-CARO-002](SI-CARO-002-Metric-Space-and-CCC-Intelligence.md) and [SI-CARO-003](SI-CARO-003-UTN-and-Growing-Intelligence-Organization.md).

## 4. Multiple Control Planes and Minimum Sufficient Control

A control plane organizes decisions about how object-level computation proceeds. Candidate responsibilities include localization, resource allocation, Perspective selection, method selection, qualification, lifecycle management and coordination across units. These are functional responsibilities, not a mandatory number of planes or a canonical replacement for the existing SI multi-plane architectures.

A useful separation distinguishes object-level execution from control decisions and from learning that revises either of them. A method may execute within a fixed resource envelope while a control mechanism selects its applicability conditions; a separate learning process may later revise the selection policy using observed residuals. Such separation permits independent learning and testing, but requires explicit interfaces and ownership of state changes.

The proposed **Minimum Sufficient Control** principle is to introduce only the control structure needed to satisfy the task’s evidence, coordination, resource and safety requirements. Additional planes must justify their lifecycle cost. A simple fixed rule may outperform a learned controller for a stable, well-understood task. A sophisticated controller is not automatically an improvement.

A candidate control policy can be compared using total cost, including execution, coordination, evaluation, maintenance and adaptation. Hard constraints must remain explicit rather than being traded away for a higher aggregate score. Control policies should support abstention, bounded exploration, rollback and escalation when evidence is insufficient.

Control itself can proliferate. A controller that creates more controllers without measurable benefit risks consuming the resources needed by the object-level task. Control learning therefore requires stopping criteria, resource budgets and independent evaluation.

## 5. Scoring Intelligence: From Numbers to Evidence-Conditioned Decisions

A score is an output of a mechanism, not a self-explanatory fact. A scoring asset should identify its target, Perspective, input evidence, scale, uncertainty, applicability, version and intended decision. Similarity, confidence, utility, feasibility and priority are different quantities even when all are expressed numerically.

For a candidate method m under Perspective p, a proposed scoring representation is a vector

$$s_p(m) = (q_p, c_p, r_p, u_p),$$

where the components may represent estimated quality, cost, risk and uncertainty. These symbols are illustrative; their definitions and units must be established for each experiment. A decision policy may aggregate compatible components, use Pareto comparisons, or retain several candidates for further evaluation. It should not silently combine incomparable scales.

A feasibility gate can be represented separately as G(m,p), with values pass, fail or unknown. An unknown condition may permit a bounded diagnostic experiment but not unrestricted operational use. A high utility score does not override a failed mandatory constraint.

Confidence must not be interpreted as a calibrated probability unless calibration has been established against suitable observations. Missing evidence is not automatically negative evidence; repeated reports from the same source are not independent confirmation. Scoring Intelligence includes the ability to recognize these distinctions and decide when more evidence is worth acquiring.

## 6. Confidence Scoring Trees and Scoring Forests

A scoring tree organizes evidence and evaluation responsibilities hierarchically. Leaves may contain observations, local CCC comparisons, rule outcomes or results of diagnostic experiments. Internal nodes may combine evidence, enforce constraints, expose conflicts or request additional observations. The root supports a specific decision rather than declaring universal truth.

A scoring forest can maintain multiple trees for different Perspectives, evidence families or candidate methods. It can preserve disagreement instead of hiding it in a single mean. For example, one tree may support geometric similarity, another operational feasibility, and another transfer confidence. A decision mechanism can reject an infeasible candidate while retaining its geometric resemblance as useful research evidence.

Aggregation requires explicit semantics. A weighted sum is appropriate only when the quantities and trade-offs justify it. Logical gates, intervals, calibrated probabilities, voting and learned aggregation are alternatives with different assumptions. Shared observations should carry provenance identifiers so that a forest does not count the same evidence repeatedly.

Trees can support incremental evaluation: a low-cost exclusion test may terminate an unsuitable branch before expensive scoring. A branch with conflicting evidence may be unfolded for inspection. These are candidate efficiency mechanisms; their benefits depend on the quality of ordering, the cost of tests and the consequences of premature exclusion.

Confidence Scoring Trees in GRMI and the confidence-oriented localization research in SP-READTI motivate this direction. The forest and its learned coordination should be tested against flat scoring, conventional ensembles and simpler rule-based alternatives.

## 7. Transformer-Based and Contextual Whole-Structure Scoring

Local scoring may miss dependencies between nodes, links and paths. A candidate method can appear attractive in isolation while conflicting with a downstream interface or duplicating another method’s evidence. Contextual scoring seeks to evaluate an asset in relation to the larger structure in which it participates.

The GSTFI research direction motivates **Contextual Whole-Structure Scoring Intelligence (CWSSI)**: a candidate capability for assessing structural elements and combinations using their surrounding context. A Transformer or graph-aware attention mechanism may be investigated as one implementation. Other mechanisms, including message passing, structured probabilistic models and explicit rule aggregation, remain valid alternatives.

A proposed hybrid architecture uses local scoring trees to expose evidence and constraints, a contextual model to estimate interactions and revise candidate priorities, and an independent qualification mechanism to test the resulting choices. Contextual scores can guide localization, identify overlooked links or suggest which evidence to acquire next. They should not be treated as independent verification of the very candidates they helped generate.

The distinction between structural role and computational mechanism is important. A Transformer may act as a generalized Link or SOS-O from the caller’s Perspective, while internally it is an expandable computational mechanism. This does not imply that every Link is a Transformer or that a standard Transformer automatically supports arbitrary graph transformation. See [Fig-014 — Transformer as a Generalized Intelligence Link](../figures/Fig-014-Transformer-as-a-Generalized-Intelligence-Link.png) and [SI-CARO-019](SI-CARO-019-Structural-Unification-and-Specialization.md).

Contextual scoring introduces training cost, opacity, distribution-shift sensitivity and potential spurious correlations. Attention weights are not automatically causal explanations. The value of CWSSI must be established through held-out structural combinations, ablation and comparison with resource-matched non-Transformer mechanisms.

## 8. Bidirectional Distillation and Learning How to Score

Scoring trees can provide explicit features, intermediate judgments and structured examples for training a contextual model. Conversely, a learned model may identify interactions, candidate rules or missing branches that can be proposed as revisions to a scoring tree. This is a candidate bidirectional distillation process, not an assumption that either representation faithfully reproduces the other.

The learning target can be the score itself, the method of obtaining the score, or the method of deciding which scoring mechanism is appropriate. These levels should be distinguished:

- Object-level scoring learning: improve estimates under a defined Perspective.
- Scoring-method learning: select, compose or revise evidence aggregation and diagnostic tests.
- Meta-level control learning: learn how to discover, qualify and retire scoring methods and Perspectives.

A residual may arise when a highly scored method fails, a low-ranked candidate succeeds, or a scoring mechanism becomes unnecessarily expensive. The residual should be localized before revision: the cause may be a defective metric, incomplete evidence, an incorrect Perspective, a changed environment or an implementation fault. Not every error warrants a new branch or a new model.

Proposal, implementation and qualification of scoring methods should be separated. Training labels and final evaluation evidence must be kept distinct. A learned evaluator must not become the sole judge of its own improvement. Versioned scoring assets, counterexamples and independent test sets make progressive qualification possible.

## 9. Mutual Reinforcement with CCC, UTN and Method Learning

CCC makes relevant commonality and differences available for comparison. UTN makes Perspectives, scoring methods, evidence sources and their lineages identifiable and retrievable. Method Learning makes their improvement an explicit research target. These mechanisms support each other without becoming interchangeable.

A practical research loop is:

``` text
Task / residual → Perspective localization → candidate methods
        → local scoring trees → contextual coordination
        → bounded execution / independent qualification
        → scoring residuals → revised scoring methods or Perspectives
        → versioned UTN organization → future localization
```

Per-Node Intelligence can perform local scoring where evidence is available; Per-Link Intelligence can evaluate compatibility and transfer; Caller or Graph Intelligence can coordinate competing assessments. FIUs may encapsulate these operations as reusable flows. Weak-evidence inheritance can propose scoring methods for a new domain, but the inherited method must be requalified under its new conditions.

Collective Learning may improve shared interface semantics and the ability of scoring mechanisms to cooperate. It may also create correlated errors and shared blind spots. Independent evidence, open baselines and diverse evaluation mechanisms are necessary counterweights.

## 10. Representative SI Research Assets

The following mapping is thematic rather than a claim that each asset implements the complete architecture.

| Research asset                                                                                    | Relevance                                                                 |
|---------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------|
| SP-READTI                                                                                         | Confidence-oriented localization and candidate selection                  |
| [GRMI](https://github.com/sizhet/Growing-Rule-and-Method-Intelligence)                            | Confidence Scoring Trees, rule and method growth, voting                  |
| [DGML-IFL](https://github.com/sizhet/Dynamic-Growing-Method-Learning-and-Iterative-Localization)  | Counterexample-driven localization and method revision                    |
| RP-002 — Generative Method Control Engineering                                                    | Control of candidate method generation and qualification                  |
| [MES-SI](https://github.com/sizhet/Mountain-Echo-Search-and-Structural-Intelligence), RP-001      | Multi-plane organization and cross-plane evidence                         |
| [MCN-MLP](https://github.com/sizhet/Market-Curve-Normalization-and-Method-Learning-Proliferation) | Settings organization, diagnostic control and method proliferation        |
| [TCI](https://github.com/sizhet/Trajectory-Channel-Intelligence)                                  | Multi-Perspective channel construction and selection                      |
| CEVI                                                                                              | Comparison and equivalence boundaries                                     |
| [CICWE](https://github.com/sizhet/Comparative-Intelligence-of-CCC-Encoding-and-Word-Encoding)     | Per-Node, Link and Caller intelligence                                    |
| FIU                                                                                               | Recursive composition, dual-level Method Learning and shared resources    |
| NCII                                                                                              | Weak-evidence inheritance and conditional transfer                        |
| GSTFI                                                                                             | Contextual whole-structure scoring and structural transformation research |

The mapping should be refined through the planned SI-CARO DOI research map. Repository names, formal DOI identifiers and evidence status require release-time verification. No private research asset is assumed to be publicly accessible.

## 11. Potential Comparative Advantages and Related Paradigms

The proposed advantage is the integration of multiple evaluation Perspectives with explicit intelligence organization and growing methods, rather than superiority of every scoring mechanism.

| Existing paradigm                            | Relevant strength                                  | SI research question                                                    |
|----------------------------------------------|----------------------------------------------------|-------------------------------------------------------------------------|
| Multi-criteria decision analysis             | Explicit trade-offs and decision preferences       | Can criteria and evaluation methods grow from residuals?                |
| Probabilistic graphical models               | Structured dependencies and uncertainty            | Can explicit structural assets and learned applicability improve reuse? |
| Ensemble learning                            | Complementary predictors                           | Can Perspective-specific disagreement be preserved and localized?       |
| Hierarchical decision systems                | Decomposed evaluation                              | Can scoring structures themselves be learned and inherited?             |
| Graph neural networks and graph Transformers | Contextual representation and interaction modeling | Does hybrid explicit/learned scoring improve transfer or diagnosis?     |
| Meta-learning and automated model selection  | Learning selection and adaptation policies         | Can versioned scoring assets improve lifecycle reuse and qualification? |

A fair comparison must include strong existing implementations and count the cost of organization, evidence acquisition, training and maintenance. A transparent tree may be preferable to a learned model for small tasks. A learned model may outperform a hand-designed tree on complex interactions. Hybridization is a hypothesis to test, not a guaranteed advantage.

## 12. Criticism, Failure Modes and Evidence Boundaries

Multi-Perspective organization can introduce inconsistent semantics, redundant views and expensive alignment. Scoring forests may double-count evidence, conceal uncertainty or create false precision. Learned contextual scorers may overfit, exploit shortcuts or amplify the biases of their training evaluators. Control planes may become bottlenecks, conflict over state or optimize proxy metrics at the expense of actual task outcomes.

Mitigations include explicit evidence provenance, calibration checks, hard feasibility gates, independent evaluation, resource limits, versioned contracts and controlled retirement of redundant mechanisms. Conflicting Perspectives should be recorded and investigated rather than forcibly merged. Evaluation should include cases where no candidate is sufficiently qualified.

The architecture is a conceptual framework (E1); the contracts and experiments are proposed designs (E2). These labels apply to the claims made here, not to the maturity of every referenced project. No comparative result, calibrated scoring model or integrated executable system is reported in this chapter.

## 13. Testable Hypotheses and MVP Validation

| Hypothesis                                                   | Proposed test and falsification condition                                                                       |
|--------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------|
| H1: Multiple qualified Perspectives improve selection        | Compare with a single-view baseline; reject if held-out qualified success does not improve at matched cost      |
| H2: Structured scoring reduces unnecessary evaluation        | Compare tree/forest with flat scoring; reject if total cost rises without meaningful quality or diagnostic gain |
| H3: Contextual scoring captures useful interactions          | Test unseen structural combinations; reject if a simpler aggregation matches or exceeds performance             |
| H4: Residual-driven scoring learning improves transfer       | Compare fixed and evolving scoring methods; reject if gains disappear on held-out tasks or regressions dominate |
| H5: Minimum Sufficient Control improves lifecycle efficiency | Compare bounded adaptive control with fixed and unrestricted control; reject if overhead outweighs benefits     |

A four-group MVP can use synthetic trajectory-channel selection and bounded AI Coding method selection tasks. Group A uses a fixed single-Perspective flat scorer. Group B uses multiple Perspectives and fixed scoring trees or forests. Group C adds a contextual learned scorer with independent qualification. Group D additionally learns scoring methods and Perspective selection from residuals under explicit control budgets.

Keep task splits, initial information, candidate inventories, available tools and total resource budgets comparable. Include strong conventional multi-criteria and graph-aware baselines. Use ablations to separate the contributions of multiple Perspectives, tree organization, contextual learning and control learning. The four groups alone cannot identify every component’s causal effect.

Measure qualified selection success, false acceptance and rejection, calibration where probabilistic scores are claimed, ranking quality, diagnostic localization accuracy, evidence acquisition cost, latency, training and maintenance cost, transfer and regression. Record uncertainty across repeated trials. Include missing evidence, correlated evidence, conflicting constraints, unseen combinations and environment changes. Freeze independent final evaluation before learning begins.

## 14. Research Guidance, Open Relay and Conclusion

Begin with a small number of manually defined Perspectives, a transparent scoring tree and explicit feasibility constraints. Establish a baseline before adding a scoring forest or contextual model. Preserve evidence provenance and score semantics. Introduce learning only when residuals reveal a specific limitation and a testable improvement path.

Open Collective Learning contributions may include Subject-SOS alignment examples, scoring contracts, calibrated aggregation methods, graph-aware baselines, negative transfer cases, low-cost diagnostic strategies, control-plane conflict tests and bidirectional distillation experiments. External researchers should be encouraged to demonstrate when simpler scoring mechanisms suffice.

For SI for SI Research, multiple Perspectives can help distinguish conceptual novelty, engineering feasibility, evidence maturity, reuse potential and research priority. Such assessments should guide exploration rather than collapse research value into a single opaque number. The Research Compass and UTN registry can provide initial organization for these judgments.

> Scoring is not merely a number attached to intelligence; it is an intelligence capability that can itself be organized, qualified, learned and evolved.

> Control should be sufficient to support the growth of intelligence, but not so excessive that it suppresses that growth.

The strategic opportunity is to connect local evaluation, contextual structural assessment and the learning of evaluation methods. Its success must be measured by better qualified decisions, lower lifecycle cost and improved transfer, not by the complexity of the scoring architecture.

### Cross-chapter navigation

- Previous: [SI-CARO-008 — Method Learning and Intelligence Production](SI-CARO-008-Method-Learning-and-Intelligence-Production.md)
- Next: [SI-CARO-010 — Residual, Inheritance and Proliferation](SI-CARO-010-Residual-Inheritance-and-Proliferation.md)
- [SI-CARO-016 — Decoupling and Progressive Qualification](SI-CARO-016-Decoupling-and-Progressive-Qualification.md)
- [SI-CARO-019 — Structural Unification and Specialization](SI-CARO-019-Structural-Unification-and-Specialization.md)
- [SI-CARO-028 — Hypotheses, Baselines and MVP Roadmap](SI-CARO-028-Hypotheses-Baselines-and-MVP-Roadmap.md)
- [SI-CARO-030 — SI for SI Research](SI-CARO-030-SI-for-SI-Research.md)

*Editorial note: Figure paths and companion links follow the planned SI-CARO v0.1.0 repository structure; some targets are scheduled for later creation. Research asset names and repository URLs are carried forward from the research context and have not been independently audited. The Perspective contract, Minimum Sufficient Control principle, hybrid scoring architecture and experiments are proposed research designs, not validated specifications or reported results.*
