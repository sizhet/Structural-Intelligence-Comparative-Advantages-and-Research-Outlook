# SI Structures and Algorithms Registry

**Registry:** SI-CARO / UTN computational and organizational asset layer  
**Version:** v0.1.0 — initial candidate registry  
**Status:** Editorial research inventory; not an executable library or validated algorithm catalog  
**Companion:** [SI Core Concepts Registry](SI-CORE-CONCEPTS-REGISTRY.md)

## 1. Purpose and scope

This registry identifies representative structures, algorithms, methods, intelligence units and research principles discussed across SI-CARO. It separates the identity of a computational or organizational asset from the identity of its conceptual description. It supports localization, comparison, conditional inheritance, composition and future implementation without asserting that every asset is executable or empirically superior. The inventory is intentionally selective and open to correction.

## 2. Identity and registration contract

The prefixes `SI-STRUCT-`, `SI-METHOD-`, `SI-UNIT-` and `SI-PRINCIPLE-` designate primary registration roles. They do not define mutually exclusive computational categories. A method may be encapsulated in a unit, a unit may occupy a link role, and a folded link may contain a graph. Preserve identity across views and assign a separate ID when an independently versioned realization is created. Concept references point to the companion registry; they are associations, not equivalence claims.

Each record below declares an ID, working label, concept associations, chapter localization, candidate input/output contract and a qualification boundary or test. All records have candidate editorial status. Chapter links establish research localization only, not implementation or empirical evidence. Unknown implementation versions, licenses, source DOI identifiers and evidence references remain unspecified.

| Orthogonal descriptor | Candidate values |
|---|---|
| Structural role | Node, Link, Path, Graph, SOS operation, organizational record |
| Computational mechanism | Search, rule, numerical solver, encoding, Transformer, composite flow |
| Capability | Fixed, adaptive, learning, growing |
| Granularity | Folded, expanded, primitive, composite |
| Lifecycle | Candidate, reviewed, qualified within scope, deprecated |

These descriptors are proposed registry fields, not a replacement for the source-specific Subject-SOS role trees. Qualification and operational authorization remain independent.

## 3. Asset records


### 3.1. Structural representation and localization

#### SI-STRUCT-CCC — CCC representation

- **Concept associations:** `SI-CONCEPT-CCC`, `SI-CONCEPT-METRIC`
- **Chapter localization:** [002](../papers/SI-CARO-002-Metric-Space-and-CCC-Intelligence.md), [004](../papers/SI-CARO-004-Multi-Channel-Localization-Intelligence.md)
- **Candidate contract:** Observations and perspective → comparable representation with provenance.
- **Qualification boundary / test:** Declare features, units, missingness and comparison semantics; measure distortion.

#### SI-METHOD-CCCGEN — CCC generation

- **Concept associations:** `SI-CONCEPT-CCC`, `SI-CONCEPT-PRIMITIVE`
- **Chapter localization:** [002](../papers/SI-CARO-002-Metric-Space-and-CCC-Intelligence.md), [007](../papers/SI-CARO-007-Fundamental-Intelligence-Primitives.md)
- **Candidate contract:** Observations and constraints → candidate CCC.
- **Qualification boundary / test:** Compare with direct feature construction; preserve source evidence.

#### SI-METHOD-TWC — Two-Ways CCC

- **Concept associations:** `SI-CONCEPT-TWC`, `SI-CONCEPT-CCC`
- **Chapter localization:** [002](../papers/SI-CARO-002-Metric-Space-and-CCC-Intelligence.md), [007](../papers/SI-CARO-007-Fundamental-Intelligence-Primitives.md), [010](../papers/SI-CARO-010-Residual-Inheritance-and-Proliferation.md)
- **Candidate contract:** Representation or target constraints → forward decision or reverse candidates.
- **Qualification boundary / test:** Reverse generation is not necessarily unique or invertible; test feasibility, including Boolean combinations of multiple CCCs.

#### SI-STRUCT-DT — Differential Tree

- **Concept associations:** `SI-CONCEPT-DT`, `SI-CONCEPT-LOCALIZATION`
- **Chapter localization:** [002](../papers/SI-CARO-002-Metric-Space-and-CCC-Intelligence.md), [004](../papers/SI-CARO-004-Multi-Channel-Localization-Intelligence.md)
- **Candidate contract:** Comparable objects and differences → hierarchical organization.
- **Qualification boundary / test:** Declare split/merge criteria and update cost; compare flat and standard tree indexes.

#### SI-METHOD-BUDT — Bottom-Up differential grouping

- **Concept associations:** `SI-CONCEPT-DT`, `SI-CONCEPT-ML`
- **Chapter localization:** [004](../papers/SI-CARO-004-Multi-Channel-Localization-Intelligence.md), [008](../papers/SI-CARO-008-Method-Learning-and-Intelligence-Production.md)
- **Candidate contract:** Fine-grained observations → candidate groups and composite structures.
- **Qualification boundary / test:** Test order sensitivity and stability against batch clustering.

