# SI-CARO-027 — Task Graph and Task Intelligence

**Series:** Structural Intelligence: Comparative Advantages and Research Outlook (SI-CARO)  
**Part V:** Research Status and Future Directions  
**Version:** v0.1.0  
**Date:** 2026-12-14  
**Status:** Pre-research synthesis and proposed engineering experiments; no integrated implementation or comparative result is claimed.

<figure>
<img src="../figures/Fig-017-Research-Maturity-and-Comparative-Validation-Roadmap.png" alt="Fig-017 — Research Maturity and Comparative Validation Roadmap" />
<figcaption aria-hidden="true">Fig-017 — Research Maturity and Comparative Validation Roadmap</figcaption>
</figure>

*Figure 017. Task Intelligence is an open research direction to be progressively specified, implemented and independently evaluated.*

## Abstract

Task Intelligence concerns the capability to understand, represent, decompose, organize, revise and learn tasks, rather than merely execute an already specified procedure. This chapter proposes Task Graph research as an important but comparatively underdeveloped direction within Structural Intelligence (SI). It distinguishes task semantics, method selection, Calling Graph organization and Action Graph execution, and explores how CCC, UTN, differential trees, Flow Intelligence Units (FIUs), residual intelligence, weak-evidence inheritance and multi-perspective control may support their integration. A task graph is treated as a versioned, revisable intelligence asset, not necessarily a directed acyclic graph or a complete execution plan. The proposed research extends method learning to the production and qualification of task structures themselves. An illustrative scheduling laboratory, five falsifiable hypotheses and a four-group comparative experiment provide a path from pre-research toward executable evidence. The central claim is a research proposition: task understanding and task organization deserve independent learning and qualification even when they share computational substrates with execution intelligence.

**Keywords:** Task Intelligence; Task Graph; Calling Graph; Action Graph; task decomposition; FIU; UTN; CCC; method learning; residual intelligence; progressive qualification.

## 1. Research Observation: Tasks Are Not Given for Free

Many computational problems begin with a formal objective, a known input schema and a declared set of constraints. In practical intelligence work, establishing these conditions is itself a substantial part of the work. A request may be incomplete, contradictory, context dependent or expressed at a granularity that is unsuitable for execution. The intelligence required to discover what ought to be done is not identical to the intelligence required to perform a particular operation.

A mature numerical solver may optimize a well-defined objective without identifying whether that objective represents the intended task. A language model may produce a plausible task decomposition without establishing that its proposed operations are feasible. A workflow engine may execute a graph reliably without knowing whether the graph is appropriate. These are complementary capabilities rather than interchangeable measures of intelligence.

The SI program has concentrated on structural computation, localization, method learning and the growth of intelligence assets. Task Graph and Task Intelligence have received comparatively less dedicated research attention. This is a statement about the emphasis of the present research program, not a claim that task planning is absent from computer science or contemporary AI. The present chapter preserves the opening for further research rather than prematurely declaring a complete task architecture.

## 2. Task Intelligence and Execution Intelligence

Task Intelligence is provisionally defined as the capability to construct, interpret, qualify, organize and revise representations of intended work. Execution Intelligence is the capability to realize authorized operations in an environment, observe their outcomes and respond to execution conditions. Method Intelligence connects these capabilities by proposing or selecting ways to realize tasks.

| Capability                 | Principal question                             | Candidate output                 |
|----------------------------|------------------------------------------------|----------------------------------|
| Task understanding         | What is intended, and what remains uncertain?  | Qualified task interpretation    |
| Task organization          | How should intended work be structured?        | Task Graph                       |
| Method intelligence        | Which methods might realize the intended work? | Candidate method assignments     |
| Calling intelligence       | Which intelligence units should cooperate?     | Calling Graph or path            |
| Execution intelligence     | Which authorized actions should occur?         | Action Graph and execution trace |
| Qualification intelligence | Did the work satisfy the intended criteria?    | Evidence and residuals           |

These are functional responsibilities, not mandatory software modules. One model may perform several roles, while a complex role may be distributed among multiple units. The distinction permits independent diagnosis: a task can fail because the goal was misunderstood even when every action was executed correctly. Conversely, a correct task graph does not guarantee successful execution.

