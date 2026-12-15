# EX-004 — Co-Evolutionary Interface Lab

**Series:** Structural Intelligence: Comparative Advantages and Research Outlook (SI-CARO)  
**Version:** v0.1.0  
**Date:** 2026-12-14  
**Status:** Executable synthetic micro-example and proposed comparative laboratory; no empirical superiority claim.

## 1. Purpose

Can intelligence accumulate between independently responsible Intelligence Units (IUs), rather than only inside them? Can such intelligence be retained, inherited, and used to recover functionality when a familiar partner disappears? This example turns the conceptual arguments of [SI-CARO-017](../papers/SI-CARO-017-Co-Evolutionary-Familiarity-Intelligence.md), [SI-CARO-018](../papers/SI-CARO-018-Per-Link-Intelligence-and-Growing-Interfaces.md), [SI-CARO-021](../papers/SI-CARO-021-Complementarity-and-Co-Evolutionary-Capital.md), and [SI-CARO-022](../papers/SI-CARO-022-Decoupled-Responsibilities-and-Co-Evolution.md) into a small laboratory design.

The example continues the scheduling problem in [EX-001](EX-001-New-Research-Topic-Localization.md) and the resource-conflict counterexample in [EX-002](EX-002-Cross-DOI-Intelligence-Inheritance.md). It deliberately isolates a different problem: how independently developed scheduling components learn to exchange usable intelligence.

> Decoupled responsibilities, co-evolving intelligence. Freedom through decoupling; strength through co-evolution.

The laboratory addresses SI-HYP-008 and its associated claims SI-CLAIM-007, SI-CLAIM-020, SI-CLAIM-021 and SI-CLAIM-024. A supplementary factorial design extends the interaction-testing principle of SI-HYP-015 to interface mechanisms; it is not the original CCC/localization experiment. See [Testable Hypotheses](../research/TESTABLE-HYPOTHESES.md) and [Claims and Evidence](../research/CLAIMS-AND-EVIDENCE.md).

## 2. Minimal functional architecture

| IU | Responsibility | Explicit boundary |
|---|---|---|
| A | Observe resource availability and produce a repair request | Does not authorize a schedule |
| B | Generate a candidate repair using a familiar protocol | Does not certify its own output |
| C | Alternative repair generator with a different protocol | Requires independent adaptation and qualification |
| V | Independently verify resource and dependency constraints | Cannot silently modify a candidate |
| F | Accept a qualified repair for simulated execution | Rejects unqualified or stale candidates |

The ordinary Calling Path is A → B → V → F. When B is unavailable, A → C → V → F is a candidate path, not an automatic entitlement to execute. The Task Graph remains the task/dependency specification; the Calling Graph describes invoked intelligence; the Action Graph describes the scheduled operations. Changing the Calling Path does not by itself change task requirements.

The generalized link L_AB may contain a unit conversion, schema mapping, negotiation rule, learned method or composite FIU. Its external structural role is a link; its internal computational mechanism remains separately identified. L_AC can inherit parts of L_AB only when the target interface contract supports that inheritance.

## 3. Interface contract and familiarity

The canonical repair request contains the resource identity, earliest permissible start, duration, deadline, time unit, contract version and observation epoch. A candidate response contains start, end, resource, contract version and request identity. The toy implementation below reduces this contract to integer time slots and an independently checked repair interval. Production implementations must also verify freshness, provenance, task dependencies, resource conflicts, authorization and side effects.

| Familiarity dimension | Candidate observable |
|---|---|
| Semantic | Correct interpretation of units and field meanings |
| Structural | Correct schema and dependency alignment |
| Functional | Correct understanding of partner capability and limitations |
| Behavioral | Predictable response to requests and exceptions |
| Residual | Accurate recognition of partner-specific failure patterns |
| Method | Reusable adaptation and repair methods |
| Evolutionary | Compatibility across partner versions |
| Complementary | Ability to exploit different capabilities without hiding defects |

