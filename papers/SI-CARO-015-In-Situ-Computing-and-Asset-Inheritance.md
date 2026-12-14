# SI-CARO-015 — In-Situ Computing and Asset Inheritance

**Series:** Structural Intelligence: Comparative Advantages and Research Outlook (SI-CARO)  
**Version:** v0.1.0  
**Date:** 2026-12-14  
**Part III:** Higher-Order Systemic Advantages  
**Status:** Strategic research synthesis; proposed architecture and comparative experimental design

<figure>
<img src="../figures/Fig-004-Three-Research-Axes-of-Structural-Intelligence.png" alt="Fig-004 — Three Research Axes of Structural Intelligence" />
<figcaption aria-hidden="true">Fig-004 — Three Research Axes of Structural Intelligence</figcaption>
</figure>

*Fig-004. Structural computation, intelligence organization and growing intelligence provide complementary axes for incremental integration with existing computational assets. Conceptual framework.*

## Abstract

Structural Intelligence (SI) investigates a pathway from established computational systems toward growing intelligence without requiring wholesale replacement of existing assets. In-situ computing brings selected intelligence operations to the environments in which data, domain algorithms and operational constraints already reside. Asset inheritance makes existing computational capabilities available to new intelligence structures under explicit applicability, provenance and qualification conditions. This chapter connects SI-SQL, CCC, Universal Type and Name (UTN), Residual and Directional Intelligence (RDI), Per-Node Intelligence, Flow Intelligence Units (FIU), Method Learning and Base-Guest Distillation into a proposed incremental architecture. It distinguishes physical data locality from semantic and operational continuity, and proposes a staged migration strategy, a reusable asset contract, and comparative experiments in market information processing and geospatial analysis. The central hypothesis is that preserving useful assets while learning their organization, invocation and adaptation can reduce the total cost of intelligence growth. The architecture and comparative advantages remain research propositions rather than demonstrated system-level results.

**Keywords:** Structural Intelligence; in-situ computing; asset inheritance; SI-SQL; RDI; CCC; UTN; FIU; hybrid architecture; incremental migration; Method Learning.

## 1. Research Observation: Existing Computing Is an Intelligence Asset

The development of digital computing has produced databases, numerical libraries, domain simulators, control systems, application software, engineering standards and operational experience. These assets embody different forms of intelligence: some encode mathematical knowledge, some implement reliable procedures, and others preserve observations or constraints that would be expensive to rediscover. A transition to AI-Native computing should not assume that their value disappears when a new learning mechanism becomes available.

The important distinction is between replacing an implementation and replacing the intelligence that it carries. A new implementation may preserve an established method, while an unchanged implementation may acquire a new role in a larger intelligence structure. For example, a conventional spatial query can remain unchanged while a learned localization method decides which region, resolution and subsequent computation are appropriate. The intelligence gain is then located partly in the organization and selection of existing operations rather than in the operations themselves.

SI therefore investigates whether existing systems can become the substrate of growing intelligence. This is a comparative research direction, not an argument that legacy systems must always be preserved. Some assets are unreliable, insecure, prohibitively expensive or fundamentally incompatible with new requirements. Inheritance is valuable only when its qualified benefits exceed the cost and risk of retaining the asset.

The relevant engineering question is not simply whether an AI can reproduce an existing result. It is whether the system can learn to locate, invoke, combine, qualify and improve the capabilities that produce useful results, while preserving the evidence and operational constraints necessary to trust them.

## 2. In-Situ Computing: Four Complementary Forms of Locality

In-situ computing is used here as a design principle rather than a claim about a unique database execution technology. Its narrow interpretation concerns computation close to stored data. Its broader SI interpretation concerns retaining the meaningful context in which a computational asset operates. The following distinctions are proposed to make the principle testable.

