# SI-CARO-005 --- Per-Node and Distributed Intelligence

**Series:** Structural Intelligence: Comparative Advantages and Research Outlook (SI-CARO)\
**Version:** v0.1.0\
**Date:** 2026-12-14\
**Part I:** Foundational Comparative Advantages\
**Status:** Strategic research synthesis; conceptual architecture and proposed experimental designs

![Fig-006 --- Per-Node, Per-Link and Per-Graph Intelligence](../figures/Fig-006-Per-Node-Per-Link-and-Per-Graph-Intelligence.png)

*Fig-006. Distribution of intelligence across nodes, links, callers, paths and graphs, with recursive composition and pluggable computational mechanisms. Proposed research architecture, not an experimentally validated system.*

## Abstract

Structural Intelligence (SI) investigates the distribution of computational, organizational and learning capabilities across the components of a structure. Per-Node Intelligence extends the role of a node beyond passive representation: a node may participate in local comparison, qualification, candidate generation, rule application, method selection, residual diagnosis and controlled learning. The proposal is not that every node should become an autonomous agent, but that intelligence should be allocated at the granularity and location where it produces useful results under explicit resource and qualification constraints. Two-Ways CCC, local rules engines, pluggable computational interfaces, UTN-based identity and multi-channel localization provide complementary research mechanisms. Per-Link, Caller, Per-Path and Per-Graph Intelligence extend this allocation beyond individual nodes. This chapter examines their division of responsibilities, recursive organization, potential comparative advantages, failure modes and experimentally testable implications. It connects distributed intelligence to Method Learning, Flow Intelligence Units (FIUs), growing interfaces and collective evolution while distinguishing conceptual proposals from demonstrated engineering capabilities.

**Keywords:** Structural Intelligence; Per-Node Intelligence; distributed intelligence; Two-Ways CCC; rules engines; UTN; Calling Graph; Per-Link Intelligence; FIU; Method Learning; collective learning.

## 1. Research Observation: Where Should Intelligence Reside?

A conventional data structure can represent an object without itself deciding how that object should be compared, transformed or used. Such decisions are frequently assigned to an external algorithm. This separation is useful and should remain available: simple data structures and centralized algorithms are often the most efficient and reliable engineering choices.

However, in a heterogeneous and growing intelligence system, a single external procedure may have difficulty accommodating the accumulated differences among objects, types, methods and contexts. A node may possess local knowledge about its own applicability, neighboring structures, historical residuals or available operations that is expensive to reconstruct repeatedly at a central controller.

SI therefore asks whether some of this intelligence can be associated with the node or structural region to which it is most relevant. A node representing a trajectory family, for example, might expose its characteristic CCC, admissible normalization methods, known exceptions and links to alternative trajectory families. A caller can use these capabilities without reconstructing the entire domain model.

The distinction is between storing information about an object and organizing callable intelligence around that object. Physical execution need not occur on a separate processor. Per-Node Intelligence is primarily a logical allocation of responsibility; distributed deployment is a separate engineering decision.

The strategic research question is whether such allocation improves the discovery, reuse, adaptation and evolution of intelligence compared with centralized or fixed alternatives, after accounting for coordination and maintenance costs.

## 2. A Proposed Capability Model for Per-Node Intelligence

A node can expose a subset of the following capabilities. These are research categories, not mandatory fields in a normative SI node specification.

  ---------------------------------------------------------------------------------------------------------------------
  Capability                          Illustrative responsibility
  ----------------------------------- ---------------------------------------------------------------------------------
  Representation                      Maintain CCC, attributes and relevant structural context.

  Identification                      Expose UTN identity, type, aliases and contextual roles.

  Comparison                          Evaluate similarity, difference or applicability under a specified perspective.

  Localization                        Recommend neighboring nodes, relevant methods or finer-grained regions.

  Qualification                       Check local conditions, constraints and evidence requirements.

  Generation                          Propose candidate objects, rules, methods or structural extensions.

  Execution                           Invoke a qualified local or external computational mechanism.

  Diagnosis                           Record unexplained residuals, exceptions and failure conditions.

  Learning                            Propose changes to local representations, rules or method selection.

  Communication                       Exchange typed evidence and capability descriptions with other units.
  ---------------------------------------------------------------------------------------------------------------------

