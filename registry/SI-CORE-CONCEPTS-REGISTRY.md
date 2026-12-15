# SI Core Concepts Registry

**Registry:** SI-CARO / UTN foundational concept layer  
**Version:** v0.1.0 — initial candidate registry  
**Status:** Editorial research organization; not a validated ontology or executable registry  
**Scope:** SI-CARO core papers 001–030

## 1. Purpose

This registry gives recurring Structural Intelligence concepts stable candidate identifiers, preferred labels, working meanings, research boundaries and chapter-level localization. It is an initial application of Universal Type and Name (UTN) to SI research itself. Its purpose is not to freeze the research vocabulary but to make its evolution traceable. A glossary explains terms; a registry additionally enables identity resolution, relation discovery, versioned inheritance and qualification. A concept may be useful before its computational realization is mature. Registration never promotes a hypothesis to an established result.

## 2. Registry contract

Each record below contains a candidate identifier, preferred label, working meaning, boundary, SI-CARO chapter references and related concept identifiers. The namespace `SI-CONCEPT-` identifies conceptual records, not the implementations that may realize them. A later structure, method, unit or principle registry may assign separate typed asset identifiers such as `SI-STRUCT-DT`, `SI-METHOD-MES`, `SI-UNIT-FIU`, `SI-METHOD-NCII`, `SI-PRINCIPLE-DPQ` and `SI-PRINCIPLE-OCE`. Those are cross-layer identity candidates, not aliases that erase the distinction between a concept and its realization.

For machine-readable expansion, each record should additionally support `version`, `aliases`, `source_refs`, `perspective_ids`, `claim_ids`, `evidence_refs`, `relations`, `status`, `supersedes`, `review_notes` and `license_scope`. Unknown values remain null rather than being inferred. All entries in this edition have editorial status **candidate**; chapter references are conceptual provenance, not empirical evidence. Evidence grades belong to individual claims and versions.

## 3. Foundational axes

| Axis | Entry points | Research objective |
|---|---|---|
| Structural Computation | CCC, METRIC, DT, LOCALIZATION, NODE | Make intelligence computable under declared views. |
| Intelligence Organization | UTN, IDENTITY, PERSPECTIVE, INTERFACE, CALLGRAPH | Make intelligence organizable and interoperable. |
| Growing Intelligence | ML, RESIDUAL, NCII, FIU, EVOLUTION | Make intelligence growable through qualified learning. |

These are overlapping research perspectives, not exclusive taxonomy branches. Collective learning and open co-evolution connect all three axes.

## 4. Concept records

Related identifiers are navigation associations only; they do not yet assert typed causal, inheritance or equivalence relations. All meanings are working summaries subordinate to source-specific definitions.

### SI-CONCEPT-SI — Structural Intelligence

- **Working meaning:** Research program for computing, organizing, producing and evolving intelligence through explicit structures and qualified mechanisms.
- **Boundary:** Not a demonstrated universal intelligence architecture.
- **Chapter localization:** [001](../papers/SI-CARO-001-Expanding-Digital-Computing-Benchmarks.md), [020](../papers/SI-CARO-020-Systemic-Mutual-Reinforcement.md), [024](../papers/SI-CARO-024-Strategic-Transitions-of-Intelligence.md), [030](../papers/SI-CARO-030-SI-for-SI-Research.md)
- **Related concepts:** `SI-CONCEPT-CCC`, `SI-CONCEPT-UTN`, `SI-CONCEPT-ML`

### SI-CONCEPT-DBM — DBM

- **Working meaning:** Existing SI research designation associated with expanding digital computing benchmarks and biomimetic research.
- **Boundary:** Canonical expansion and source definition require confirmation; no biological equivalence is asserted.
- **Chapter localization:** [001](../papers/SI-CARO-001-Expanding-Digital-Computing-Benchmarks.md)
- **Related concepts:** `SI-CONCEPT-MTE`

### SI-CONCEPT-MTE — MTE

- **Working meaning:** Existing SI research designation associated with cross-substrate intelligence research and evolutionary pathways.
- **Boundary:** Preserve source-specific meaning; canonical expansion requires confirmation.
- **Chapter localization:** [001](../papers/SI-CARO-001-Expanding-Digital-Computing-Benchmarks.md), [007](../papers/SI-CARO-007-Fundamental-Intelligence-Primitives.md), [011](../papers/SI-CARO-011-Evolutionary-and-Recursive-Intelligence.md)
- **Related concepts:** `SI-CONCEPT-DBM`, `SI-CONCEPT-EVOLUTION`

### SI-CONCEPT-METRIC — Metric-Space-Based Computation

- **Working meaning:** Computing through distance, similarity and neighborhoods under declared representations.
- **Boundary:** A general similarity score need not satisfy metric axioms; proximity is not causation.
- **Chapter localization:** [002](../papers/SI-CARO-002-Metric-Space-and-CCC-Intelligence.md), [004](../papers/SI-CARO-004-Multi-Channel-Localization-Intelligence.md)
- **Related concepts:** `SI-CONCEPT-CCC`, `SI-CONCEPT-PERSPECTIVE`

### SI-CONCEPT-CCC — CCC