| Locality               | Meaning                                                     | Candidate benefit            | Boundary                                           |
|------------------------|-------------------------------------------------------------|------------------------------|----------------------------------------------------|
| Data locality          | Execute suitable operations near data storage               | Reduce unnecessary movement  | Remote execution may be cheaper for some workloads |
| Computational locality | Reuse existing engines and specialized algorithms           | Preserve optimized execution | Engine capabilities and portability differ         |
| Semantic locality      | Retain units, schemas, domain meanings and provenance       | Reduce interpretation errors | Semantic alignment still requires qualification    |
| Operational locality   | Preserve permissions, constraints and operational workflows | Reduce disruptive migration  | Existing controls may require redesign             |

These forms need not coincide. A computation can run inside a database yet violate semantic locality by ignoring the meaning of a field. Conversely, a remote service may preserve semantic and operational context while moving a limited, authorized result. The objective is not to force all computation into one engine, but to choose an appropriate placement under explicit resource and correctness constraints.

A candidate placement decision should consider data movement, latency, selectivity, computational complexity, privacy, engine support, observability and the cost of reproducing domain semantics. For an expensive specialized solver, passing a compact, qualified input to the solver may be more effective than attempting to reproduce it in SQL. For a selective aggregation over a large table, pushing computation toward the database may be preferable. Neither choice is universally superior.

## 3. Asset Inheritance and the UTN–CCC Foundation

Asset inheritance extends the organization, transfer and inheritance principles of SI-CARO-012 to existing engineering systems. A candidate inherited asset may be a data collection, a query, a numerical kernel, a rule, a domain model, a workflow, an interface or a validation procedure. These categories describe different kinds of assets, not the canonical Subject-SOS role trees.

UTN provides a proposed organizational basis for locating an asset, distinguishing its identity from its aliases, recording its versions and describing its computational capabilities. CCC provides a structural basis for representing relevant conditions, characteristics and comparison criteria under a specified perspective. The two are complementary: an asset must be identifiable before its applicability can be systematically compared, but identity alone does not establish applicability.

A minimal candidate inheritance record includes:

- Stable asset identity, version, source and ownership or license conditions.
- Input and output contracts, units, coordinate systems and missing-data semantics.
- Applicable domain, preconditions, resource requirements and failure modes.
- Existing evidence, test fixtures and the limits of that evidence.
- Invocation mechanism, permissions and observable execution state.
- Adaptation deltas, parent assets and qualification status in the receiving context.

A record can be initially incomplete. Missing information should be represented as a residual rather than silently filled by an LLM or an adapter. For a low-risk exploratory task, a partial record may support a candidate invocation. For consequential execution, unresolved preconditions must block promotion or trigger independent review.

Inheritance is not the same as copying source code. A receiving system may inherit an invocation contract, a verified behavioral property or a method-selection rule without owning the underlying implementation. Conversely, copying an implementation without its constraints may preserve little of its useful intelligence.

## 4. SI-SQL and Hybrid Computational Architecture

SI-SQL is investigated as an engineering bridge between structural intelligence and established relational computation. SQL already supports declarative selection, joins, aggregation and many forms of organization. SI can investigate how these operations become components of a larger localization, comparison and method-learning process without requiring a new database language for every intelligence operation.

A proposed hybrid architecture separates three concerns: the domain data and execution substrate; structural organization and localization; and the intelligence control and learning mechanisms that select, qualify and revise computational paths. These are architectural concerns rather than a mandatory physical deployment or a replacement for canonical SI control-plane definitions.

``` text
Task / residual / observation
          |
UTN + CCC + perspective-qualified localization
          |
Candidate method and execution placement
          |
   +------+-------------------+
   |                          |
SQL / native engine      Specialized external IU / FIU
   |                          |
   +------+-------------------+
          |
Qualified results + execution evidence
          |
Residual diagnosis -> method learning -> CDE gate
```

