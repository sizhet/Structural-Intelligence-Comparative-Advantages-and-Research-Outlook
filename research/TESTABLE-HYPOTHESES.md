# Testable Hypotheses

**Series:** Structural Intelligence: Comparative Advantages and Research Outlook (SI-CARO)  
**Version:** v0.1.0  
**Date:** 2026-12-14  
**Status:** Proposed experimental designs; not executed or empirically qualified.

## 1. Purpose and scope

This document operationalizes the [Claims and Evidence](CLAIMS-AND-EVIDENCE.md) registry into discriminating experiments. It preserves the twelve principal hypothesis families in SI-CARO-028 and adds five complementary experiments to cover the remaining claims. The identifiers `SI-HYP-001` through `SI-HYP-017` are local candidate identities, not evidence identifiers. A single hypothesis can address several claims, but each claim must be assessed separately. The [high-water marks](RESEARCH-HIGH-WATER-MARKS.md) and [guidance principles](RESEARCH-GUIDANCE-PRINCIPLES.md) provide conceptual provenance, not experimental results.

> The purpose of comparative validation is to discover the conditions under which intelligence works, fails, transfers and improves—not to certify a research program in advance.

## 2. Common experimental contract

Before running a confirmatory experiment, freeze the mechanism version, comparator versions, task population, split strategy, resource envelope, primary endpoint, direction of improvement, minimum practically important effect (delta), acceptable degradation margins, exclusion rules, sample-size rationale and statistical analysis. Use a separate pilot to estimate variance and feasibility; do not tune on the final test set. Record random seeds, hardware, model access, data snapshots, prompts, failed runs and human effort. Match resources where feasible and report actual consumption as well as the budget. Strong external baselines must receive comparable tuning opportunities. For longitudinal experiments, account for accumulated training, qualification, storage and maintenance costs, not merely inference cost.

For a higher-is-better endpoint define D = Q_treatment - Q_baseline; for a lower-is-better endpoint reverse the sign. The candidate alternative is D > delta, with all mandatory constraints satisfied. The null is D <= delta. A confidence interval wholly above delta supports the bounded superiority claim; an interval wholly below or at delta weighs against practical superiority; an interval crossing delta is inconclusive. An observed hard constraint violation disqualifies the affected run from operational acceptance regardless of mean utility. Report effect sizes and uncertainty, not just significance. Use paired or clustered analysis when tasks share data, components or trajectories; correct for multiplicity in confirmatory families. Do not interpret failure to reject a null as equivalence. Establish equivalence with a prespecified margin and appropriate interval or test.

## 3. Principal and complementary hypotheses

### SI-HYP-001 — CCC localization

**Claim links:** `SI-CLAIM-002`, `SI-CLAIM-004`

**Candidate mechanism and prediction.** Perspective-qualified CCC representations can improve candidate retrieval under a fixed verification budget. Complementary localization channels can improve recall at matched end-to-end cost.

**Experimental population and controls.** Held-out queries with independently labeled relevant items; include rare and ambiguous queries. Use identical held-out instances across arms where feasible; separate tuning and evaluation.

**Comparator arms.** Best tuned feature or embedding retrieval; hybrid lexical-vector retrieval; CCC only; CCC plus complementary channels.

**Primary endpoint.** Recall at fixed total verification budget.

**Secondary endpoints and guardrails.** Latency, distortion, rare-class recall and false exclusions.

**Disconfirmation or restriction.** No meaningful recall gain or unacceptable rare-class loss. Apply the common interval-based decision rule; an inconclusive result is not evidence of superiority.

**Evidence status:** untested; evidence IDs empty; operational authorization not assessed.

### SI-HYP-002 — Differential tree maintenance

**Claim links:** `SI-CLAIM-003`

**Candidate mechanism and prediction.** Incremental differential organization can reduce update and search cost while retaining relevant candidates.

**Experimental population and controls.** Replay identical insert, delete and distribution-shift streams at increasing collection sizes. Use identical held-out instances across arms where feasible; separate tuning and evaluation.