A minimal node may expose only identity and representation. A more capable node may additionally provide comparison or method-selection functions. A composite node may encapsulate an entire FIU or a graph of computational units.

For discussion, a node can be described abstractly as

$$N_i=(u_i,R_i,A_i,M_i,E_i,C_i,V_i),$$

where $u_i$ is a stable UTN identity, $R_i$ a representation, $A_i$ a capability description, $M_i$ references to callable mechanisms, $E_i$ evidence and residual records, $C_i$ constraints, and $V_i$ version information. The tuple is illustrative. It does not require duplicating data or methods at each node; references to shared assets are often preferable.

The central principle is minimum sufficient local intelligence. Additional capability should be justified by its marginal contribution to the system rather than by a desire to make every node increasingly complex.

## 3. Two-Ways CCC: From Recognition to Candidate Generation

CCC provides a structural carrier for commonality and difference, as discussed in [SI-CARO-002](SI-CARO-002-Metric-Space-and-CCC-Intelligence.md). Per-Node Intelligence gives such representations an operational context.

In one direction, a node can evaluate whether an observation or candidate is compatible with a CCC under a specified perspective. This may support localization, recognition, membership qualification or method selection. Compatibility is not necessarily strict membership and should not be confused with causal explanation.

In the reverse direction, a CCC can participate in generating candidate observations, objects, rules or methods that satisfy or approximate its structural conditions. This reverse direction is not generally a mathematical inverse: multiple candidates may satisfy the same conditions, and some conditions may be inconsistent or infeasible.

For an illustrative constraint predicate $Q_P(x,c)$, the recognition direction evaluates $Q_P(x,c)$, while a generation procedure searches for candidates in a set such as

$$G_P(c)=\{x: Q_P(x,c)\text{ satisfies the required qualification conditions}\}.$$

The actual search may be approximate, stochastic or delegated to an external solver. Generated candidates require independent qualification. Where multiple CCCs are involved, Boolean combinations of predicates may express conjunctions, alternatives or exclusions; negation requires an explicit universe and missing evidence must not automatically be treated as false.

This two-way relationship creates a research opening: a node can learn not only how to recognize a useful structure but also how to generate candidates associated with that structure. Recognition errors, infeasible candidates and unexpected successful candidates become residuals for improving both directions.

The relevant research assets include GRMI, CICWE and NCII. Their connection here is a proposed synthesis rather than a claim that all reverse-generation capabilities have already been implemented.

## 4. Local Rules Engines and Pluggable Computational Mechanisms

Per-Node Intelligence does not require one universal execution mechanism. Different nodes may delegate operations to different specialized engines.

A rule-oriented node might use a local rules engine to evaluate applicability or generate a candidate inference. A numerical node might invoke an optimization routine. A database-oriented node might express a calculation through SQL. A language-oriented node might invoke an LLM to propose a method or interpret an ambiguous request. A composite node might call a FIU that coordinates several such operations.

  -------------------------------------------------------------------------------------------------------------------
  Mechanism               Possible node-level role                       Qualification requirement
  ----------------------- ---------------------------------------------- --------------------------------------------
  Rules engine            Apply or propose contextual rules              Check premises, scope and conflicts

  Numerical solver        Compute a constrained candidate                Check feasibility and numerical error

  SQL / SI-SQL            Execute in-situ data operations                Check schema, permissions and semantics

  User-supplied plugin    Supply specialized domain computation          Validate interface, isolation and outputs

  LLM                     Generate interpretations or method proposals   Independently check claims and constraints

  FIU                     Coordinate a reusable flow of operations       Check component and end-to-end contracts
  -------------------------------------------------------------------------------------------------------------------

A pluggable interface should specify input and output types, units, perspective, preconditions, side effects, resource limits, failure behavior, evidence requirements and version compatibility. User-supplied mechanisms should execute with bounded permissions and appropriate isolation; registering a plugin does not qualify its behavior.

