# EX-005 — Progressive Method Qualification

**Structural Intelligence: Comparative Advantages and Research Outlook (SI-CARO)**  
**Version:** v0.1.0 | **Status:** Synthetic executable example and proposed research protocol

> Intelligence does not have to be mature at birth. It needs a viable path to maturity.

## 1. Purpose and continuity

This example continues the adaptive scheduling problem introduced in [EX-001](EX-001-New-Research-Topic-Localization.md) and the counterexample in [EX-002](EX-002-Cross-DOI-Intelligence-Inheritance.md). It illustrates the separation of method proposal, implementation, and qualification, rather than claiming a new scheduling algorithm. The central research object is the production of reusable, qualified methods, including the methods used to qualify them.

A promising seed may originate from an LLM, a human, an inherited method, a rule, or an observed residual. Its origin does not determine its validity. Weak evidence can justify inexpensive exploration, but cannot authorize execution or promotion. The production process should preserve promising alternatives without confusing their plausibility with established performance.

See [SI-CARO-016](../papers/SI-CARO-016-Decoupling-and-Progressive-Qualification.md), [SI-CARO-008](../papers/SI-CARO-008-Method-Learning-and-Intelligence-Production.md), and [SI-CARO-013](../papers/SI-CARO-013-Industrialization-of-Intelligence-Production.md).

## 2. The synthetic scheduling problem

Use half-open time intervals, integer time slots, non-preemptive tasks, fixed machine assignments and a known outage. Tasks A and C use M1; B, D and E use M2. A precedes B and C; both B and C precede D. E has no precedence relationship with the other tasks. A and C retain their original intervals. The repair is computed before the affected tasks start; no already-executed work is undone.

| Task | Machine | Duration | Original interval | Predecessors |
|---|---|---:|---|---|
| A | M1 | 2 | [0,2) | None |
| B | M2 | 3 | [2,5) | A |
| C | M1 | 2 | [2,4) | A |
| D | M2 | 1 | [5,6) | B, C |
| E | M2 | 2 | [6,8) | None |

M2 becomes unavailable during [2,5). The horizon is 12. This example uses the inherited resource conflict from EX-002 as a development counterexample, not as independent evidence of generalization. An additional set of synthetic challenge cases is introduced below.

The objective is feasibility first, then makespan and schedule disruption. Feasibility alone does not establish optimality. A method may be useful under a restricted contract even if a stronger optimizer finds a better schedule.

## 3. Independent production responsibilities

| Responsibility | Input | Output | Boundary |
|---|---|---|---|
| Proposal IU | Residual, CCC, donor assets | Candidate method contract | Cannot certify its own proposal |
| Pre-qualification IU | Contract, constraints, budget | Reject, defer or admit | Admission is not promotion |
| Implementation IU | Admitted contract | Versioned executable method | Cannot change acceptance criteria silently |
| Qualification IU | Executable, frozen cases, oracle | Evidence and counterexamples | Does not repair candidates during testing |
| Promotion IU | Evidence, scope, lineage | Restricted promotion, revision or rejection | Cannot override hard constraints |
| Distribution IU | Qualified asset | Discoverable method and applicability | No authorization beyond declared scope |

The same software process may host these roles in a small MVP, but their decision rights and records remain distinct. Independent qualification in a full experiment requires separation of test design, development access and final evaluation. Merely naming a verifier does not guarantee independence.

## 4. Candidate seeds and low-cost exclusion

| Candidate | Method seed | Expected boundary |
|---|---|---|
| EX005-M0 | Shift B and its dependent D | Ignores shared-resource dependencies |
| EX005-M1 | Repair B, D and E in their original machine order | Assumes fixed resources and known outage |
| EX005-M2 | Enumerate feasible B, D and E starts within horizon | Small exact reference; cost grows with horizon |

M0 is a legitimate exploratory seed inherited from precedence-based localization. The E conflict is a low-cost counterexample. M1 extends the localization perspective to shared resources. M2 is a reference method rather than an SI-specific invention. It provides an independent check of objective quality on the tiny problem.

Pre-qualification rejects missing units, incompatible machine semantics, unknown duration, impossible deadlines, and contracts that require moving completed tasks. It also estimates the cost of further testing. It must not reject a seed merely because its ultimate generality or convergence properties are not yet established. Hard constraints are not relaxed to make a candidate pass.

## 5. Progressive qualification gates

| Gate | Required artifact | Decision |
|---|---|---|
| Q0 Seed registration | Identity, provenance, proposed scope | Explore or defer |
| Q1 Pre-qualification | Interface, assumptions, cheap checks | Admit or reject |
| Q2 Implementation | Executable version and reproducible configuration | Test or return for repair |
| Q3 Local qualification | Independent feasibility and counterexamples | Restrict, revise or reject |
| Q4 Comparative qualification | Frozen holdout, strong baseline, cost and uncertainty | Promote within evidenced scope or defer |
| Q5 Operational qualification | Monitoring, authorization, rollback and risk review | Separate deployment decision |

