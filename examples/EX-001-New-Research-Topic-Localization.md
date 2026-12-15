# EX-001 — New Research Topic Localization

**Series:** Structural Intelligence: Comparative Advantages and Research Outlook (SI-CARO)  
**Version:** v0.1.0  
**Example ID:** SI-EX-001 (candidate UTN identity)  
**Status:** Worked research-design example; not an experimentally validated system  
**Topic:** Adaptive Task Scheduling under Dynamic Resource Constraints

## Abstract

This example demonstrates how a new research question can be transformed into a traceable localization problem over existing Structural Intelligence (SI) research assets. Rather than starting with a new architecture or asking a language model to invent an entire solution, the researcher identifies the problem's structural characteristics, retrieves relevant mechanisms through multiple channels, recovers prior understanding, qualifies candidate inheritance, and isolates the residuals that justify new research. A small scheduling simulation provides a concrete downstream test. The example separates research-topic localization from task execution and separates candidate mechanisms from qualified implementations. It uses the existing SI-CARO registry as an initial machine-readable asset collection, not as a source of automatic empirical authority.

## 1. Research question and scope

Consider a workshop with tasks that have precedence constraints, release times, resource requirements and deadlines. Machines may become unavailable, task durations may change, and new tasks may arrive. The research question is whether a scheduler can localize and revise only the affected portion of its task organization, reuse suitable scheduling methods, and learn from recurring failures without violating feasibility constraints.

The question is deliberately narrower than autonomous general task intelligence. We do not assume that an arbitrary natural-language objective can be converted into a correct task graph. The first laboratory receives explicit task descriptions and resource events. It returns a feasible schedule or an explicit failure report. A second laboratory evaluates the research process that selected the mechanisms used by the scheduler.

Two independent questions must therefore be answered:

- **Object level:** does the selected scheduling architecture improve recovery cost or schedule quality under controlled disturbances?
- **Research level:** does structured localization recover more relevant prior mechanisms and fewer unsupported claims than a strong retrieval baseline, at comparable cost?

A positive result at either level does not establish a positive result at the other.

## 2. Input contract and research CCC views

The following is a synthetic research request, not a registered source or an observed industrial workload.

```json
{
  "topic_id": "EX001-TOPIC-01",
  "goal": "Revise a feasible schedule after resource disturbances",
  "objects": ["task", "resource", "precedence", "schedule", "event"],
  "operations": ["localize", "select", "repair", "verify", "reuse"],
  "hard_constraints": ["precedence", "resource_capacity", "release_time"],
  "objectives": ["tardiness", "makespan", "revision_cost"],
  "learning_target": "repair_method_selection",
  "evaluation_mode": "offline_simulation"
}
```

The operations and constraints in this request are query facets, not a replacement for the canonical Subject-SOS role organization. The research team may project them into several CCC views: object and dependency structure; temporal disturbance; feasibility; method production; and evidence qualification. Each view has its own representation and comparison semantics. A categorical match is not automatically a metric distance. Numeric features require explicit normalization; a weighted similarity is not necessarily a metric.

A useful initial distinction is between a resource disturbance, a changed objective, and an invalid task decomposition. The first may require only schedule repair; the second may require method reselection; the third may require task graph revision. Conflating these residuals would produce unnecessary search and unsafe reuse.

## 3. Multi-channel research localization

Use [SI-RESEARCH-ASSETS.json](../registry/SI-RESEARCH-ASSETS.json) as the initial searchable corpus. The first pass is deliberately inexpensive. The second pass retrieves original text and checks the candidate mechanism's actual contract and scope.

| Channel | Candidate retrieval operation | Limitation |
|---|---|---|
| UTN identity | Resolve known labels and aliases to stable IDs | Ambiguous aliases need disambiguation |
| Lexical | Match scheduling, task, resource, repair and residual terms | Vocabulary mismatch |
| CCC similarity | Compare declared research views | Representation distortion |
| Structural | Match dependency, invocation and action patterns | Similar topology does not imply equivalent behavior |
| Relation | Follow registered candidate reinforcement links | Links are not proof of benefit |
| Source | Recover relevant research source and chapter context | Publication status is not evidence |
| Residual | Search for failure modes and unresolved gaps | A shared failure symptom may have different causes |

