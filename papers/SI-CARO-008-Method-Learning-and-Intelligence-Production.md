# SI-CARO-008 — Method Learning and Intelligence Production

**Series:** Structural Intelligence: Comparative Advantages and Research Outlook (SI-CARO)  
**Version:** v0.1.0  
**Date:** 2026-12-14  
**Part II:** Growing and Evolutionary Intelligence  
**Status:** Strategic research synthesis; proposed architecture and comparative experiments

<figure>
<img src="../figures/Fig-008-From-Intelligence-Primitives-to-Method-Learning.png" alt="Fig-008 — From Intelligence Primitives to Method Learning" />
<figcaption aria-hidden="true">Fig-008 — From Intelligence Primitives to Method Learning</figcaption>
</figure>

*Fig-008. From reusable intelligence primitives to composite methods, Flow Intelligence Units and recursive Method Learning. Conceptual research framework, not an experimentally validated architecture.*

## Abstract

Structural Intelligence (SI) investigates a transition from computing with existing methods to computing, learning and evolving methods themselves. This chapter synthesizes a Method Learning skeleton in which problem localization, candidate proposal, implementation, execution, comparative qualification, residual discovery and controlled publication form a growing intelligence production process. A central principle is the separation of proposal generation from implementation and qualification: each responsibility can develop its own methods while remaining connected through explicit interfaces, evidence and feedback. CCC supports comparison and conditional applicability; Universal Type and Name (UTN) organizes methods, identities and lineages; differential trees and multi-channel localization make accumulated intelligence accessible. Flow Intelligence Units (FIUs) provide a candidate mechanism for recursive composition and dual-level Method Learning. AI Coding and Market Intelligence offer complementary experimental domains, while intelligence seed proliferation, weak-evidence inheritance and collective learning motivate research into the production of intelligence-producing mechanisms. The chapter distinguishes this agenda from claims of automatic superiority over parameter learning, program synthesis or existing automated discovery systems. It proposes testable hypotheses, resource-matched experiments and open research directions.

**Keywords:** Structural Intelligence; Method Learning; intelligence production; CCC; UTN; FIU; residual intelligence; progressive qualification; method proliferation; Collective Learning; AI Coding; Market Intelligence.

## 1. Research Observation: From Using Methods to Learning Methods

A mature computational method can solve a class of problems repeatedly. Its value is not limited to any one result: the method captures a reusable relationship between a problem, an operation and the conditions under which the operation is useful. Yet many computational systems are designed around a relatively fixed inventory of such methods. Their ability to solve unfamiliar problems depends on whether an appropriate method already exists, can be retrieved or can be constructed externally.

Human research and engineering suggest a broader computational target. A researcher may locate a partially relevant method, inherit only a useful fragment, generate alternatives, implement a simplified version, compare outcomes and revise the original method. A failed attempt can become evidence for a new applicability boundary or a different search strategy. The result of learning may therefore be a new method, a better way of selecting methods, or a better way of producing methods.

SI proposes to make these activities explicit computational objects. This is not a rejection of parameter learning. Learned parameters can encode useful procedures, support proposal generation and improve scoring. The research question is whether methods can additionally become identifiable, inspectable, conditionally callable, inheritable and independently evolvable assets.

The distinction matters because improved task performance alone does not establish that a reusable method has been learned. Evidence of Method Learning should include transfer to held-out tasks, an explicit or behaviorally testable change in method capability, and an accounting of the cost of obtaining that change.

This chapter builds on [SI-CARO-007](SI-CARO-007-Fundamental-Intelligence-Primitives.md), where intelligence primitives are treated as relative-granularity functional mechanisms rather than a complete atomic basis of intelligence.

## 2. The Method as an Intelligence Asset

A method is a reusable mechanism for producing a class of results under specified conditions. It may be a deterministic algorithm, a rule composition, a learned policy, a search procedure, an executable program, a Calling Path or a composite FIU. A textual suggestion is a candidate method description, not necessarily an executable or qualified method.

A proposed method asset contract contains the following information. It supplements rather than replaces existing CCC and UTN conventions.