These are proposed measurement dimensions, not a validated psychological or biological model. The biological analogy of familiar collaborators motivates the question but does not establish computational performance.

## 4. Five interface capability levels

1. Fixed: a declared contract and static adapter.
2. Adaptive: selection among known adapters under declared conditions.
3. Learning: retention of a mapping or adaptation method from qualified observations.
4. Co-evolutionary: both endpoints and their interaction methods change through repeated collaboration, with versioned shared evidence.
5. Generative: new candidate interface methods or Calling Paths are proposed and independently qualified.

These levels are research distinctions rather than mandatory stages. A fixed interface may remain the best engineering choice. The micro-example implements only fixed conversion, a learned link mapping and explicit fallback; genuine reciprocal endpoint learning is reserved for the comparative laboratory.

## 5. Bottom-Up synthetic failure and recovery

A repair must start no earlier than slot 5, occupy three slots, and finish by slot 9. B accepts canonical slots directly. C expects native ticks, with two ticks per slot. C returns its proposed interval in ticks. A naïve substitution that passes slots as ticks produces an interval that violates the canonical duration and start constraints.

| Case | Candidate interval in canonical slots | Qualification |
|---|---|---|
| Familiar B | [5, 8) | Pass |
| B unavailable, no fallback | None | No candidate |
| Naive C substitution | [2.5, 4) | Reject |
| C with qualified mapping | [5, 8) | Pass |
| C version changes to three ticks per slot | Stale mapping | Reject before invocation |
| C with newly qualified mapping | [5, 8) | Pass |

The mapping is a small relational intelligence asset. Its existence does not prove that joint learning outperforms a manually specified conversion. Indeed, a static adapter with correct metadata solves this example equally well. That comparator is essential.

The unavailable B illustrates a functional gap. C and its adapter provide a provisional cantilever support: the original function is recovered within a narrow contract, without claiming that all of B's capabilities have been inherited. A more complex scheduling instance may expose further residuals.

## 6. Executable Python micro-example

Run the following block with Python 3.10 or later; no third-party packages are needed. Calibration pairs are synthetic trusted observations, not hidden test answers. A held-out calibration pair is checked before the mapping is retained. The independent interval verifier does not use the learned scale to decide whether the canonical result satisfies the request.

```python
from fractions import Fraction
from dataclasses import dataclass

@dataclass(frozen=True)
class Request:
    earliest: int = 5
    duration: int = 3
    deadline: int = 9

@dataclass(frozen=True)
class Adapter:
    partner: str
    version: int
    ticks_per_slot: Fraction


def learn_adapter(partner, version, train, heldout):
    ratios = {Fraction(ticks, slots) for slots, ticks in train if slots > 0}
    if len(ratios) != 1 or len(train) < 2:
        raise ValueError('inconsistent or insufficient calibration')
    scale = ratios.pop()
    if scale <= 0 or not heldout or any(
        slots <= 0 or ticks != scale * slots for slots, ticks in heldout
    ):
        raise ValueError('calibration rejected')
    return Adapter(partner, version, scale)


def qualify(req, interval):
    if interval is None:
        return False
    start, end = interval
    return (start.denominator == end.denominator == 1
            and start >= req.earliest
            and end - start == req.duration
            and end <= req.deadline)


def native_generator(start, duration):
    return start, start + duration


def invoke(req, partner, version, true_scale, adapter):
    if (adapter.partner, adapter.version) != (partner, version):
        return None
    # The simulator knows the actual native unit for decoding.
    # In deployment this requires trusted contract metadata.
    native = native_generator(req.earliest * adapter.ticks_per_slot,
                              req.duration * adapter.ticks_per_slot)
    return tuple(Fraction(x) / true_scale for x in native)


r = Request()
b = Adapter('B', 1, Fraction(1))
naive = Adapter('C', 1, Fraction(1))
c1 = learn_adapter('C', 1, [(1, 2), (2, 4)], [(3, 6)])
c2 = learn_adapter('C', 2, [(1, 3), (2, 6)], [(3, 9)])
cases = [
    ('familiar B', invoke(r, 'B', 1, 1, b), True),
    ('B unavailable', None, False),
    ('naive C', invoke(r, 'C', 1, 2, naive), False),
    ('adapted C', invoke(r, 'C', 1, 2, c1), True),
    ('stale C adapter', invoke(r, 'C', 2, 3, c1), False),
    ('requalified C', invoke(r, 'C', 2, 3, c2), True),
]
for label, interval, expected in cases:
    accepted = qualify(r, interval)
    assert accepted == expected, label
    print(label, interval, 'PASS' if accepted else 'REJECT')
try:
    learn_adapter('C', 3, [(1, 2), (2, 5)], [(3, 6)])
except ValueError:
    print('inconsistent calibration: REJECT')
else:
    raise AssertionError('bad calibration accepted')
```

