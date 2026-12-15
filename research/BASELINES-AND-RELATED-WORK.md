# Baselines and Related Work

**Structural Intelligence: Comparative Advantages and Research Outlook (SI-CARO)**  
Version: v0.1.0 | Research companion | 2026-12-14  
Status: Proposed comparative framework; no comparative results are asserted.

## 1. Purpose and research position

Structural Intelligence (SI) investigates the organization, computation, generation, inheritance and evolution of intelligence assets. Its comparative question is not whether a single new algorithm can defeat every established computing paradigm. It is whether explicit structural organization, qualified method production and collective evolution can produce measurable benefits under specified conditions, including their additional costs.

This document complements SI-CARO-023 and SI-CARO-028, [Claims and Evidence](CLAIMS-AND-EVIDENCE.md), and [Testable Hypotheses](TESTABLE-HYPOTHESES.md). It treats related work in three roles: a competitive baseline, a possible source of conditional inheritance, and a candidate partner in mutual reinforcement. These roles must be distinguished experimentally. A method can be useful to SI without being inferior to SI, and an SI integration can be useful without establishing novelty in its constituent algorithms.

The literature pointers below are selective starting points, not a systematic review or a claim of priority. Baseline identifiers are proposed local registry identities, not external standard identifiers.

## 2. Nine families of comparative baselines

### SI-BASE-001 — Mathematical and numerical computing

Use exact enumeration on small instances, linear and mixed-integer programming, constraint optimization, numerical solvers and domain-specific dynamic programming where applicable. Established solvers provide strong feasibility, optimality or approximation guarantees under their respective assumptions. SI should inherit those guarantees through explicit contracts rather than replace them with similarity scores.

Candidate contribution: CCC-based localization of applicable solvers, reusable solver configurations, residual diagnosis and method adaptation across problem families. Compare against a tuned solver and an algorithm-selection portfolio. Measure solution quality, feasibility, runtime, preprocessing and amortized selection cost. A slower SI wrapper is not an advantage merely because it exposes more structure. If the task admits a reliable closed-form solution, additional method learning may be unnecessary.

Related foundations: Dantzig, *Linear Programming and Extensions* (1963); Rice, *The Algorithm Selection Problem* (1976).

### SI-BASE-002 — Databases, information retrieval and metric indexing

Use indexed SQL, full-text retrieval, BM25, exact nearest neighbors, approximate nearest-neighbor search, hierarchical clustering and hybrid retrieval with reranking. Compare Differential Trees with suitable dynamic indexes and clustering structures rather than only flat scans. Compare Mountain-Echo Search with centralized retrieval, hierarchical routing and distributed query fan-out under equivalent communication budgets.

Candidate contribution: multi-perspective CCC representations, multi-channel localization, evidence drill-down, incremental structural organization and SI-SQL in-situ computation. Measure recall at fixed latency, latency at fixed recall, index maintenance, memory, bytes moved and provenance preservation. Keep embeddings and underlying records identical in index-only comparisons. When representations differ, use independently judged relevance and report representation effects separately. HNSW sensitivity to data and insertion order is a useful reminder that benchmark construction matters [R04].

### SI-BASE-003 — Symbolic AI, rules and knowledge organization

Use rule engines, Datalog, constraint logic programming, SAT/SMT, ontologies, knowledge graphs, schema registries and truth-maintenance mechanisms. These already support many forms of explicit inference, identity management, provenance and consistency checking. UTN must therefore be compared with competent ontology and registry implementations, not with an unstructured filename collection alone.

Candidate contribution: growing identity organization, Two-Ways CCC candidate generation, partial and conditional inheritance, and integration of weak evidence with strict qualification. Compare exact entailment separately from heuristic proposal generation. A plausible analogy is not a proof. Evaluate rule satisfaction, false acceptance, candidate coverage, identity resolution, schema migration effort and the cost of detecting contradictions. Preserve logical solvers as independent validators when formal constraints are available.