An important research question is whether separating these responsibilities improves transfer, diagnosis and reuse enough to justify the additional organizational cost. The answer must be determined empirically.

## 3. Task Graph as a Growing Structural Asset

Let a candidate task graph be represented as G_T = (V_T, E_T, C_T, P_T, R_T), where V_T denotes task nodes, E_T typed task relations, C_T constraints, P_T perspective information and R_T references to evidence and unresolved residuals. This notation is a proposed abstraction, not a canonical SI specification.

A node may represent a goal, subtask, acceptance condition, unresolved question or alternative task interpretation. A relation may express decomposition, dependency, precedence, exclusion, conditional activation, shared resources or an alternative realization. Relations should have declared semantics; a generic edge does not establish that two tasks must be executed sequentially.

A decomposition view may be acyclic while a revision view contains feedback loops. Recurrence, iteration and conditional branching should not be prohibited merely to simplify the graph representation. Execution-specific scheduling constraints may nevertheless require a DAG after a particular loop is bounded or expanded. Graph validity must therefore be defined relative to a perspective and execution model.

A growing task asset should preserve its identity, version, origin, scope, acceptance conditions, assumptions and evidence. It should distinguish user-stated requirements from inferred requirements and proposed refinements. A revision must not silently replace an authorized objective with a more convenient objective. Changes to intent require the appropriate authority; changes to a proposed decomposition may be evaluated within a delegated scope.

## 4. Task Graph, Calling Graph and Action Graph

The three graphs represent different projections of a problem-solving process.

| Graph         | Organizing object              | Typical relation                     | Qualification focus                    |
|---------------|--------------------------------|--------------------------------------|----------------------------------------|
| Task Graph    | Intended work                  | Goal decomposition or dependency     | Coverage of intent and constraints     |
| Calling Graph | Intelligence units and methods | Invocation, composition or fallback  | Capability and interface compatibility |
| Action Graph  | Concrete operations            | Execution dependency or control flow | Feasibility, authorization and effects |

The mappings between these graphs are generally many-to-many. A task may require several FIUs; one FIU may support several tasks; a single action may satisfy multiple task conditions. Alternative Calling Paths may realize the same Task Graph, and different Action Graphs may implement the same Calling Path under different environmental conditions.

A candidate transformation is Task Graph → method localization → Calling Graph → action planning → Action Graph. Qualification and residual feedback can revise any preceding representation. This is not a requirement for three separate runtime engines. A small system may use one data structure with typed projections, provided the semantic distinctions remain inspectable.

The TaskGraph-to-ActionGraph planning laboratory in the method-learning Relay direction is a useful starting point. Its existence as a research design does not establish that the proposed mappings are already implemented or generally correct. Future work should specify mapping contracts, preservation of constraints, failure attribution and conditions under which folding or unfolding the graphs is useful.

## 5. CCC, UTN and Multi-Channel Task Localization

Task descriptions may be represented through perspective-qualified CCCs that capture relevant goals, context, constraints and expected outcomes. Metric-space localization can retrieve related tasks or methods, while explicit predicates preserve requirements that cannot safely be reduced to a similarity score. A nearby task is not necessarily a feasible or authorized substitute.

UTN can organize task types, instances, task templates, methods, FIUs, constraints and evidence as independently identifiable assets. A task type and a task instance should remain distinct. Historical versions should be retrievable without making their old qualification status automatically applicable to a new environment.

Differential trees can organize task families according to relevant differences. Multi-channel localization may use goal similarity, constraint compatibility, structural similarity, historical outcomes and available capabilities. Mountain-Echo Search suggests an exploratory calling, echoing and grouping mechanism when the appropriate task family is uncertain. These are candidate mechanisms whose recall, cost and false exclusion rates must be tested.

Two-Ways CCC suggests a complementary direction: given a task, locate candidate methods; given a method or a combination of methods, locate candidate tasks for which it may be useful. Reverse localization generates possibilities rather than certifying applicability. Boolean combinations of multiple CCCs may express task conditions when a single CCC is insufficient, subject to explicit semantics and qualification.

## 6. Task Decomposition, Composition and FIU Intelligence

Task decomposition is a method-learning problem. A useful decomposition exposes manageable subtasks while preserving the intended outcome, dependencies and cross-subtask constraints. Excessive decomposition may introduce communication overhead or hide global trade-offs. Insufficient decomposition may prevent specialized methods from being discovered.