| Field                             | Research purpose                                                      |
|-----------------------------------|-----------------------------------------------------------------------|
| UTN identity, aliases and version | Identify a method independently of its current name or representation |
| Problem and result CCC            | Express relevant commonality, differences and desired outcomes        |
| Applicability and Perspective     | Identify the conditions under which a method may be useful            |
| Mechanism and dependencies        | Describe or reference executable operations and required resources    |
| Calling contract                  | Specify inputs, outputs, state changes and failure behavior           |
| Evidence and permissions          | Distinguish candidate exploration from qualified operational use      |
| Residuals and counterexamples     | Preserve observed gaps, failure conditions and unresolved questions   |
| Lineage and inheritance           | Record parent methods, borrowed fragments and revisions               |
| Cost and resource envelope        | Support comparison, selection and controlled execution                |

The same identity may refer to a method at different observation granularities. A caller may treat a solver as one operation, while a method-learning system unfolds its search, scoring and stopping mechanisms. Changes to the interface, implementation or qualification state should be recorded explicitly rather than silently conflated.

Method identity does not imply equivalence. Two methods with similar descriptions may differ in implementation, scope or resource consumption. Conversely, distinct names may refer to equivalent mechanisms under a particular Perspective. UTN-based organization and CCC-based comparison must cooperate to resolve such cases without forcing premature merges.

## 3. A General Method Learning Skeleton

The proposed skeleton is a functional decomposition, not a mandatory linear pipeline. Stages may be revisited, executed concurrently or recursively invoked by other methods.

``` text
Problem / Task / Residual
          |
          v
Localization of experience, methods and constraints
          |
          v
Candidate method proposal and composition
          |
          v
Implementation / Simulation / Controlled execution
          |
          v
Comparison / Qualification / Residual diagnosis
          |
          v
CDE Publication Gate (conditional promotion)
          |
          v
Growing method repository and distribution
          |
          +----> Future localization and reuse
          +----> Learning the methods of each stage
```

Localization searches not only for finished methods but also for applicable fragments, counterexamples, evaluation procedures and related residuals. Proposal generation constructs alternatives through retrieval, composition, inheritance, rule transformation or LLM-assisted exploration. Implementation converts a candidate into a testable artifact. Execution produces observations under a bounded resource envelope. Qualification compares observations with requirements and baselines. Residual diagnosis asks what remains unexplained, and whether that gap warrants a revision, a new branch or rejection.

The CDE Publication Gate represents a controlled promotion responsibility. It does not imply that every candidate must become an operational method. A candidate may be archived, restricted to a narrower context, returned for implementation, superseded or rejected. Negative evidence should remain locatable even when a method is no longer recommended.

Distribution is a learning problem in its own right. A qualified method may be useful to a particular node, task family or Perspective but harmful elsewhere. Method distribution should therefore preserve applicability, evidence and version information. A growing repository must improve the availability of useful methods, not merely accumulate more entries.

## 4. Decoupling Proposal, Implementation and Qualification

A central research principle is to distinguish the responsibilities of generating a method proposal, realizing it and determining its qualification. These responsibilities need not be assigned to different people or processes in every implementation, but their evidence requirements and interfaces should remain distinguishable.

The separation has three motivations.

First, it reflects a functional observation about human learning: tentative hypotheses and analogies can precede formal realization or proof. A weakly supported proposal can be useful if it leads to a low-cost discriminating experiment. This is a biomimetic research motivation, not a claim that human cognition follows a single pipeline.

Second, specialization permits each stage to learn. Proposal methods can improve diversity and relevance; implementation methods can improve translation into executable artifacts; qualification methods can improve test coverage, counterexample discovery and low-cost exclusion. A pipeline can retain the results of one stage for reuse by another, including unsuccessful attempts.

Third, separation reduces premature concentration of research obligations. Mature mathematical and engineering methods rightly face demanding correctness, robustness and resource requirements. Imposing all those requirements on a newly generated candidate before any exploratory work can suppress potentially useful research. The alternative is not to weaken final standards, but to distribute qualification responsibilities across stages and time.

> Freedom in generation, rigor in qualification, and continuity in evolution.

A proposal must still meet minimum admissibility conditions: identifiable purpose, provenance, plausible applicability, bounded exploration cost and respect for safety and authorization constraints. High-impact execution requires appropriate evidence before deployment. A candidate cannot acquire operational authority simply because it is novel or plausible.