#### SI-METHOD-TDDT — Top-Down incremental localization

- **Concept associations:** `SI-CONCEPT-DT`, `SI-CONCEPT-LOCALIZATION`
- **Chapter localization:** [004](../papers/SI-CARO-004-Multi-Channel-Localization-Intelligence.md), [010](../papers/SI-CARO-010-Residual-Inheritance-and-Proliferation.md)
- **Candidate contract:** New observation and existing tree → candidate placement or branch.
- **Qualification boundary / test:** Measure recall and restructuring cost; allow fallback search.

#### SI-METHOD-ENC — CCC encoding and word encoding

- **Concept associations:** `SI-CONCEPT-ENCODING`, `SI-CONCEPT-CCC`
- **Chapter localization:** [002](../papers/SI-CARO-002-Metric-Space-and-CCC-Intelligence.md), [004](../papers/SI-CARO-004-Multi-Channel-Localization-Intelligence.md), [006](../papers/SI-CARO-006-LLM-SI-Co-Development.md)
- **Candidate contract:** Structured or linguistic input → encoded coordinates or vectors.
- **Qualification boundary / test:** Compare retrieval and reconstruction errors; do not equate proximity with equivalence.

#### SI-METHOD-2PHASE — Two-phase localization

- **Concept associations:** `SI-CONCEPT-LOCALIZATION`, `SI-CONCEPT-ENCODING`
- **Chapter localization:** [004](../papers/SI-CARO-004-Multi-Channel-Localization-Intelligence.md)
- **Candidate contract:** Query → coarse candidates → evidence-level refinement.
- **Qualification boundary / test:** Measure recall before refinement and total cost against direct retrieval.

#### SI-METHOD-MES — Mountain-Echo Search

- **Concept associations:** `SI-CONCEPT-MES`, `SI-CONCEPT-LOCALIZATION`
- **Chapter localization:** [004](../papers/SI-CARO-004-Multi-Channel-Localization-Intelligence.md), [020](../papers/SI-CARO-020-Systemic-Mutual-Reinforcement.md)
- **Candidate contract:** Query and distributed groups → calling, echoing and grouping candidates.
- **Qualification boundary / test:** Specify message budget and weak-evidence aggregation; compare broadcast and indexed search.

#### SI-STRUCT-VSBI — Variable-Size Block Index

- **Concept associations:** `SI-CONCEPT-DT`, `SI-CONCEPT-LOCALIZATION`
- **Chapter localization:** [004](../papers/SI-CARO-004-Multi-Channel-Localization-Intelligence.md), [029](../papers/SI-CARO-029-Integrated-Research-Systems.md)
- **Candidate contract:** Variable-size observations or sections → searchable blocks.
- **Qualification boundary / test:** Benchmark fixed-size indexing; declare overlap and boundary rules.

#### SI-STRUCT-TCHANNEL — Trajectory Channel

- **Concept associations:** `SI-CONCEPT-CCC`, `SI-CONCEPT-LOCALIZATION`
- **Chapter localization:** [004](../papers/SI-CARO-004-Multi-Channel-Localization-Intelligence.md), [029](../papers/SI-CARO-029-Integrated-Research-Systems.md)
- **Candidate contract:** Aligned trajectories and sections → channel representation.
- **Qualification boundary / test:** Compare centroid-radius, observed passage union and convex/non-convex constructions; retain alignment uncertainty.

#### SI-METHOD-TCHANNEL — Trajectory channel localization and switching

- **Concept associations:** `SI-CONCEPT-LOCALIZATION`, `SI-CONCEPT-RESIDUAL`
- **Chapter localization:** [004](../papers/SI-CARO-004-Multi-Channel-Localization-Intelligence.md), [029](../papers/SI-CARO-029-Integrated-Research-Systems.md)
- **Candidate contract:** Trajectory and candidate channels → location, selection or switch proposal.
- **Qualification boundary / test:** Test out-of-sample channel assignment and false switching.

#### SI-METHOD-CURVENORM — Bottom-Up curve normalization

- **Concept associations:** `SI-CONCEPT-CCC`, `SI-CONCEPT-ML`
- **Chapter localization:** [008](../papers/SI-CARO-008-Method-Learning-and-Intelligence-Production.md), [029](../papers/SI-CARO-029-Integrated-Research-Systems.md)
- **Candidate contract:** Curve segments and anchor candidates → normalized CCC and method proposal.
- **Qualification boundary / test:** Test peak, valley and cliff anchors and X/Y framing; avoid future-data leakage.

### 3.2. Intelligence organization and control

#### SI-STRUCT-UTN — UTN asset registry

