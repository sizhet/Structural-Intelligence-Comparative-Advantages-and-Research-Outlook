# MVP Validation Roadmap

**Series:** Structural Intelligence: Comparative Advantages and Research Outlook (SI-CARO)  
**Version:** v0.1.0  
**Date:** 2026-12-14  
**Status:** Proposed engineering and experimental roadmap; no implementation or comparative result is asserted.

## 1. Purpose and engineering philosophy

This roadmap translates the research program into independently executable minimum viable prototypes (MVPs), discriminating experiments and progressively integrated research systems. It operationalizes [SI-CARO-028](../papers/SI-CARO-028-Hypotheses-Baselines-and-MVP-Roadmap.md) and [SI-CARO-029](../papers/SI-CARO-029-Integrated-Research-Systems.md). It inherits the identifiers and laboratory grouping in [Testable Hypotheses](TESTABLE-HYPOTHESES.md), the evidence policy in [Claims and Evidence](CLAIMS-AND-EVIDENCE.md), and the external comparators in [Baselines and Related Work](BASELINES-AND-RELATED-WORK.md).

> Build independently, qualify locally, inherit conditionally, integrate progressively, and co-evolve openly.

The objective is not to demonstrate that every SI mechanism outperforms every established algorithm. It is to identify where structural representation, organization, method production and evolutionary learning provide measurable value, where they do not, and how to improve them. A small reproducible negative result is preferable to a large demonstration whose causal mechanisms cannot be distinguished.

An MVP is a scoped executable mechanism with an explicit contract and a reproducible evaluation, not merely a diagram, a prompt or an attractive interface. A successful execution establishes feasibility within its tested scope; it does not establish comparative advantage or operational authorization. The roadmap is dependency-oriented rather than a calendar or staffing commitment.

## 2. Common experimental infrastructure

Start with a lightweight local harness rather than a comprehensive platform. Use versioned fixtures, deterministic reference implementations where possible, and adapters to existing algorithms. Preserve original observations and record transformations. Use the [machine-readable research registry](../registry/SI-RESEARCH-ASSETS.json) as a navigation input, not as evidence of executable capabilities.

Every laboratory should provide:

- A problem contract: input, output, perspective, assumptions, constraints and acceptance criteria.
- A baseline adapter and an SI candidate adapter with equivalent access to observations and comparable resource budgets.
- A data manifest with source, license, split, version, hash and known limitations; synthetic fixtures must be explicitly identified.
- A run manifest recording code revision, dependencies, model versions, prompts where applicable, seeds, hardware and budgets.
- An independent evaluator, raw outcomes, uncertainty estimates, failure traces and a reproducible command.
- A residual ledger, versioned candidate assets and an explicit promotion, restriction, revision or rejection decision.

The proposed harness can initially use Python, JSON, CSV and SQLite, with optional external libraries for mature search, numerical and graph algorithms. These are suggested implementation choices, not architectural requirements. Prefer a stable adapter over reimplementing an established solver. Separate the experiment configuration from the candidate method so that a method cannot silently redefine its own acceptance criteria.

Suggested layout for future implementation (not an assertion that these directories exist):

```text
implementation/
  common/       # contracts, fixtures, evaluation and run manifests
  lab-a/        # representation and localization
  lab-b/        # UTN organization
  lab-c/        # qualified production
  lab-d/        # residual and inheritance
  lab-e/        # collective intelligence
  lab-f/        # task and contextual control
  lab-g/        # recursive production
  integration/  # matched factorial and longitudinal tests
  reports/      # immutable run summaries and residual references
```

## 3. Seven independently testable laboratories

The following lab identities are local roadmap identifiers, not replacements for existing UTN asset IDs. Each laboratory can be implemented independently with fixtures standing in for dependencies until real adapters are qualified.

### MVP-A — Representation and localization

**Hypotheses:** SI-HYP-001, SI-HYP-002, SI-HYP-004.