The initial candidate pool is the union of retrieved IDs, with channel provenance retained. Correlated channels must not be counted as independent confirmations. A simple rank fusion may be used as a retrieval baseline; it must not be interpreted as calibrated confidence. For a small registry, exhaustive search is a strong and inexpensive alternative to a differential tree or distributed Mountain-Echo Search. Introduce more elaborate indexing only when the workload justifies it.

## 4. Worked candidate asset localization

The following shortlist is a manually constructed reference for the example, not a measured ranking produced by a retrieval engine.

| Asset ID | Proposed role | Boundary to verify |
|---|---|---|
| `SI-STRUCT-UTN` | Resolve asset identity and version | Identity does not imply compatibility |
| `SI-STRUCT-CCC` | Represent task and resource contexts | Preserve hard constraints outside similarity |
| `SI-STRUCT-TASKGRAPH` | Organize goals and dependencies | Pre-research; no general planner assumed |
| `SI-STRUCT-CALLGRAPH` | Organize repair-method invocation | Invocation does not ensure feasibility |
| `SI-STRUCT-ACTIONGRAPH` | Represent executable scheduling operations | Check resource and temporal semantics |
| `SI-METHOD-2PHASE` | Retrieve candidates and inspect contracts | Measure missed candidates |
| `SI-METHOD-RDI` | Localize disturbance and repair residual | A residual is not necessarily causal |
| `SI-METHOD-NCII` | Propose conditional method inheritance | Revalidate on target constraints |
| `SI-UNIT-FIU` | Encapsulate repair workflow and provenance | No automatic production learning |
| `SI-METHOD-DELTAREUSE` | Reuse unaffected intermediate results | Invalidate stale dependencies |
| `SI-PRINCIPLE-DPQ` | Separate proposal, implementation and qualification | Preserve independent evaluation |
| `SI-METHOD-CDE` | Gate candidate method promotion | Promotion requires evidence |
| `SI-METHOD-CWSSI` | Compare globally interacting repair proposals | Do not replace hard feasibility checks |
| `SI-METHOD-HWM` | Recover previous research understanding | Preserve criticism and uncertainty |

The source map offers complementary navigation: `SI-SOURCE-DGML-IFL` for iterative localization; `SI-SOURCE-RDI` for residual diagnosis; `SI-SOURCE-NCII` for inheritance; `SI-SOURCE-FIU` for workflow assets; `SI-SOURCE-MET` for method learning; and `SI-SOURCE-GSTFI` for contextual scoring. These are source identities, not independently verified DOI citations. Consult the [DOI research map](../registry/SI-DOI-RESEARCH-MAP.md) before attributing a precise algorithm or empirical claim to any source.

## 5. Recover understanding before inheriting mechanisms

The [high-water marks](../research/RESEARCH-HIGH-WATER-MARKS.md) provide an initial recovery layer. In particular, HWM-004 concerns localization, HWM-008 method learning, HWM-010 residuals and inheritance, HWM-013 progressive qualification, and HWM-018 task intelligence as a frontier. Recover both the retained understanding and its open residual. Do not treat a later date or a more elaborate architecture as evidence of greater correctness.

The resulting research synthesis is that task organization, method invocation and action realization should be distinguishable. Their graphs may be related many-to-many. A change in a machine's availability can require an action revision without changing the task graph; a changed goal can require task graph revision and new method selection. A feedback edge from execution to research diagnosis is useful, but its existence does not demonstrate learning.

For each proposed inheritance, record the donor mechanism, target context, shared characteristics, mismatches, required adaptation, test and fallback. For example, delta-aware reuse can inherit the idea of retaining unaffected intermediate results, but scheduling requires dependency invalidation for both precedence and shared resources. This is conditional inheritance, not a claim that the donor implementation can be reused unchanged.

## 6. A concrete scheduling episode

Use two unit-capacity machines M1 and M2 and four non-preemptive tasks. Time is discrete; intervals are half-open. All tasks are released at time zero. Task D has deadline 9; the others have no deadline. Machine eligibility is fixed.

| Task | Duration | Machine | Predecessors |
|---|---:|---|---|
| A | 2 | M1 | none |
| B | 3 | M2 | A |
| C | 2 | M1 | A |
| D | 1 | M2 | B, C |

Initial schedule: A [0,2), B [2,5), C [2,4), D [5,6). At time 2, before B starts, M2 becomes unavailable during [2,5). A is complete and immutable. The disturbance invalidates B's planned interval. D is affected through precedence and resource availability. C remains feasible on M1.