The native engine remains responsible for its established execution semantics. An adapter exposes an explicit contract rather than pretending that a query, solver or model is interchangeable with every other operation. The control mechanism can select among alternatives, but selection authority does not imply authority to modify production data or engine policies.

Map, Organize and Reduce offer a useful conceptual decomposition. Mapping produces candidate representations or observations; organization groups and indexes them under relevant perspectives; reduction produces a selected or aggregated result. These operations may be realized through SQL, native indexes, external functions or specialized methods. The decomposition does not imply that every workload is expressible efficiently as relational aggregation.

For an initial MVP, use read-only queries, versioned views and a small number of explicitly registered external methods. Capture query plans, data versions and intermediate evidence. Introduce learned placement only after a deterministic placement baseline is reproducible. This makes it possible to isolate the contribution of structural intelligence from ordinary query optimization.

## 5. RDI: In-Situ Residual and Directional Intelligence

RDI investigates the use of historical observations to localize residuals and identify directions for further observation or computation. In an in-situ architecture, residuals can be represented alongside their original data context rather than exported as unexplained scalar errors.

Consider a set of geospatial observations with coordinates, measurement types, timestamps and uncertainty. A conventional method produces an expected value or a candidate region. The difference between observation and expectation becomes meaningful only after its measurement context and applicability are established. A spatial or relational query can retrieve nearby observations, related geological conditions and historical comparisons. CCC-based localization can then organize candidate explanations or follow-up methods.

The directional component may suggest where additional observation is useful, which perspective should be changed, or which computational method should be tested. A direction is a candidate decision, not proof of a physical cause. Sparse sampling, coordinate transformations, correlated observations and systematic measurement bias can produce misleading residual structures.

A practical loop records the observation, the baseline prediction, the residual, the relevant perspective, the proposed response, and the evidence obtained after that response. The loop can learn a better localization method or a better choice of observation. It should also retain negative results and uncertainty. This is how in-situ computation may support method learning rather than merely accelerate a fixed query.

## 6. Per-Node Intelligence, FIU and Learned Invocation

Existing computational assets can be exposed as nodes or callable units within a larger structure. Their external structural role is distinct from their internal mechanism. A database query, a solver, an LLM and a composite FIU can all participate in a Calling Graph without being computationally equivalent.

Per-Node Intelligence may include local capability description, applicability assessment, method selection, execution monitoring and residual reporting. The principle of minimum sufficient local intelligence is important: a stable deterministic kernel does not need an LLM attached to every invocation. A shared adapter or a higher-level FIU may supply the necessary intelligence at lower cost.

FIU provides a candidate structure for combining multiple operations into reusable flows. A mother FIU may generate or adapt child flows by changing a query, selecting a different solver, adding a qualification step or modifying a localization perspective. The child inherits useful parts of the parent while recording the delta and independently qualifying its new behavior. Shared intermediate results may be reused only when their data versions, assumptions and dependency conditions remain compatible.

The distinction between executing an inherited flow and learning how to produce flows is central. The first can improve task performance; the second can improve the production capability of the system. Neither should be inferred merely from the presence of a workflow engine. Evidence of persistent improvement on new tasks is needed.

## 7. Base-Guest Distillation and Bidirectional Asset Enrichment

A Base-Guest arrangement can support incremental integration without demanding immediate convergence on one representation or runtime. A base system retains its established data and execution capabilities. A guest intelligence mechanism contributes candidate localization, interpretation, method selection or adaptation. These roles are relative to the experiment and may change over time.

An LLM guest can propose a query or explain a failure, but the base system can supply schema constraints, executable tests and observed outcomes. Conversely, an established domain solver can serve as a guest to a growing SI system, contributing qualified computations that the SI system does not need to rediscover. Bidirectional distillation is a research direction in which useful knowledge is extracted from both sides and represented in reusable forms.