- **Working meaning:** Structured computational representation used for comparison, localization and candidate generation under a declared perspective.
- **Boundary:** Preserve canonical source definition; not every representation is a metric or sufficient evidence.
- **Chapter localization:** [002](../papers/SI-CARO-002-Metric-Space-and-CCC-Intelligence.md), [004](../papers/SI-CARO-004-Multi-Channel-Localization-Intelligence.md), [007](../papers/SI-CARO-007-Fundamental-Intelligence-Primitives.md)
- **Related concepts:** `SI-CONCEPT-METRIC`, `SI-CONCEPT-TWC`, `SI-CONCEPT-UTN`

### SI-CONCEPT-TWC — Two-Ways CCC

- **Working meaning:** Forward characterization and reverse generation or retrieval of candidates satisfying CCC conditions, potentially including Boolean combinations.
- **Boundary:** Reverse candidates require qualification; inversion need not be unique or feasible.
- **Chapter localization:** [002](../papers/SI-CARO-002-Metric-Space-and-CCC-Intelligence.md), [007](../papers/SI-CARO-007-Fundamental-Intelligence-Primitives.md), [010](../papers/SI-CARO-010-Residual-Inheritance-and-Proliferation.md), [027](../papers/SI-CARO-027-Task-Graph-and-Task-Intelligence.md)
- **Related concepts:** `SI-CONCEPT-CCC`, `SI-CONCEPT-QUAL`

### SI-CONCEPT-UTN — Universal Type and Name

- **Working meaning:** Growing identity, type, naming and organizational infrastructure for intelligence assets.
- **Boundary:** Universal organizational capacity does not imply a single universal taxonomy.
- **Chapter localization:** [003](../papers/SI-CARO-003-UTN-and-Growing-Intelligence-Organization.md), [012](../papers/SI-CARO-012-Organization-Transfer-and-Inheritance.md), [030](../papers/SI-CARO-030-SI-for-SI-Research.md)
- **Related concepts:** `SI-CONCEPT-IDENTITY`, `SI-CONCEPT-PERSPECTIVE`, `SI-CONCEPT-LINEAGE`

### SI-CONCEPT-IDENTITY — Persistent Asset Identity

- **Working meaning:** Stable reference to an asset across aliases, versions and contextual roles.
- **Boundary:** Identity is not equivalence of behavior or permission to substitute versions.
- **Chapter localization:** [003](../papers/SI-CARO-003-UTN-and-Growing-Intelligence-Organization.md), [012](../papers/SI-CARO-012-Organization-Transfer-and-Inheritance.md), [019](../papers/SI-CARO-019-Structural-Unification-and-Specialization.md)
- **Related concepts:** `SI-CONCEPT-UTN`, `SI-CONCEPT-LINEAGE`

### SI-CONCEPT-PERSPECTIVE — Perspective

- **Working meaning:** Declared view determining relevant attributes, comparisons and interpretation, organized through Subject-SOS role trees where applicable.
- **Boundary:** Candidate perspectives need qualification; do not substitute generic attribute trees for canonical role trees.
- **Chapter localization:** [002](../papers/SI-CARO-002-Metric-Space-and-CCC-Intelligence.md), [009](../papers/SI-CARO-009-Multi-Perspective-and-Scoring-Intelligence.md), [019](../papers/SI-CARO-019-Structural-Unification-and-Specialization.md)
- **Related concepts:** `SI-CONCEPT-CCC`, `SI-CONCEPT-CONTROL`, `SI-CONCEPT-SOS`

### SI-CONCEPT-SOS — Subject-Operation-Subject (SOS)

- **Working meaning:** Structural relation in which an operation relates or transforms subjects, interpreted under a declared view.
- **Boundary:** Role assignment is contextual; exact source terminology should be checked before formal standardization.
- **Chapter localization:** [009](../papers/SI-CARO-009-Multi-Perspective-and-Scoring-Intelligence.md), [019](../papers/SI-CARO-019-Structural-Unification-and-Specialization.md)
- **Related concepts:** `SI-CONCEPT-PERSPECTIVE`, `SI-CONCEPT-LINK`

### SI-CONCEPT-DT — Differential Tree

- **Working meaning:** Multi-granularity organization of differences supporting localization and incremental growth.
- **Boundary:** Not necessarily a balanced search tree or optimal partition.
- **Chapter localization:** [004](../papers/SI-CARO-004-Multi-Channel-Localization-Intelligence.md), [010](../papers/SI-CARO-010-Residual-Inheritance-and-Proliferation.md)
- **Related concepts:** `SI-CONCEPT-LOCALIZATION`, `SI-CONCEPT-RESIDUAL`

### SI-CONCEPT-LOCALIZATION — Localization Intelligence

- **Working meaning:** Selection of relevant regions, assets, methods or evidence under a query and budget.
- **Boundary:** Retrieval relevance is not qualification; missed candidates remain possible.
- **Chapter localization:** [004](../papers/SI-CARO-004-Multi-Channel-Localization-Intelligence.md), [008](../papers/SI-CARO-008-Method-Learning-and-Intelligence-Production.md), [030](../papers/SI-CARO-030-SI-for-SI-Research.md)
- **Related concepts:** `SI-CONCEPT-DT`, `SI-CONCEPT-MES`, `SI-CONCEPT-CCC`

### SI-CONCEPT-MES — Mountain-Echo Search

- **Working meaning:** Calling, echoing and grouping mechanism for distributed evidence discovery and localization.
- **Boundary:** Echoes are evidence candidates, not independent votes by default.
- **Chapter localization:** [004](../papers/SI-CARO-004-Multi-Channel-Localization-Intelligence.md), [020](../papers/SI-CARO-020-Systemic-Mutual-Reinforcement.md)
- **Related concepts:** `SI-CONCEPT-LOCALIZATION`, `SI-CONCEPT-WEAK`

