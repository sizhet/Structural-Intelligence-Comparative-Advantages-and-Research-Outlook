# SI-CARO-018 — Per-Link Intelligence and Growing Interfaces

**Series:** Structural Intelligence: Comparative Advantages and Research Outlook (SI-CARO)  
**Part III:** Higher-Order Systemic Advantages  
**Version:** v0.1.0  
**Status:** Conceptual research framework and proposed comparative validation; no empirical performance claim.

<figure>
<img src="../figures/Fig-013-Growing-Interfaces-and-Functional-Recovery.png" alt="Fig-013 — Growing Interfaces and Functional Recovery" />
<figcaption aria-hidden="true">Fig-013 — Growing Interfaces and Functional Recovery</figcaption>
</figure>

*Figure 013. Proposed progression from fixed to generative interfaces, with conditional inheritance and Calling Path reorganization as candidate mechanisms for functional recovery. The progression is not an empirically established maturity scale.*

## Abstract

Structural Intelligence (SI) investigates the possibility that useful computational intelligence can accumulate not only within nodes but also in the relations that connect them. This chapter develops Per-Link Intelligence and Growing Interfaces as complementary research directions. A link is treated as a structural role that may encapsulate a relation, mapping, rule, method, Transformer or composite Intelligence Unit (IU). An interface is treated as a qualified boundary of interaction rather than as a synonym for a link. The proposed framework distinguishes fixed, adaptive, learning, co-evolutionary and generative interfaces; connects these capabilities to CCC, Universal Type and Name (UTN), Flow Intelligence Units (FIUs), Node CCC Intelligence Inheritance (NCII), residual intelligence and contextual scoring; and examines functional recovery through alternative Calling Paths. It proposes independently qualified link assets, conditional inheritance, controlled interface evolution and comparative experiments. The central hypothesis is that explicitly organizing and learning relational intelligence can improve adaptation and reuse under changing conditions, provided that the additional coordination, validation and maintenance costs do not outweigh the gains. The framework preserves fixed interfaces as strong baselines and does not claim that all links should become learning systems.

**Keywords:** Structural Intelligence; Per-Link Intelligence; growing interfaces; generalized link; Calling Graph; FIU; NCII; functional recovery; UTN; co-evolutionary familiarity; method learning.

## 1. Research observation: intelligence at the boundary

A computational system can contain excellent algorithms and still perform poorly because its components exchange incomplete, incompatible or misleading information. A localization method may return candidates without their applicability conditions; a downstream selector may interpret a distance as a calibrated probability; an executor may accept a method whose resource assumptions no longer hold. Improving each component in isolation does not necessarily resolve these problems.

The interface between two units can contain substantial domain knowledge: conversions, alignment methods, uncertainty propagation, timing constraints, exception handling and conventions for requesting additional evidence. Some of these capabilities may be designed once. Others may need to adapt as the units, tasks and environments change.

Chapter 017 distinguishes structural complementarity from familiarity acquired through joint learning. This chapter asks where the acquired capabilities can be represented and how they can be independently improved. A useful answer may be a link asset with its own identity, history, applicability conditions and qualification evidence. This does not imply that all interaction intelligence belongs to the link; it may remain in an endpoint, a path or a shared control plane.

Software adapters, protocol negotiation, learned communication in multi-agent systems, schema matching and adaptive middleware provide important precedents. The SI research opportunity is to connect such mechanisms to a common framework for localization, method learning, conditional inheritance and structural evolution. The potential advantage lies in this integration, not in claiming that adaptive interfaces are new.

> Intelligence can accumulate within a node, between nodes, and through the evolution of the structures that connect them.

## 2. Link, interface and intelligence unit: distinct research roles

A link describes a structural relation or transformation. An interface describes the conditions under which participants interact. An IU describes a computational capability. These concepts can overlap in implementation without being identical in meaning.