For example, repeated successful query adaptations might become an explicit method family with applicability conditions. Repeated failures might become exclusion rules or residual-localization methods. A guest model may learn from these explicit assets through retrieval, supervised adaptation or other appropriate mechanisms. A base system may acquire a new control policy after independent qualification. Merely sending prompts and receiving responses is not evidence that either side has learned.

See [Fig-007 — LLM-SI Co-Development and Bidirectional Distillation](../figures/Fig-007-LLM-SI-Co-Development-and-Bidirectional-Distillation.png). Distillation must preserve provenance, avoid unauthorized extraction of sensitive assets, and distinguish observed behavior from inferred internal mechanisms.

## 8. Inheritance-Based Architectural Transition

A candidate four-stage transition is proposed for engineering evaluation. It is not a universal maturity model; projects may stop at any stage or reverse a migration when the evidence does not justify further change.

| Stage                     | Architectural change                                                               | Qualification requirement                                                                |
|---------------------------|------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------|
| A — Observe and register  | Inventory existing assets and collect read-only evidence                           | Reproduce baseline behavior and identify constraints                                     |
| B — Embed intelligence    | Add structural localization and candidate method selection around existing engines | Compare recommendations with fixed policies in shadow mode                               |
| C — Adapt and compose     | Introduce qualified FIU flows, learned adapters and conditional inheritance        | Validate changed paths, dependencies and rollback                                        |
| D — Co-evolve selectively | Learn production and organization methods; replace components when justified       | Independent comparative evidence, operational controls and continuous regression testing |

An architecture becomes more AI-Native in the proposed sense when learning is integrated into its organization and production of computational methods, not merely when an AI interface is attached. Nevertheless, a hybrid system can remain the best engineering outcome. Replacing an optimized component is not a success metric by itself.

Migration should preserve a working baseline, maintain versioned interfaces and use reversible changes. Shadow execution and controlled comparison can separate observed improvements from optimistic assumptions. Where state changes are necessary, explicit authorization, transaction boundaries, idempotency and recovery procedures are essential. A learning controller should not acquire unrestricted execution privileges as a side effect of improved scores.

## 9. Representative SI Research Assets

The following map identifies thematic research connections rather than asserting that the listed projects implement the integrated architecture. Repository links are supplied only where established in the series context; DOI identifiers and release status require independent verification.