### SI-CONCEPT-ENCODING — CCC and Word Encoding

- **Working meaning:** Representation mappings supporting retrieval and comparison across computational and language spaces.
- **Boundary:** Compression and folding may lose task-relevant distinctions.
- **Chapter localization:** [002](../papers/SI-CARO-002-Metric-Space-and-CCC-Intelligence.md), [004](../papers/SI-CARO-004-Multi-Channel-Localization-Intelligence.md), [006](../papers/SI-CARO-006-LLM-SI-Co-Development.md)
- **Related concepts:** `SI-CONCEPT-CCC`, `SI-CONCEPT-LOCALIZATION`

### SI-CONCEPT-NODE — Per-Node Intelligence

- **Working meaning:** Intelligence attached to a node for local computation, selection, learning or adaptation.
- **Boundary:** Local optimization need not improve system behavior.
- **Chapter localization:** [005](../papers/SI-CARO-005-Per-Node-and-Distributed-Intelligence.md), [018](../papers/SI-CARO-018-Per-Link-Intelligence-and-Growing-Interfaces.md)
- **Related concepts:** `SI-CONCEPT-LINK`, `SI-CONCEPT-GRAPH`

### SI-CONCEPT-LINK — Per-Link Intelligence

- **Working meaning:** Intelligence associated with a relation or transformation, including adaptive interaction.
- **Boundary:** Not every link learns; external role differs from internal mechanism.
- **Chapter localization:** [018](../papers/SI-CARO-018-Per-Link-Intelligence-and-Growing-Interfaces.md), [019](../papers/SI-CARO-019-Structural-Unification-and-Specialization.md)
- **Related concepts:** `SI-CONCEPT-NODE`, `SI-CONCEPT-INTERFACE`, `SI-CONCEPT-GLINK`

### SI-CONCEPT-PATH — Per-Path Intelligence

- **Working meaning:** Intelligence in selecting, organizing, executing or learning a sequence of calls or relations.
- **Boundary:** Path success is conditional on context and component compatibility.
- **Chapter localization:** [005](../papers/SI-CARO-005-Per-Node-and-Distributed-Intelligence.md), [008](../papers/SI-CARO-008-Method-Learning-and-Intelligence-Production.md), [018](../papers/SI-CARO-018-Per-Link-Intelligence-and-Growing-Interfaces.md)
- **Related concepts:** `SI-CONCEPT-CALLGRAPH`, `SI-CONCEPT-FIU`

### SI-CONCEPT-GRAPH — Per-Graph Intelligence

- **Working meaning:** Intelligence associated with whole-structure organization, coordination or scoring.
- **Boundary:** Not reducible by assumption to independent node scores.
- **Chapter localization:** [005](../papers/SI-CARO-005-Per-Node-and-Distributed-Intelligence.md), [009](../papers/SI-CARO-009-Multi-Perspective-and-Scoring-Intelligence.md), [019](../papers/SI-CARO-019-Structural-Unification-and-Specialization.md)
- **Related concepts:** `SI-CONCEPT-NODE`, `SI-CONCEPT-LINK`, `SI-CONCEPT-CWSSI`

### SI-CONCEPT-GLINK — Generalized Intelligence Link

- **Working meaning:** Structural operation role that can encapsulate complex computation, an IU, or an internal graph.
- **Boundary:** Not synonymous with Transformer or an ordinary binary edge.
- **Chapter localization:** [019](../papers/SI-CARO-019-Structural-Unification-and-Specialization.md)
- **Related concepts:** `SI-CONCEPT-LINK`, `SI-CONCEPT-SOS`, `SI-CONCEPT-TRANSFORMER`

### SI-CONCEPT-TRANSFORMER — Transformer

- **Working meaning:** Attention-based computational architecture; may be represented as a generalized link at an external structural granularity.
- **Boundary:** Standard Transformer does not automatically generate topology or implement SI mechanisms.
- **Chapter localization:** [009](../papers/SI-CARO-009-Multi-Perspective-and-Scoring-Intelligence.md), [019](../papers/SI-CARO-019-Structural-Unification-and-Specialization.md), [023](../papers/SI-CARO-023-Comparative-Computing-and-AI-Paradigms.md)
- **Related concepts:** `SI-CONCEPT-GLINK`, `SI-CONCEPT-CWSSI`

### SI-CONCEPT-IU — Intelligence Unit

- **Working meaning:** Identifiable unit of computational or intelligent capability with a declared contract.
- **Boundary:** Unit granularity is contextual, not necessarily a process or autonomous agent.
- **Chapter localization:** [005](../papers/SI-CARO-005-Per-Node-and-Distributed-Intelligence.md), [008](../papers/SI-CARO-008-Method-Learning-and-Intelligence-Production.md), [019](../papers/SI-CARO-019-Structural-Unification-and-Specialization.md)
- **Related concepts:** `SI-CONCEPT-FIU`, `SI-CONCEPT-UTN`

### SI-CONCEPT-FIU — Flow Intelligence Unit

- **Working meaning:** Composable flow-oriented intelligence unit with execution and method-production research dimensions.
- **Boundary:** A workflow is not automatically a learning FIU; mother-child generation requires evidence.
- **Chapter localization:** [008](../papers/SI-CARO-008-Method-Learning-and-Intelligence-Production.md), [013](../papers/SI-CARO-013-Industrialization-of-Intelligence-Production.md), [027](../papers/SI-CARO-027-Task-Graph-and-Task-Intelligence.md)
- **Related concepts:** `SI-CONCEPT-IU`, `SI-CONCEPT-ML`, `SI-CONCEPT-LINEAGE`