Related foundations: W3C OWL 2 and PROV-O [R05–R06]; de Kleer, *An Assumption-Based TMS* (1986).

### SI-BASE-004 — Statistical learning and deep learning

Use task-appropriate regression, tree ensembles, neural networks, representation learning, transfer learning, online learning and continual-learning methods. Parameter learning is a powerful mechanism and can be embedded inside SI units. Explicit method assets are not inherently more accurate, interpretable or economical than learned representations.

Candidate contribution: separating reusable method identity from parameter state, locating residuals across perspectives, qualifying method changes and maintaining alternative methods. Compare equal training data, tuning budgets, compute and adaptation opportunities. Measure held-out quality, calibration, forgetting, adaptation cost, robustness and lifecycle maintenance. Include replay and fine-tuning baselines when evaluating residual-driven growth. Do not compare a continually updated SI system against a frozen learner unless freezing is the actual deployment constraint.

Related foundations: Pan and Yang, *A Survey on Transfer Learning* (2010); Kirkpatrick et al., *Overcoming Catastrophic Forgetting in Neural Networks* (2017).

### SI-BASE-005 — LLMs, retrieval and distillation

Use direct prompting, few-shot prompting, retrieval-augmented generation (RAG), hybrid retrieval with reranking, tool-augmented generation and teacher-student distillation. RAG is a particularly relevant baseline because it combines learned language generation with retrievable external memory [R01].

Candidate contribution: UTN-based identity localization, explicit method assets, research high-water-mark recovery, bidirectional distillation and independent qualification of candidate methods. Hold model version, context budget, tools, source corpus and inference budget constant where possible. Measure grounded correctness, source attribution, transfer to new tasks, token and tool costs, and persistence of qualified improvements. Test whether explicit SI assets add value beyond ordinary retrieval, prompting and reusable tool libraries. Language Scaling and implicit method intelligence are research interpretations, not established explanations of all LLM capabilities.

Related foundations: Vaswani et al., *Attention Is All You Need* (2017); Hinton et al., *Distilling the Knowledge in a Neural Network* (2015).

### SI-BASE-006 — Agentic AI, planning and workflow systems

Use fixed workflows, tool-calling agents, planner-executor architectures, generator-verifier loops, hierarchical task networks, DAG schedulers and adaptive orchestration. Compare FIU with reusable workflows and skill libraries that already provide persistence, composition, testing and version control.

Candidate contribution: explicit Task Graph / Calling Graph / Action Graph separation, mother-child FIU generation, delta-aware reuse and learning the production of methods. Compare task completion, constraint violations, recovery, workflow maintenance and reuse across task families. Give baseline agents the same tools, validation access and memory budget. Separate the benefit of a stronger verifier from the benefit of the proposed organizational mechanism. An agent trace is not automatically a qualified reusable method.

Related foundations: Yao et al., *ReAct: Synergizing Reasoning and Acting in Language Models* (2023); Erol et al., *HTN Planning: Complexity and Expressivity* (1994).

### SI-BASE-007 — Graph intelligence and contextual scoring

Use graph traversal, graph optimization, message passing, graph neural networks, graph attention, graph Transformers, and calibrated learning-to-rank. Compare local scoring, additive aggregation, learned aggregation and contextual whole-structure scoring on identical candidate graphs.

Candidate contribution: Per-Node, Per-Link, Per-Path and Per-Graph intelligence; Subject-SOS role trees; multi-control-plane organization; and contextual whole-structure scoring intelligence (CWSSI). A Transformer may serve as a generalized Link by external role while retaining its specific computational mechanism. This is an organizational interpretation, not a claim that standard Transformers automatically modify arbitrary graph topology. Test contextual scoring on cases where local evidence is insufficient, and include simple aggregation where it is sufficient. Measure calibration, ranking quality, constraint satisfaction, compute and sensitivity to correlated evidence.

