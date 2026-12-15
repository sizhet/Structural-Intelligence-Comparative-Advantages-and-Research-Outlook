# EX-002 — Cross-DOI Intelligence Inheritance

**Series:** Structural Intelligence: Comparative Advantages and Research Outlook (SI-CARO)  
**Version:** v0.1.0  
**Example ID:** SI-EX-002 (candidate UTN identity)  
**Status:** Worked research-design example with a synthetic executable check; not comparative validation  
**Predecessor:** [EX-001 — New Research Topic Localization](EX-001-New-Research-Topic-Localization.md)

## Abstract

This example takes the candidate mechanisms localized in EX-001 and turns them into explicit inheritance proposals for adaptive task scheduling. The donor research families include RDI, NCII, FIU, DGML-IFL, TCI and MET. The target is not a copy of any donor architecture: it is a small scheduling repair workflow with independently testable contracts. Universal Type and Name (UTN) identifies the assets; CCC views expose similarities and mismatches; NCII organizes weak evidence and conditional inheritance; Gaps Cantilever Engineering provides provisional support; FIU organizes the resulting workflow. The example distinguishes inheritance of a representation, a method, a result, a qualification procedure and a method-production mechanism. It also distinguishes evidence about a donor from evidence about its target. A synthetic scheduling episode and an adversarial variation demonstrate why an apparently reasonable inheritance must remain subject to independent qualification.

## 1. Target problem and inheritance boundary

EX-001 introduced four non-preemptive tasks, two unit-capacity machines and a disturbance on M2. The target research question is whether a repair workflow can preserve unaffected decisions, localize invalidated decisions, reuse qualified methods and learn from subsequent residuals. This is a research hypothesis, not a requirement that every repair be local.

The target receives explicit task durations, machine eligibility, precedence, release times, availability and a previous schedule. It returns a candidate schedule or a failure report. Completed tasks are immutable. Hard constraints are never relaxed by similarity, a confidence score or a donor's reputation. The experiment is offline; it grants no authority over actual machines.

Three questions must remain separate:

- Can a donor mechanism be meaningfully expressed in the target vocabulary?
- Does the adapted mechanism satisfy the target contract?
- Does it provide a measurable advantage over an appropriate target-domain baseline?

An affirmative answer to the first is weak evidence for investigating the second, not a substitute for the third.

## 2. Donor localization and inheritance ledger

The [DOI research map](../registry/SI-DOI-RESEARCH-MAP.md) and [machine-readable registry](../registry/SI-RESEARCH-ASSETS.json) provide initial identities. The following mappings are proposed interpretations of registered research families, not assertions that their original repositories contain ready-to-run scheduling implementations. Before reuse, inspect the original source passage, version, implementation contract and license.

| Local proposal | Donor family | Registered asset | Candidate target inheritance | Critical mismatch |
|---|---|---|---|---|
| I01 | `SI-SOURCE-RDI` | `SI-METHOD-RDI` | Compare expected and observed resource availability; localize affected intervals | Residual does not identify every causal dependency |
| I02 | `SI-SOURCE-NCII` | `SI-METHOD-NCII` | Conditional method reuse with explicit scope | Similar task patterns can have different feasibility constraints |
| I03 | `SI-SOURCE-FIU` | `SI-METHOD-DELTAREUSE` | Retain unaffected intermediate decisions | Resource coupling can invalidate non-descendants |
| I04 | `SI-SOURCE-FIU` | `SI-UNIT-FIU` | Encapsulate proposal, execution and verification | Workflow encapsulation alone is not learning |
| I05 | `SI-SOURCE-DGML-IFL` | `SI-METHOD-DGML` | Counterexample-driven expansion of localization | Expansion cost may exceed full search |
| I06 | `SI-SOURCE-TCI` | `SI-METHOD-TCHANNEL` | Borrow the idea of admissible temporal corridors | Scheduling feasibility is discrete and jointly constrained; no geometric equivalence assumed |
| I07 | `SI-SOURCE-MET` | `SI-METHOD-ML` | Learn when to select or revise repair methods | Historical success may not transfer to new event families |
| I08 | `SI-SOURCE-NCII` | `SI-METHOD-GAPS` | Provisional conservative conflict closure | Support is not resolution of optimal localization |
| I09 | `SI-SOURCE-GSTFI` | `SI-METHOD-CWSSI` | Compare globally interacting feasible repairs | A learned score cannot certify feasibility |