This approach preserves existing digital computing assets instead of requiring their replacement. The node organizes access to specialized intelligence, while the underlying mechanism retains its own mathematical or engineering semantics.

## 5. UTN, Identity and Multi-Perspective Organization

Distributed intelligence becomes difficult to reuse when each node develops private names, incompatible types or implicit assumptions. UTN provides a proposed organizational foundation for locating and aligning these capabilities.

A stable identity should be distinguished from a contextual type, a name and a structural role. The same intelligence asset may appear as a node in a Calling Graph, an operation in a Subject-SOS expression, or a composite graph when its internal organization is examined. These roles need not create separate identities for the same underlying asset.

Perspectives determine which attributes and relationships matter for a particular comparison or task. The Subject-SOS role-tree organization should be preserved where applicable rather than replaced with an arbitrary fixed taxonomy of operations and constraints.

Node capabilities may evolve, but changes to their meaning or contracts should be versioned. An older caller must not silently receive incompatible behavior from a newly learned method. UTN-based localization, alias resolution, lineage tracking and qualification metadata are therefore closely related to distributed learning.

The broader organizational interpretation is developed in [SI-CARO-003](SI-CARO-003-UTN-and-Growing-Intelligence-Organization.md). The research hypothesis is that stable identities combined with evolving, multi-perspective descriptions can reduce coordination costs without preventing local specialization.

## 6. Beyond Nodes: Links, Callers, Paths and Graphs

Intelligence is not exhausted by the capabilities of individual nodes. A relationship may contain learned adaptation knowledge; a caller may know how to select and coordinate mechanisms; a path may encode a reusable method; and a graph may support contextual comparison or global constraints.

  -----------------------------------------------------------------------------------------------------------
  Structural locus                    Candidate intelligence responsibility
  ----------------------------------- -----------------------------------------------------------------------
  Per-Node                            Local representation, comparison, generation and qualification

  Per-Link                            Compatibility, mapping, adaptation and relationship-specific learning

  Caller                              Localization, selection, invocation and resource coordination

  Per-Path                            Ordered or branching method composition and execution history

  Per-Graph                           Whole-structure scoring, consistency, coordination and reorganization

  Collective                          Shared experience, interface maturation and co-evolution
  -----------------------------------------------------------------------------------------------------------

These responsibilities can overlap. Their boundaries should be chosen according to the task and engineering constraints, not treated as mutually exclusive ontological categories.

A generalized link may encapsulate a simple relation, a rule, a numerical mapping, a Transformer or a composite FIU. Transformer is a computational mechanism, whereas Link is a structural role in the proposed SI interpretation. Not every intelligent link is a Transformer. See [Fig-014 --- Transformer as a Generalized Intelligence Link](../figures/Fig-014-Transformer-as-a-Generalized-Intelligence-Link.png) and [SI-CARO-019](SI-CARO-019-Structural-Unification-and-Specialization.md).

Folding and unfolding allow a composite intelligence asset to be treated as one callable unit externally while its internal nodes, links and paths remain available for specialized research. This recursive representation supports granularity changes without implying that arbitrary graph composition is automatically correct or efficient.

## 7. Distributed Localization and Evidence Coordination

Per-Node Intelligence can contribute to the multi-channel localization architecture described in [SI-CARO-004](SI-CARO-004-Multi-Channel-Localization-Intelligence.md). Rather than requiring a central search mechanism to know every local detail, a caller may issue a query to selected nodes or structural regions. Nodes may return candidate matches, exclusions, relevant neighbors or requests for additional evidence.

Mountain-Echo Search offers a research model for such distributed evidence discovery through Calling, Echoing and Grouping. Differential trees can restrict the granularity and scope of the calls; CCC encoding can support inexpensive candidate retrieval; local mechanisms can perform more detailed qualification.

A useful response should include provenance, perspective, applicable constraints, uncertainty and the cost of further investigation. A weak echo is not a validated conclusion. Several echoes derived from the same source should not be counted as independent corroboration.

A caller or graph-level mechanism can aggregate evidence, detect contradictions, allocate a remaining budget and decide whether to refine the search or stop. Where evidence is insufficient, returning an unresolved residual may be preferable to forcing a decision.