### SI-CONCEPT-CALLGRAPH — Calling Graph

- **Working meaning:** Organization of intelligence invocations and their dependencies.
- **Boundary:** Distinct from task intent and concrete action realization.
- **Chapter localization:** [005](../papers/SI-CARO-005-Per-Node-and-Distributed-Intelligence.md), [008](../papers/SI-CARO-008-Method-Learning-and-Intelligence-Production.md), [027](../papers/SI-CARO-027-Task-Graph-and-Task-Intelligence.md)
- **Related concepts:** `SI-CONCEPT-PATH`, `SI-CONCEPT-TASKGRAPH`, `SI-CONCEPT-ACTIONGRAPH`

### SI-CONCEPT-PRIMITIVE — Intelligence Primitive

- **Working meaning:** Reusable elementary intelligence operation or method component at a declared granularity.
- **Boundary:** Elementary is relative; composition does not guarantee correctness.
- **Chapter localization:** [007](../papers/SI-CARO-007-Fundamental-Intelligence-Primitives.md), [008](../papers/SI-CARO-008-Method-Learning-and-Intelligence-Production.md)
- **Related concepts:** `SI-CONCEPT-IU`, `SI-CONCEPT-ML`

### SI-CONCEPT-ML — Method Learning

- **Working meaning:** Learning to generate, select, qualify, adapt and retain reusable methods.
- **Boundary:** Parameter learning can contribute; generated methods are not automatically qualified.
- **Chapter localization:** [008](../papers/SI-CARO-008-Method-Learning-and-Intelligence-Production.md), [011](../papers/SI-CARO-011-Evolutionary-and-Recursive-Intelligence.md), [024](../papers/SI-CARO-024-Strategic-Transitions-of-Intelligence.md)
- **Related concepts:** `SI-CONCEPT-FIU`, `SI-CONCEPT-DPQ`, `SI-CONCEPT-PROLIFERATION`

### SI-CONCEPT-PRODUCTION — Intelligence Production

- **Working meaning:** Organized generation and qualification of reusable intelligence assets.
- **Boundary:** Output volume is not qualified production capability.
- **Chapter localization:** [008](../papers/SI-CARO-008-Method-Learning-and-Intelligence-Production.md), [013](../papers/SI-CARO-013-Industrialization-of-Intelligence-Production.md), [024](../papers/SI-CARO-024-Strategic-Transitions-of-Intelligence.md)
- **Related concepts:** `SI-CONCEPT-ML`, `SI-CONCEPT-DPQ`, `SI-CONCEPT-FIU`

### SI-CONCEPT-DPQ — Decoupling and Progressive Qualification

- **Working meaning:** Separation of responsibilities with staged evidence requirements and controlled promotion.
- **Boundary:** Exploration freedom does not grant execution authority.
- **Chapter localization:** [016](../papers/SI-CARO-016-Decoupling-and-Progressive-Qualification.md), [022](../papers/SI-CARO-022-Decoupled-Responsibilities-and-Co-Evolution.md)
- **Related concepts:** `SI-CONCEPT-QUAL`, `SI-CONCEPT-CDE`, `SI-CONCEPT-CONTROL`

### SI-CONCEPT-QUAL — Qualification

- **Working meaning:** Evidence-based determination of fitness for a declared use and scope.
- **Boundary:** Not universal correctness or operational authorization.
- **Chapter localization:** [016](../papers/SI-CARO-016-Decoupling-and-Progressive-Qualification.md), [025](../papers/SI-CARO-025-Pre-Research-and-Evidence-Maturity.md)
- **Related concepts:** `SI-CONCEPT-DPQ`, `SI-CONCEPT-EVIDENCE`, `SI-CONCEPT-CDE`

### SI-CONCEPT-CDE — CDE Publication Gate

- **Working meaning:** Controlled promotion boundary for candidate intelligence assets following qualification.
- **Boundary:** Source-specific CDE semantics must be preserved; publication is not proof of general validity.
- **Chapter localization:** [008](../papers/SI-CARO-008-Method-Learning-and-Intelligence-Production.md), [010](../papers/SI-CARO-010-Residual-Inheritance-and-Proliferation.md), [016](../papers/SI-CARO-016-Decoupling-and-Progressive-Qualification.md)
- **Related concepts:** `SI-CONCEPT-QUAL`, `SI-CONCEPT-LINEAGE`

### SI-CONCEPT-CONTROL — Multi-Control-Plane Intelligence

- **Working meaning:** Separation and coordination of settings, constraints, evidence, resources and decisions across control planes.
- **Boundary:** Plane taxonomy is context-dependent; avoid unnecessary control complexity.
- **Chapter localization:** [009](../papers/SI-CARO-009-Multi-Perspective-and-Scoring-Intelligence.md), [022](../papers/SI-CARO-022-Decoupled-Responsibilities-and-Co-Evolution.md)
- **Related concepts:** `SI-CONCEPT-PERSPECTIVE`, `SI-CONCEPT-SCORE`

### SI-CONCEPT-SCORE — Scoring Tree and Forest