Build a small corpus of structured observations with known similarity judgments, deliberately ambiguous cases, update events and constraint targets. Implement a perspective-qualified CCC representation, differential grouping and two-stage localization. Preserve raw observations for second-stage drilldown. Add a bounded Two-Ways CCC candidate generator with an independent forward verifier. Multiple CCC Boolean combinations may be explored as a separate extension, not assumed equivalent to single-CCC inversion.

Compare exact search, a tuned approximate nearest-neighbor index, hybrid retrieval and reranking; for updates compare full rebuild and incremental conventional indexes. For reverse generation compare constrained enumeration or an appropriate solver under matched budgets. Ablate the encoding, grouping and second-stage verification separately. Measure recall at fixed cost, false exclusion, update time, memory, distortion and verified candidate yield. A fast first stage that systematically excludes relevant cases fails its intended contract. Report negative results for difficult perspectives instead of averaging them away.

**Minimum exit artifact:** a replayable query/update benchmark, a forward-verification test suite and a documented accuracy-cost frontier. No specific speedup is required for feasibility; comparative promotion requires a predeclared practical benefit.

### MVP-B — UTN organization

**Hypothesis:** SI-HYP-003.

Use a versioned corpus containing concepts, structures, methods, units, sources, aliases and relations. Introduce deliberate naming collisions, semantic changes, split/merge events and historical versions. Build stable identity lookup, typed relation navigation and a candidate alias resolver. Preserve the distinction between identity, structural role, computational mechanism and research granularity. Do not automatically merge similar labels.

Compare keyword and embedding retrieval, a conventional schema registry and an ontology-backed approach where appropriate. Use identical corpus and annotation budgets. Measure identity precision and recall, false merges, missed alignments, version recovery, reuse success and maintenance cost. Include an unseen naming convention and an external asset import. A successful lookup is not evidence that the retrieved mechanism is applicable.

**Minimum exit artifact:** a versioned registry adapter, identity ground truth, migration tests and a report on ambiguous or unresolved terminology. The existing JSON registry is a starting fixture, not ground truth for all semantic claims.

### MVP-C — Qualified intelligence production

**Hypotheses:** SI-HYP-005, SI-HYP-007.

Choose repeated low-risk workflow or programming tasks with independently specified acceptance tests. Separate proposal, implementation, execution, qualification and promotion. Represent reusable methods as candidate FIU assets with contracts, provenance and versioned dependencies. Introduce a minimal CDE publication gate that records decisions without granting operational permissions automatically. Store rejected candidates and their failure reasons.

Compare a fixed workflow or skill library, fresh generation, a generator-verifier pipeline and the proposed reusable FIU organization. Match model access, test budget and human review effort. Measure accepted task success, false promotion, proposal diversity, cost per qualified method, reuse on held-out tasks and rollback success. Track proposal quality separately from qualification quality; a stricter gate may improve reliability while reducing throughput.

**Minimum exit artifact:** an executable method-production loop, independent acceptance tests, at least one replayed reuse attempt and a tested rejection/rollback path. A generated method is not a learned method unless retained experience changes future production or selection in a measurable way.

### MVP-D — Residual intelligence and conditional inheritance

**Hypothesis:** SI-HYP-006.

Construct a controlled distribution-shift benchmark with known perturbations and misleading correlations. Record the expected behavior, observed discrepancy and competing explanations. Implement residual localization and retrieve candidate support from previously qualified methods. Apply NCII partial, complete or conditional inheritance only within declared applicability boundaries. Test Gaps Cantilever support as a reversible provisional intervention rather than a completed solution.

Compare no adaptation, fresh learning, conventional transfer or fine-tuning and residual-directed inheritance. Include deliberately incompatible source methods and a no-shift control. Measure diagnostic accuracy, adaptation cost, recovery, negative-transfer frequency and remaining residuals. A method that improves the target metric while violating a hard constraint is not qualified. Weak evidence may prioritize probes, but cannot independently authorize promotion.

**Minimum exit artifact:** a shift replay, inheritance decision log, independent verification and a documented case of rejected or restricted transfer.