- **Concept associations:** `SI-CONCEPT-UTN`, `SI-CONCEPT-IDENTITY`
- **Chapter localization:** [003](../papers/SI-CARO-003-UTN-and-Growing-Intelligence-Organization.md), [030](../papers/SI-CARO-030-SI-for-SI-Research.md)
- **Candidate contract:** Typed asset records → identity resolution and navigation.
- **Qualification boundary / test:** Stable IDs are not semantic proof; test aliases, version conflicts and retrieval.

#### SI-STRUCT-SOS — Subject-SOS role organization

- **Concept associations:** `SI-CONCEPT-SOS`, `SI-CONCEPT-PERSPECTIVE`
- **Chapter localization:** [003](../papers/SI-CARO-003-UTN-and-Growing-Intelligence-Organization.md), [009](../papers/SI-CARO-009-Multi-Perspective-and-Scoring-Intelligence.md)
- **Candidate contract:** Subject, operation and subject roles → perspective-qualified organization.
- **Qualification boundary / test:** Preserve source role trees; do not substitute generic taxonomy categories.

#### SI-STRUCT-PERSPECTIVE — Perspective registry and lifecycle

- **Concept associations:** `SI-CONCEPT-PERSPECTIVE`, `SI-CONCEPT-UTN`
- **Chapter localization:** [003](../papers/SI-CARO-003-UTN-and-Growing-Intelligence-Organization.md), [009](../papers/SI-CARO-009-Multi-Perspective-and-Scoring-Intelligence.md)
- **Candidate contract:** Declared view and constraints → versioned perspective record.
- **Qualification boundary / test:** Separate fixed MVP views from candidate and qualified evolving views.

#### SI-STRUCT-CONTROL — Multi-control-plane organization

- **Concept associations:** `SI-CONCEPT-CONTROL`, `SI-CONCEPT-PERSPECTIVE`
- **Chapter localization:** [009](../papers/SI-CARO-009-Multi-Perspective-and-Scoring-Intelligence.md), [022](../papers/SI-CARO-022-Decoupled-Responsibilities-and-Co-Evolution.md)
- **Candidate contract:** Settings, authority and evidence → coordinated control decisions.
- **Qualification boundary / test:** Measure cross-plane conflict and overhead; preserve independent authorization.

#### SI-STRUCT-SCORE — Confidence scoring tree and forest

- **Concept associations:** `SI-CONCEPT-SCORE`, `SI-CONCEPT-QUAL`
- **Chapter localization:** [009](../papers/SI-CARO-009-Multi-Perspective-and-Scoring-Intelligence.md)
- **Candidate contract:** Local evidence and dependencies → structured score aggregation.
- **Qualification boundary / test:** Calibrate uncertainty and dependence; prevent double counting.

#### SI-METHOD-CWSSI — Contextual whole-structure scoring

- **Concept associations:** `SI-CONCEPT-CWSSI`, `SI-CONCEPT-TRANSFORMER`
- **Chapter localization:** [009](../papers/SI-CARO-009-Multi-Perspective-and-Scoring-Intelligence.md), [019](../papers/SI-CARO-019-Structural-Unification-and-Specialization.md)
- **Candidate contract:** Context and structure → contextual scores or candidate rankings.
- **Qualification boundary / test:** Compare local scoring and graph models; validate calibration independently.

#### SI-STRUCT-CALLGRAPH — Calling Graph

- **Concept associations:** `SI-CONCEPT-CALLGRAPH`, `SI-CONCEPT-PATH`
- **Chapter localization:** [005](../papers/SI-CARO-005-Per-Node-and-Distributed-Intelligence.md), [027](../papers/SI-CARO-027-Task-Graph-and-Task-Intelligence.md)
- **Candidate contract:** Available units and dependencies → candidate invocation graph.
- **Qualification boundary / test:** Check contracts, termination and resource bounds; invocation is not authorization.

#### SI-STRUCT-TASKGRAPH — Task Graph

- **Concept associations:** `SI-CONCEPT-TASKGRAPH`, `SI-CONCEPT-TASK`
- **Chapter localization:** [027](../papers/SI-CARO-027-Task-Graph-and-Task-Intelligence.md)
- **Candidate contract:** Goals, constraints and acceptance conditions → task structure.
- **Qualification boundary / test:** Pre-research; compare decomposition quality and revision cost.

#### SI-STRUCT-ACTIONGRAPH — Action Graph

- **Concept associations:** `SI-CONCEPT-ACTIONGRAPH`, `SI-CONCEPT-TASK`
- **Chapter localization:** [027](../papers/SI-CARO-027-Task-Graph-and-Task-Intelligence.md)
- **Candidate contract:** Qualified task and selected methods → candidate action structure.
- **Qualification boundary / test:** Check execution constraints separately; test in simulation first.

#### SI-STRUCT-LINEAGE — Differential and generational lineage

