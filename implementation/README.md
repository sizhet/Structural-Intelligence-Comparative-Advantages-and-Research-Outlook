# SI-CARO — Implementation and Experimental Engineering

**Structural Intelligence: Comparative Advantages and Research Outlook (SI-CARO)**  
**Version:** v0.1.0  
**Status:** Proposed implementation program and engineering entry point; not a software release.

[Repository overview](../README.md) · [Start here](../START-HERE.md) · [Research compass](../AUTHORS-RESEARCH-COMPASS.md) · [Validation roadmap](../research/MVP-VALIDATION-ROADMAP.md)

## 1. Purpose

This directory is the engineering entry point for translating SI-CARO's research synthesis into executable, independently qualified intelligence mechanisms. Its purpose is not to build an all-in-one SI platform before the constituent mechanisms are understood. It is to develop small, reproducible experiments, retain qualified methods, and investigate whether their composition produces measurable systemic benefits.

The three foundational axes provide complementary engineering responsibilities:

| Axis | Initial engineering objects | Research objective |
|---|---|---|
| Structural Computation | CCC, metric views, differential organization, localization, Two-Ways CCC | Make intelligence computable |
| Intelligence Organization | UTN identities, typed relations, interfaces, perspectives, Calling Graphs | Make intelligence organizable |
| Growing Intelligence | Method Learning, FIU, residual diagnosis, NCII, qualification and lineage | Make intelligence growable |

Collective learning and evolutionary intelligence connect these axes. Their proposed benefits must be evaluated rather than assumed.

> Build independently, qualify locally, inherit conditionally, integrate progressively, and co-evolve openly.

## 2. Current status and prerequisites

The v0.1.0 research release provides papers, registries, experimental designs and worked examples. This README does not install or execute an SI runtime. The proposed laboratory directories below are future implementation locations, not claims of existing code. The examples are useful starting fixtures; their illustrative outcomes must not be treated as general comparative evidence.

Before implementing a mechanism, consult:

- [Research guidance principles](../research/RESEARCH-GUIDANCE-PRINCIPLES.md) and [research priorities](../research/RESEARCH-PRIORITIES.md).
- [Testable hypotheses](../research/TESTABLE-HYPOTHESES.md), [claims and evidence](../research/CLAIMS-AND-EVIDENCE.md), and [external baselines](../research/BASELINES-AND-RELATED-WORK.md).
- [Open residuals](../research/OPEN-RESIDUALS-AND-RELAY.md) and [research high-water marks](../research/RESEARCH-HIGH-WATER-MARKS.md).
- [Machine-readable research assets](../registry/SI-RESEARCH-ASSETS.json) and [terminology and aliases](../registry/SI-TERMINOLOGY-AND-ALIASES.md).

Use stable research IDs to connect engineering work to these assets. A registry entry identifies a research object; it does not establish that the object is executable, applicable or validated.

## 3. Proposed implementation layout

```text
implementation/
  README.md
  common/       # contracts, fixtures, evaluators, manifests
  lab-a/        # representation and localization
  lab-b/        # UTN organization
  lab-c/        # qualified intelligence production
  lab-d/        # residual and conditional inheritance
  lab-e/        # collective intelligence and interfaces
  lab-f/        # task and contextual control
  lab-g/        # recursive intelligence production
  integration/  # factorial, longitudinal and domain tests
  reports/      # versioned run reports and residual references
```

Python, JSON, CSV and SQLite are suggested initial tools, not mandatory architectural dependencies. Mature numerical solvers, database engines, retrieval systems and graph libraries should be reused through explicit adapters. Use SI-SQL or other in-situ execution mechanisms when appropriate; compare them against native and export-based alternatives. Keep raw observations accessible for evidence drilldown.

Each lab should eventually contain a README, problem contract, fixtures and data manifest, baseline and candidate adapters, independent tests, run instructions, results and residual ledger. Begin with the smallest useful subset. Do not create empty infrastructure merely to satisfy a directory convention.

## 4. Seven independently testable laboratories

The lab labels inherit the existing roadmap. They are not new UTN identities or replacements for hypothesis IDs.

| Lab | Hypotheses | Minimum engineering deliverable |
|---|---|---|
| A — Representation and localization | SI-HYP-001, 002, 004 | Replayable query/update benchmark and reverse-generation verifier |
| B — UTN organization | SI-HYP-003 | Versioned identity adapter and migration tests |
| C — Qualified production | SI-HYP-005, 007 | Executable FIU production and independent qualification loop |
| D — Residual and inheritance | SI-HYP-006 | Controlled shift replay and inheritance decision log |
| E — Collective intelligence | SI-HYP-008, 015 | Replaceable units, interface tests and failure-recovery comparison |
| F — Task and contextual control | SI-HYP-009, 010 | Contextual scoring and constrained task-replanning benchmark |
| G — Recursive production | SI-HYP-011, 012, 017 | Versioned production-policy comparison and held-out research recovery |