Related foundations: Kipf and Welling, *Semi-Supervised Classification with Graph Convolutional Networks* (2017); Veličković et al., *Graph Attention Networks* (2018).

### SI-BASE-008 — Evolutionary computation and self-adaptive systems

Use evolutionary algorithms, genetic programming, population-based search, novelty search, adaptive control and monitor-analyze-plan-execute feedback architectures. These already investigate variation, selection, adaptation and, in some cases, evolution of search mechanisms.

Candidate contribution: explicit qualified method lineages, residual-driven branching, controlled proliferation, recursive production and evolutionary freedom under constraints. Compare matched evaluation budgets and include diversity-preserving search, rollback and incumbent retention where appropriate. Measure cumulative quality, diversity, failure rates, lineage reuse, adaptation latency and resource growth. Do not infer intelligence improvement from the number of generated methods. The MAPE-K and AutoML comparison in [R03] illustrates a neighboring research direction, not evidence for SI.

Related foundations: Holland, *Adaptation in Natural and Artificial Systems* (1975); Koza, *Genetic Programming* (1992); Kephart and Chess, *The Vision of Autonomic Computing* (2003).

### SI-BASE-009 — AutoML, meta-learning and program synthesis

Use random and Bayesian search, algorithm portfolios, AutoML, neural architecture search, meta-learning, program synthesis and counterexample-guided inductive synthesis. These are particularly important comparisons for Growing Method Learning. Existing work already learns how to select and construct computational procedures; SI must not define method learning so narrowly that such precedents disappear.

Candidate contribution: explicit multi-granular method assets, qualification contracts, cross-domain conditional inheritance and recursive learning of production methods. Compare under equal search spaces when isolating search strategy, and under equal resource budgets when comparing end-to-end systems. Measure time to qualified method, generalization, adaptation, human intervention, failed proposals and maintenance costs. Include a portfolio that can reuse prior experiments. The AutoML survey [R02] provides a starting point for algorithm selection and meta-learning literature.

Related foundations: Finn et al., *Model-Agnostic Meta-Learning for Fast Adaptation of Deep Networks* (2017); Solar-Lezama et al., *Combinatorial Sketching for Finite Programs* (2006).

## 3. Cross-hypothesis baseline matrix

The identifiers below refer to the proposed hypotheses in TESTABLE-HYPOTHESES.md. They identify comparisons, not completed experiments.

| Hypothesis | Primary baseline | Stronger or complementary control | Primary endpoint |
|---|---|---|---|
| SI-HYP-001 | Exact / ANN retrieval | Hybrid retrieval + reranker | Recall at fixed cost |
| SI-HYP-002 | Dynamic index / clustering | Periodic rebuild with tuned schedule | Update cost at matched quality |
| SI-HYP-003 | Schema / ontology registry | Versioned entity resolution | Correct reuse and migration cost |
| SI-HYP-004 | Rule / constraint solver | Retrieval plus constrained generation | Qualified candidate yield |
| SI-HYP-005 | Generator-verifier | Budget-matched staged testing | Cost per qualified method |
| SI-HYP-006 | Fine-tuning / retrieval reuse | Transfer with rejection and rollback | Adaptation cost and negative transfer |
| SI-HYP-007 | Workflow / skill library | Adaptive orchestration | Qualified method reuse |
| SI-HYP-008 | Fixed interfaces + failover | Adaptive interfaces / reconfiguration | Recovery success and cost |
| SI-HYP-009 | Local calibrated scoring | Graph attention / learned aggregation | Held-out ranking and calibration |
| SI-HYP-010 | HTN / constraint planner | Incremental replanning | Repair cost at matched feasibility |
| SI-HYP-011 | RAG / one-way distillation | Matched bidirectional training | Transfer and retained capability |
| SI-HYP-012 | AutoML / meta-learning | Reusable search policy | Cumulative production cost |
| SI-HYP-013 | Task-level benchmark | Lifecycle cost accounting | Decision usefulness and overhead |
| SI-HYP-014 | Indexed SQL / pushdown | Hybrid database + external compute | End-to-end cost at matched correctness |
| SI-HYP-015 | Single mechanisms | Four-arm factorial design | Interaction contrast |
| SI-HYP-016 | Transfer learning | Domain adaptation / portfolio reuse | Target adaptation and failures |
| SI-HYP-017 | Hybrid RAG | Structured retrieval + provenance | Recovery fidelity and cost |