The proposed Progressive Qualification principle allows intelligence to mature through increasingly demanding evidence gates. See [Fig-011 — Decoupled Production and Progressive Qualification](../figures/Fig-011-Decoupled-Production-and-Progressive-Qualification.png) and [SI-CARO-016](SI-CARO-016-Decoupling-and-Progressive-Qualification.md).

## 5. Three Levels of Method Learning

The following levels distinguish different learning targets. They are a proposed analytical decomposition, not a universal maturity ranking.

| Level                         | Learning target                                                              | Illustrative output                                                 |
|-------------------------------|------------------------------------------------------------------------------|---------------------------------------------------------------------|
| Object-level method learning  | Improve or discover a method for a task family                               | A revised curve-normalization procedure                             |
| Method-production learning    | Improve how methods are located, proposed, implemented or qualified          | A better candidate-generation or diagnostic procedure               |
| Recursive production learning | Improve how the system learns and organizes its method-production mechanisms | A revised strategy for selecting and evaluating proposal generators |

The first level may modify an existing algorithm or create a new one. The second level treats the production stages themselves as reusable intelligence assets. The third level investigates the controlled evolution of those production methods, including their organization, distribution and qualification.

Recursive learning must not imply unlimited self-modification. A system may use fixed validation policies while learning proposal mechanisms, or learn a new validation procedure only in a separate experimental environment. Recursion requires explicit stopping conditions, resource budgets, version boundaries and independent checks. Otherwise the system may learn to satisfy its own evaluation proxy rather than improve actual performance.

An important research question is whether the cost of learning a production method can be amortized across subsequent tasks. This is a stronger claim than improvement on the original task and requires held-out task families and lifecycle cost accounting.

## 6. CCC, UTN and Localization as Supporting Foundations

Method Learning requires both computation and organization. CCC provides a candidate basis for expressing commonality, differences and conditional applicability across problems, methods and results. Two-Ways CCC supports investigation of both recognizing an applicable structure and generating candidates that may satisfy a desired structure. Neither direction by itself establishes correctness.

UTN provides stable identity, type, role, aliases, interfaces and lineage for growing method assets. It allows a method to retain its identity across changes in representation while preserving the distinctions needed for versioned qualification. Differential trees organize shared characteristics and differences among method families. Multi-channel localization can search across these trees, encoded representations, Calling Graphs and distributed evidence.

The relationship is reciprocal. Better organization may reduce the cost of finding a method; Method Learning may discover new distinctions that require a revised type or Perspective. Residuals may reveal that a CCC fails to discriminate two method families, or that an existing UTN classification hides a critical applicability condition. The resulting organizational revision becomes a further learning target.

See [Fig-003 — CCC, UTN and Method Learning Foundations](../figures/Fig-003-CCC-UTN-and-Method-Learning-Foundations.png).

> CCC makes intelligence computable. UTN makes intelligence organizable. Method Learning makes intelligence growable.

These statements express complementary research emphases, not exclusive definitions or guarantees of performance.

## 7. FIU and Dual-Level Method Intelligence

Flow Intelligence Units (FIUs) provide a candidate structural mechanism for organizing a method as a callable flow. An FIU may contain primitive operations, decisions, branches, subordinate FIUs, shared resources and intermediate results. It may be folded into a single callable role or unfolded into a graph for inspection and learning.

Dual-level Method Intelligence distinguishes the intelligence embodied in a flow from the intelligence used to generate, select, modify and qualify that flow. A mother FIU may produce a child FIU adapted to a task or context. The child can inherit qualified components while introducing candidate modifications. Its lineage should record which components were inherited, which were changed and which evidence remains applicable.

Qualification does not automatically propagate from a mother to a child. An inherited component may remain valid in isolation but fail in a new composition. Interface changes, state dependencies and resource contention can invalidate earlier evidence. Delta-aware reuse therefore requires explicit dependency tracking and targeted regression tests.

FIUs also make production-stage specialization concrete. A proposal FIU, an implementation FIU and a qualification FIU can be improved separately, provided their contracts and evidence remain compatible. Shared intermediate results may reduce redundant computation. Collective learning can improve the interfaces between them, but must preserve the ability to compare independent alternatives.

The industrialization hypothesis is that reusable production flows can reduce the marginal cost of creating qualified methods. This remains an empirical question, particularly when orchestration, validation and maintenance costs are included.

## 8. AI Coding as a Method Learning Laboratory