**Comparator arms.** Flat scan; tuned dynamic index; differential tree with frozen split policy; adaptive differential tree.

**Primary endpoint.** Amortized update plus query cost at matched recall.

**Secondary endpoints and guardrails.** Memory, rebuild cost, tail latency and branch loss.

**Disconfirmation or restriction.** Savings disappear after maintenance or recall falls below the floor. Apply the common interval-based decision rule; an inconclusive result is not evidence of superiority.

**Evidence status:** untested; evidence IDs empty; operational authorization not assessed.

### SI-HYP-003 — UTN identity and reuse

**Claim links:** `SI-CLAIM-006`, `SI-CLAIM-022`

**Candidate mechanism and prediction.** Stable identities with versioned semantics can reduce asset localization and reuse errors across research sources. Separating structural role from mechanism and granularity can improve asset substitution and composition.

**Experimental population and controls.** Versioned assets with renames, splits, merges, homonyms and role changes; blind identity labels. Use identical held-out instances across arms where feasible; separate tuning and evaluation.

**Comparator arms.** Metadata search; ontology-backed retrieval; UTN stable IDs; UTN with qualified lineage.

**Primary endpoint.** Correct asset reuse rate.

**Secondary endpoints and guardrails.** False merges, stale versions, integration time and registry maintenance.

**Disconfirmation or restriction.** No gain over ontology baseline or increased unsafe substitution. Apply the common interval-based decision rule; an inconclusive result is not evidence of superiority.

**Evidence status:** untested; evidence IDs empty; operational authorization not assessed.

### SI-HYP-004 — Two-Ways CCC candidate generation

**Claim links:** `SI-CLAIM-005`

**Candidate mechanism and prediction.** Reverse CCC search including Boolean combinations can generate useful feasible candidates for forward verification.

**Experimental population and controls.** Constraint problems with known feasible solutions, including multi-CCC Boolean expressions and infeasible cases. Use identical held-out instances across arms where feasible; separate tuning and evaluation.

**Comparator arms.** Constraint solver; retrieval; reverse CCC single predicate; reverse CCC Boolean composition with forward verification.

**Primary endpoint.** Verified feasible yield per budget.

**Secondary endpoints and guardrails.** Coverage, duplicate rate, false acceptance and verification cost.

**Disconfirmation or restriction.** No yield gain or any violation of mandatory acceptance constraints. Apply the common interval-based decision rule; an inconclusive result is not evidence of superiority.

**Evidence status:** untested; evidence IDs empty; operational authorization not assessed.

### SI-HYP-005 — Progressive qualification

**Claim links:** `SI-CLAIM-019`, `SI-CLAIM-009`

**Candidate mechanism and prediction.** Separating proposal, implementation and qualification can improve qualified yield per unit cost. Reusable intelligence primitives can reduce effort for producing new qualified methods.

**Experimental population and controls.** Repeated method-generation tasks with seeded easy-to-detect and subtle defects. Use identical held-out instances across arms where feasible; separate tuning and evaluation.

**Comparator arms.** Integrated generation; generate-and-test; staged proposal/implementation/qualification; staged plus learned early exclusion.

**Primary endpoint.** Qualified methods per total cost.

**Secondary endpoints and guardrails.** False rejection, defect escape, diversity and evaluator cost.

**Disconfirmation or restriction.** Yield does not improve or independent defect escape exceeds tolerance. Apply the common interval-based decision rule; an inconclusive result is not evidence of superiority.

**Evidence status:** untested; evidence IDs empty; operational authorization not assessed.

### SI-HYP-006 — Residual-directed conditional inheritance

**Claim links:** `SI-CLAIM-014`, `SI-CLAIM-015`

**Candidate mechanism and prediction.** Structured residual localization can reduce diagnostic and adaptation cost. Conditional inheritance and active gap support can improve adaptation with limited evidence.

**Experimental population and controls.** Shifted tasks with labeled failure causes and scarce adaptation evidence. Use identical held-out instances across arms where feasible; separate tuning and evaluation.