- **Concept associations:** `SI-CONCEPT-LINEAGE`, `SI-CONCEPT-EVOLUTION`
- **Chapter localization:** [011](../papers/SI-CARO-011-Evolutionary-and-Recursive-Intelligence.md), [017](../papers/SI-CARO-017-Co-Evolutionary-Familiarity-Intelligence.md)
- **Candidate contract:** Asset versions and parent relations → traceable lineage.
- **Qualification boundary / test:** Record branching and provenance; ancestry is not qualification.

### 3.3. Distributed units and interfaces

#### SI-UNIT-IU — Intelligence Unit

- **Concept associations:** `SI-CONCEPT-IU`, `SI-CONCEPT-NODE`
- **Chapter localization:** [005](../papers/SI-CARO-005-Per-Node-and-Distributed-Intelligence.md), [008](../papers/SI-CARO-008-Method-Learning-and-Intelligence-Production.md)
- **Candidate contract:** Declared inputs and context → bounded intelligence service.
- **Qualification boundary / test:** Specify capability, failure behavior and resource budget.

#### SI-UNIT-FIU — Flow Intelligence Unit

- **Concept associations:** `SI-CONCEPT-FIU`, `SI-CONCEPT-ML`
- **Chapter localization:** [008](../papers/SI-CARO-008-Method-Learning-and-Intelligence-Production.md), [013](../papers/SI-CARO-013-Industrialization-of-Intelligence-Production.md), [022](../papers/SI-CARO-022-Decoupled-Responsibilities-and-Co-Evolution.md)
- **Candidate contract:** Task and context → composed flow and result with trace.
- **Qualification boundary / test:** Separate flow execution from flow-production learning; test reuse and composition.

#### SI-METHOD-MOTHERFIU — Mother-child FIU generation

- **Concept associations:** `SI-CONCEPT-FIU`, `SI-CONCEPT-PRODUCTION`
- **Chapter localization:** [008](../papers/SI-CARO-008-Method-Learning-and-Intelligence-Production.md), [013](../papers/SI-CARO-013-Industrialization-of-Intelligence-Production.md)
- **Candidate contract:** Mother method and child requirements → candidate child FIU.
- **Qualification boundary / test:** Require child-specific qualification; inherited evidence is conditional.

#### SI-METHOD-DELTAREUSE — Delta-aware intermediate reuse

- **Concept associations:** `SI-CONCEPT-FIU`, `SI-CONCEPT-RESIDUAL`
- **Chapter localization:** [008](../papers/SI-CARO-008-Method-Learning-and-Intelligence-Production.md), [013](../papers/SI-CARO-013-Industrialization-of-Intelligence-Production.md)
- **Candidate contract:** Prior intermediate state and change → reusable subset or recomputation.
- **Qualification boundary / test:** Test invalidation and dependency tracking against full recomputation.

#### SI-UNIT-NODE — Per-Node Intelligence

- **Concept associations:** `SI-CONCEPT-NODE`, `SI-CONCEPT-IU`
- **Chapter localization:** [005](../papers/SI-CARO-005-Per-Node-and-Distributed-Intelligence.md)
- **Candidate contract:** Node context → local decisions or candidate updates.
- **Qualification boundary / test:** Minimum sufficient local intelligence; compare centralized alternatives.

#### SI-UNIT-LINK — Per-Link Intelligence

- **Concept associations:** `SI-CONCEPT-LINK`, `SI-CONCEPT-GLINK`
- **Chapter localization:** [018](../papers/SI-CARO-018-Per-Link-Intelligence-and-Growing-Interfaces.md), [019](../papers/SI-CARO-019-Structural-Unification-and-Specialization.md)
- **Candidate contract:** Endpoint structures and context → relation computation or transformation.
- **Qualification boundary / test:** Keep link role separate from mechanism; measure interface cost.

#### SI-UNIT-PATH — Per-Path Intelligence

- **Concept associations:** `SI-CONCEPT-PATH`, `SI-CONCEPT-CALLGRAPH`
- **Chapter localization:** [005](../papers/SI-CARO-005-Per-Node-and-Distributed-Intelligence.md), [018](../papers/SI-CARO-018-Per-Link-Intelligence-and-Growing-Interfaces.md)
- **Candidate contract:** Candidate paths and context → path selection or adaptation.
- **Qualification boundary / test:** Test path validity, alternatives and recovery.

#### SI-UNIT-GRAPH — Per-Graph Intelligence

- **Concept associations:** `SI-CONCEPT-GRAPH`, `SI-CONCEPT-CWSSI`
- **Chapter localization:** [005](../papers/SI-CARO-005-Per-Node-and-Distributed-Intelligence.md), [009](../papers/SI-CARO-009-Multi-Perspective-and-Scoring-Intelligence.md)
- **Candidate contract:** Graph and context → graph-level inference or scoring.
- **Qualification boundary / test:** Compare node-only and conventional graph baselines.

#### SI-STRUCT-GLINK — Generalized Intelligence Link