A candidate repair is A [0,2), C [2,4), B [5,8), D [8,9). The repaired makespan is 9, D's tardiness is zero, and two unstarted task start times change. This is a hand-derived feasible schedule, not an experimental result or proof that the SI mechanism outperforms a conventional solver. In this simple case, the repair also reaches the lower bound imposed by M2 availability, B's duration and D's dependence on B. A conventional scheduler should be able to achieve the same makespan.

The example distinguishes three graph views:

- Task Graph: A precedes B and C; B and C precede D. No dependency changes in this episode.
- Calling Graph: event detector invokes affected-set localization, repair proposal, feasibility checker and schedule comparison.
- Action Graph: retain A and C, shift B and D, verify intervals, publish the repaired schedule in the simulator.

A future event that changes D's required inputs could change the Task Graph itself. That extension is deliberately excluded from the first experiment.

## 7. Candidate FIU and qualification contract

The repair FIU receives the current schedule, immutable completed actions, disturbance, constraints and method version. It returns a candidate schedule, affected set, changed decisions, resource cost, provenance and failure reasons. Its proposal component may use a rule, constraint solver or learned selector. The independent verifier checks all precedence edges, machine capacity, availability intervals, release times, durations and immutable actions. The verifier must not rely on the proposal component's self-assessment.

```text
Observe event -> Localize affected set -> Select repair method
    -> Generate candidate -> Independent feasibility check
    -> Compare feasible alternatives -> Accept or fall back
    -> Record residual -> Propose method update -> Offline qualification
```

The last two steps are method-level learning, not necessary for the immediate repair. A method update remains a candidate until tested on separate episodes. A CDE decision may promote, restrict, revise or reject the method. A rejected method and its counterexample should remain available for future diagnosis.

A local repair may fail because its affected set is too small. Expand the set under a declared budget, or fall back to full rescheduling. If no feasible solution exists, return an explicit infeasibility or unresolved status rather than silently relaxing a hard constraint. The initial laboratory has no authorization to control real machines.

## 8. Minimal executable research-localization probe

The following Python example uses only the standard library. It is a lexical baseline and a seed for later multi-channel experiments, not an implementation of CCC, NCII or method learning. Run from the repository root.

```python
import json
import re
from pathlib import Path

registry = json.loads(Path('registry/SI-RESEARCH-ASSETS.json').read_text(encoding='utf-8'))
assets = {a['id']: a for a in registry['assets']}
query = 'task graph resource scheduling repair residual method qualification'

def tokens(text):
    return set(re.findall(r'[a-z0-9]+', text.lower()))

q = tokens(query)
ranked = []
for aid, asset in assets.items():
    text = json.dumps(asset, ensure_ascii=False)
    overlap = sorted(q & tokens(text))
    ranked.append((len(overlap), aid, overlap))
for score, aid, overlap in sorted(ranked, key=lambda r: (-r[0], r[1]))[:10]:
    print(aid, assets[aid]['preferred_label'], score, overlap)
```

For a fair baseline, index comparable fields across all groups and avoid letting long registry records receive an accidental advantage. The production experiment should compare BM25 or hybrid retrieval with reranking, not just this elementary overlap probe. A second-stage inspection should retrieve original chapter passages, record the source location and identify explicit support, contradiction or absence of evidence. The output of the first stage is a candidate list, not a qualified method selection.

## 9. Two independent comparative experiments

### 9.1 Research localization experiment

| Group | Mechanism |
|---|---|
| R0 | Strong hybrid retrieval and LLM synthesis |
| R1 | R0 plus UTN identity and alias resolution |
| R2 | R1 plus structural and relation channels with source inspection |
| R3 | R2 plus high-water-mark recovery and conditional inheritance review |

Use a held-out collection of research questions with independently annotated relevant assets, required boundaries and source passages. The manually curated shortlist above is a development example and must not be used as an independent test set. Match source access, model, token budget and time allowance. Report Recall@k, precision, source attribution accuracy, boundary retention, unsupported inheritance rate, latency and human review effort. Use paired comparisons across questions and report uncertainty. The central hypothesis is that structured localization improves useful recovery at acceptable cost, not that it necessarily increases raw retrieval recall in every setting.

### 9.2 Scheduling experiment

| Group | Mechanism |
|---|---|
| S0 | Conventional constraint-based full rescheduling |
| S1 | Explicit task graph with fixed local repair methods |
| S2 | S1 plus residual localization and conditional method reuse |
| S3 | S2 plus offline qualified method selection learning |