**Comparator arms.** No transfer; unconditional transfer; conventional error analysis; RDI plus NCII with active gap probes.

**Primary endpoint.** Adaptation cost to reach target quality.

**Secondary endpoints and guardrails.** Negative transfer, probe cost, residual localization accuracy.

**Disconfirmation or restriction.** No cost reduction or harmful inheritance exceeds tolerance. Apply the common interval-based decision rule; an inconclusive result is not evidence of superiority.

**Evidence status:** untested; evidence IDs empty; operational authorization not assessed.

### SI-HYP-007 — FIU method production

**Claim links:** `SI-CLAIM-010`, `SI-CLAIM-011`, `SI-CLAIM-016`

**Candidate mechanism and prediction.** Retaining qualified method assets can improve cumulative adaptation compared with fresh generation. Mother-child FIU organization can reduce the cost of producing qualified workflow variants. Qualification-gated proliferation can retain useful variants while limiting maintenance burden.

**Experimental population and controls.** Chronological workflow variants with changing constraints and reusable subflows. Use identical held-out instances across arms where feasible; separate tuning and evaluation.

**Comparator arms.** Manual or fixed templates; fresh agent generation; reusable FIU families; FIU plus gated proliferation.

**Primary endpoint.** Cost per independently qualified workflow variant.

**Secondary endpoints and guardrails.** Reuse rate, maintenance burden, diversity and rollback success.

**Disconfirmation or restriction.** Lifecycle cost does not improve or accumulated variants degrade quality. Apply the common interval-based decision rule; an inconclusive result is not evidence of superiority.

**Evidence status:** untested; evidence IDs empty; operational authorization not assessed.

### SI-HYP-008 — Growing interfaces and recovery

**Claim links:** `SI-CLAIM-007`, `SI-CLAIM-020`, `SI-CLAIM-021`, `SI-CLAIM-024`

**Candidate mechanism and prediction.** Local node and link intelligence can reduce coordination cost without sacrificing global constraints. Joint learning can accumulate reusable coordination assets beyond independent unit learning. Learned interfaces and qualified path reorganization can improve recovery after component failure. Independent qualification with shared learning can preserve portability while improving coordination.

**Experimental population and controls.** Multi-unit simulated workflows with unseen partner substitutions and injected failures. Use identical held-out instances across arms where feasible; separate tuning and evaluation.

**Comparator arms.** Independent learning/fixed interfaces; joint learning/fixed interfaces; joint learning/learned interfaces; learned interfaces plus qualified path reorganization.

**Primary endpoint.** Recovery success within fixed budget.

**Secondary endpoints and guardrails.** Recovery time, coordination overhead, portability and normal-task quality.

**Disconfirmation or restriction.** Recovery does not improve or partner replacement causes unacceptable degradation. Apply the common interval-based decision rule; an inconclusive result is not evidence of superiority.

**Evidence status:** untested; evidence IDs empty; operational authorization not assessed.

### SI-HYP-009 — Contextual whole-structure scoring

**Claim links:** `SI-CLAIM-012`, `SI-CLAIM-013`

**Candidate mechanism and prediction.** Explicit perspectives and control planes can improve constraint handling in heterogeneous tasks. Contextual whole-structure scoring can improve decisions when local scores omit important dependencies.

**Experimental population and controls.** Graph decisions with controlled dependency strength, including cases where local scoring suffices. Use identical held-out instances across arms where feasible; separate tuning and evaluation.

**Comparator arms.** Local score aggregation; tuned graph model; contextual Transformer scoring; contextual scoring with perspective controls.

**Primary endpoint.** Held-out decision utility under constraints.

**Secondary endpoints and guardrails.** Calibration, inference cost, constraint violations and dependency sensitivity.

**Disconfirmation or restriction.** No benefit on dependency-rich cases or costs erase benefit. Apply the common interval-based decision rule; an inconclusive result is not evidence of superiority.

**Evidence status:** untested; evidence IDs empty; operational authorization not assessed.