- **Working meaning:** Hierarchical or multi-view aggregation of qualified scoring evidence.
- **Boundary:** Scores require calibration and dependence handling; not automatically probabilities.
- **Chapter localization:** [009](../papers/SI-CARO-009-Multi-Perspective-and-Scoring-Intelligence.md), [023](../papers/SI-CARO-023-Comparative-Computing-and-AI-Paradigms.md)
- **Related concepts:** `SI-CONCEPT-CONTROL`, `SI-CONCEPT-CWSSI`

### SI-CONCEPT-CWSSI — Contextual Whole-Structure Scoring Intelligence

- **Working meaning:** Context-sensitive assessment of a structure as a whole, including interactions among components.
- **Boundary:** Potential advantage over local scoring requires matched experiments.
- **Chapter localization:** [009](../papers/SI-CARO-009-Multi-Perspective-and-Scoring-Intelligence.md), [019](../papers/SI-CARO-019-Structural-Unification-and-Specialization.md), [028](../papers/SI-CARO-028-Hypotheses-Baselines-and-MVP-Roadmap.md)
- **Related concepts:** `SI-CONCEPT-GRAPH`, `SI-CONCEPT-SCORE`, `SI-CONCEPT-TRANSFORMER`

### SI-CONCEPT-RESIDUAL — Residual Intelligence

- **Working meaning:** Discovery, qualification and use of discrepancies between expected and observed behavior or evidence.
- **Boundary:** Residuals may reflect noise or measurement error rather than missing intelligence.
- **Chapter localization:** [010](../papers/SI-CARO-010-Residual-Inheritance-and-Proliferation.md), [026](../papers/SI-CARO-026-Limitations-Risks-and-Challenges.md), [030](../papers/SI-CARO-030-SI-for-SI-Research.md)
- **Related concepts:** `SI-CONCEPT-RDI`, `SI-CONCEPT-NCII`

### SI-CONCEPT-RDI — Residual and Directional Intelligence

- **Working meaning:** Localization of residuals and candidate directions for observation, adaptation or method improvement.
- **Boundary:** Direction is not proof of causal mechanism.
- **Chapter localization:** [010](../papers/SI-CARO-010-Residual-Inheritance-and-Proliferation.md), [015](../papers/SI-CARO-015-In-Situ-Computing-and-Asset-Inheritance.md), [029](../papers/SI-CARO-029-Integrated-Research-Systems.md)
- **Related concepts:** `SI-CONCEPT-RESIDUAL`, `SI-CONCEPT-LOCALIZATION`

### SI-CONCEPT-WEAK — Weak Evidence

- **Working meaning:** Evidence insufficient for final qualification but potentially useful for candidate generation or exclusion.
- **Boundary:** Must retain provenance, uncertainty and scope; accumulation need not imply independence.
- **Chapter localization:** [007](../papers/SI-CARO-007-Fundamental-Intelligence-Primitives.md), [010](../papers/SI-CARO-010-Residual-Inheritance-and-Proliferation.md), [016](../papers/SI-CARO-016-Decoupling-and-Progressive-Qualification.md)
- **Related concepts:** `SI-CONCEPT-NCII`, `SI-CONCEPT-QUAL`

### SI-CONCEPT-NCII — Node CCC Intelligence Inheritance

- **Working meaning:** Partial, complete or conditional inheritance of intelligence using structural evidence and qualified transfer.
- **Boundary:** Similarity alone does not authorize transfer; negative transfer must be tested.
- **Chapter localization:** [010](../papers/SI-CARO-010-Residual-Inheritance-and-Proliferation.md), [012](../papers/SI-CARO-012-Organization-Transfer-and-Inheritance.md), [030](../papers/SI-CARO-030-SI-for-SI-Research.md)
- **Related concepts:** `SI-CONCEPT-CCC`, `SI-CONCEPT-WEAK`, `SI-CONCEPT-RESIDUAL`

### SI-CONCEPT-GAPS — Gaps Cantilever Engineering

- **Working meaning:** Candidate approach to extending research into gaps using weak inheritance and active evidential support.
- **Boundary:** Analogy is not engineering proof; unsupported extensions remain candidates.
- **Chapter localization:** [010](../papers/SI-CARO-010-Residual-Inheritance-and-Proliferation.md), [026](../papers/SI-CARO-026-Limitations-Risks-and-Challenges.md)
- **Related concepts:** `SI-CONCEPT-NCII`, `SI-CONCEPT-WEAK`

### SI-CONCEPT-PROLIFERATION — Controlled Intelligence Proliferation

- **Working meaning:** Generation, branching, qualification and retention of intelligence variants under resource and evidence constraints.
- **Boundary:** Growth in asset count is not improvement.
- **Chapter localization:** [008](../papers/SI-CARO-008-Method-Learning-and-Intelligence-Production.md), [010](../papers/SI-CARO-010-Residual-Inheritance-and-Proliferation.md), [011](../papers/SI-CARO-011-Evolutionary-and-Recursive-Intelligence.md)
- **Related concepts:** `SI-CONCEPT-ML`, `SI-CONCEPT-QUAL`, `SI-CONCEPT-EVOLUTION`

### SI-CONCEPT-EVOLUTION — Evolutionary Intelligence

- **Working meaning:** Capability to change intelligence assets and their production or learning mechanisms over time.
- **Boundary:** Change is not necessarily beneficial; regression and rollback matter.
- **Chapter localization:** [011](../papers/SI-CARO-011-Evolutionary-and-Recursive-Intelligence.md), [024](../papers/SI-CARO-024-Strategic-Transitions-of-Intelligence.md)
- **Related concepts:** `SI-CONCEPT-ML`, `SI-CONCEPT-LINEAGE`, `SI-CONCEPT-EFI`