## 4. Nine comparative dimensions

Use a vector of outcomes rather than an unexplained aggregate ranking: task quality; correctness and constraints; localization efficiency; adaptation and transfer; organization and reuse; qualification and provenance; recovery and robustness; production and maintenance cost; longitudinal evolution. Report compute, storage, communication and human labor separately where feasible. If a scalar utility is necessary, preregister its units, weights and sensitivity analysis. Compare Pareto frontiers when systems trade accuracy for cost. A high score on one perspective does not erase a failure on a mandatory constraint.

Three levels of comparison must remain distinct: individual algorithm, integrated architecture and longitudinal intelligence ecology. An architectural benefit does not establish superiority of each component. An ecological benefit requires repeated tasks, changing conditions and independently measured retention of useful assets.

## 5. Fair comparative protocol

1. Freeze task distributions, information access, data splits, resource budgets and primary outcomes before evaluation. Use temporal, spatial or task-family holdouts as appropriate.
2. Include a simple baseline, a strong tuned baseline, a mechanism-matched ablation and, where relevant, an integrated alternative. Report versions and tuning effort.
3. Record initialization, training, index construction, execution, verification, maintenance, failed attempts and human labor. Report both marginal and amortized costs with the amortization horizon stated.
4. Separate development and final evaluation. Use independent evaluators, hidden tests and multiple seeds or paired instances where appropriate. Report uncertainty intervals and practical effect sizes; address multiple comparisons.
5. Preregister a minimum practically important effect and noninferiority margins for mandatory quality constraints. An inconclusive result is not proof of equivalence. A result that fails a prespecified criterion does not support promotion.
6. Preserve failed runs, counterexamples and implementation defects. Distinguish evidence against the mechanism from an invalid experiment. Revisions require a new version and fresh evaluation.

## 6. Mutual reinforcement and conditional inheritance

For mechanisms A and B, compare baseline Q0, A alone QA, B alone QB and both QAB. On a fixed higher-is-better outcome scale, the interaction contrast is I_AB = QAB - QA - QB + Q0. Report uncertainty and absolute performance alongside this contrast. Positive interaction does not establish practical superiority, and the sign depends on the chosen scale. Match budgets and distinguish factorial component effects from additional training opportunities.

For co-evolutionary familiarity, use independent learning with fixed interfaces; joint learning with fixed interfaces; joint learning with adaptive interfaces; and joint learning with qualified path reorganization. Include unfamiliar partners and controlled component failures. Compare against ordinary redundancy and adaptive failover. Test whether retained interface knowledge, rather than extra compute or shared training data, explains recovery. Use separate factorial experiments to isolate these mechanisms where necessary.

An external algorithm may enter SI as a candidate asset with provenance, license, input-output contract, assumptions, resource requirements and qualification scope. NCII-style inheritance should record which capabilities are transferred, which are untested and which constraints block reuse. A failed transfer becomes a residual, not a reason to silently weaken acceptance criteria.

## 7. Three integrated research systems

**Market Informetrics (MI-SESI):** compare against simple no-change and historical statistical forecasts, event retrieval, conventional time-series models, dynamic time warping and fixed trading-rule research pipelines. TCI and MCN-MLP are candidate SI components. Use chronological walk-forward evaluation, point-in-time data, transaction costs where simulated trading is involved, and strict leakage controls. Predictive quality and simulated economic performance are separate outcomes. No live trading authorization follows from research results.