### MVP-E — Collective intelligence and growing interfaces

**Hypotheses:** SI-HYP-008, SI-HYP-015.

Build replaceable units with explicit input/output contracts and a small Calling Graph. Introduce partner substitution, interface mismatch and controlled component failure. Compare independently learned units with fixed interfaces, jointly learned units with fixed interfaces, jointly learned units with adaptive interfaces, and units with qualified path reorganization. Equalize training and coordination resources as far as practicable and report remaining differences.

Measure task quality, adaptation cost, recovery time, coordination overhead, unfamiliar-partner performance and retention of interface knowledge. Separate structural complementarity from co-evolutionary familiarity using an additional factorial mechanism-presence test. Track co-evolutionary capital as retained interface mappings, coordination methods, shared evidence and path assets rather than treating it as a single unmeasured score. Test portability to a new partner to expose lock-in.

**Minimum exit artifact:** a substitution and failure-recovery harness, a versioned interface asset and comparative traces of successful and unsuccessful recovery. Recovery must preserve task constraints; hidden fallback to an unaccounted external solver invalidates attribution.

### MVP-F — Task and contextual control

**Hypotheses:** SI-HYP-009, SI-HYP-010.

Use a small scheduling or graph-decision simulator with explicit goals, dependencies, resource limits and acceptance criteria. Distinguish Task Graph (what is required), Calling Graph (which intelligence is invoked) and Action Graph (how execution is realized). Implement local task revision and contextual whole-structure scoring as separable mechanisms. Represent perspectives using Subject-SOS role trees; do not substitute an unrelated generic taxonomy. Fixed perspectives are sufficient for the initial MVP; dynamic perspective generation is a later research extension.

Compare conventional scheduling or planning, local scoring, graph attention or learned aggregation, and full replanning. Match observations, constraints and compute. Measure feasibility, objective value, calibration where scores represent probabilities, revision cost and stability under perturbation. Include cases where local decisions conflict with global constraints. Preserve hard constraints outside the learned scoring mechanism.

**Minimum exit artifact:** a simulator, independently checked feasible schedules, a local-revision trace and an ablation of contextual scoring. No claim of general Task Intelligence follows from one scheduling domain.

### MVP-G — Recursive intelligence production

**Hypotheses:** SI-HYP-011, SI-HYP-012, SI-HYP-017.

Use a frozen sequence of future tasks and a versioned research corpus. Implement three distinct learning levels: task execution, production of reusable methods, and improvement of the method-production process itself. Begin with explicit retained methods and only then allow bounded changes to proposal, selection or qualification methods. Explore LLM-to-SI distillation and SI-to-LLM assistance separately before claiming bidirectional reinforcement. Keep model versions and external knowledge access fixed within each comparison.

For the research sub-lab, compare hybrid retrieval plus LLM, UTN-structured retrieval, high-water-mark recovery with conditional inheritance, and residual-driven research method learning. Use blinded evaluators and held-out questions with independently established reference evidence. Measure source fidelity, boundary preservation, repeated-work cost, qualified method yield, cumulative learning and regression on earlier tasks. Record the cost of failed proposals, maintenance and review.

**Minimum exit artifact:** a longitudinal replay with frozen evaluation tasks, versioned method lineage, independent scoring and a rollback test. A single improved answer or a larger method repository does not establish recursive learning.

## 4. Cross-laboratory evaluation

| Hypothesis | Cross-lab experiment | Principal comparator | Required boundary |
|---|---|---|---|
| SI-HYP-013 | Lifecycle cost and quality ledger across A–G | Task-only evaluation and conventional lifecycle accounting | Include maintenance, failures, review and migration; do not hide costs in a composite score |
| SI-HYP-014 | Database replay with in-situ SI adapters | Native SQL and equivalent external pipeline | Equal semantics, access controls, consistency and data movement accounting |
| SI-HYP-016 | Transfer of a qualified method or interface between two domains | Fresh target learning and conventional transfer | Frozen target holdout, explicit source/target assumptions, negative-transfer checks |