### Lab A — Representation and localization

Build a small corpus with explicit perspectives, raw observations, CCC representations and known relevance judgments. Compare exact search, tuned approximate retrieval and hybrid retrieval against differential organization and two-stage localization. Measure recall at matched end-to-end cost, update overhead, false exclusion and distortion. For Two-Ways CCC, generate bounded candidates and verify them forward against constraints; treat multi-CCC Boolean combinations as a separately testable extension. Preserve original evidence when encoding loses information.

### Lab B — UTN organization

Start from the existing registry as a fixture. Implement identity lookup, alias resolution, typed relationships and version recovery. Inject collisions, renames, splits and merges. Compare conventional registry and retrieval approaches. Measure false merges, missed alignments, maintenance effort and downstream reuse. Keep identity stable while semantics evolve; distinguish structural role, computational mechanism and research granularity. Similarity alone must not trigger irreversible merging.

### Lab C — Qualified intelligence production

Separate proposal, implementation, execution, qualification and promotion. Represent candidate methods and FIUs with explicit contracts, dependencies, provenance and version history. Compare fresh generation, fixed skill libraries and generator-verifier workflows. Measure cost per qualified method, false promotion, held-out reuse and rollback. The CDE publication gate records a qualification decision; it does not confer operational authorization. Retain failed candidates and learn from their residuals.

### Lab D — Residual intelligence and inheritance

Introduce controlled perturbations with known causes and misleading correlations. Localize discrepancies, retrieve candidate support and test partial or complete inheritance within declared applicability conditions. Compare no adaptation, fresh learning and conventional transfer. Measure diagnostic accuracy, adaptation cost, negative transfer and remaining residuals. Gaps Cantilever support is provisional until independently qualified. Include incompatible donors and reversible rejection paths.

### Lab E — Collective learning and growing interfaces

Use replaceable units with explicit contracts and a small Calling Graph. Compare independent learning with fixed interfaces, joint learning with fixed interfaces, joint learning with adaptive interfaces, and qualified path reorganization. Inject partner changes and component failures. Measure recovery, coordination cost, unfamiliar-partner performance and retained interface knowledge. Separate structural complementarity from co-evolutionary familiarity through additional factorial tests. Preserve portable interface assets rather than optimizing only for familiar partners.

### Lab F — Task and contextual control

Separate Task Graph (what is required), Calling Graph (which intelligence is invoked) and Action Graph (how the task is realized). Test constrained replanning and contextual whole-structure scoring against conventional planners, local scoring and appropriate graph models. Preserve Subject-SOS role organization and explicit perspectives. Measure constraint satisfaction, scoring calibration, revision cost and task quality. A feasible task plan does not establish executable action capability.

### Lab G — Recursive intelligence production

Compare fixed production policies, fresh LLM generation, one-way and bidirectional distillation, and retained method-learning policies over chronological task sequences. Include research high-water-mark recovery with blinded questions and independent assessment. Freeze evaluation sets and track cumulative compute, human review and maintenance costs. Distinguish learning a method from learning how to produce or qualify methods. Improvements must survive held-out tasks and regression checks; recursive change is not inherently progress.

## 5. Worked examples as engineering entry points

| Existing example | Suggested initial use |
|---|---|
| [EX-001 — Research topic localization](../examples/EX-001-New-Research-Topic-Localization.md) | A/B/F: retrieval and scheduling repair fixtures |
| [EX-002 — Cross-DOI inheritance](../examples/EX-002-Cross-DOI-Intelligence-Inheritance.md) | D/F: applicability and resource-conflict tests |
| [EX-003 — High-water-mark recovery](../examples/EX-003-Research-High-Water-Mark-Recovery.md) | B/G: research recovery packets and blinded evaluation |
| [EX-004 — Co-evolutionary interfaces](../examples/EX-004-Co-Evolutionary-Interface-Lab.md) | E: unit conversion, version mismatch and recovery |
| [EX-005 — Progressive qualification](../examples/EX-005-Progressive-Method-Qualification.md) | C: independent feasibility and optimality tests |
| [EX-006 — Growing UTN](../examples/EX-006-Growing-UTN-for-SI-Research.md) | B: experimental identity and lineage operations |

Extract fixtures into executable tests without changing the original research examples. Document which assertions are reproduced and which require new evidence.

## 6. Common contracts and experimental records

Every candidate mechanism should declare input/output semantics, perspective, constraints, dependencies, resource budget, state changes, applicability and failure behavior. Every run should retain code revision, dataset provenance and hashes, split, configuration, seeds, model and prompt versions where relevant, baseline configuration, raw outcomes, uncertainty and residuals.