In an SOS expression, a transformation O can connect an input subject structure S1 to an output subject structure S2. At the selected research granularity, O may be represented as a generalized link. Its internal implementation may contain many nodes, links, methods and control structures. A link need not be a binary edge in an ordinary graph.

A candidate functional representation is:

`S_out = O(S_in, C; theta)`

Here C represents relevant context, perspective and constraints, and theta represents the transformation’s configurable or learned state. Stateful links additionally require an explicit state-transition contract. This notation does not require every link to be parameterized or differentiable. A deterministic SQL mapping, a symbolic rule and a neural transformation may all occupy the same external structural role while employing different mechanisms.

The interface specifies what inputs are accepted, what outputs mean, which side effects are permitted, how uncertainty is expressed, and what constitutes a failure. A link may implement an interface adaptation method; several links may share an interface; and one composite link may expose multiple interfaces.

This distinction matters for engineering. Changing a link’s internal scoring method need not change its external contract. Conversely, changing the meaning of an output field can invalidate a downstream method even when the internal implementation is unchanged. Independent versioning of contract and mechanism therefore supports more precise inheritance and rollback.

## 3. Candidate dimensions of Per-Link Intelligence

Per-Link Intelligence is the capability associated with a relation or transformation at a specified granularity. The following dimensions are proposed as research perspectives, not a mandatory feature list.

| Dimension                 | Candidate capability                                                                |
|---------------------------|-------------------------------------------------------------------------------------|
| Semantic alignment        | Translate meanings, terminology and units without silently changing interpretation. |
| Structural alignment      | Map schemas, granularity, coordinate systems and CCC representations.               |
| Functional adaptation     | Select or compose a suitable transformation for the receiving capability.           |
| Contextual selection      | Determine when a relation or method is applicable under the current perspective.    |
| Evidence transmission     | Preserve provenance, confidence, missingness and qualification boundaries.          |
| Residual diagnosis        | Localize mismatches to an endpoint, transformation, contract or shared context.     |
| Recovery and substitution | Propose alternative transformations or routes when the original relation fails.     |
| Evolutionary adaptation   | Learn, qualify and inherit improved interaction methods across versions.            |

A link may possess only one of these capabilities. For example, a unit conversion can be a fully qualified deterministic transformation with no learning state. A learned semantic adapter may need a much more extensive qualification regime. The appropriate level of intelligence depends on the variability of the boundary and the consequences of failure.

Per-Link Intelligence should not become an excuse to hide every difficult computation inside a connector. The ownership of a capability should be determined by its scope, reuse opportunities, evidence requirements and maintenance cost. A transformation shared by many links may be better represented as a reusable IU referenced by those links.

## 4. Five levels of Growing Interface Intelligence

| Level                | Interface capability                                        | Illustrative behavior                                                                  |
|----------------------|-------------------------------------------------------------|----------------------------------------------------------------------------------------|
| I1 — Fixed           | Stable explicit contract and mapping                        | Validate a known schema and reject incompatible inputs.                                |
| I2 — Adaptive        | Select among qualified adaptations                          | Choose an approved mapping for a recognized version.                                   |
| I3 — Learning        | Improve adaptation methods from evidence                    | Learn a candidate alignment from observed residuals.                                   |
| I4 — Co-evolutionary | Accumulate mutually adaptive interaction capabilities       | Coordinate compatible changes in two independently evolving units.                     |
| I5 — Generative      | Propose new contracts, adapters or interaction compositions | Generate a candidate interface for an unfamiliar unit and submit it for qualification. |

These levels describe possible capabilities rather than a compulsory development sequence. A system may employ I5 in a sandbox while keeping its production interface at I1. A stable safety-critical boundary may never need an adaptive contract. A generated adapter may eventually be frozen as a deterministic qualified asset.

The distinction between I2 and I3 is especially important: selecting an existing qualified mapping is not the same as learning a new mapping. I4 requires evidence of mutual adaptation rather than merely repeated communication. I5 concerns proposal generation, not automatic permission to change production contracts.