CDE Publication Gate refers here to controlled promotion of a research method asset, not to a grant of operational permission. A Q3 pass can justify keeping a local experimental asset; it cannot substitute for Q4 or Q5. The evidence maturity scheme in [CLAIMS-AND-EVIDENCE](../research/CLAIMS-AND-EVIDENCE.md) is separate from this process: a gate is a decision, while E0–E5 describe evidence maturity for a particular claim and scope.

## 6. Executable micro-example

Run the following Python 3 code without third-party dependencies. The candidate implementations do not call the verifier. The verifier checks the complete schedule, not merely the tasks changed by a candidate. The exhaustive reference uses the same declared feasibility predicate; a production experiment should additionally cross-check that predicate with an independently implemented oracle.

```python
from itertools import product

DUR = dict(A=2, B=3, C=2, D=1, E=2)
MACHINE = dict(A=1, B=2, C=1, D=2, E=2)
EDGES = [('A','B'), ('A','C'), ('B','D'), ('C','D')]
ORIGINAL = dict(A=0, B=2, C=2, D=5, E=6)
H = 12


def overlap(a, b, c, d):
    return a < d and c < b


def verify(s, outage, horizon=H):
    if set(s) != set(DUR):
        return False
    if any(type(s[t]) is not int or s[t] < 0 or
           s[t] + DUR[t] > horizon for t in DUR):
        return False
    if any(s[t] != ORIGINAL[t] for t in ('A','C')):
        return False
    if any(s[u] + DUR[u] > s[v] for u,v in EDGES):
        return False
    for t in DUR:
        if MACHINE[t] == 2 and overlap(s[t], s[t]+DUR[t], *outage):
            return False
    for i,u in enumerate(DUR):
        for v in list(DUR)[i+1:]:
            if MACHINE[u] == MACHINE[v] and overlap(
                    s[u], s[u]+DUR[u], s[v], s[v]+DUR[v]):
                return False
    return True


def earliest(start, duration, outage):
    a,b = outage
    return b if overlap(start,start+duration,a,b) else start


def m0(outage):
    s = ORIGINAL.copy()
    s['B'] = earliest(2,3,outage)
    s['D'] = earliest(max(4,s['B']+3),1,outage)
    return s


def m1(outage):
    s = m0(outage)
    s['E'] = earliest(max(6,s['D']+1),2,outage)
    return s


def objective(s):
    return (max(s[t]+DUR[t] for t in DUR),
            sum(abs(s[t]-ORIGINAL[t]) for t in DUR))


def reference(outage, horizon=H):
    best = None
    for b,d,e in product(range(horizon+1), repeat=3):
        s = dict(A=0,C=2,B=b,D=d,E=e)
        if verify(s,outage,horizon) and (
                best is None or objective(s)<objective(best)):
            best = s
    return best


cases = [(2,5), (4,6), (6,8), (2,9)]
for outage in cases:
    r = reference(outage)
    results = []
    for method in (m0,m1):
        s = method(outage)
        results.append(objective(s) if verify(s,outage) else None)
    print(outage, *results, objective(r) if r else None)

assert not verify(m0((2,5)), (2,5))
assert verify(m1((2,5)), (2,5))
assert objective(m1((2,5))) == (11,9)
assert objective(reference((2,5))) == (9,12)
assert not verify(m1((2,9)), (2,9))
assert reference((2,9)) is None
assert not verify(dict(A=0,B=5,C=2,D=8,E=8), (2,5))
```

## 7. Interpretation and residuals

For the development outage [2,5), M0 places B at [5,8), D at [8,9), and E at [6,8). It fails because B and E overlap. M1 moves E to [9,11), achieving feasibility with makespan 11 and total absolute start-time displacement 9. The exhaustive reference finds a better makespan of 9 with displacement 12 by moving E before the outage. Thus M1 is feasible but not optimal. This is a concrete qualification residual, not a reason to discard its local feasibility evidence. The reference is not a scalable scheduler.

The [2,9) outage leaves five available M2 slots across [0,2) and [9,12), while six slots are required. The reference finds no feasible schedule. Rejecting a candidate in this case is correct; the system should not interpret infeasibility as evidence that a more elaborate learning mechanism must succeed. A separate task-level proposal could request a changed horizon or resource assignment, but only with explicit authorization and a new contract.

The executed results (makespan, displacement) are:

| Outage | M0 | M1 | Exact reference |
|---|---|---|---|
| [2,5) | Rejected | (11,9) | (9,12) |
| [4,6) | Rejected | (12,12) | (10,12) |
| [6,8) | Rejected | (10,2) | (6,6) |
| [2,9) | Rejected | Rejected | Infeasible |