- **Concept associations:** `SI-CONCEPT-GLINK`, `SI-CONCEPT-SOS`
- **Chapter localization:** [018](../papers/SI-CARO-018-Per-Link-Intelligence-and-Growing-Interfaces.md), [019](../papers/SI-CARO-019-Structural-Unification-and-Specialization.md)
- **Candidate contract:** Input structure and context → output structure via declared operation.
- **Qualification boundary / test:** Folded role may encapsulate a graph; topology change is not inherent in standard Transformers.

#### SI-METHOD-INTERFACE — Growing interface adaptation

- **Concept associations:** `SI-CONCEPT-INTERFACE`, `SI-CONCEPT-CEFI`
- **Chapter localization:** [017](../papers/SI-CARO-017-Co-Evolutionary-Familiarity-Intelligence.md), [018](../papers/SI-CARO-018-Per-Link-Intelligence-and-Growing-Interfaces.md)
- **Candidate contract:** Interaction traces and compatibility residuals → interface revision candidate.
- **Qualification boundary / test:** Test replacement, backward compatibility and rollback.

#### SI-METHOD-RECOVERY — Calling path functional recovery

- **Concept associations:** `SI-CONCEPT-CALLGRAPH`, `SI-CONCEPT-NCII`
- **Chapter localization:** [017](../papers/SI-CARO-017-Co-Evolutionary-Familiarity-Intelligence.md), [018](../papers/SI-CARO-018-Per-Link-Intelligence-and-Growing-Interfaces.md)
- **Candidate contract:** Failed unit and residual → alternative qualified path candidate.
- **Qualification boundary / test:** Test recovery under controlled faults; no automatic permission to execute.

### 3.4. Method production and qualification

#### SI-METHOD-ML — Growing Method Learning

- **Concept associations:** `SI-CONCEPT-ML`, `SI-CONCEPT-PRODUCTION`
- **Chapter localization:** [008](../papers/SI-CARO-008-Method-Learning-and-Intelligence-Production.md), [011](../papers/SI-CARO-011-Evolutionary-and-Recursive-Intelligence.md), [024](../papers/SI-CARO-024-Strategic-Transitions-of-Intelligence.md)
- **Candidate contract:** Problem and residual → candidate methods, tests and retained assets.
- **Qualification boundary / test:** Compare fixed methods and fresh generation; retain negative outcomes.

#### SI-METHOD-PRIMITIVE — Intelligence primitive composition

- **Concept associations:** `SI-CONCEPT-PRIMITIVE`, `SI-CONCEPT-FIU`
- **Chapter localization:** [007](../papers/SI-CARO-007-Fundamental-Intelligence-Primitives.md), [008](../papers/SI-CARO-008-Method-Learning-and-Intelligence-Production.md)
- **Candidate contract:** Qualified primitive contracts → candidate composite method.
- **Qualification boundary / test:** Composition can invalidate individual guarantees; test composite behavior.

#### SI-METHOD-RULE — Growing rule learning

- **Concept associations:** `SI-CONCEPT-ML`, `SI-CONCEPT-TWC`
- **Chapter localization:** [007](../papers/SI-CARO-007-Fundamental-Intelligence-Primitives.md), [008](../papers/SI-CARO-008-Method-Learning-and-Intelligence-Production.md)
- **Candidate contract:** Observations and counterexamples → candidate rules.
- **Qualification boundary / test:** Compare symbolic and statistical baselines; distinguish implication from association.

#### SI-METHOD-IMITATION — Imitation-based method transfer

- **Concept associations:** `SI-CONCEPT-ML`, `SI-CONCEPT-NCII`
- **Chapter localization:** [007](../papers/SI-CARO-007-Fundamental-Intelligence-Primitives.md), [012](../papers/SI-CARO-012-Organization-Transfer-and-Inheritance.md)
- **Candidate contract:** Source behavior and target context → candidate transferred method.
- **Qualification boundary / test:** Test against target-only learning; avoid copying unsupported assumptions.

#### SI-METHOD-DGML — Counterexample-driven iterative localization

- **Concept associations:** `SI-CONCEPT-ML`, `SI-CONCEPT-RESIDUAL`
- **Chapter localization:** [008](../papers/SI-CARO-008-Method-Learning-and-Intelligence-Production.md), [010](../papers/SI-CARO-010-Residual-Inheritance-and-Proliferation.md)
- **Candidate contract:** Failed prediction or method → localized residual and revision proposal.
- **Qualification boundary / test:** Compare global retraining and local repair under matched resources.

#### SI-PRINCIPLE-DPQ — Decoupling and Progressive Qualification

- **Concept associations:** `SI-CONCEPT-DPQ`, `SI-CONCEPT-QUAL`
- **Chapter localization:** [016](../papers/SI-CARO-016-Decoupling-and-Progressive-Qualification.md), [022](../papers/SI-CARO-022-Decoupled-Responsibilities-and-Co-Evolution.md)
- **Candidate contract:** Candidate method and evidence → staged qualification workflow.
- **Qualification boundary / test:** Separate proposal, implementation and independent qualification; no automatic promotion.