AI Coding offers an accessible experimental domain because programs, tests, execution traces, errors and revisions can often be recorded explicitly. A coding agent may produce a solution to one task without learning a reusable method. SI proposes to investigate how successful and unsuccessful coding trajectories can become structured method assets.

Consider a family of data-processing tasks requiring schema adaptation, validation and incremental updates. A system first localizes prior solutions and known failure cases. A proposal stage constructs several candidate procedures. An implementation stage generates executable code in an isolated environment. A qualification stage evaluates correctness, hidden tests, resource consumption and regression. Residual diagnosis identifies whether failure arose from schema assumptions, algorithm choice, implementation errors or insufficient tests.

A successful candidate may yield a reusable FIU containing schema inspection, transformation selection and verification steps. A failed candidate may yield a counterexample or a narrower applicability condition. A later task should test whether the accumulated assets reduce total effort relative to a fresh coding agent.

The experimental design must guard against benchmark contamination, repeated exposure to hidden tests, unsafe execution and reward hacking. Test generation itself may be learned, but final evaluation should remain independently controlled. Report code quality, correctness, human intervention, token and compute costs, security failures and maintenance burden.

The research target is not merely automatic code generation; it is the learning and reuse of methods for generating, diagnosing and qualifying code.

## 9. Market Intelligence as a Cross-Domain Laboratory

Market Informetrics and Structural Intelligence (MI-SESI), Trajectory Channel Intelligence (TCI), and Market Curve Normalization and Method Learning Proliferation (MCN-MLP) provide complementary research directions for studying method learning under noisy, changing observations.

A candidate workflow may normalize market curves using peak, valley and cliff anchors, organize curve families through CCC and differential grouping, construct trajectory channels, and learn alternative normalization or localization methods. Residuals can indicate missing distinctions, changing regimes or inappropriate alignment assumptions. Method families may branch rather than force all observations into a single representation.

The value of this laboratory is its changing applicability conditions. A method that works in one historical period may fail in another. The learning system must distinguish a reusable structural improvement from accidental fit, leakage or transient market behavior. It should preserve uncertainty and allow abstention when evidence is insufficient.

A defensible evaluation uses chronological splits, walk-forward tests, held-out instruments or regimes, realistic transaction and execution costs where relevant, and comparisons with simple fixed methods. Curve normalization and trajectory localization should first be evaluated on their own tasks; predictive or trading performance requires separate evidence. No profitability or investment performance is claimed by this chapter.

AI Coding and Market Intelligence thus expose different failure modes: executable correctness and compositional reuse in one domain, changing distributions and weak evidence in the other. A common Method Learning skeleton should be tested without assuming that the same qualification rules apply to both.

## 10. Intelligence Seeds, Proliferation and Collective Learning

An intelligence seed is proposed here as an identifiable candidate mechanism or fragment with sufficient structure to support further exploration. It may be an incomplete rule, a partial method, a candidate interface or a production FIU. It need not already be a qualified method.

Weak-evidence inheritance, as investigated in NCII, can support candidate generation from partially relevant experience. Residual Intelligence can identify where an existing method fails or leaves a gap. Together they motivate controlled branching, composition and adaptation. The Gaps Cantilever Engineering metaphor emphasizes extending partially supported intelligence while seeking additional evidence and support; it does not justify unsupported operational conclusions.

Proliferation is valuable only when it increases useful capability relative to its costs. Duplicate candidates, inherited errors and excessive branching can overwhelm localization and qualification. A growing method repository therefore needs candidate deduplication, resource limits, pruning, conditional promotion, retirement and the preservation of counterexamples.

A candidate measure of intelligence reproductive capability is the number or utility of independently qualified descendant methods produced per unit of lifecycle resource, evaluated on held-out tasks. Counts alone are insufficient: descendants must contribute distinct useful capability, and shared ancestry must be tracked to avoid counting superficial variants as independent discoveries.

Collective Learning extends this process across specialized units and research participants. Shared contracts, lineage and evidence allow contributions to be inherited without requiring all participants to adopt identical methods. Interface familiarity may itself become a learned asset. The complementary principle is developed in [SI-CARO-017](SI-CARO-017-Co-Evolutionary-Familiarity-Intelligence.md): decoupled responsibilities can coexist with co-evolving intelligence.

## 11. Representative SI Research Assets and Mutual Reinforcement