This architecture introduces communication overhead, duplicated computation and potential search cycles. Budget limits, visited-state tracking, caching with version checks and explicit termination conditions are necessary candidate controls. Distributed search should be compared against a strong centralized retrieval baseline rather than assumed to be superior.

## 8. Per-Node Learning and Progressive Qualification

A node can be an object of learning as well as a location at which learning occurs. Local residuals may suggest improvements to its CCC, comparison method, rule set, interface or method-selection policy.

A proposed lifecycle is:

1.  Observe a local failure, unexpected success or unresolved residual.
2.  Localize relevant existing methods, rules and inheritance candidates.
3.  Generate a candidate modification with explicit provenance and scope.
4.  Implement and test the modification in an isolated environment.
5.  Compare it against the current version and relevant alternatives.
6.  Promote qualified changes through an appropriate CDE Publication Gate.
7.  Monitor downstream effects and retain rollback and lineage information.

Proposal, implementation and qualification should be separable responsibilities. A node may generate a candidate without being authorized to deploy it. A graph-level evaluator or an independent test mechanism may be needed when the modification affects shared resources or other nodes.

This is especially important for weak-evidence inheritance. NCII motivates partial and conditional inheritance from related nodes, but structural resemblance does not guarantee that an inherited method is applicable. Negative transfer should be recorded, and inherited capabilities should retain source and qualification metadata.

The learning target can also be the procedure used to diagnose and qualify local changes. Thus Per-Node Learning may become a component of recursive Method Learning, subject to explicit stopping criteria and resource constraints.

## 9. Collective Learning and Growing Interfaces

Independently improved nodes do not necessarily form a better system. Two units can become more capable individually while their interfaces become less compatible. Conversely, repeated collaboration may create relationship-specific knowledge that is not reducible to either endpoint alone.

SI therefore investigates the potential value of co-evolutionary familiarity: accumulated knowledge of another unit's representations, capabilities, typical residuals, timing, constraints and adaptation needs. Such knowledge may reside in a link, a caller, shared records or a jointly learned interface.

A growing interface may learn to map compatible representations, detect contract mismatches or propose an alternative calling procedure. Changes must preserve explicit semantic and safety constraints. Familiarity is not a substitute for testing, and tightly co-adapted units may perform poorly with unfamiliar partners.

The proposed collective learning architecture combines local specialization with shared evidence and controlled interface evolution. It should retain independent evaluation, modular replacement and open interoperability to reduce lock-in and shared blind spots.

FIU mother-child organization, generational lineages, NCII inheritance and EFI provide relevant research directions. Detailed treatment is reserved for [SI-CARO-017](SI-CARO-017-Co-Evolutionary-Familiarity-Intelligence.md) and [SI-CARO-018](SI-CARO-018-Per-Link-Intelligence-and-Growing-Interfaces.md).

## 10. Representative SI Research Assets