### SI-CONCEPT-EFI — Evolutionary Freedom of Intelligence

- **Working meaning:** Research direction concerning freedom to explore and evolve intelligence mechanisms and organization.
- **Boundary:** Freedom is bounded by qualification, resources and authorization; exact source naming to verify.
- **Chapter localization:** [011](../papers/SI-CARO-011-Evolutionary-and-Recursive-Intelligence.md), [024](../papers/SI-CARO-024-Strategic-Transitions-of-Intelligence.md)
- **Related concepts:** `SI-CONCEPT-EVOLUTION`, `SI-CONCEPT-DPQ`

### SI-CONCEPT-LINEAGE — Intelligence Lineage

- **Working meaning:** Versioned ancestry, derivation and inheritance relationships among assets.
- **Boundary:** Ancestry does not establish validity or ownership of all derived content.
- **Chapter localization:** [011](../papers/SI-CARO-011-Evolutionary-and-Recursive-Intelligence.md), [012](../papers/SI-CARO-012-Organization-Transfer-and-Inheritance.md), [013](../papers/SI-CARO-013-Industrialization-of-Intelligence-Production.md)
- **Related concepts:** `SI-CONCEPT-IDENTITY`, `SI-CONCEPT-NCII`, `SI-CONCEPT-FIU`

### SI-CONCEPT-COLLECTIVE — Collective Learning

- **Working meaning:** Learning distributed across units and actors, including interaction and shared experience.
- **Boundary:** Shared experience can amplify correlated errors.
- **Chapter localization:** [014](../papers/SI-CARO-014-Open-Collective-Intelligence-Ecology.md), [017](../papers/SI-CARO-017-Co-Evolutionary-Familiarity-Intelligence.md), [021](../papers/SI-CARO-021-Complementarity-and-Co-Evolutionary-Capital.md)
- **Related concepts:** `SI-CONCEPT-CEFI`, `SI-CONCEPT-CAPITAL`, `SI-CONCEPT-OCE`

### SI-CONCEPT-CEFI — Co-Evolutionary Familiarity Intelligence

- **Working meaning:** Accumulated ability of interacting units to understand, anticipate and adapt to one another.
- **Boundary:** Familiarity is not necessarily transferable or beneficial outside its context.
- **Chapter localization:** [017](../papers/SI-CARO-017-Co-Evolutionary-Familiarity-Intelligence.md), [021](../papers/SI-CARO-021-Complementarity-and-Co-Evolutionary-Capital.md), [022](../papers/SI-CARO-022-Decoupled-Responsibilities-and-Co-Evolution.md)
- **Related concepts:** `SI-CONCEPT-COLLECTIVE`, `SI-CONCEPT-INTERFACE`, `SI-CONCEPT-CAPITAL`

### SI-CONCEPT-CAPITAL — Co-Evolutionary Capital

- **Working meaning:** Retained assets arising from joint evolution, including contracts, shared experience and coordination methods.
- **Boundary:** Distinguish retained assets from current familiarity capability and measured performance.
- **Chapter localization:** [021](../papers/SI-CARO-021-Complementarity-and-Co-Evolutionary-Capital.md), [022](../papers/SI-CARO-022-Decoupled-Responsibilities-and-Co-Evolution.md)
- **Related concepts:** `SI-CONCEPT-CEFI`, `SI-CONCEPT-LINEAGE`

### SI-CONCEPT-INTERFACE — Growing Interface Intelligence

- **Working meaning:** Learning and evolution of interaction contracts, mappings and coordination methods.
- **Boundary:** Adaptation must preserve compatibility, authority and rollback boundaries.
- **Chapter localization:** [018](../papers/SI-CARO-018-Per-Link-Intelligence-and-Growing-Interfaces.md), [022](../papers/SI-CARO-022-Decoupled-Responsibilities-and-Co-Evolution.md)
- **Related concepts:** `SI-CONCEPT-LINK`, `SI-CONCEPT-CEFI`, `SI-CONCEPT-UTN`

### SI-CONCEPT-OCE — Open Co-Evolution

- **Working meaning:** Joint evolution with replaceability, contribution, independent qualification and conditional inheritance.
- **Boundary:** Openness does not mean unrestricted access or automatic trust.
- **Chapter localization:** [014](../papers/SI-CARO-014-Open-Collective-Intelligence-Ecology.md), [021](../papers/SI-CARO-021-Complementarity-and-Co-Evolutionary-Capital.md), [022](../papers/SI-CARO-022-Decoupled-Responsibilities-and-Co-Evolution.md)
- **Related concepts:** `SI-CONCEPT-COLLECTIVE`, `SI-CONCEPT-DPQ`

### SI-CONCEPT-DCE — Decoupled Responsibilities and Co-Evolving Intelligence

- **Working meaning:** Independent responsibilities and qualification combined with shared learning and adaptive coordination.
- **Boundary:** Neither maximal separation nor maximal coupling is assumed optimal.
- **Chapter localization:** [022](../papers/SI-CARO-022-Decoupled-Responsibilities-and-Co-Evolution.md)
- **Related concepts:** `SI-CONCEPT-DPQ`, `SI-CONCEPT-CEFI`, `SI-CONCEPT-OCE`

### SI-CONCEPT-INSITU — In-Situ Computing