The other synthetic outages probe different overlap positions. They are challenge cases chosen by the author, not a statistically independent holdout. M1 may preserve original order unnecessarily; alternative machine orders, release dates, multiple outages and resource substitutions remain open residuals. A verifier failure should record the violated constraint and witness, not just a scalar penalty.

## 8. Method asset and evidence contract

```json
{
  "id": "EX005-M1",
  "version": "0.1.0",
  "parent": "EX005-M0",
  "role": "schedule-repair-method",
  "scope": {"machines": "fixed", "outages": 1,
            "preemption": false, "time": "integer"},
  "development_counterexample": "B-E resource overlap",
  "qualification": {"gate": "Q3", "status": "local-test-only",
                     "comparative_evidence": null},
  "fallback": "exact-reference-if-small-otherwise-established-solver",
  "authorization": "not-assessed",
  "open_residuals": ["multiple outages", "alternative ordering",
                     "generalization", "runtime scaling"]
}
```

This is an example-local identity, not an amendment to the shared [registry](../registry/SI-RESEARCH-ASSETS.json). In a real registry, the evidence record should also contain the executable digest, test-set digest, configuration, actual outcomes, reviewer and disposition. Inherited evidence must retain its source and applicability mapping. Do not count the same test as multiple independent confirmations.

## 9. Comparative experiment: does progressive qualification help?

Use chronological task families and matched compute, data, implementation time and human review budgets. Freeze the final evaluation cases before development. Include feasible and infeasible cases, unseen dependency patterns, resource contention and version changes. Use a mature constraint solver or tuned incremental scheduler as an external reference.

| Group | Production mechanism |
|---|---|
| G0 | Established solver with conventional engineering tests |
| G1 | Integrated proposal and implementation with final verifier |
| G2 | Decoupled proposal, implementation and staged qualification |
| G3 | G2 plus qualified method retention and conditional reuse |
| G4 | G3 plus residual-driven learning of production and qualification methods |

All groups receive the same final independent verifier and access to the same underlying task information. Count rejected seeds, failed implementation attempts, verifier costs and maintenance. The primary endpoint is qualified reusable methods per total production cost on held-out task families, subject to a predeclared maximum false-promotion rate. Secondary endpoints include feasible-task success, objective gap, time to first qualified method, reuse success, negative transfer and adaptation cost. Predeclare thresholds and uncertainty analysis before running the experiment. Report failures and inconclusive results.

A separate factorial experiment should vary responsibility decoupling and progressive gating independently; the sequential groups above cannot isolate their interaction. Compare equally strong final verifiers, rather than allowing one group to pass unsafe schedules. A null or negative result under matched budgets is a useful research residual, not a reason to weaken the baseline.

## 10. Mother FIU and child qualification FIUs

A candidate Mother FIU organizes child proposal, implementation, pre-qualification, independent test and promotion FIUs. Each child has its own contract and may learn within that contract. The mother can propose new compositions or test strategies, but changes to the acceptance contract require versioning and independent approval. The final evaluator remains outside the learning loop during a frozen evaluation period.

Three learning objects must remain distinct: the scheduling method, the method of producing scheduling methods, and the method of qualifying those methods. A successful schedule is not evidence that the production method has improved. Likewise, passing more tests is not evidence of improved qualification if the tests have become easier. Evaluate qualification learning on independently labeled counterexamples, false acceptance and false rejection, detection cost and robustness to new failure classes.

## 11. Relay and implementation boundaries

The next relay may implement a constraint solver reference, generate resource-sharing counterexamples, add a versioned method repository, or compare qualification policies under a fixed budget. Use [TESTABLE-HYPOTHESES](../research/TESTABLE-HYPOTHESES.md), especially SI-HYP-005, SI-HYP-007 and SI-HYP-012, and [MVP-VALIDATION-ROADMAP](../research/MVP-VALIDATION-ROADMAP.md), particularly MVP-C and MVP-G. Preserve the negative inheritance example and its source in [OPEN-RESIDUALS-AND-RELAY](../research/OPEN-RESIDUALS-AND-RELAY.md). Consult [BASELINES-AND-RELATED-WORK](../research/BASELINES-AND-RELATED-WORK.md) before selecting comparison methods.

The executable example is a deterministic micro-test, not autonomous method generation, recursive FIU learning, a deployed CDE service or evidence of SI superiority. No real scheduling system is controlled. The proposed gates, synthetic cases and experiment groups are illustrative research designs. Full comparative qualification and operational authorization remain open.

## 12. Research takeaway

Freedom in generation, rigor in qualification, and continuity in evolution. Preserve a seed when exploration is justified; reject or restrict it when evidence demands; retain the counterexample that makes the next method better. The long-term research question is whether the entire production and qualification process can itself become a growing intelligence asset without compromising independent evaluation.