### SI-HYP-010 — Task graph local revision

**Claim links:** `SI-CLAIM-025`

**Candidate mechanism and prediction.** Separating task, calling and action graphs may reduce replanning cost under changing constraints.

**Experimental population and controls.** Scheduling simulation with unseen changes to resources, goals and dependencies. Use identical held-out instances across arms where feasible; separate tuning and evaluation.

**Comparator arms.** Conventional planner; LLM planner; explicit Task Graph; separated Task/Calling/Action Graphs with local revision.

**Primary endpoint.** Replanning cost at matched feasible completion.

**Secondary endpoints and guardrails.** Makespan, constraint violations, global replanning frequency.

**Disconfirmation or restriction.** No reduction in replanning cost or feasibility deteriorates. Apply the common interval-based decision rule; an inconclusive result is not evidence of superiority.

**Evidence status:** untested; evidence IDs empty; operational authorization not assessed.

### SI-HYP-011 — LLM-SI bidirectional distillation

**Claim links:** `SI-CLAIM-008`

**Candidate mechanism and prediction.** Bidirectional distillation can improve reuse of explicit methods and expose transferable implicit LLM behavior.

**Experimental population and controls.** Held-out task families with explicit method assets and fixed model access. Use identical held-out instances across arms where feasible; separate tuning and evaluation.

**Comparator arms.** Prompt-only; retrieval; one-way distillation; bidirectional distillation with independent verification.

**Primary endpoint.** Verified transfer success at matched lifecycle budget.

**Secondary endpoints and guardrails.** Token cost, provenance, hallucination and negative transfer.

**Disconfirmation or restriction.** No gain over retrieval or increased unsupported outputs. Apply the common interval-based decision rule; an inconclusive result is not evidence of superiority.

**Evidence status:** untested; evidence IDs empty; operational authorization not assessed.

### SI-HYP-012 — Recursive method production

**Claim links:** `SI-CLAIM-017`, `SI-CLAIM-028`

**Candidate mechanism and prediction.** Learning how to produce methods can improve later method-production efficiency. Residual-driven research method learning may reduce repeated research effort while preserving independent criticism.

**Experimental population and controls.** Chronological task episodes with separate training and future evaluation periods. Use identical held-out instances across arms where feasible; separate tuning and evaluation.

**Comparator arms.** Fixed production policy; reusable methods; learned production policy; residual-driven recursive research FIU.

**Primary endpoint.** Future qualified method-production cost.

**Secondary endpoints and guardrails.** Learning overhead, forgetting, drift and independent criticism quality.

**Disconfirmation or restriction.** Future savings fail to repay learning overhead or quality declines. Apply the common interval-based decision rule; an inconclusive result is not evidence of superiority.

**Evidence status:** untested; evidence IDs empty; operational authorization not assessed.

### SI-HYP-013 — Lifecycle benchmarks

**Claim links:** `SI-CLAIM-001`

**Candidate mechanism and prediction.** Repeated-task evaluation including adaptation and production cost can distinguish systems that are indistinguishable on single-task accuracy.

**Experimental population and controls.** Repeated task streams with equal initial quality and different adaptation burdens. Use identical held-out instances across arms where feasible; separate tuning and evaluation.

**Comparator arms.** Single-task ranking versus lifecycle ranking using identical systems and workloads.

**Primary endpoint.** Predictive validity for held-out lifecycle utility.

**Secondary endpoints and guardrails.** Ranking stability, accounting overhead and sensitivity to cost weights.

**Disconfirmation or restriction.** Broader metrics add no predictive value or reward bookkeeping. Apply the common interval-based decision rule; an inconclusive result is not evidence of superiority.

**Evidence status:** untested; evidence IDs empty; operational authorization not assessed.

### SI-HYP-014 — In-situ hybrid computing

**Claim links:** `SI-CLAIM-018`

**Candidate mechanism and prediction.** In-situ hybrid computation can preserve evidence and reduce unnecessary data movement.