The simulator deliberately exposes the true native scale to the decoder. This isolates the request adaptation problem; it is not a solution to unknown semantic alignment. A real interface must independently establish both directions of conversion. The interval verifier covers only the stated single-resource window, not a complete multi-task schedule. Passing these assertions establishes a deterministic example, not E4 comparative evidence.

## 7. Link assets and conditional inheritance

A candidate record for the learned adapter is:

```json
{
  "id": "EX-004-LINK-AC",
  "version": 1,
  "role": "generalized_link",
  "mechanism": "rational_unit_conversion",
  "source": "A",
  "target": "C",
  "target_contract_version": 1,
  "scope": "synthetic integer-slot repair requests",
  "mapping": {"ticks_per_slot": 2},
  "calibration": {"train": [[1,2],[2,4]], "holdout": [[3,6]]},
  "qualification": "synthetic_contract_check_only",
  "operational_authorization": "not_assessed",
  "residuals": ["unknown nonlinear mapping", "partner version drift"]
}
```

This is a local example identity, not an addition to the canonical UTN registry. A subsequent version must retain the previous mapping and its scope rather than overwrite the historical evidence. NCII can propose inheritance of the conversion *method* from C version 1 to version 2, but the numeric scale itself must not be inherited without new evidence. The distinction between method inheritance and parameter inheritance is important here.

RDI localizes the mismatch to a contract or conversion residual rather than immediately blaming the scheduling algorithm. Candidate support is generated, independently checked, and restricted to the verified scope. CDE promotion remains a separate decision; no production authorization follows from the toy test.

## 8. Comparative co-evolution laboratory

| Arm | Endpoint learning | Interface learning | Path policy |
|---|---|---|---|
| G1 | Independent | Fixed | Fixed |
| G2 | Joint | Fixed | Fixed |
| G3 | Joint | Learned | Fixed |
| G4 | Joint | Learned | Qualified reorganization |

Add a strong engineering baseline with explicit schema negotiation, versioned static adapters and conventional failover. All arms receive identical task distributions, initial capabilities, partner metadata, calibration opportunities, compute budgets and independent verification. Independent learning receives equivalent task exposure, but not shared adaptation state. Joint learning must be implemented explicitly (e.g., alternating updates to request policy and response policy using shared feedback); the toy code does not implement it.

Use separate training, calibration and held-out evaluation task families. Test normal collaboration, new tasks with familiar partners, unseen partner substitution, contract drift, single-unit outage and correlated failures. Reset state between independent replicates. Record all adaptation and human engineering costs, including failed candidates. For the main recovery experiment, the primary endpoint is qualified recovery success within a fixed time and resource budget. Secondary endpoints include recovery latency, normal-task utility, message count, verification cost, portability and constraint violations.

Preregister the practical improvement margin, minimum acceptable portability and normal-task quality, sample size based on pilot variance, and paired or clustered analysis. Report confidence intervals across independent teams and task families. A hard constraint violation is a failure, even when aggregate utility improves. A null or inconclusive outcome is not evidence of equivalence.