The governing principle is Minimum Sufficient Control and Minimum Sufficient Interface Intelligence. Add learning only when a measurable residual or opportunity justifies its cost. Preserve stable contracts wherever possible, and expose new capabilities through versioned, reversible changes.

## 5. UTN, CCC and the link asset contract

UTN provides a candidate organizational foundation for independently identifying link assets. CCC and metric-space computation provide ways to compare relevant characteristics, applicability and observed behavior. Neither a name nor a similarity score establishes semantic equivalence or authorization.

A minimal candidate link record could contain:

``` yaml
link_id: candidate-stable-id
contract_version: 1
mechanism_version: 1
source_role: source-capability-reference
target_role: target-capability-reference
perspective_refs: []
input_output_contract_ref: contract-reference
method_ref: transformation-reference
applicability_ref: conditions-reference
evidence_refs: []
residual_refs: []
lineage_refs: []
qualification_status: candidate
execution_permission: sandbox-only
rollback_ref: previous-qualified-version
```

The identifiers are illustrative placeholders, not an adopted UTN specification. In a real implementation, endpoint versions, dependency fingerprints, resource bounds, state ownership and security policies would also need to be resolved. Evidence maturity and execution permission must remain distinct.

A CCC-based localization method may compare a new interface requirement with historical adapters. A differential tree can organize adapter families by meaningful differences. Two-Ways CCC may support both the evaluation of a candidate adapter and the generation of candidates satisfying selected requirements. A reverse query involving multiple CCC conditions can generate a set of alternatives, but its output still requires independent testing.

The research opportunity is to make link assets discoverable and reusable without requiring a universal global interface schema. Multiple perspectives and federated registries can coexist, with explicit alignment methods and unresolved residuals.

## 6. Transformer as a generalized link

A Transformer can occupy the external role of a generalized link, the computational role of an IU, and the internal organizational role of a graph. These descriptions are compatible when their perspectives and granularity are explicit.

A conventional Transformer uses attention and learned transformations to process representations. A proposed General Structure Transformer may investigate richer structure-to-structure transformations and contextual whole-structure scoring. The latter is a research extension, not a capability automatically provided by every conventional Transformer.

At a folded granularity, an attention-based adapter may map an input structure to an output structure through a qualified interface. At an expanded granularity, researchers may inspect its internal scoring, aggregation and transformation mechanisms. This enables structural unification without conflating mechanisms.

For example, a deterministic mapping may outperform a Transformer on a stable schema conversion. A contextual model may be more useful when the meaning of an incoming structure depends on several related nodes and historical interactions. The choice should be based on comparative evidence, not on the complexity or novelty of the mechanism.

Chapter 019 develops this distinction further. See [Fig-014 — Transformer as a Generalized Intelligence Link](../figures/Fig-014-Transformer-as-a-Generalized-Intelligence-Link.png) and [Fig-006 — Per-Node, Per-Link and Per-Graph Intelligence](../figures/Fig-006-Per-Node-Per-Link-and-Per-Graph-Intelligence.png).

## 7. Functional recovery and latent collective intelligence

Consider an abstract Calling Path A → B → F. B provides a transformation necessary for F. After B becomes unavailable, the system discovers that C and D possess partially relevant capabilities. Their existing interfaces were not designed to replace B.

A candidate recovery process is to localize the failed contract, identify the missing functional requirements, retrieve partially compatible units and adapters, generate alternative paths such as A → C → D → F, and test whether their combined output meets F’s requirements. If a path qualifies, it can be registered with its applicability conditions and evidence. If it fails, the failure becomes a residual for further learning.

The system may exploit shared experience between A and C, previously learned alignment methods between C and D, or historical observations of F’s response to incomplete inputs. These assets may provide weak evidence that a new composition is worth testing. They do not prove that the replacement is equivalent to B.