The local proposal IDs are scoped to EX-002. They do not change the central registry. A donor source identity is not a verified DOI citation or evidence grade. Multiple sources may describe related mechanisms; correlated descriptions must not be counted as independent evidence.

## 3. Inheritance modes and perspectives

Partial, complete and conditional inheritance are useful descriptions, but they need not form mutually exclusive categories. Extent and applicability are separate dimensions. A whole contract may be inherited conditionally; a partial method may be inherited under a narrow, explicitly verified scope.

| Candidate mode | Worked example | Qualification requirement |
|---|---|---|
| Partial | Inherit TCI's corridor concept, not its geometric cross-section algorithm | Construct discrete admissible start intervals and verify coupled constraints |
| Complete within a declared contract | Reuse a target-tested pure interval-overlap predicate without changing its input/output semantics | Establish identical interval conventions, version, tests and license |
| Conditional | Reuse a delta-aware repair method when immutable decisions and dependency closure remain valid | Check preconditions and independently verify the full schedule |
| No inheritance | Reject a proposed transfer of continuous trajectory distance as a scheduling feasibility certificate | Preserve the reason and reconsider only if a new mapping is justified |

The complete-reuse example concerns a local primitive, not a claim that an entire DOI research family is transferable unchanged. Its contract uses half-open intervals and positive durations. If the target uses inclusive endpoints or zero-duration events, the mapping must be revisited.

For each candidate, compare several CCC views: object identity, dependency topology, temporal semantics, resource coupling, input/output contract, failure modes and evidence scope. These are query projections; they do not replace the Subject-SOS role organization. A shared structural pattern can justify investigation even when numeric representations differ. Similarity is not a causal guarantee or an operational permission.

A useful screening sequence is: identity resolution, inexpensive mismatch exclusion, explicit mapping, adaptation proposal, independent test. Missing evidence remains unknown rather than being converted into a favorable score. Hard incompatibilities cannot be compensated by high similarity elsewhere.

## 4. Worked inheritance: from residual to repaired schedule

Use the same synthetic episode as EX-001. All tasks are released at zero. D has deadline 9; other tasks have no deadline. Time is discrete and intervals are half-open.

| Task | Duration | Machine | Predecessors | Original interval | Candidate repair |
|---|---:|---|---|---|---|
| A | 2 | M1 | none | [0,2) | [0,2) |
| B | 3 | M2 | A | [2,5) | [5,8) |
| C | 2 | M1 | A | [2,4) | [2,4) |
| D | 1 | M2 | B, C | [5,6) | [8,9) |

At time 2, before B starts, M2 becomes unavailable during [2,5). A is complete. The RDI-inspired comparison identifies B's planned interval as inconsistent with the new availability. Precedence closure includes D. C has no affected predecessor and uses M1. The candidate FIU preserves A and C and shifts B and D.

A TCI-inspired partial inheritance represents B's admissible starts as a set of discrete time intervals rather than a continuous geometric channel. B cannot start before 5; D cannot start before B and C finish. The admissible start sets are coupled: a valid start for each task in isolation is insufficient to certify the joint schedule.

The repaired schedule has makespan 9, D tardiness zero and two changed start times. The lower bound from M2 availability and the B-to-D chain is 9, so this particular repair attains that bound. A conventional constraint solver should also attain it. No comparative advantage follows from this example.

## 5. Counterexample and Gaps Cantilever support

Extend the original episode with an independent task E of duration 2 on M2, initially scheduled [6,8). E has no predecessor and no deadline. The original extended schedule is feasible. After the disturbance, the proposed B interval [5,8) overlaps E. A precedence-only affected-set rule misses E because E is not a descendant of B.

The independently checked repair must therefore reject the unchanged E interval. A conservative support mechanism expands the affected set to include unstarted tasks sharing a disturbed resource, and then their successors, repeating until closure. For this episode the set is B, D and E. One feasible candidate retains A and C, places B at [5,8), D at [8,9) and E at [9,11). D remains on time and makespan becomes 11. This is an illustrative feasible repair, not a general optimality result.

The conservative closure is a Gaps Cantilever support: it permits progress while the best conflict-localization method is still unknown. Its scope is the fixed-machine, non-preemptive simulator. It can over-expand the affected set and become expensive. Its review condition is failure to improve the predeclared cost-quality tradeoff relative to incremental or full rescheduling. A bounded fallback to a conventional solver remains available.

This counterexample should be retained in the method lineage. It is evidence against the sufficiency of precedence-only closure for the extended episode, not evidence against all local repair methods or all SI research.