- **Working meaning:** Embedding computation near existing data, semantics and operational assets where appropriate.
- **Boundary:** Locality does not guarantee lower cost or safe access.
- **Chapter localization:** [015](../papers/SI-CARO-015-In-Situ-Computing-and-Asset-Inheritance.md), [029](../papers/SI-CARO-029-Integrated-Research-Systems.md)
- **Related concepts:** `SI-CONCEPT-RDI`, `SI-CONCEPT-UTN`

### SI-CONCEPT-SISQL — SI-SQL

- **Working meaning:** Research direction integrating SI operations with SQL-oriented representation and in-situ computation.
- **Boundary:** Not a claim of a standardized or implemented SQL extension.
- **Chapter localization:** [015](../papers/SI-CARO-015-In-Situ-Computing-and-Asset-Inheritance.md), [029](../papers/SI-CARO-029-Integrated-Research-Systems.md)
- **Related concepts:** `SI-CONCEPT-INSITU`, `SI-CONCEPT-CCC`

### SI-CONCEPT-LLMSI — LLM-SI Co-Development

- **Working meaning:** Complementary development of implicit language-model capabilities and explicit SI assets.
- **Boundary:** LLM fluency is not independent validation.
- **Chapter localization:** [006](../papers/SI-CARO-006-LLM-SI-Co-Development.md), [023](../papers/SI-CARO-023-Comparative-Computing-and-AI-Paradigms.md), [030](../papers/SI-CARO-030-SI-for-SI-Research.md)
- **Related concepts:** `SI-CONCEPT-DISTILL`, `SI-CONCEPT-ML`

### SI-CONCEPT-LANG — Language Scaling

- **Working meaning:** Research direction exploring language-mediated expansion of intelligence representation, interaction and production.
- **Boundary:** Not a proven scaling law or synonym for parameter scaling.
- **Chapter localization:** [006](../papers/SI-CARO-006-LLM-SI-Co-Development.md), [024](../papers/SI-CARO-024-Strategic-Transitions-of-Intelligence.md)
- **Related concepts:** `SI-CONCEPT-LLMSI`, `SI-CONCEPT-UTN`

### SI-CONCEPT-DISTILL — Bidirectional Distillation

- **Working meaning:** Transfer between implicit and explicit intelligence mechanisms with independent evaluation in both directions.
- **Boundary:** Imitation does not establish faithful recovery of internal reasoning.
- **Chapter localization:** [006](../papers/SI-CARO-006-LLM-SI-Co-Development.md), [012](../papers/SI-CARO-012-Organization-Transfer-and-Inheritance.md), [030](../papers/SI-CARO-030-SI-for-SI-Research.md)
- **Related concepts:** `SI-CONCEPT-LLMSI`, `SI-CONCEPT-NCII`

### SI-CONCEPT-TASK — Task Intelligence

- **Working meaning:** Understanding, organizing, qualifying and revising tasks and task-production methods.
- **Boundary:** Task understanding cannot substitute for qualified execution.
- **Chapter localization:** [027](../papers/SI-CARO-027-Task-Graph-and-Task-Intelligence.md)
- **Related concepts:** `SI-CONCEPT-TASKGRAPH`, `SI-CONCEPT-ML`

### SI-CONCEPT-TASKGRAPH — Task Graph

- **Working meaning:** Structured representation of goals, subgoals, dependencies, constraints and acceptance conditions.
- **Boundary:** Not necessarily a DAG; cycles require explicit semantics.
- **Chapter localization:** [027](../papers/SI-CARO-027-Task-Graph-and-Task-Intelligence.md)
- **Related concepts:** `SI-CONCEPT-TASK`, `SI-CONCEPT-CALLGRAPH`, `SI-CONCEPT-ACTIONGRAPH`

### SI-CONCEPT-ACTIONGRAPH — Action Graph

- **Working meaning:** Concrete realization plan describing actions, resources and execution dependencies.
- **Boundary:** A plan is not authorization or evidence of successful execution.
- **Chapter localization:** [027](../papers/SI-CARO-027-Task-Graph-and-Task-Intelligence.md)
- **Related concepts:** `SI-CONCEPT-TASKGRAPH`, `SI-CONCEPT-CALLGRAPH`

### SI-CONCEPT-EVIDENCE — Evidence Maturity

- **Working meaning:** Claim-scoped E0–E5 classification of evidence development.
- **Boundary:** Not a repository-wide score, favorable outcome or permission.
- **Chapter localization:** [025](../papers/SI-CARO-025-Pre-Research-and-Evidence-Maturity.md), [028](../papers/SI-CARO-028-Hypotheses-Baselines-and-MVP-Roadmap.md)
- **Related concepts:** `SI-CONCEPT-QUAL`, `SI-CONCEPT-HWM`

### SI-CONCEPT-HWM — Research High-Water Mark

- **Working meaning:** Versioned record of the reach of research understanding, distinctions, reasoning and open residuals.
- **Boundary:** Conceptual reach is not empirical maturity.
- **Chapter localization:** [025](../papers/SI-CARO-025-Pre-Research-and-Evidence-Maturity.md), [030](../papers/SI-CARO-030-SI-for-SI-Research.md)
- **Related concepts:** `SI-CONCEPT-EVIDENCE`, `SI-CONCEPT-RESEARCH`

### SI-CONCEPT-MESSENGER — AI Messenger