Include a strong incremental scheduling baseline as a separate comparison, because full rescheduling alone may be too weak on revision cost. Generate reproducible task DAGs with varying density, machine eligibility, resource contention and disturbance rates. Use separate development and held-out event sequences. Freeze the evaluation protocol before testing. Record feasibility rate, tardiness, makespan, changed decisions, wall time, memory, fallback frequency and total lifecycle cost. Compare feasible schedules separately from failures; do not hide infeasibility inside a weighted quality score.

The proposed benefit is falsified for a specified workload if the structured repair does not improve the predeclared quality-cost tradeoff, or if its reuse increases constraint violations. Method learning is not supported if gains disappear on held-out disturbances or after accounting for training and qualification costs. A null result can justify retaining the simpler conventional method.

## 10. Research residuals and active support

| Residual | Candidate support | Discriminating test |
|---|---|---|
| Query view misses a relevant mechanism | Alias expansion and source drill-down | Held-out recall and false positives |
| Graph locality misses resource coupling | Resource conflict closure | Adversarial shared-machine episodes |
| Reused method is invalid in new context | NCII conditions and independent verifier | Changed eligibility and capacity |
| Local repair becomes globally expensive | Whole-structure scoring or full solver fallback | Dense dependency workloads |
| Learning overfits repeated disturbances | Versioned methods and held-out qualification | Unseen event families |
| Research synthesis invents source support | Source passage audit and abstention | Independent attribution review |

These are example-specific residuals, not new official registry IDs. Gaps Cantilever Engineering can provide provisional support, such as a conservative conflict closure, while the best localization mechanism remains unresolved. A provisional support must have an explicit scope and expiry or review condition. It is not a resolution of the underlying research gap.

## 11. Deliverables and progression gates

The first deliverable is a reproducible localization report containing the input request, registry version, channel candidates, source passages, inherited mechanisms, rejected candidates and open residuals. The second is a small simulator with an independent feasibility checker and deterministic event fixtures. The third is a comparative report with raw results, resource accounting and negative findings. The fourth is a versioned candidate repair-method asset, only if qualification supports it.

At the first gate, verify registry references and source provenance. At the second, verify simulator correctness against known small schedules. At the third, compare strong baselines under matched conditions. At the fourth, test method reuse and learning on held-out disturbances. Do not proceed to integrated or real-world deployment merely because a conceptual example is internally coherent.

The example relates to SI-HYP-001, SI-HYP-003, SI-HYP-006, SI-HYP-007, SI-HYP-010 and SI-HYP-017. See [Testable Hypotheses](../research/TESTABLE-HYPOTHESES.md), [Baselines and Related Work](../research/BASELINES-AND-RELATED-WORK.md), [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md), and [Open Residuals and Relay](../research/OPEN-RESIDUALS-AND-RELAY.md). These links identify relevant research directions, not completed tests of those hypotheses.

## 12. Open Relay and conclusion

Useful Relay contributions include a stronger incremental scheduling baseline, an independently annotated research retrieval benchmark, a counterexample to local repair, a formal affected-set closure, an alternative CCC view, and a reproducible negative result. A later Relay may compare this laboratory with market-event localization or spatial residual localization, but cross-domain inheritance must be qualified separately.

The key lesson is that a new topic need not begin with an empty research space. Existing mechanisms can be localized, compared, conditionally inherited and composed, while unresolved differences become explicit research residuals. The same process can eventually become a learnable research method. The current example demonstrates a research design and a small worked schedule; it does not establish comparative advantage or recursive learning capability.

> Localize before inventing, recover before inheriting, qualify before promoting, and preserve the residual that makes the next research step possible.

### Related core papers

- [SI-CARO-004 — Multi-Channel Localization Intelligence](../papers/SI-CARO-004-Multi-Channel-Localization-Intelligence.md)
- [SI-CARO-027 — Task Graph and Task Intelligence](../papers/SI-CARO-027-Task-Graph-and-Task-Intelligence.md)
- [SI-CARO-030 — SI for SI Research](../papers/SI-CARO-030-SI-for-SI-Research.md)

**Editorial note:** The scheduling topic, synthetic data, experiment groups and candidate FIU contract are illustrative design choices for v0.1.0. No empirical results or external DOI verification are claimed. The existing registry is not modified by this example.