**RDI / AI Geometrics:** compare against spatial interpolation, kriging where assumptions fit, spatial indexes, conventional geostatistical workflows and domain-expert rules. Use spatially separated holdouts, uncertainty estimates and explicit observation costs. SI-SQL comparisons must include efficient database pushdown. A spatial similarity is not a causal geological explanation.

**SI for SI Research:** compare hybrid RAG, versioned knowledge graphs and reusable research workflows with UTN-based localization, high-water-mark recovery and qualified method learning. Use held-out research questions, independently annotated source passages, contradiction tests and later corrections. Evaluate provenance and boundary retention, not just answer fluency. SI must not be its own sole evaluator.

## 8. Selected external references and audit status

The following links are entry points checked during preparation. They support related-work context only, not SI claims.

- R01. Lewis et al. (2020), *Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks*. NeurIPS. https://proceedings.neurips.cc/paper/2020/hash/6b493230205f780e1bc26945df7481e5-Abstract.html
- R02. *Automated machine learning: past, present and future* (2024), Artificial Intelligence Review. https://doi.org/10.1007/s10462-024-10726-1
- R03. Lecheheb, Boulehouache and Brahimi (2026), *Comparison of AutoML frameworks for effective analysis in MAPE-K self adaptive systems*. Discover Artificial Intelligence. https://doi.org/10.1007/s44163-026-01083-9
- R04. Elliott and Clark (2024), *The Impacts of Data, Ordering, and Intrinsic Dimensionality on Recall in Hierarchical Navigable Small Worlds*. ICTIR. https://doi.org/10.1145/3664190.3672512
- R05. W3C, OWL 2 Web Ontology Language, https://www.w3.org/TR/owl2-overview/ (reference pointer; not independently checked in this preparation).
- R06. W3C, PROV-O, https://www.w3.org/TR/prov-o/ (reference pointer; not independently checked in this preparation).

Other named foundational works in Section 2 are bibliographic leads requiring release-stage metadata verification. This document does not claim exhaustive coverage or novelty relative to all published work.

## 9. Baseline assets as growing research intelligence

A baseline record should include stable identity, version, task scope, implementation reference, assumptions, tuning protocol, resource envelope, evaluation split, outcomes, limitations, and replacement lineage. Register the experiment separately from the baseline family. Keep negative results and obsolete versions discoverable. Do not attach a single evidence grade to an entire paradigm.

The long-term research opening is **Learning How to Compare Intelligence**: locating appropriate comparators, generating discriminating tests, learning evaluation methods and detecting obsolete baselines. The evaluator itself must be independently qualified; otherwise a system can learn to select easy tests instead of improving intelligence.

## 10. Open relay and conclusion

Invite external researchers to propose stronger baselines, reproduce failures, identify prior art, challenge the proposed distinctions and contribute qualified components. Prioritize comparisons that could change an engineering decision. If a mature method is sufficient, inherit it rather than introducing unnecessary structural machinery. If SI adds overhead without compensating benefit, retain that result and localize the residual.

> Compare rigorously, inherit conditionally, specialize mechanisms, and qualify mutual reinforcement independently.

Related internal navigation: [Research High-Water Marks](RESEARCH-HIGH-WATER-MARKS.md), [Research Guidance Principles](RESEARCH-GUIDANCE-PRINCIPLES.md), [DOI Research Map](../registry/SI-DOI-RESEARCH-MAP.md), [Mutual Reinforcement Matrix](../registry/SI-MUTUAL-REINFORCEMENT-MATRIX.md).

Editorial status: nine baseline families and their identifiers are initial design choices. No experiment was executed. External reference checking is selective; implementation versions, datasets, thresholds and complete bibliographic metadata remain release-stage or experiment-stage work. The machine-readable registry is unchanged.