FIUs provide a candidate unit of reusable procedural intelligence. An FIU may consume a task description and return a proposed decomposition, a method assignment, a qualified result or a residual report. Mother-child FIU relationships may support the generation of specialized task organizers, while lineage records preserve the relationship between inherited and newly generated capabilities.

A proposed task organizer contract includes the input task version, accepted perspectives, constraints, decomposition method, candidate output graph, unresolved assumptions, evidence references and resource budget. It should also declare whether it proposes work, executes work or evaluates work. These roles can be composed recursively without granting a child unit greater authority than the parent task permits.

Bottom-Up learning can discover recurring subtask combinations from successful traces. Top-Down organization can introduce goal-directed decomposition when a new task arrives. Their combination is an open research direction: historical regularities may suggest reusable structure, but top-level intent and constraints must remain authoritative. The useful unit of inheritance may be a fragment rather than an entire graph.

## 7. Multi-Perspective Control and Progressive Qualification

A task may be viewed from the perspectives of the requesting subject, the implementing unit, the resource controller and the evaluator. Perspective organization should follow the established Subject-SOS role-tree conventions, with exact role definitions verified against the relevant source assets rather than replaced by an improvised taxonomy.

Candidate control planes include task intent, method selection, resources, execution authorization and evidence qualification. These are functional control concerns, not proposed replacements for the Subject-SOS role trees. Cross-plane residuals arise when a task is semantically appropriate but infeasible, a method is available but unauthorized, or an execution result satisfies a local metric while violating the global objective.

Scoring Trees and Forests may organize competing interpretations and method assignments. Contextual whole-structure scoring, including Transformer-based mechanisms, may help evaluate interactions among subtasks. Hard constraints must remain distinct from soft preferences. Scores require calibration and should not be treated as probabilities without evidence.

Progressive qualification separates candidate task generation, low-cost checks, implementation and testing, independent qualification and CDE promotion. A candidate decomposition may be explored without being authorized for external execution. Minimum Sufficient Control favors the simplest control architecture that preserves intent, safety and reliable feedback.

## 8. Residual-Driven Task Revision and Weak Inheritance

Task residuals can occur before, during or after execution. A candidate taxonomy distinguishes intent ambiguity, missing subtasks, incompatible constraints, incorrect dependencies, capability gaps, execution failures, acceptance failures and changed environmental conditions. These categories are diagnostic hypotheses; a failure may have multiple causes.

RDI motivates localization of residuals and their directional implications. DGML-IFL motivates counterexample-driven revision of task organization methods. NCII motivates partial and conditional inheritance of useful task fragments from related contexts. Gaps Cantilever Engineering suggests exploring weakly supported extensions while actively seeking supporting evidence and low-cost exclusions.

Consider a task graph whose method assignment becomes infeasible after a resource change. The task goal may remain valid while a Calling Path requires replacement. Alternatively, a newly discovered constraint may require revising the task decomposition itself. A system should localize the appropriate revision layer before regenerating the entire plan. Delta-Aware Reuse can preserve unaffected qualified fragments, provided dependencies and qualification conditions are rechecked.

The learning target is not merely the corrected graph. It includes the method used to identify the gap, select a revision layer, propose a replacement and qualify the result. Negative inheritance and failed repairs should be recorded as reusable evidence rather than erased from the lineage.

## 9. LLM-SI Co-Development and Recursive Task Learning

LLMs already exhibit useful capabilities in interpreting natural-language requests, proposing decompositions and generating candidate plans. Their output may reflect implicit task-organization methods learned from training. This observation motivates active distillation, but does not establish that a generated plan faithfully exposes the model’s internal computation.

An LLM can act as a leading proposer when explicit task assets are sparse, and as a fallback when localization fails. Explicit SI assets can provide context, qualified constraints, method interfaces and feedback to the LLM. Bidirectional distillation may improve both the explicit task repository and the use of implicit language intelligence. Independent checks remain necessary because fluent plans can contain omissions, fabricated dependencies or infeasible actions.

Three learning levels are proposed: Level A learns to organize a particular task; Level B learns methods for producing and qualifying task graphs; Level C learns how to improve the organization and evolution of task-learning methods. The third level connects Task Intelligence to EFI and the strategic transition from intelligence evolution to evolution of learning and evolution.