**Experimental population and controls.** Versioned database workloads with evidence lineage and selective queries. Use identical held-out instances across arms where feasible; separate tuning and evaluation.

**Comparator arms.** Database-native execution; exported pipeline; hybrid SI-SQL implementation.

**Primary endpoint.** Bytes moved at matched correctness.

**Secondary endpoints and guardrails.** Latency, provenance completeness, memory and integration cost.

**Disconfirmation or restriction.** Data movement savings vanish or evidence fidelity decreases. Apply the common interval-based decision rule; an inconclusive result is not evidence of superiority.

**Evidence status:** untested; evidence IDs empty; operational authorization not assessed.

### SI-HYP-015 — Mechanism interaction

**Claim links:** `SI-CLAIM-023`

**Candidate mechanism and prediction.** Selected mechanism pairs can yield positive interaction effects under matched budgets.

**Experimental population and controls.** Preselected CCC/localization or RDI/NCII pair on identical task instances. Use identical held-out instances across arms where feasible; separate tuning and evaluation.

**Comparator arms.** Neither mechanism; A only; B only; A+B, with matched resource envelopes.

**Primary endpoint.** Factorial interaction on prespecified utility scale.

**Secondary endpoints and guardrails.** Absolute utility, costs and uncertainty across task families.

**Disconfirmation or restriction.** Interaction is not meaningfully positive or combined utility is inferior. Apply the common interval-based decision rule; an inconclusive result is not evidence of superiority.

**Evidence status:** untested; evidence IDs empty; operational authorization not assessed.

### SI-HYP-016 — Cross-domain conditional transfer

**Claim links:** `SI-CLAIM-026`

**Candidate mechanism and prediction.** Shared contracts may enable qualified transfer among market, geospatial and research workflows.

**Experimental population and controls.** Market historical replay, spatial holdout and research retrieval; transfer only contracts qualified for target scope. Use identical held-out instances across arms where feasible; separate tuning and evaluation.

**Comparator arms.** Independent domain implementation; shared fixed contracts; conditional transfer with target qualification.

**Primary endpoint.** Target adaptation cost at matched domain quality.

**Secondary endpoints and guardrails.** Negative transfer, integration overhead and domain-specific errors.

**Disconfirmation or restriction.** No target savings or domain constraints are violated. Apply the common interval-based decision rule; an inconclusive result is not evidence of superiority.

**Evidence status:** untested; evidence IDs empty; operational authorization not assessed.

### SI-HYP-017 — High-water-mark recovery

**Claim links:** `SI-CLAIM-027`

**Candidate mechanism and prediction.** Structured recovery can improve research continuity without increasing unsupported assertions.

**Experimental population and controls.** Blinded research questions with independently curated source passages and known caveats. Use identical held-out instances across arms where feasible; separate tuning and evaluation.

**Comparator arms.** Hybrid retrieval plus LLM; UTN localization; HWM recovery plus conditional inheritance.

**Primary endpoint.** Correct recovery of prior insights and caveats.

**Secondary endpoints and guardrails.** Unsupported assertions, source accuracy, time and duplicate work.

**Disconfirmation or restriction.** No recovery gain or unsupported assertion rate increases. Apply the common interval-based decision rule; an inconclusive result is not evidence of superiority.

**Evidence status:** untested; evidence IDs empty; operational authorization not assessed.

## 4. Bottom-up laboratory organization

| Lab | Hypotheses | Minimum deliverable |
|---|---|---|
| A — Representation and localization | 001, 002, 004 | Labeled query and constraint benchmark; update replay; forward verifier |
| B — UTN organization | 003 | Versioned asset corpus with identity ground truth |
| C — Qualified production | 005, 007 | Repeated workflow tasks and independent acceptance tests |
| D — Residual and inheritance | 006 | Controlled shift and negative-transfer benchmark |
| E — Collective intelligence | 008, 015 | Partner substitution and factorial interaction harness |
| F — Task and contextual control | 009, 010 | Graph decision and scheduling simulator |
| G — Recursive production | 011, 012, 017 | Frozen future tasks and blinded research evaluation |
| Cross-lab evaluation | 013, 014, 016 | Lifecycle ledger, database replay and domain holdouts |