#### SI-METHOD-CDE — CDE Publication Gate

- **Concept associations:** `SI-CONCEPT-CDE`, `SI-CONCEPT-QUAL`
- **Chapter localization:** [008](../papers/SI-CARO-008-Method-Learning-and-Intelligence-Production.md), [016](../papers/SI-CARO-016-Decoupling-and-Progressive-Qualification.md)
- **Candidate contract:** Candidate asset and independent evidence → promote, reject or defer.
- **Qualification boundary / test:** Record scope, version, evidence and rollback; publication is not operational permission.

#### SI-METHOD-PROLIFERATION — Controlled method proliferation

- **Concept associations:** `SI-CONCEPT-PROLIFERATION`, `SI-CONCEPT-ML`
- **Chapter localization:** [010](../papers/SI-CARO-010-Residual-Inheritance-and-Proliferation.md), [011](../papers/SI-CARO-011-Evolutionary-and-Recursive-Intelligence.md)
- **Candidate contract:** Seed methods and residuals → bounded candidate family.
- **Qualification boundary / test:** Measure qualified yield, redundancy and resource cost, not candidate count.

#### SI-METHOD-RDI — Residual and Directional Intelligence

- **Concept associations:** `SI-CONCEPT-RDI`, `SI-CONCEPT-RESIDUAL`
- **Chapter localization:** [010](../papers/SI-CARO-010-Residual-Inheritance-and-Proliferation.md), [015](../papers/SI-CARO-015-In-Situ-Computing-and-Asset-Inheritance.md), [029](../papers/SI-CARO-029-Integrated-Research-Systems.md)
- **Candidate contract:** Observation, expectation and context → residual and candidate direction.
- **Qualification boundary / test:** Direction is a hypothesis, not causal attribution; test against residual-only baselines.

#### SI-METHOD-NCII — Node CCC Intelligence Inheritance

- **Concept associations:** `SI-CONCEPT-NCII`, `SI-CONCEPT-WEAK`
- **Chapter localization:** [010](../papers/SI-CARO-010-Residual-Inheritance-and-Proliferation.md), [012](../papers/SI-CARO-012-Organization-Transfer-and-Inheritance.md)
- **Candidate contract:** Source asset, target and weak evidence → partial, complete or conditional inheritance proposal.
- **Qualification boundary / test:** Require target qualification; track negative transfer and low-cost exclusion.

#### SI-METHOD-GAPS — Gaps Cantilever Engineering

- **Concept associations:** `SI-CONCEPT-GAPS`, `SI-CONCEPT-NCII`
- **Chapter localization:** [010](../papers/SI-CARO-010-Residual-Inheritance-and-Proliferation.md), [012](../papers/SI-CARO-012-Organization-Transfer-and-Inheritance.md)
- **Candidate contract:** Evidence gap and candidate supports → prioritized support experiments.
- **Qualification boundary / test:** Analogy is not proof; measure information gain and false support.

#### SI-METHOD-EVOLUTION — Recursive method-production learning

- **Concept associations:** `SI-CONCEPT-EVOLUTION`, `SI-CONCEPT-EFI`, `SI-CONCEPT-ML`
- **Chapter localization:** [011](../papers/SI-CARO-011-Evolutionary-and-Recursive-Intelligence.md), [024](../papers/SI-CARO-024-Strategic-Transitions-of-Intelligence.md)
- **Candidate contract:** Production traces and qualified outcomes → revised production method.
- **Qualification boundary / test:** Use held-out longitudinal tests; bound recursion and detect degeneration.

### 3.5. Collective learning and integration

#### SI-METHOD-CEFI — Co-evolutionary familiarity learning

- **Concept associations:** `SI-CONCEPT-CEFI`, `SI-CONCEPT-COLLECTIVE`
- **Chapter localization:** [017](../papers/SI-CARO-017-Co-Evolutionary-Familiarity-Intelligence.md), [021](../papers/SI-CARO-021-Complementarity-and-Co-Evolutionary-Capital.md)
- **Candidate contract:** Shared interaction history → coordination or adaptation candidates.
- **Qualification boundary / test:** Compare independent and joint learning with matched budgets.

#### SI-STRUCT-CAPITAL — Co-evolutionary capital record

- **Concept associations:** `SI-CONCEPT-CAPITAL`, `SI-CONCEPT-LINEAGE`
- **Chapter localization:** [021](../papers/SI-CARO-021-Complementarity-and-Co-Evolutionary-Capital.md)
- **Candidate contract:** Retained node, link, path and shared assets → traceable capital inventory.
- **Qualification boundary / test:** Distinguish accumulated assets from demonstrated capability.