For in-situ computing, retain the original data and execution semantics. A pushdown optimization is not a new intelligence mechanism merely because it runs inside a database. Compare both query correctness and total cost. For cross-domain transfer, preserve source identity and create a target-specific applicability record rather than silently replacing the original contract.

## 5. Phased roadmap and exit gates

| Phase | Candidate deliverable | Exit gate |
|---|---|---|
| P0 — Claim preparation | Hypotheses, baseline inventory, data manifests and preregistered contracts | Falsifiable scope, independent metrics, data access and resource limits defined |
| P1 — Local feasibility | MVP-A and MVP-B; minimal common harness | Reproducible execution, limitations and cost instrumentation |
| P2 — Qualified production | MVP-C and MVP-D | Independent tests, versioned assets, rejection and rollback paths |
| P3 — Coordination | MVP-E and MVP-F | Replaceable interfaces, constraint-valid execution and recovery tests |
| P4 — Integrated comparison | Four-group factorial experiment and component ablations | Resource-accounted comparisons, uncertainty and failure analysis |
| P5 — Longitudinal learning | MVP-G and repeated integration trials | Evidence of sustained benefit or documented negative findings |
| P6 — Domain relay | Scoped integrated research systems | Domain-specific validation, independent review and operational boundaries |

Phases express preferred dependencies, not mandatory serial execution. A lab may use qualified external components or fixture adapters. A failed gate triggers a residual investigation, narrower scope, alternative mechanism or termination. It does not automatically justify more complexity. At each gate retain the decision, evidence and conditions for reopening. A feasibility gate may pass with no advantage over the baseline; an advantage claim cannot pass on feasibility alone.

## 6. Integrated experiments and mutual reinforcement

Select two independently testable mechanisms A and B, such as UTN organization and qualified method reuse. Use four groups: G0 baseline, GA baseline plus A, GB baseline plus B, GAB baseline plus both. For a prespecified higher-is-better outcome Q, estimate:

`I_AB = Q_AB - Q_A - Q_B + Q_0`

Positive interaction is superadditive on the selected scale, not proof of overall superiority. Report all four group outcomes, absolute benefit, cost and uncertainty. Use paired task instances and randomized run order where feasible. Do not interpret a nonlinear score transformation as evidence of a mechanism interaction. If the combined architecture has additional resources, report that explicitly and run a budget-matched sensitivity analysis.

The co-evolution experiment in MVP-E is distinct: compare independently trained and jointly trained units, fixed and learned interfaces, and qualified reorganization. A factorial interaction can demonstrate complementarity without demonstrating familiarity acquired through shared experience. A longitudinal comparison must include training history, partner substitutions and held-out environments.

For integrated systems, start with one qualified mechanism and one measurable residual. Add components only when an ablation can distinguish their contribution. Keep a conventional fallback, and log every fallback invocation. An integration success must not retroactively qualify every component claim.

## 7. Three integrated research environments

### Market Informetrics and Structural Intelligence (MI-SESI)

Use historical market observations and events, with trajectory channels (TCI), curve normalization (MCN-MLP) and residual-directed method selection. Begin with offline replay and frozen time-ordered splits. Compare conventional time-series methods, fixed pattern rules and appropriate learned baselines. Prevent look-ahead and survivorship leakage, account for transaction costs and report regime-specific results. A profitable backtest is not authorization for live trading. Start with localization and method qualification rather than execution of financial transactions.

### RDI-based AI Geometrics

Use spatial observations, uncertainty and residual-direction estimates to test CCC localization, conditional inheritance and SI-SQL in-situ computation. Start with synthetic or appropriately licensed historical data and spatially separated holdouts. Compare established geostatistical and numerical methods, with equivalent observations and domain constraints. Evaluate localization quality, uncertainty, data movement and robustness to sparse observations. No claim of mineral discovery or field deployment follows from a synthetic benchmark.

### SI for SI Research