Begin with independently executable local mechanisms rather than an integrated SI platform. Only combine mechanisms after establishing their contracts and basic feasibility. A failed local test may motivate revision, a restricted scope or a competing mechanism; it need not block unrelated laboratories. The lab grouping is a scheduling proposal, not a dependency proof.

## 5. Interaction, co-evolution and causal attribution

For a pair A and B, define the factorial contrast I_AB = Q_AB - Q_A - Q_B + Q_0 on a prespecified higher-is-better scale. Estimate uncertainty using paired task instances or randomized assignment as appropriate. Positive interaction is scale-dependent and does not establish absolute superiority. Report all four arm outcomes, costs and failure rates. Separate static complementarity from the additional effect of shared learning: compare independently trained units and jointly trained units with matched training opportunities, then introduce learned interfaces and path reorganization as distinct interventions. The four-arm recovery design in H008 estimates incremental package effects; additional factorial ablations are required to isolate interface learning from path reorganization or their interaction. Evaluate unfamiliar partners to distinguish reusable coordination assets from narrow co-adaptation.

## 6. Domain-specific evaluation boundaries

Market experiments must use chronological splits, point-in-time inputs, realistic transaction costs where applicable, and no future information. Historical simulation is not live trading validation. Geospatial experiments require spatially separated holdouts, provenance and attention to sampling bias; spatial autocorrelation can inflate random-split results. Research intelligence experiments require blinded questions, independently adjudicated source evidence, and explicit measurement of unsupported claims. The system under test must not be its sole evaluator. Across domains, report target-specific endpoints separately before considering any aggregate utility. Do not transfer a qualification grade solely because two assets share a UTN identity or similar CCC representation.

## 7. Evidence record and progressive qualification

Each run should produce a versioned evidence record with hypothesis and claim IDs, protocol hash, implementation version, data snapshot, comparator settings, resource ledger, raw outcomes, uncertainty estimates, deviations, reviewer identity and reproducibility instructions. Preserve negative, null, inconclusive and invalidated runs with explicit status. Exploratory results can motivate a new version but cannot retroactively change the confirmatory endpoint. A CDE Publication Gate may promote a bounded claim, restrict its scope, request revision or reject it; publication of an experimental record is distinct from authorization to deploy a method. Evidence levels follow Claims and Evidence: a design is not an executable MVP, and an executable MVP is not comparative evidence.

## 8. Residual-driven experimental learning

Treat unexplained errors, negative transfer, missing controls, inconsistent scoring and excessive experiment cost as research residuals. Use RDI to localize the residual, NCII to propose conditional inheritance from related protocols, and low-cost probes to discriminate competing explanations. Retain the original protocol and its outcomes before revising it. Method learning can improve experiment selection, but a learned evaluator must be independently checked against frozen tasks and external criteria. A failed mechanism can still yield a qualified diagnostic method or a useful boundary condition. This is a candidate route toward Learning How to Qualify Intelligence.

## 9. Open Relay and next steps

Contributions are invited in the form of stronger comparators, formal counterexamples, executable benchmarks, independent replications, cost accounting, negative results and alternative explanations. Priority should be given to inexpensive tests that discriminate mechanisms, rather than demonstrations that merely reproduce their intended behavior. The planned Baselines and Related Work and MVP Validation Roadmap documents will refine comparator selection and implementation order. The existing [machine-readable registry](../registry/SI-RESEARCH-ASSETS.json) remains unchanged; these hypothesis identities are proposed for a later reviewed extension.

> Generate freely, test discriminatingly, qualify independently, and learn from every outcome.

**Editorial note:** All protocols and endpoints are proposed. Numerical effect margins, sample sizes, dataset versions and implementation details must be specified during protocol preparation; none are represented as measured results. The 17 hypotheses are selective and revisable, not a complete inventory of possible SI experiments.