- **Working meaning:** AI-mediated explanation, localization and transmission of research context to a reader.
- **Boundary:** Explanations must distinguish source evidence from generated synthesis.
- **Chapter localization:** [030](../papers/SI-CARO-030-SI-for-SI-Research.md)
- **Related concepts:** `SI-CONCEPT-HWM`, `SI-CONCEPT-LLMSI`

### SI-CONCEPT-RESEARCH — SI for SI Research

- **Working meaning:** Application of SI mechanisms to organization, localization, qualification and evolution of SI research itself.
- **Boundary:** Self-application is not self-validation; independent evaluation is required.
- **Chapter localization:** [029](../papers/SI-CARO-029-Integrated-Research-Systems.md), [030](../papers/SI-CARO-030-SI-for-SI-Research.md)
- **Related concepts:** `SI-CONCEPT-UTN`, `SI-CONCEPT-HWM`, `SI-CONCEPT-ML`

### SI-CONCEPT-RELAY — Open Research Relay

- **Working meaning:** Versioned continuation, criticism, experiment or extension of existing research assets.
- **Boundary:** A relay need not endorse the original hypothesis.
- **Chapter localization:** [014](../papers/SI-CARO-014-Open-Collective-Intelligence-Ecology.md), [028](../papers/SI-CARO-028-Hypotheses-Baselines-and-MVP-Roadmap.md), [030](../papers/SI-CARO-030-SI-for-SI-Research.md)
- **Related concepts:** `SI-CONCEPT-OCE`, `SI-CONCEPT-LINEAGE`, `SI-CONCEPT-EVIDENCE`

### SI-CONCEPT-REINFORCE — Structural Intelligence Reinforcement Loop

- **Working meaning:** Candidate loop linking organization, localization, selection, execution, residuals, method learning and structural growth.
- **Boundary:** Positive reinforcement is a hypothesis; measure interaction and adverse effects.
- **Chapter localization:** [020](../papers/SI-CARO-020-Systemic-Mutual-Reinforcement.md), [021](../papers/SI-CARO-021-Complementarity-and-Co-Evolutionary-Capital.md), [024](../papers/SI-CARO-024-Strategic-Transitions-of-Intelligence.md)
- **Related concepts:** `SI-CONCEPT-UTN`, `SI-CONCEPT-ML`, `SI-CONCEPT-RESIDUAL`

## 5. Relation qualification and identity evolution

A related-concept reference is a weak navigation edge. Promotion to a typed relation requires an explicit assertion, source, direction, perspective, scope and review. Suggested relation types are `depends_on`, `complements`, `realized_by`, `specializes`, `candidate_transfer_to`, `contrasts_with`, `supersedes` and `evaluated_by`. Inverse relations must not be inferred unless their semantics permit it. Similar names do not establish equivalence; shared mechanisms do not establish shared identity.

Use a stable identifier for editorial corrections and retain version history for semantic changes. When one concept splits into two, create new identifiers and preserve the old record with a split relation and migration notes. When concepts merge, retain historical identifiers and declare a reviewed mapping to the successor. Never silently recycle an identifier. Aliases can be language-specific or perspective-specific; collisions should be recorded as residuals, not resolved by arbitrary renaming.

## 6. Example: from a concept to a qualified asset

A new research question asks whether reverse CCC retrieval can reduce the cost of method proposal. Resolve `SI-CONCEPT-TWC`, locate its chapter references, follow the related CCC and qualification records, then retrieve a specific candidate method implementation from the structures and algorithms registry. Register the claim, compare against a resource-matched forward-only baseline, and retain the observed residuals. The concept record remains stable even if the implementation fails. A negative result updates the claim and method lineage, not the meaning of Two-Ways CCC by default.

## 7. Evidence and governance

Use E0 observation or hypothesis, E1 conceptual framework, E2 specification or experiment design, E3 executable MVP, E4 comparative quantitative evidence and E5 scaled validation. These are claim-level evidence categories, not automatic stages of concept promotion. Distinguish editorial acceptance, empirical support and operational authorization. A rigorous negative result may provide mature evidence. External terminology and alternative mechanisms should be admitted without requiring adoption of SI vocabulary.

A registry review should check identity collisions, source fidelity, orphaned references, unsupported equivalence, ambiguous roles, missing boundaries and obsolete versions. Prioritize low-cost checks that distinguish competing meanings. Preserve unresolved canonical expansions and naming discrepancies as explicit review tasks. No DOI identifiers or release statuses are inferred in this edition.

## 8. Registry ecosystem and open Relay

Companion files planned for this registry layer:

- `SI-STRUCTURES-AND-ALGORITHMS-REGISTRY.md`: realizations, methods, units and contracts.
- `SI-DOI-RESEARCH-MAP.md`: source research assets and cross-repository localization.
- `SI-MUTUAL-REINFORCEMENT-MATRIX.md`: candidate directional reinforcement relationships and tests.
- `SI-TERMINOLOGY-AND-ALIASES.md`: canonical names, contextual aliases and unresolved naming questions.
- `SI-RESEARCH-ASSETS.json`: machine-readable asset records and cross-layer references.

These filenames are planned companions, not assertions of existing files. The registry should remain a small, extensible organizational projection rather than a mandatory exhaustive classification of SI. Contributions may propose a new concept, correct a boundary, distinguish previously conflated concepts, supply source evidence, or reject an unnecessary abstraction. Review should preserve independent criticism and provenance.

**Research principle:** Register intelligence so that it can be located, compared, inherited and revised; qualify its claims independently of its registration.