Latent Collective Intelligence describes the candidate potential for useful functionality to emerge from recombination of distributed capabilities and relational experience. It is not an already qualified method. A recovery may be partial, temporary or conditional; the system must communicate degraded capability explicitly rather than silently treating it as complete recovery.

Biological functional recovery offers a motivating analogy, but software recovery can arise from redundancy, explicit failover or ordinary reconfiguration without any learning. Comparative experiments must distinguish these explanations from benefits attributable to learned interfaces.

## 8. NCII, residual intelligence and conditional inheritance

NCII investigates intelligence inheritance supported by weak evidence, including partial, complete and conditional inheritance. A link learned for one endpoint pair may provide a useful starting point for another pair whose CCC characteristics are similar. The transferred mapping should be treated as a candidate until its assumptions are tested.

Residual intelligence can help distinguish several failure locations: source representation, target expectations, adapter mechanism, context selection, execution timing and the larger Calling Path. A residual at an interface is not necessarily evidence that the interface is defective. It may originate upstream or downstream. Diagnostic experiments should vary one factor at a time where feasible.

Gaps Cantilever Engineering provides a complementary research perspective: a missing capability can be approached from multiple existing supports. A candidate adapter may inherit a semantic mapping from one asset, a structural transformation from another and a qualification procedure from a third. The supports are independently assessed, and their combination is tested for interactions.

Low-cost exclusion is essential. Incompatible units, prohibited side effects, invalid dimensions and missing permissions can eliminate candidates before expensive learned alignment or full execution. A promising weak inheritance relation may be stored in a candidate network; repeated qualification may support organization into a growing differential tree of adapter families.

## 9. FIU, Calling Paths and the learning of interaction methods

A Flow Intelligence Unit can encapsulate a workflow for constructing, selecting, executing or qualifying links. A mother FIU may generate child adapter FIUs for related endpoint families. Delta-Aware Reuse can preserve qualified common transformations while testing changes specific to a new endpoint version.

Three learning levels are particularly relevant:

- Object-level interaction learning: improve a specific transformation or coordination behavior.
- Interface-method learning: learn methods for constructing, selecting, diagnosing and qualifying adapters across related interfaces.
- Meta-level interaction learning: improve the organization, distribution and evolution of the interface-production methods themselves.

The third level connects Per-Link Intelligence to the industrialization of intelligence production. A useful result is not simply a repaired link but a reusable method for repairing a family of links under specified conditions.

Calling Graphs provide a broader organizational context. A local adapter may satisfy its own contract yet cause a global path failure through accumulated latency, uncertainty or semantic distortion. Path-level and graph-level qualification are therefore necessary in addition to local testing. Contextual scoring can propose alternative compositions, while independent execution evidence determines whether they are acceptable.

## 10. Co-evolutionary familiarity and open interface evolution

Growing interfaces can serve as carriers of co-evolutionary familiarity. Shared experience may reveal recurring ambiguity, predictable failure modes or complementary capabilities. Such knowledge can be represented in link methods, endpoint models, path policies or shared residual registries. Its placement should remain an engineering decision rather than a theoretical requirement.

Open co-evolution requires preserving the ability to collaborate with unfamiliar units. An interface optimized exclusively for one familiar partner may become brittle when that partner changes. Base-Guest Distillation offers a candidate pattern: a stable base exposes qualified interaction capabilities, while a guest explores new adaptations under limited permissions. Useful guest methods can be distilled back into the base after independent qualification, and the guest may inherit relevant base knowledge.

The interface lifecycle should support proposal, sandbox testing, comparison, CDE publication, monitoring, deprecation and rollback. Version negotiation must not bypass authorization. A change in learned behavior may require requalification even when the nominal schema is unchanged.

> Interfaces are not merely designed; they can be learned, inherited, and evolved.

## 11. Representative SI research assets and mutual reinforcement