The following mapping identifies research connections, not a verified inventory of implemented capabilities. Repository links are supplied where known; formal DOI identifiers and publication states require release-stage verification.

  ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  Research asset                                                                                     Relevance to distributed intelligence
  -------------------------------------------------------------------------------------------------- -------------------------------------------------------------------------
  [CICWE](https://github.com/sizhet/Comparative-Intelligence-of-CCC-Encoding-and-Word-Encoding)      Per-Node Intelligence; Node, Link and Caller roles; Two-Ways CCC.

  [GRMI](https://github.com/sizhet/Growing-Rule-and-Method-Intelligence)                             Growing rules and methods; bidirectional qualification and generation.

  [MSCWEA](https://github.com/sizhet/Metric-Space-CCC-Words-Encoding-and-Applications)               Distributed professional BUs, alignment and bidirectional distillation.

  [MES-SI](https://github.com/sizhet/Mountain-Echo-Search-and-Structural-Intelligence)               Distributed calling, weak echoes and evidence grouping.

  [DGML-IFL](https://github.com/sizhet/Dynamic-Growing-Method-Learning-and-Iterative-Localization)   Counterexample-driven local method growth and iterative localization.

  [MET](https://github.com/sizhet/Method-Evolution-and-Transfer)                                     Learning, transferring and evolving methods.

  [LMSI](https://github.com/sizhet/Language-Mediated-Structural-Intelligence)                        Language-mediated organization, UTN and SQL-oriented expression.

  OCSRE                                                                                              Object-centric structural reasoning and evolution.

  NCII                                                                                               Partial and conditional inheritance of node CCC intelligence.

  FIU                                                                                                Recursive flow units, shared resources and generational learning.

  GSTFI                                                                                              Contextual structural transformation and whole-structure scoring.

  EFI                                                                                                Controlled freedom of intelligence evolution.
  ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Together these assets suggest a research trajectory from object-associated intelligence toward recursively organized, distributed and collectively evolving intelligence. The degree of integration remains an open engineering question.

## 11. Potential Comparative Advantages and Critical Boundaries

Distributed intelligence is not unique to SI. Object-oriented programming, active objects, actor systems, multi-agent systems, distributed databases, service-oriented architectures, graph neural networks, blackboard systems and modular learning all provide relevant precedents. The proposed SI advantage must therefore be evaluated at the level of concrete mechanisms and their integration.

  -------------------------------------------------------------------------------------------------------------
  Potential advantage                 Required condition or countervailing cost
  ----------------------------------- -------------------------------------------------------------------------
  Local specialization                Local knowledge must outweigh duplication and maintenance costs.

  Reduced central reconstruction      Capability descriptions must be accurate and discoverable.

  Incremental learning                Local changes must not violate global constraints.

  Reuse across contexts               Interfaces, identity and qualification must support transfer.

  Fault containment                   Isolation and recovery must actually limit propagation.

  Collective adaptation               Joint learning must outperform independent improvement at matched cost.
  -------------------------------------------------------------------------------------------------------------

Centralized execution may be preferable for tightly coupled optimization, global consistency, simple homogeneous tasks or cases where communication dominates computation. A hybrid architecture may use local proposals and centralized qualification, or centralized planning and distributed execution.

A particular risk is over-intelligent nodes: excessive local autonomy can duplicate methods, increase coordination cost, create conflicting objectives and make failures difficult to reproduce. Shared method references, minimum sufficient capability, explicit contracts and independent graph-level evaluation are proposed mitigations.

The comparative claim is consequently conditional: SI may benefit from making intelligence allocation itself an explicit, learnable design decision, rather than from maximizing distribution.

## 12. Testable Hypotheses and MVP Validation

The following hypotheses are proposed, not established results.

-   **H005-01 --- Local specialization:** On heterogeneous tasks, qualified node-local methods improve quality or reduce execution cost relative to a shared fixed method under matched resources.
-   **H005-02 --- Two-way capability:** Combining recognition and candidate generation improves the yield of qualified candidates relative to recognition-only retrieval, after accounting for generation cost.
-   **H005-03 --- Controlled local learning:** Residual-driven node updates improve held-out performance without unacceptable regression on neighboring tasks.
-   **H005-04 --- Interface learning:** Learning relationship-specific adaptations improves transfer or recovery compared with fixed interfaces at matched learning budgets.
-   **H005-05 --- Allocation learning:** Adaptive placement of capabilities across node, caller and graph levels improves the quality-cost trade-off relative to fixed placement.

A small MVP can use synthetic trajectory families or heterogeneous diagnostic tasks. Each node represents a family with known local characteristics, constraints and exceptions. Shared methods, local methods and interface adapters are available under controlled budgets.

  ------------------------------------------------------------------------------------------------------------------
  Group                               Architecture
  ----------------------------------- ------------------------------------------------------------------------------
  A                                   Centralized controller with shared fixed methods and strong retrieval.

  B                                   Node-local specialized methods with fixed interfaces and no online learning.

  C                                   Group B plus residual-driven local learning and independent qualification.

  D                                   Group C plus learned interfaces and adaptive caller-level allocation.
  ------------------------------------------------------------------------------------------------------------------

Use identical initial data, candidate method access, task splits and total computational budgets wherever feasible. Record additional training, communication, memory, qualification and maintenance costs. Include held-out families, shifted conditions, incompatible interfaces and node failures. Use multiple random seeds and report uncertainty and negative results.

Primary metrics include qualified task success, latency, total resource cost, false qualification rate, transfer performance, regression rate, recovery time and reproducibility. An ablation of reverse CCC generation should separately test H005-02. Compare learned allocation against both centralized and fixed distributed policies to test H005-05.

Promotion should depend on predeclared task-specific thresholds, not on a single aggregate score that hides serious failures. No performance figures are asserted here. This chapter supplies conceptual hypotheses and an experimental design; executable implementations and comparative evidence remain future work.

## 13. Research Guidance and Open Collective Learning

Future research should prioritize small, independently testable node capabilities before attempting a fully distributed growing intelligence ecosystem. A useful starting point is a shared registry of callable methods, typed node contracts, local residual records and a caller capable of comparing alternatives.

Open Relay contributions may include alternative node architectures, stronger centralized and distributed baselines, rules-engine integration, safe plugin contracts, evidence aggregation protocols, interface-learning experiments, negative-transfer diagnostics and reproducible failures.

SI for SI Research offers a direct application: a DOI chapter or research asset may expose its identity, conceptual relationships, evidence status, unresolved residuals and related methods. A research caller can localize and compose these assets without treating each document as an autonomous agent. The practical question is whether such organization improves research recall, inheritance and critical evaluation.

The research principle is to preserve specialized local intelligence while making its contribution to collective intelligence observable, qualified and revisable.

## 14. Conclusion

Per-Node Intelligence extends the research role of structural nodes from passive representation toward selectively allocated computational and learning capabilities. Two-Ways CCC, local rules engines, UTN, pluggable mechanisms and distributed localization provide complementary means of organizing these capabilities. Per-Link, Caller, Per-Path and Per-Graph Intelligence extend the same research question to relationships and larger structures.

> Intelligence should be allocated where it is useful, qualified where it is applied, and learned where its residuals can be observed.

> Intelligence grows within units, between units, and through their collective evolution.

The objective is not universal node autonomy. It is a growing, composable intelligence architecture in which the allocation, coordination and evolution of intelligence can themselves become objects of Method Learning. Its comparative advantages remain conditional on evidence, resource efficiency and successful integration.

### Cross-chapter navigation

-   Previous: [SI-CARO-004 --- Multi-Channel Localization Intelligence](SI-CARO-004-Multi-Channel-Localization-Intelligence.md)
-   Next: [SI-CARO-006 --- LLM-SI Co-Development](SI-CARO-006-LLM-SI-Co-Development.md)
-   [SI-CARO-002 --- Metric Space and CCC Intelligence](SI-CARO-002-Metric-Space-and-CCC-Intelligence.md)
-   [SI-CARO-003 --- UTN and Growing Intelligence Organization](SI-CARO-003-UTN-and-Growing-Intelligence-Organization.md)
-   [SI-CARO-008 --- Method Learning and Intelligence Production](SI-CARO-008-Method-Learning-and-Intelligence-Production.md)
-   [SI-CARO-016 --- Decoupling and Progressive Qualification](SI-CARO-016-Decoupling-and-Progressive-Qualification.md)
-   [SI-CARO-017 --- Co-Evolutionary Familiarity Intelligence](SI-CARO-017-Co-Evolutionary-Familiarity-Intelligence.md)
-   [SI-CARO-018 --- Per-Link Intelligence and Growing Interfaces](SI-CARO-018-Per-Link-Intelligence-and-Growing-Interfaces.md)
-   [SI-CARO-019 --- Structural Unification and Specialization](SI-CARO-019-Structural-Unification-and-Specialization.md)
-   [SI-CARO-020 --- Systemic Mutual Reinforcement](SI-CARO-020-Systemic-Mutual-Reinforcement.md)

*Editorial note: Figure paths and companion-file links follow the planned SI-CARO v0.1.0 repository structure. Some targets are scheduled for later creation. Representative repository references have not been independently checked in this drafting step. Formal DOI identifiers and evidence states require release-stage verification. The capability model, notation and experimental designs are proposed research interpretations, not normative specifications or reported experimental results.*