A practical MVP should begin with bounded Level A and Level B learning. Level C should remain an explicitly scoped research opening until reproducible evidence supports the lower levels. Recursive improvement must be evaluated against fixed external acceptance criteria and resource budgets.

## 10. Illustrative Laboratory: Adaptive Scheduling

Consider a simulated workshop with jobs, machines, deadlines, maintenance windows and precedence constraints. The task is to produce a feasible schedule that minimizes a declared cost while preserving mandatory constraints. The environment is synthetic and no real equipment is controlled.

The Task Graph represents the requested outcome, hard constraints, optional preferences and acceptance tests. The Calling Graph selects a feasibility checker, a scheduling solver, a resource monitor and a revision FIU. The Action Graph specifies operations in the simulator. A conventional optimization solver is retained as a qualified computational asset rather than replaced by a language model.

Introduce a machine outage after an initial schedule has been produced. The system must distinguish a change in available resources from a change in the task objective. It may inherit unaffected job assignments, localize the affected subgraph and invoke a repair method. A full reoptimization baseline is necessary because local repair is not always cheaper or better.

A second perturbation changes a soft preference; a third introduces an incompatible hard constraint. The latter should produce a qualified infeasibility report or request for clarification rather than silently relax the constraint. Record graph revisions, solver calls, costs, constraint violations, user clarification needs and the reuse of qualified fragments. This laboratory provides a small discriminating test of the proposed architecture, not a demonstration of general task intelligence.

## 11. Representative SI Research Assets and Mutual Reinforcement

| Research asset or direction      | Candidate contribution to Task Intelligence            |
|----------------------------------|--------------------------------------------------------|
| MET                              | Learning task-organization and realization methods     |
| DGML-IFL                         | Counterexample-driven task revision                    |
| RP-001 Bottom-Up and Multi-Plane | Task fragments and cross-plane organization            |
| RP-002 Generative Method Control | Control of candidate task methods                      |
| RP-003 Method Learning           | TaskGraph-to-ActionGraph laboratory                    |
| RP-004 Calling Path Intelligence | Invocation and granularity relay                       |
| MES-SI                           | Weak-evidence task localization                        |
| GRMI                             | Growing rules and method qualification                 |
| LMSI                             | Language-mediated task expression                      |
| MSCWEA / CICWE                   | Task representation and encoding comparison            |
| RDI                              | Residual and directional task revision                 |
| MCN-MLP                          | Controlled proliferation and settings organization     |
| FIU                              | Recursive task and method composition                  |
| NCII                             | Conditional inheritance of task fragments              |
| EFI / GSTFI                      | Evolutionary freedom and contextual structural scoring |