A suggested minimal run manifest (illustrative, not a registered schema or executed run):

```yaml
run_id: null
hypothesis_ids: [SI-HYP-003]
claim_ids: [SI-CLAIM-006]
asset_version: null
code_revision: null
data_manifest: null
baseline: null
candidate: null
budget: null
seed: null
evaluator_version: null
metrics: []
results_uri: null
residual_ids: []
qualification_decision: pending
operational_authorization: not_assessed
```

Keep experimental records separate from the research registry until review. Do not populate evidence fields with proposed results. Preserve negative and inconclusive runs. Record the scope of each qualification and any restrictions.

## 7. Dependency-oriented implementation and qualification

| Phase | Engineering objective |
|---|---|
| P0 | Prepare claims, contracts, datasets, baselines and acceptance criteria |
| P1 | Establish local feasibility in A and B |
| P2 | Establish qualified production and inheritance in C and D |
| P3 | Investigate coordination and contextual control in E and F |
| P4 | Compare integrated mechanisms and their interactions |
| P5 | Test longitudinal and recursive learning in G |
| P6 | Conduct conditional cross-domain relay and integrated system tests |

These phases are dependencies, not deadlines. Labs may proceed in parallel with explicit fixtures and independently qualified adapters. Exit criteria must be defined before each experiment.

Evidence maturity is a separate dimension: E0 observation or hypothesis; E1 conceptual framework; E2 specification or experiment design; E3 executable MVP; E4 comparative quantitative evidence; E5 scaled validation. Assign maturity to scoped claims and versions, not entire repositories. Negative results can constitute mature evidence. Operational authorization and formal proof remain separate from this scale.

Use independent acceptance tests and predeclared practical effect thresholds. Match data, compute, model access and human effort; report uncertainty and full lifecycle costs. A successful run establishes only the tested scope. Promotion, restriction, revision or rejection must be explicit and reversible where feasible.

## 8. Testing systemic mutual reinforcement

Do not infer systemic advantage from two individually promising mechanisms. For a higher-is-better metric Q, compare four matched configurations: baseline Q0, mechanism A only QA, mechanism B only QB, and both QAB. The interaction contrast is QAB − QA − QB + Q0. Report uncertainty and resource differences; positive interaction is conditional on the selected metric and test scope.

Prioritize UTN plus localization, residual diagnosis plus conditional inheritance, and FIU production plus progressive qualification. Investigate decoupled responsibilities and co-evolution in a separate factorial design. Include failure injection, partner replacement and ablations to expose coupling, lock-in and shared blind spots.

## 9. Three integrated research systems

- **MI-SESI:** historical market replay, event localization, trajectory channels and curve normalization. Use chronological holdouts, leakage controls and realistic costs; no live trading authorization follows from an MVP.
- **RDI-based AI Geometrics:** spatial residual and directional intelligence, spatial holdouts, original observation drilldown and SI-SQL in-situ computation. Retain spatial uncertainty and compare domain baselines.
- **SI for SI Research:** UTN organization, cross-DOI localization, high-water-mark recovery, Research Recovery Packets, research FIUs and open Relay. Use blinded research questions and independent evaluation to avoid circular self-validation.

See [integrated research systems](../papers/SI-CARO-029-Integrated-Research-Systems.md) and [SI for SI Research](../papers/SI-CARO-030-SI-for-SI-Research.md). These systems should remain independently buildable. Share qualified contracts and assets rather than requiring a single runtime.

## 10. Recommended first implementation sprint

For a resource-limited research team, begin with a local UTN lookup and lineage fixture (EX-006), a research localization and recovery benchmark (EX-001/003), and an independently evaluated method qualification fixture (EX-005). These provide a practical SI-for-SI Research entry point while exposing the interfaces between organization, computation and growing intelligence.

First freeze the corpus and baseline; then implement one adapter at a time, run independent tests, record costs and residuals, and decide whether the candidate should be retained. This sprint is a recommendation, not an experimentally established optimal order. Avoid premature platform construction or automatic promotion of generated code.

## 11. Open engineering relay

Contributions may be small fixtures, baseline adapters, counterexamples, reproducible experiments, implementation improvements or independent systems. Follow the [Relay invitation](../RELAY-INVITATION.md) and preserve source attribution, licensing, evidence boundaries and lineage. Use a separate experimental branch or Relay Piece for unqualified changes. Do not publish restricted datasets, credentials or private research materials.

The engineering objective is not merely to execute intelligence mechanisms, but to learn how to organize, produce, qualify, inherit and improve them. The implementation program succeeds when these capabilities become reproducible and independently measurable, including when experiments reveal limits or failures.