| Research asset                                                                                   | Relevance to Per-Link Intelligence                                 |
|--------------------------------------------------------------------------------------------------|--------------------------------------------------------------------|
| UTN and growing intelligence organization                                                        | Identity, role, version and lineage of links and contracts.        |
| CCC and Two-Ways CCC                                                                             | Comparison, applicability and candidate transformation generation. |
| [MET](https://github.com/sizhet/Method-Evolution-and-Transfer)                                   | Learning and transferring interaction methods.                     |
| [DGML-IFL](https://github.com/sizhet/Dynamic-Growing-Method-Learning-and-Iterative-Localization) | Counterexample-driven localization and method refinement.          |
| [MES-SI](https://github.com/sizhet/Mountain-Echo-Search-and-Structural-Intelligence)             | Multi-channel discovery of candidate interaction capabilities.     |
| [IBMT](https://github.com/sizhet/Imitation-Based-Method-Transfer)                                | Active imitation and method transfer across boundaries.            |
| [GRMI](https://github.com/sizhet/Growing-Rule-and-Method-Intelligence)                           | Growing rule families and confidence-based qualification.          |
| [LMSI](https://github.com/sizhet/Language-Mediated-Structural-Intelligence)                      | Language-mediated alignment and implicit interaction intelligence. |
| [RDI](https://github.com/sizhet/Residual-and-Directional-Intelligence)                           | Residual localization and directional improvement.                 |
| FIU                                                                                              | Composite transformation units and recursive method production.    |
| NCII                                                                                             | Conditional inheritance of interaction capabilities.               |
| EFI                                                                                              | Controlled evolutionary freedom of link mechanisms.                |
| GSTFI                                                                                            | Contextual scoring and generalized structural transformation.      |

These are thematic research connections, not evidence that the combined architecture has been implemented. UTN makes interaction assets locatable; CCC supports comparison; localization retrieves candidates; FIU composes methods; residual intelligence diagnoses failures; NCII supports candidate inheritance; progressive qualification controls promotion. Their mutual reinforcement is a hypothesis to be tested against simpler approaches.

## 12. Potential comparative advantages and critical boundaries

Explicit link assets may improve fault localization, reuse, adaptation to changing partners and auditability. They may also enable an existing computational unit to remain unchanged while its interaction methods evolve. This is consistent with in-situ computing and inherited architecture evolution.

However, learning at every boundary can create excessive latency, hidden state, cascading changes and combinatorial growth in adapter families. Learned mappings may introduce semantic errors that ordinary schema validation misses. A highly familiar pair may develop private conventions that undermine interoperability. Shared learning can propagate correlated errors. Automatic contract changes may violate security, privacy or operational constraints.

The appropriate comparison includes fixed contracts, conventional adapters, schema registries, protocol negotiation, static failover, learned communication and end-to-end jointly trained models. Where a simple adapter solves the problem, additional SI machinery may offer no benefit. The research question is whether explicit organization and inheritance provide incremental value under changing conditions and across repeated tasks.

A candidate economic criterion is the difference in total lifecycle cost between the baseline and growing-interface system, conditional on meeting the same quality and safety thresholds. Costs include design, training, execution, qualification, monitoring, maintenance and recovery. A positive saving in adaptation time alone is insufficient if downstream errors increase.

## 13. Testable hypotheses, comparative MVP and open Relay

Five hypotheses are proposed at conceptual or experimental-design maturity (E1–E2 in the SI-CARO evidence scheme):

| ID    | Hypothesis                                                             | Possible falsification                                                 |
|-------|------------------------------------------------------------------------|------------------------------------------------------------------------|
| H18-1 | Explicit link assets improve mismatch localization.                    | No improvement over conventional tracing at matched cost.              |
| H18-2 | Learned adapters reduce adaptation cost across related versions.       | Savings disappear after qualification and maintenance costs.           |
| H18-3 | Conditional inheritance improves adaptation to unfamiliar partners.    | Negative transfer offsets reuse benefits.                              |
| H18-4 | Co-evolved interfaces improve functional recovery.                     | Matched independent units with ordinary failover recover equally well. |
| H18-5 | Learning interface-production methods improves later adaptation tasks. | No held-out improvement over fixed production methods.                 |

A minimal laboratory can use three or four computational units with explicit contracts, controlled schema and semantic variations, and a known reference task. Generate a sequence of related tasks, introduce unfamiliar versions and remove one capability in a controlled sandbox. Preserve a held-out family of variations for final evaluation.

| Group | Configuration                                                                           |
|-------|-----------------------------------------------------------------------------------------|
| A     | Fixed interfaces, conventional validation and preconfigured failover.                   |
| B     | Qualified adaptive mappings selected from a fixed library.                              |
| C     | Explicit link assets with residual-driven adapter learning and conditional inheritance. |
| D     | Group C plus joint interface learning and qualified Calling Path reorganization.        |

Match initial component capabilities, data access, task exposure, compute and human engineering budgets as closely as possible. Record additional learning and validation costs rather than treating them as free. Use ablations to separate link learning, inheritance, joint experience and path reorganization. Compare normal operation, version changes, unfamiliar partners and controlled unit failures.

Primary metrics should include contract compliance, end-to-end task quality, recovery success under a fixed budget and total adaptation cost. Secondary metrics include time to localize a fault, false acceptance of invalid mappings, rollback frequency, coordination overhead, transfer success and maintenance burden. Report repeated trials, uncertainty and negative outcomes. No numerical performance is asserted here.

Open Relay questions include the minimum sufficient link record, how to share relational experience without leaking sensitive endpoint data, how to detect semantic drift, how to qualify generated interfaces and how to prevent excessive pairwise specialization. Contributions from software architecture, distributed systems, multi-agent learning, databases, graph learning and verification are welcome. A rigorous demonstration that simpler interfaces suffice in a given regime is a valuable result.

## 14. Conclusion

Per-Link Intelligence expands the research scope from intelligence inside computational units to the capabilities that connect them. Growing Interfaces provide a candidate mechanism for organizing, learning, inheriting and evolving these capabilities while maintaining explicit contracts and independent qualification.

The strategic objective is not to make every link intelligent or every interface mutable. It is to discover where relational intelligence provides measurable value, to accumulate that intelligence as reusable assets, and to preserve the independence and openness of the participating units. Functional recovery, unfamiliar-partner adaptation and repeated interface evolution provide concrete laboratories for testing this objective.

> A growing intelligence ecology should learn not only how to improve its units, but also how to improve the ways in which its units interact.

## Cross-chapter navigation

- [SI-CARO-005 — Per-Node and Distributed Intelligence](SI-CARO-005-Per-Node-and-Distributed-Intelligence.md)
- [SI-CARO-009 — Multi-Perspective and Scoring Intelligence](SI-CARO-009-Multi-Perspective-and-Scoring-Intelligence.md)
- [SI-CARO-010 — Residual, Inheritance and Proliferation](SI-CARO-010-Residual-Inheritance-and-Proliferation.md)
- [SI-CARO-016 — Decoupling and Progressive Qualification](SI-CARO-016-Decoupling-and-Progressive-Qualification.md)
- [SI-CARO-017 — Co-Evolutionary Familiarity Intelligence](SI-CARO-017-Co-Evolutionary-Familiarity-Intelligence.md)
- [SI-CARO-019 — Structural Unification and Specialization](SI-CARO-019-Structural-Unification-and-Specialization.md)
- [SI-CARO-021 — Complementarity and Co-Evolutionary Capital](SI-CARO-021-Complementarity-and-Co-Evolutionary-Capital.md)
- [SI-CARO-028 — Hypotheses, Baselines and MVP Roadmap](SI-CARO-028-Hypotheses-Baselines-and-MVP-Roadmap.md)

**Editorial note:** The link record, interface levels, capability dimensions, recovery process and MVP are proposed research constructs. Repository links are thematic references; formal DOI identifiers and publication status require release-time verification. Planned figures and forward chapter links require final checks. No empirical validation is asserted.