The table is a thematic research map, not a verified bibliography or assertion that all listed mechanisms implement Task Graphs. Representative repository links include [MET](https://github.com/sizhet/Method-Evolution-and-Transfer), [DGML-IFL](https://github.com/sizhet/Dynamic-Growing-Method-Learning-and-Iterative-Localization), [LMSI](https://github.com/sizhet/Language-Mediated-Structural-Intelligence) and [RDI](https://github.com/sizhet/Residual-and-Directional-Intelligence). Exact release identifiers and source definitions require verification before publication.

## 12. Testable Hypotheses and Comparative MVP

The following hypotheses are proposed, not established results.

- H27-1: Explicit task representations improve intent coverage and failure attribution relative to an implicit planning baseline on ambiguous or changing tasks.
- H27-2: Separating task, calling and action projections reduces unnecessary replanning after localized changes without increasing hard-constraint violations.
- H27-3: Conditional inheritance of qualified task fragments reduces adaptation cost on related tasks compared with fresh decomposition.
- H27-4: Residual-driven learning of task-organization methods improves performance on held-out task families compared with a fixed method library.
- H27-5: Contextual scoring of whole task structures improves selection among candidate decompositions beyond independent node scoring under matched budgets.

Use four experimental groups with identical task distributions, available tools, execution permissions and external evaluators:

| Group | Configuration                                                                    |
|-------|----------------------------------------------------------------------------------|
| G1    | Conventional planner or LLM planner with fixed tools and external checks         |
| G2    | Explicit Task Graph with fixed decomposition and mapping methods                 |
| G3    | G2 plus separate calling/action projections and conditional fragment inheritance |
| G4    | G3 plus residual-driven task-method learning and contextual scoring              |

Use strong conventional planning and optimization baselines where applicable. Compare total lifecycle cost, not just inference latency. Hold out entire task families and perturbation patterns; prevent test leakage into learned assets. Repeat runs with declared seeds and report uncertainty, failures and negative results. Measure intent coverage against independently annotated criteria, feasibility, hard-constraint violations, task success, adaptation cost, graph churn, qualification cost and retained transfer benefits. Do not collapse hard violations into an average utility score.

Ablate inheritance, projection separation, contextual scoring and residual feedback individually. The four-group progression alone cannot identify every causal contribution. Predefine practical improvement thresholds and failure criteria. If a simpler planner achieves equal or better results at lower cost, retain it as an inheritance candidate and revise the architectural hypothesis.

## 13. Limitations, Evidence Boundaries and Open Relay

Task graphs can overformalize ambiguous requests, proliferate unnecessary nodes and encode incorrect assumptions with apparent precision. Graph transformations can lose intent. Learned task templates can propagate outdated constraints. A scoring mechanism can reward superficial completeness rather than successful realization. Separating responsibilities may introduce expensive coordination, while tightly co-evolving units may develop correlated blind spots.

Existing hierarchical task networks, automated planning, workflow systems, behavior trees, constraint programming, process mining and agent planning provide substantial prior art and appropriate baselines. The proposed contribution is not the invention of task graphs or decomposition, but the investigation of their integration with qualified, growing intelligence assets and recursive method learning. A dedicated literature review is needed before any novelty claim.

The present chapter provides conceptual framing and candidate experimental designs (E1–E2 in the proposed evidence vocabulary). It does not establish E3 executable implementation, E4 comparative evidence or E5 scaled validation. Evidence grades must ultimately be assigned per claim and version, not to the entire research direction.

Open Relay priorities include formal graph semantics; preservation of intent across projections; task-fragment equivalence and inheritance; uncertainty and clarification methods; efficient incremental revision; external baseline comparison; and learning methods for task qualification. A minimal implementation should precede a comprehensive architecture. Critical Relay contributions and negative results are explicitly welcome.

## 14. Conclusion and Research Navigation

Task Intelligence deserves independent attention because the organization of intended work is itself a learnable intelligence capability. The potential SI contribution is to connect this capability to structural computation, UTN organization, method localization, FIU composition, residual learning and qualified inheritance. The value of that connection remains to be demonstrated.

> Task Intelligence should learn not only how to solve a task, but also how to understand, organize, qualify and revise the task that is to be solved.

> A qualified task representation is an input to intelligence production, not a substitute for qualified execution.

The immediate objective is a small, reproducible Task Graph laboratory with clear external baselines. The longer-term objective is to investigate whether task-organization methods can themselves become growing, transferable intelligence assets.

**Related chapters:** [SI-CARO-008 — Method Learning](SI-CARO-008-Method-Learning-and-Intelligence-Production.md); [SI-CARO-009 — Multi-Perspective and Scoring Intelligence](SI-CARO-009-Multi-Perspective-and-Scoring-Intelligence.md); [SI-CARO-016 — Decoupling and Progressive Qualification](SI-CARO-016-Decoupling-and-Progressive-Qualification.md); [SI-CARO-025 — Pre-Research and Evidence Maturity](SI-CARO-025-Pre-Research-and-Evidence-Maturity.md); [SI-CARO-028 — Hypotheses, Baselines and MVP Roadmap](SI-CARO-028-Hypotheses-Baselines-and-MVP-Roadmap.md); [SI-CARO-029 — Integrated Research Systems](SI-CARO-029-Integrated-Research-Systems.md).

**Supporting figure:** [Fig-008 — From Intelligence Primitives to Method Learning](../figures/Fig-008-From-Intelligence-Primitives-to-Method-Learning.png).

**Editorial note:** The graph notation, task organizer contract, taxonomy and experimental groups are proposed research tools. Figure assets, cross-chapter links, canonical terminology and DOI metadata should be checked during release assembly. No experimental measurements are reported in this chapter.