#### SI-PRINCIPLE-OCE — Open Co-Evolution

- **Concept associations:** `SI-CONCEPT-OCE`, `SI-CONCEPT-COLLECTIVE`
- **Chapter localization:** [014](../papers/SI-CARO-014-Open-Collective-Intelligence-Ecology.md), [022](../papers/SI-CARO-022-Decoupled-Responsibilities-and-Co-Evolution.md)
- **Candidate contract:** Independent assets and shared contracts → collaboration and conditional inheritance policy.
- **Qualification boundary / test:** Test portability and replacement; avoid ecosystem lock-in.

#### SI-PRINCIPLE-DCE — Decoupled Responsibilities and Co-Evolving Intelligence

- **Concept associations:** `SI-CONCEPT-DCE`, `SI-CONCEPT-DPQ`
- **Chapter localization:** [022](../papers/SI-CARO-022-Decoupled-Responsibilities-and-Co-Evolution.md)
- **Candidate contract:** Responsibility and authority contracts → independently qualified collaboration.
- **Qualification boundary / test:** Shared learning does not imply shared decision authority.

#### SI-METHOD-DISTILL — Bidirectional LLM-SI distillation

- **Concept associations:** `SI-CONCEPT-DISTILL`, `SI-CONCEPT-LLMSI`
- **Chapter localization:** [006](../papers/SI-CARO-006-LLM-SI-Co-Development.md), [012](../papers/SI-CARO-012-Organization-Transfer-and-Inheritance.md)
- **Candidate contract:** Model outputs and explicit assets → candidate distilled methods or model improvements.
- **Qualification boundary / test:** Test independently; do not infer hidden mechanisms from generated explanations.

#### SI-METHOD-BASEGUEST — Base-Guest distillation

- **Concept associations:** `SI-CONCEPT-DISTILL`, `SI-CONCEPT-OCE`
- **Chapter localization:** [006](../papers/SI-CARO-006-LLM-SI-Co-Development.md), [014](../papers/SI-CARO-014-Open-Collective-Intelligence-Ecology.md)
- **Candidate contract:** Base and guest capabilities → bounded transfer candidate.
- **Qualification boundary / test:** Preserve independent evaluation and source provenance.

#### SI-METHOD-SISQL — SI-SQL in-situ hybrid computation

- **Concept associations:** `SI-CONCEPT-SISQL`, `SI-CONCEPT-INSITU`
- **Chapter localization:** [015](../papers/SI-CARO-015-In-Situ-Computing-and-Asset-Inheritance.md), [029](../papers/SI-CARO-029-Integrated-Research-Systems.md)
- **Candidate contract:** Data-local query and intelligence contract → result and residual.
- **Qualification boundary / test:** Compare native SQL and external computation; respect data and execution permissions.

#### SI-METHOD-REINFORCE — Structural Intelligence Reinforcement Loop

- **Concept associations:** `SI-CONCEPT-REINFORCE`, `SI-CONCEPT-ML`
- **Chapter localization:** [020](../papers/SI-CARO-020-Systemic-Mutual-Reinforcement.md), [024](../papers/SI-CARO-024-Strategic-Transitions-of-Intelligence.md)
- **Candidate contract:** Organization, localization and execution traces → qualified structural growth.
- **Qualification boundary / test:** Measure interaction effects and total costs; no assumed positive reinforcement.

### 3.6. Research intelligence

#### SI-STRUCT-CLAIMS — Claims and Evidence Registry

- **Concept associations:** `SI-CONCEPT-EVIDENCE`, `SI-CONCEPT-UTN`
- **Chapter localization:** [025](../papers/SI-CARO-025-Pre-Research-and-Evidence-Maturity.md), [028](../papers/SI-CARO-028-Hypotheses-Baselines-and-MVP-Roadmap.md), [030](../papers/SI-CARO-030-SI-for-SI-Research.md)
- **Candidate contract:** Claim, scope, version and evidence → auditable record.
- **Qualification boundary / test:** Assign E0–E5 to claims, not repositories; negative evidence remains valuable.

#### SI-METHOD-HWM — Research high-water-mark recovery

- **Concept associations:** `SI-CONCEPT-HWM`, `SI-CONCEPT-RESEARCH`
- **Chapter localization:** [025](../papers/SI-CARO-025-Pre-Research-and-Evidence-Maturity.md), [030](../papers/SI-CARO-030-SI-for-SI-Research.md)
- **Candidate contract:** Research question and archive → sourced synthesis and unresolved gaps.
- **Qualification boundary / test:** Evaluate source fidelity and omission; distinguish understanding from evidence.

#### SI-UNIT-MESSENGER — AI Messenger

- **Concept associations:** `SI-CONCEPT-MESSENGER`, `SI-CONCEPT-RESEARCH`
- **Chapter localization:** [030](../papers/SI-CARO-030-SI-for-SI-Research.md)
- **Candidate contract:** Reader question and research assets → contextual explanation with provenance.
- **Qualification boundary / test:** Do not substitute model recollection for source evidence.