The following mapping identifies research directions relevant to this chapter. It is a thematic index, not a verified bibliography or an assertion of completed implementation.

| Research asset                                                                                    | Contribution to the Method Learning agenda                                         |
|---------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------|
| [MET](https://github.com/sizhet/Method-Evolution-and-Transfer)                                    | Method learning levels, evolution and transfer                                     |
| [DGML-IFL](https://github.com/sizhet/Dynamic-Growing-Method-Learning-and-Iterative-Localization)  | Counterexample-driven growing methods and iterative localization                   |
| RP-001 — Bottom-Up Method Learning                                                                | Local learning loops and progressive organization                                  |
| RP-002 — Generative Method Control Engineering                                                    | Control of candidate generation and method qualification                           |
| RP-003 — Method Learning engineering studies                                                      | Task-to-action and adaptive search experiments                                     |
| RP-004 — Calling Path Intelligence                                                                | Learning paths, granularity relay and recursive path evolution                     |
| RCPA                                                                                              | Pattern-based method discovery; internal research direction, not a public citation |
| [IBMT](https://github.com/sizhet/Imitation-Based-Method-Transfer)                                 | Imitation, transfer and learning from candidate mechanisms                         |
| [GRMI](https://github.com/sizhet/Growing-Rule-and-Method-Intelligence)                            | Growing rules, method qualification and confidence scoring                         |
| [MI-SESI](https://github.com/sizhet/Market-Informetrics-and-Structural-Intelligence)              | Market-domain research laboratory                                                  |
| [TCI](https://github.com/sizhet/Trajectory-Channel-Intelligence)                                  | Channel construction, selection and residual-driven evolution                      |
| [MCN-MLP](https://github.com/sizhet/Market-Curve-Normalization-and-Method-Learning-Proliferation) | Curve normalization and controlled method proliferation                            |
| FIU                                                                                               | Dual-level intelligence, mother-child flows and industrialization                  |
| NCII                                                                                              | Partial and conditional inheritance under weak evidence                            |
| EFI                                                                                               | Evolutionary freedom and learning of evolutionary mechanisms                       |
| GSTFI                                                                                             | Structural transformation and contextual scoring research                          |

The potential reinforcement is a closed loop: organization improves localization; localization improves proposal relevance; qualification produces evidence and residuals; residuals drive method revision; revised methods and organizational distinctions improve future localization. This is a system-level hypothesis, not evidence that every additional mechanism improves performance.

## 12. Comparative Advantages, Criticism and Evidence Boundaries

Existing research traditions already address many components of this agenda. Meta-learning investigates learning to learn; program synthesis constructs programs from specifications or examples; AutoML searches model and pipeline configurations; evolutionary computation explores variation and selection; automated theorem proving and inductive logic programming investigate formal discovery; agentic systems coordinate tools and iterative execution. Generator-verifier architectures already separate candidate production from checking in many settings.

SI’s potential comparative advantage is therefore not the invention of every individual component. It is the proposed integration of multi-granularity structural representation, explicit method identity, conditional inheritance, independently learnable production stages, residual-driven growth and collective evolution. Whether this integration produces better outcomes than simpler alternatives remains open.

Key risks include orchestration overhead, excessive candidate generation, weak or circular qualification, negative transfer, hidden dependencies, evaluation leakage, and the growth of a repository faster than its organizational capacity. Explicit method representations may also be expensive to extract from learned systems and may omit useful tacit behavior. A method description that appears plausible is not necessarily a faithful account of an LLM’s internal computation.

Use minimum sufficient structure. A fixed algorithm should remain fixed when its applicability and performance are adequate. Parameter learning, ordinary software reuse and simple retrieval should be preferred when they achieve comparable outcomes at lower total cost. Method Learning should be invoked where the residual, recurrence or transfer opportunity justifies its additional complexity.

## 13. Testable Hypotheses and MVP Validation

| ID       | Candidate hypothesis                                                                                      | Falsification signal                                                        |
|----------|-----------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------|
| H-008-01 | Explicit reusable method assets improve held-out task performance or lifecycle cost over fresh generation | No improvement after accounting for registry and maintenance costs          |
| H-008-02 | Decoupled proposal, implementation and qualification improve useful candidate yield                       | Equivalent or worse qualified yield at matched resources                    |
| H-008-03 | Residual-driven branching improves adaptation to changed applicability conditions                         | No gain over fixed methods or unguided branching on held-out changes        |
| H-008-04 | Learning production-stage methods improves future method production                                       | Gains disappear on unseen task families or require disproportionate compute |
| H-008-05 | FIU lineage and conditional inheritance improve reuse without unacceptable regression                     | Reuse savings are outweighed by negative transfer or validation costs       |

A proposed four-group MVP uses the same task families, initial method inventory, external tools, model access and total resource budget. Group A uses fixed methods and ordinary retrieval. Group B generates methods on demand without persistent method assets. Group C adds explicit method assets, localization, decoupled qualification and controlled reuse. Group D additionally learns production-stage methods and supports residual-driven branching and conditional inheritance.

Run repeated trials across AI Coding and a bounded market-curve or synthetic trajectory task family. Reserve unseen task families for transfer evaluation and keep final evaluators independent of learned proposal and test-generation mechanisms. Use ablations within Groups C and D to isolate registry, decoupling, inheritance and production-learning effects; the four-group comparison alone cannot attribute improvements to individual components.

Measure qualified task success, distinct qualified method yield, time to qualification, false promotions, regression, transfer, abstention quality, human intervention and total lifecycle cost. Report uncertainty and negative outcomes. Preserve experimental configurations, versions and counterexamples for reproduction.

These are E2-level proposed experimental designs under the SI-CARO evidence convention. No executable MVP or comparative result is reported here.

## 14. Research Guidance, Open Relay and Conclusion

Start with a small, interpretable method family and a bounded task environment. Establish a fixed baseline before adding learning. Separate candidate descriptions from executable artifacts and qualified operational assets. Record failures as first-class residuals. Add persistent organization, inheritance and recursive learning only when their individual contributions can be measured.

Open Collective Learning contributions may include stronger synthesis and meta-learning baselines, method asset contracts, FIU implementations, negative-transfer examples, independent qualification methods, cost-aware proliferation policies and cross-domain transfer experiments. External criticism is especially valuable when it reveals that a simpler existing mechanism achieves the same result.

For SI for SI Research, the same skeleton can organize research activity: localize prior DOI assets, propose extensions, realize a testable design, qualify claims, preserve residuals and publish versioned Relay contributions. The Research Compass and UTN registry are initial organizational seeds for this agenda, not proof of autonomous research intelligence.

> Intelligence does not have to be mature at birth. It needs a viable path to maturity.

> A growing intelligence system should learn not only methods, but also the methods by which useful methods are produced, qualified, inherited and evolved.

The strategic transition is from the consumption of mature intelligence toward the controlled production of growing intelligence. Its success depends not on the volume of generated methods but on the ability to organize, qualify, reuse and improve useful intelligence under explicit resource and evidence constraints.

### Cross-chapter navigation

- Previous: [SI-CARO-007 — Fundamental Intelligence Primitives](SI-CARO-007-Fundamental-Intelligence-Primitives.md)
- Next: [SI-CARO-009 — Multi-Perspective and Scoring Intelligence](SI-CARO-009-Multi-Perspective-and-Scoring-Intelligence.md)
- [SI-CARO-002 — Metric Space and CCC Intelligence](SI-CARO-002-Metric-Space-and-CCC-Intelligence.md)
- [SI-CARO-003 — UTN and Growing Intelligence Organization](SI-CARO-003-UTN-and-Growing-Intelligence-Organization.md)
- [SI-CARO-010 — Residual, Inheritance and Proliferation](SI-CARO-010-Residual-Inheritance-and-Proliferation.md)
- [SI-CARO-013 — Industrialization of Intelligence Production](SI-CARO-013-Industrialization-of-Intelligence-Production.md)
- [SI-CARO-016 — Decoupling and Progressive Qualification](SI-CARO-016-Decoupling-and-Progressive-Qualification.md)
- [SI-CARO-030 — SI for SI Research](SI-CARO-030-SI-for-SI-Research.md)

*Editorial note: Figure paths and companion links follow the planned SI-CARO v0.1.0 repository structure; some targets are scheduled for later creation. Repository URLs and research asset names are carried forward from the research context and have not been independently audited for this chapter. Formal DOI identifiers and publication status require verification before release. The method contract, learning levels, proliferation measure and experiments are proposed research designs rather than validated specifications or reported results.*