| Research asset                                                                                    | Contribution to this chapter                                                       |
|---------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------|
| [RDI](https://github.com/sizhet/Residual-and-Directional-Intelligence)                            | Historical observation, residual localization, directional intelligence and SI-SQL |
| UTN research                                                                                      | Asset identity, capability organization and evolving type systems                  |
| [MSCWEA](https://github.com/sizhet/Metric-Space-CCC-Words-Encoding-and-Applications)              | Metric encoding, two-phase localization and distortion qualification               |
| [CICWE](https://github.com/sizhet/Comparative-Intelligence-of-CCC-Encoding-and-Word-Encoding)     | Comparative encoding and Per-Node Intelligence                                     |
| [LMSI](https://github.com/sizhet/Language-Mediated-Structural-Intelligence)                       | Language-mediated expression, SQL-oriented generation and organization             |
| [MET](https://github.com/sizhet/Method-Evolution-and-Transfer)                                    | Method learning and transfer across contexts                                       |
| [DGML-IFL](https://github.com/sizhet/Dynamic-Growing-Method-Learning-and-Iterative-Localization)  | Counterexample-driven method growth and iterative localization                     |
| [IBMT](https://github.com/sizhet/Imitation-Based-Method-Transfer)                                 | Active imitation and method transfer                                               |
| [GRMI](https://github.com/sizhet/Growing-Rule-and-Method-Intelligence)                            | Growing rules, method intelligence and qualification                               |
| [MI-SESI](https://github.com/sizhet/Market-Informetrics-and-Structural-Intelligence)              | Market information processing as an integrated laboratory                          |
| [TCI](https://github.com/sizhet/Trajectory-Channel-Intelligence)                                  | Channel-based localization and inheritance-based architectural transition          |
| [MCN-MLP](https://github.com/sizhet/Market-Curve-Normalization-and-Method-Learning-Proliferation) | Curve normalization, control closure and method proliferation                      |
| FIU                                                                                               | Flow composition, mother-child generation and delta-aware reuse                    |
| NCII                                                                                              | Partial, complete and conditional weak-evidence inheritance                        |

## 10. Potential Comparative Advantages and Mutual Reinforcement

The proposed advantages concern the integration of capabilities rather than the novelty of data-local execution alone. Database pushdown, stored procedures, federated query processing, workflow orchestration, service-oriented architecture, incremental modernization and transfer learning already provide important precedents. SI must demonstrate additional value against competent implementations of these approaches.

Potential benefits include reduced unnecessary data movement, preservation of optimized domain computation, lower semantic reconstruction costs, reuse of qualification evidence, and faster adaptation to related tasks. These benefits may reinforce one another: UTN makes assets discoverable; CCC helps compare applicability; localization reduces the candidate set; FIU composes selected methods; residuals reveal failures; method learning improves future selection; and qualified new methods enrich the asset registry.

See [Fig-015 — Structural Intelligence Mutual Reinforcement Loop](../figures/Fig-015-Structural-Intelligence-Mutual-Reinforcement-Loop.png). A positive feedback loop is not automatic. Poor metadata can misdirect localization, inappropriate reuse can generate correlated failures, and an expensive controller can consume the savings of native execution.

A candidate economic measure is total lifecycle cost per independently qualified task, including integration, data movement, execution, verification, maintenance, adaptation and recovery. Report quality and risk separately; do not hide a safety regression behind a lower aggregate cost. A method that reduces execution time but increases verification cost may not improve lifecycle efficiency.

## 11. Criticism, Risks and Evidence Boundaries

In-situ computation may increase contention on production engines or restrict the use of specialized hardware. Asset inheritance may preserve technical debt, undocumented assumptions and security vulnerabilities. Adapters may hide semantic differences behind apparently uniform interfaces. A learned selector may overfit to one workload or exploit weaknesses in its evaluation metric.

Data locality does not establish privacy: unauthorized queries, derived outputs and logs can still disclose sensitive information. Operational continuity does not establish correctness: an inherited procedure may have been wrong in its original context. Evidence inherited from a parent asset is relevant only to the properties and conditions that actually remain unchanged.

The engineering response should include workload isolation, least-privilege access, versioned contracts, independent test sets, failure injection, explicit uncertainty and reversible deployment. Prefer deterministic policies when their performance is sufficient. Introduce additional learning only when measured residuals justify the added complexity.

Under the SI-CARO E0–E5 evidence convention, this chapter contributes conceptual synthesis (E1) and proposed experimental design (E2). It does not report an executable integrated MVP (E3), comparative quantitative results (E4) or scaled validation (E5). Existing database capabilities do not by themselves validate the proposed SI integration.

## 12. Testable Hypotheses

| ID     | Candidate hypothesis                                                                                | Evidence that would challenge it                                        |
|--------|-----------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------|
| H015-1 | Qualified in-situ placement reduces total resource cost at matched result quality                   | Native contention or adapter overhead eliminates the savings            |
| H015-2 | UTN and CCC contracts reduce the cost of locating and adapting inherited assets                     | A conventional catalog and fixed rules perform equally well or better   |
| H015-3 | Residual-driven selection improves adaptation to changing workloads                                 | Improvements disappear on held-out workloads or depend on extra compute |
| H015-4 | Delta-aware FIU inheritance reduces requalification effort without increasing failures              | Stale dependencies or negative transfer offset reuse benefits           |
| H015-5 | Learning invocation and placement methods improves lifecycle performance beyond fixed orchestration | A tuned static orchestrator matches or exceeds the learned policy       |

Each hypothesis requires a specified workload, comparable resources, an independent quality threshold and an explicit failure criterion. Negative outcomes should be retained as research assets rather than treated as exceptions to the framework.

## 13. Comparative MVP Roadmap

Start with a read-only relational dataset and a small library of existing methods. Use a market information workload with time-series windows and event joins, and a geospatial workload with neighborhood queries and residual comparisons. Public or synthetic datasets can reduce access constraints. These laboratories are aligned with MI-SESI and RDI respectively; neither requires live trading or operational geological decisions.

| Group | Configuration                                                                                 |
|-------|-----------------------------------------------------------------------------------------------|
| A     | Conventional optimized native queries and fixed domain workflow                               |
| B     | Conventional hybrid orchestration with native pushdown and registered external methods        |
| C     | Group B plus UTN/CCC applicability contracts, structural localization and qualified FIU reuse |
| D     | Group C plus residual-driven learning of method selection, adaptation and placement           |

Match data, task definitions, initial methods, quality thresholds and total resource budgets. Record bytes moved, latency distributions, engine load, qualification effort, adaptation time, task quality, failure rates and lifecycle cost. Include unfamiliar schemas, shifted distributions, unavailable methods and stale cached results. Separate chronological training and evaluation windows in the market workload and use spatially separated evaluation regions where appropriate in the geospatial workload.

Ablate the registry, CCC localization, learned placement and delta-aware reuse separately. Compare against tuned query optimization and conventional orchestration rather than a deliberately inefficient export baseline. Require reproducible configurations and independent evaluation. Promote a method through the CDE Publication Gate only within the scope supported by its evidence.

## 14. Research Guidance, Open Relay and Conclusion

The initial engineering priority is a small, reproducible inheritance loop: register an existing asset, locate its applicability, invoke it in an appropriate environment, qualify the result, retain the residual and learn a candidate improvement. A useful first result may be a better adapter or selection method rather than a new domain algorithm.

Open Relay contributions are invited on SI-SQL interfaces, semantic compatibility, placement cost models, reusable validation contracts, negative inheritance examples, privacy-preserving execution, FIU dependency invalidation and independent comparisons with conventional modernization approaches. The longer-term question is whether the system can learn how to inherit assets and how to choose the granularity at which an architectural transition should occur.

> In-situ intelligence should bring learning to useful computational assets, rather than require those assets to be reconstructed wherever learning takes place.

> Architectural evolution should preserve qualified intelligence, not necessarily preserve every implementation that once carried it.

The proposed higher-order advantage of SI is the ability to combine existing computational strengths with growing organization, method learning and collective evolution. Its value must be established by showing that the resulting system is more useful, adaptable or economical under explicit constraints than credible alternatives.

### Cross-chapter navigation

- Previous: [SI-CARO-014 — Open Collective Intelligence Ecology](SI-CARO-014-Open-Collective-Intelligence-Ecology.md)
- Next: [SI-CARO-016 — Decoupling and Progressive Qualification](SI-CARO-016-Decoupling-and-Progressive-Qualification.md)
- [SI-CARO-003 — UTN and Growing Intelligence Organization](SI-CARO-003-UTN-and-Growing-Intelligence-Organization.md)
- [SI-CARO-006 — LLM-SI Co-Development](SI-CARO-006-LLM-SI-Co-Development.md)
- [SI-CARO-012 — Organization, Transfer and Inheritance](SI-CARO-012-Organization-Transfer-and-Inheritance.md)
- [SI-CARO-029 — Integrated Research Systems](SI-CARO-029-Integrated-Research-Systems.md)

*Editorial note: Figure paths and companion links follow the planned SI-CARO v0.1.0 repository structure. Some targets are scheduled for later creation. Repository references and DOI publication status have not been independently audited. The locality taxonomy, inheritance contract, migration stages and experiments are proposed research designs, not validated specifications or reported results.*