## 9. Measuring co-evolutionary capital

Let Q be a prespecified higher-is-better utility at matched lifecycle cost, or report utility and cost separately. Define the familiarity contrast:

`Delta_Q_co = Q_co-evolved - Q_independently-trained`

This is a candidate observable, not a complete measure of capital. Compare matched initial components after equal exposure. Swap learned link assets between teams, freeze endpoint state, and repeat with unfamiliar partners to locate where the advantage resides. Capital may be distributed across nodes, links, paths and shared experience; it cannot generally be decomposed by simple addition.

To separate complementarity from familiarity, run a second 2×2 experiment with endpoint joint learning (J) and learned interfaces (L) independently toggled, holding path policy fixed. The interaction contrast is `I_JL = Q11 - Q10 - Q01 + Q00`. A positive interaction does not by itself establish portability or recovery benefit. Test path reorganization in a separate ablation with identical fallback candidates. Compare a familiar team with a recombined team using matched components; control for component quality and exposure.

For illustration only, if Q00=60, Q10=70, Q01=72 and Q11=88, the interaction is 6 utility units. These are hypothetical values, not observations. If replacement of a familiar partner destroys the gain, classify the result as partner-specific adaptation until further evidence establishes transferable capital.

## 10. Failure modes and open co-evolution

| Failure | Diagnostic probe | Candidate response |
|---|---|---|
| Private protocol lock-in | Unseen partner swap | Public contract and qualified adapter |
| Shared blind spot | Independent adversarial test | Separate verifier and counterexamples |
| Stale mapping | Version change | Invalidate and recalibrate |
| Excessive coupling | Remove a link or endpoint | Minimum sufficient interface and fallback |
| Negative inheritance | Transfer to incompatible units | Reject or restrict inheritance |
| Hidden lifecycle cost | Account for maintenance and review | Retain simpler baseline if preferable |

Open co-evolution means that responsibilities and qualification remain independently accountable while useful interaction experience can be shared. A Base-Guest trial can allow a guest unit to learn through a bounded contract without changing the base unit's internal policy. Promote shared interface methods only after independent checks, and retain a reversible fallback. Do not treat familiar partners as inherently trustworthy.

## 11. Learning how to become familiar

A candidate mother FIU can generate child interface-adaptation FIUs: localize mismatch → propose mapping → execute calibration → independently qualify → retain or reject → record residual. A second learning level can compare the production methods for these child FIUs, such as metadata lookup, example-based inference and active probing. This is a concrete route from Per-Link Intelligence toward learning how to become familiar. Keep proposal, implementation and qualification decoupled even when the units co-evolve.

The next experiment should determine whether learned adapters reduce total adaptation effort relative to strong explicit contracts, whether shared learning produces gains beyond component learning, and whether those gains survive unfamiliar partner replacement. Failure to show a gain is useful evidence for retaining fixed interfaces.

## 12. Relay and deliverables

The minimal deliverable is a reproducible simulator, versioned contracts, adapter records, independent verification, test logs and failure cases. The next deliverable adds reciprocal endpoint learning, randomized partner substitution and matched-budget comparisons. The final laboratory report must include negative and inconclusive results, scope restrictions, and a proposal for the next discriminating experiment.

Related assets: [Research High-Water Marks](../research/RESEARCH-HIGH-WATER-MARKS.md), [Open Residuals and Relay](../research/OPEN-RESIDUALS-AND-RELAY.md), [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md), [Research Priorities](../research/RESEARCH-PRIORITIES.md), and [Baseline Families](../research/BASELINES-AND-RELATED-WORK.md). This example belongs to MVP-E; it can be developed independently and later integrated with MVP-C and MVP-D.

> Learn within units, learn between units, qualify the shared intelligence independently, and preserve the freedom to replace and reorganize its participants.