#### SI-METHOD-RELAY — Open research Relay workflow

- **Concept associations:** `SI-CONCEPT-RELAY`, `SI-CONCEPT-OCE`
- **Chapter localization:** [014](../papers/SI-CARO-014-Open-Collective-Intelligence-Ecology.md), [030](../papers/SI-CARO-030-SI-for-SI-Research.md)
- **Candidate contract:** Residual and contribution → reviewable research increment.
- **Qualification boundary / test:** Record attribution, license and independent review; preserve dissent.

#### SI-METHOD-SIRESEARCH — SI for SI Research loop

- **Concept associations:** `SI-CONCEPT-RESEARCH`, `SI-CONCEPT-REINFORCE`
- **Chapter localization:** [030](../papers/SI-CARO-030-SI-for-SI-Research.md)
- **Candidate contract:** Research question, assets and evidence → qualified research increment and method revision.
- **Qualification boundary / test:** Compare hybrid retrieval plus LLM; prevent circular self-validation.

## 4. Composition and inheritance contract

A candidate composition must resolve the asset ID and version, match input and output semantics under a declared perspective, check constraints and resource budgets, and preserve provenance. A proposed Calling Graph can use a method or unit only within its declared applicability; execution authorization must be checked separately. A new composition requires its own evidence even when every component has previously been qualified. NCII may propose reuse of a subset of a method or contract, but target-specific tests determine whether the inheritance is useful.

For example, a research retrieval flow may compose `SI-STRUCT-UTN`, `SI-METHOD-2PHASE`, `SI-METHOD-HWM` and `SI-STRUCT-CLAIMS` inside a candidate `SI-UNIT-FIU`. A failed retrieval may be investigated using `SI-METHOD-RDI` and a candidate repair generated using `SI-METHOD-ML`. Promotion requires `SI-METHOD-CDE` under `SI-PRINCIPLE-DPQ`. This is an illustrative composition, not a tested implementation.

## 5. Machine-readable expansion

Future records should support the following fields. Null means unknown or not yet supplied; an empty list means no entries have been registered, not proof of absence.

```json
{
  "id": "SI-METHOD-MES",
  "preferred_name": "Mountain-Echo Search",
  "asset_type": "method",
  "concept_ids": ["SI-CONCEPT-MES", "SI-CONCEPT-LOCALIZATION"],
  "registry_version": "0.1.0",
  "implementation_version": null,
  "status": "candidate",
  "chapter_ids": ["SI-CARO-004", "SI-CARO-020"],
  "source_refs": [],
  "perspective_ids": [],
  "mechanism": null,
  "contract_ref": null,
  "dependencies": [],
  "claim_ids": [],
  "evidence_refs": [],
  "supersedes": null,
  "license_scope": null,
  "operational_authorization": null
}
```

This example is a proposed interchange record, not an API specification. The future machine-readable registry should distinguish navigation associations from typed relations such as `realizes`, `composes`, `depends_on`, `candidate_inheritance_from`, and `supersedes`. Every asserted relation needs provenance and scope; no transitive inheritance is assumed.

## 6. Maintenance and qualification

1. Resolve candidate duplicates and aliases before minting new IDs. Preserve deprecated IDs and record redirects or split/merge lineage.
2. Link original papers, specifications, code versions and licenses when verified. Never fabricate DOI identifiers or infer implementation maturity from a title.
3. Define minimal executable contracts and compare with mature external alternatives. Use the E0–E5 framework at claim level, including negative findings.
4. Maintain independent qualification, resource budgets, compatibility tests and rollback paths for growing assets.
5. Register residuals and unresolved definitions as research openings rather than filling them with conjectural canonical meanings. DBM, MTE and historical primitive names require source-specific review before computational contracts are assigned.
6. Accept open Relay contributions with provenance and review. Retain disagreement and competing mechanisms rather than enforcing premature unification.

## 7. Companion registry navigation

- [Core concepts](SI-CORE-CONCEPTS-REGISTRY.md): conceptual identity and boundaries.
- [DOI research map](SI-DOI-RESEARCH-MAP.md): planned source-level localization.
- [Mutual reinforcement matrix](SI-MUTUAL-REINFORCEMENT-MATRIX.md): planned directional interaction hypotheses.
- [Terminology and aliases](SI-TERMINOLOGY-AND-ALIASES.md): planned semantic alignment.
- [Machine-readable research assets](SI-RESEARCH-ASSETS.json): planned structured interchange.

The companion links other than the core concepts registry are prospective in this edition. Source repository definitions take precedence over these working summaries. No executable code, benchmark results or verified implementation inventory is supplied by this document.

> Register the mechanism, declare its contract, qualify its behavior, and preserve its capacity to evolve.