## 6. Candidate FIU composition and responsibility separation

```text
Target context + donor registry
    -> Identity and source inspection
    -> CCC perspective comparison and mismatch exclusion
    -> NCII inheritance proposal
    -> Adaptation / candidate repair FIU
    -> Independent feasibility verification
    -> Comparison with target-domain baseline
    -> CDE disposition (promote, restrict, revise, reject)
    -> Residual and lineage update
```

The repair FIU can invoke a conventional solver, a rule or a learned selector. Its child units may specialize in localization, candidate generation and verification. The mother-level production mechanism proposes new child variants, but it cannot authorize them by itself. Verification consumes the target specification and candidate output rather than the proposer's confidence.

A Calling Graph organizes the invoked units; a Task Graph describes required tasks and dependencies; an Action Graph describes realized scheduling operations. The inheritance record connects the donor mechanism to the target method version, not merely to a graph node with a similar label. Keep the three graph roles distinguishable even when their representations share identifiers.

## 7. Machine-readable candidate inheritance record

```json
{
  "inheritance_id": "EX002-I03-v1",
  "donor_source_id": "SI-SOURCE-FIU",
  "donor_asset_id": "SI-METHOD-DELTAREUSE",
  "donor_semantic_version": null,
  "source_passage": null,
  "target_context": "fixed-machine offline scheduling repair",
  "extent": "partial",
  "applicability": "conditional",
  "shared_characteristics": ["dependency invalidation", "unaffected result reuse"],
  "mismatches": ["shared machine capacity", "immutable completed tasks"],
  "adaptation": "expand precedence closure using resource coupling",
  "required_tests": ["precedence", "capacity", "availability", "immutability"],
  "fallback": "conventional rescheduling",
  "evidence_ids": [],
  "qualification_status": "candidate",
  "operational_authorization": "none"
}
```

Null fields are deliberate evidence gaps. They must be filled from original sources before claiming implementation-level inheritance. A source digest, target method version, mapping version, test protocol, results, reviewer disposition and license scope belong in the eventual qualified record. Evidence about the original method must retain its original context. An adapted method receives its own lineage and qualification history; it does not inherit the donor's evidence level automatically.

## 8. Minimal executable qualification probe

The following standard-library Python code is a deliberately small target-side verifier. It checks the worked episodes; it does not implement NCII, RDI, TCI or FIU learning. All tasks have release time zero, fixed machines and positive durations. Deadlines are evaluated as a separate objective, not as hard constraints in this example.

```python
from itertools import combinations

base = {'A': (2, 'M1', ()), 'B': (3, 'M2', ('A',)),
        'C': (2, 'M1', ('A',)), 'D': (1, 'M2', ('B', 'C'))}

def overlap(a, b):
    return max(a[0], b[0]) < min(a[1], b[1])

def verify(tasks, starts, outage=(2, 5)):
    if set(tasks) != set(starts):
        return ['task set mismatch']
    ends = {t: starts[t] + tasks[t][0] for t in tasks}
    errors = []
    if starts['A'] != 0:
        errors.append('completed A changed')
    for t, (_, machine, preds) in tasks.items():
        if not isinstance(starts[t], int) or starts[t] < 0:
            errors.append(f'{t}: invalid start')
        for p in preds:
            if ends[p] > starts[t]:
                errors.append(f'{p}->{t}: precedence')
        if machine == 'M2' and overlap((starts[t], ends[t]), outage):
            errors.append(f'{t}: outage')
    for a, b in combinations(tasks, 2):
        if tasks[a][1] == tasks[b][1] and overlap(
                (starts[a], ends[a]), (starts[b], ends[b])):
            errors.append(f'{a}/{b}: capacity')
    return errors

repair = {'A': 0, 'B': 5, 'C': 2, 'D': 8}
assert verify(base, repair) == []
extended = dict(base, E=(2, 'M2', ()))
assert 'B/E: capacity' in verify(extended, dict(repair, E=6))
assert verify(extended, dict(repair, E=9)) == []
print('Three synthetic qualification checks passed.')
```

The verifier is scoped to well-formed task dictionaries and numeric start values. A production implementation must validate input schemas, handle arbitrary immutable actions and event histories, and test the verifier itself against an independent reference solver. The three assertions are regression seeds, not a statistically meaningful validation set.

## 9. Comparative experiment and falsification