Use the SI-CARO corpus and its registries as an initial research environment. Begin with UTN lookup and high-water-mark recovery, then add conditional inheritance, independent evidence qualification and residual-driven research method learning. Compare hybrid retrieval plus LLM and structured retrieval baselines. Hold out questions and source documents where appropriate, use blinded independent review and record source fidelity. Self-application is a research opportunity, not self-validation. The system must be able to recover counterevidence and challenge its own earlier synthesis.

These environments share contracts and candidate assets, not necessarily a monolithic implementation. Domain-specific adapters and qualification remain necessary. Transfer results must be evaluated independently of source-domain success.

## 8. Measurement, evidence and release discipline

Predeclare primary outcomes, practical effect thresholds, resource budgets and stopping rules before final evaluation. Determine sample sizes using pilot variability or a justified precision target; do not select a threshold after seeing the held-out results. Report uncertainty, repeated seeds, failure rates, missing observations and sensitivity to reasonable configuration changes. Keep tuning data separate from final evaluation data. Record all attempted runs, including timeouts and rejected methods. Where repeated comparisons are exploratory, label them as such and confirm promising findings on fresh data.

Use the E0–E5 framework defined in Claims and Evidence. E2 experiment design is not E3 execution; E3 is not E4 comparative evidence; E4 within one setting is not E5 scaled validation. Assign evidence to a claim, version, perspective and scope, not to a repository as a whole. Negative results may have high evidence maturity. Operational authorization is independent of evidence maturity.

A minimal result record should contain `run_id`, `hypothesis_ids`, `claim_ids`, `asset_versions`, `dataset_manifest`, `baseline_config`, `candidate_config`, `budget`, `metrics`, `uncertainty`, `constraint_violations`, `failure_traces`, `residual_ids`, `review_status` and `decision`. The schema is proposed; it does not modify the existing JSON registry. Record unknown values explicitly rather than inventing measurements.

## 9. Minimum viable implementation sequence and risk control

A practical first increment is a small A/B harness using a shared structured corpus, followed by a C/D loop using the same versioned asset contracts. This makes localization, identity, qualification and inheritance independently observable. E/F can proceed in parallel with simulated interfaces and tasks. G should start with a fixed research retrieval benchmark before introducing recursive changes. Choose the smallest next experiment that distinguishes competing explanations; the final research priorities may revise this order.

Avoid premature architecture expansion, weak baselines, evaluator leakage, correlated evidence, false identity merges, uncontrolled proliferation, negative transfer and co-evolutionary lock-in. Cap recursive depth, candidate counts, runtime and resource use. Preserve immutable evaluation fixtures and previous qualified versions. Require independent review for promotion and maintain a tested rollback path. Treat unexpected changes in cost, quality or constraint compliance as residuals rather than suppressing them.

The first implementation release should provide a reproducible command, sample fixtures, baseline and candidate outputs, limitations and a residual report. A documentation-only release should be explicitly labeled as such. A failed prototype can be released as a negative result if its provenance and evaluation are clear.

## 10. Open Relay and conclusion

Contributors may implement a single adapter, supply a stronger baseline, design a discriminating experiment, audit an identity mapping, reproduce a negative result or propose a new domain fixture. Use [Open Residuals and Relay](OPEN-RESIDUALS-AND-RELAY.md) to identify the unresolved question and [Research Guidance Principles](RESEARCH-GUIDANCE-PRINCIPLES.md) to document the chosen approach. Preserve independent implementations and incompatible alternatives until evidence supports alignment.

The roadmap itself is a candidate method for producing research intelligence. Its scheduling, experimental contracts, qualification gates and integration choices should be evaluated and revised through experience. Learning how to build and qualify intelligence is a research object, not merely project administration.

> Build the smallest mechanism that can be tested, preserve the evidence that can challenge it, and grow only what earns its next qualification.

**Editorial boundary:** All laboratory designs, phase gates and implementation choices are proposed. No experimental results, implementation status, staffing commitments or external DOI verification are asserted. Existing registry identities and files are not modified by this document.