Connect this laboratory to H006 (conditional inheritance), H007 (FIU method production), H010 (task graph revision) and H016 (cross-domain inheritance) in [TESTABLE-HYPOTHESES.md](../research/TESTABLE-HYPOTHESES.md). The present episode tests action repair without changing the Task Graph; H010 requires additional episodes with actual task-structure changes. H016 requires independent donor and target domains, not merely different names for the same simulator.

| Group | Target repair policy |
|---|---|
| G0 | Strong conventional incremental solver, with full solver fallback |
| G1 | Same solver and fixed target-specific repair rules, no donor reuse |
| G2 | Donor-inspired reuse without contextual screening, but with the same independent verifier |
| G3 | Conditional inheritance, mismatch exclusion, adaptation and the same verifier |
| G4 | G3 plus counterexample-driven offline method selection updates |

All groups operate offline with identical hard constraints and verification. G2 is an ablation, not permission to execute unverified actions. Match access to target training data, solver capabilities, compute budgets and human effort. Account separately for donor inspection, adaptation, verification and maintenance costs. Include changed machine eligibility, dense resource coupling, new task arrivals and unseen disturbance families. Freeze held-out event sequences before method updates.

Primary endpoints should be feasible-repair rate and total cost per qualified repair at a predeclared quality threshold. Secondary endpoints include makespan, tardiness, changed decisions, candidate rejection, fallback frequency, transfer overhead and method retention. Report uncertainty across independently generated instances. Negative transfer is present when donor reuse worsens the declared target tradeoff relative to a matched no-reuse group. The hypothesis of useful conditional inheritance is not supported if G3 fails to improve on G1 or G2 at comparable cost, or if any apparent benefit disappears on held-out contexts. A feasible candidate alone is not evidence of a learning advantage.

A separate research-level experiment can measure whether the inheritance ledger improves source attribution, mismatch discovery and qualified proposal yield relative to ordinary retrieval and expert review. Do not combine its results with scheduling performance into an unqualified global intelligence score.

## 10. Residuals, progression gates and open Relay

| Residual | Next discriminating step |
|---|---|
| Donor semantics and versions unresolved | Inspect original source passages and register explicit mappings |
| Resource closure too broad | Compare conservative closure, conflict-driven expansion and incremental solver |
| Weak evidence scores uncalibrated | Measure candidate acceptance and false inheritance on held-out contexts |
| Multiple donor mechanisms interact | Use matched factorial ablations rather than attributing all gains to NCII |
| Learned selector overfits | Freeze target evaluation and test new event families |
| Transfer cost exceeds benefit | Report lifecycle cost and retain the simpler target method |

The minimum deliverable is a source-linked inheritance ledger, a target contract, a reproducible fixture, independent checks and a failure log. The next gate requires a strong baseline and held-out comparisons. Only then should a reusable method be considered for scoped promotion. A rejected candidate may still be useful as a counterexample or as a source of a narrower partial inheritance.

Open Relay participants may contribute alternative mappings, stronger baselines, formal contract arguments, counterexamples, executable adapters or independent replications. The research objective is not to maximize the number of inherited assets; it is to maximize the value of qualified inheritance while retaining the ability to reject it.

## 11. Research navigation

- [SI-CARO-010 — Residual, Inheritance and Proliferation](../papers/SI-CARO-010-Residual-Inheritance-and-Proliferation.md)
- [SI-CARO-012 — Organization, Transfer and Inheritance](../papers/SI-CARO-012-Organization-Transfer-and-Inheritance.md)
- [SI-CARO-016 — Decoupling and Progressive Qualification](../papers/SI-CARO-016-Decoupling-and-Progressive-Qualification.md)
- [SI-CARO-027 — Task Graph and Task Intelligence](../papers/SI-CARO-027-Task-Graph-and-Task-Intelligence.md)
- [Claims and Evidence](../research/CLAIMS-AND-EVIDENCE.md)
- [Baselines and Related Work](../research/BASELINES-AND-RELATED-WORK.md)
- [Open Residuals and Relay](../research/OPEN-RESIDUALS-AND-RELAY.md)
- [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md)

## 12. Concluding research principle

> Inherit the intelligence that fits, adapt the intelligence that partially fits, reject the intelligence that fails, and preserve the residual that guides the next inheritance.

Cross-DOI intelligence inheritance is a candidate production mechanism, not a shortcut around evidence. Its potential value lies in turning prior research into traceable, adaptable and independently qualified support for new research. The next generation of this laboratory should learn not only how to repair schedules, but also how to select, adapt and qualify the mechanisms that produce repair methods.
