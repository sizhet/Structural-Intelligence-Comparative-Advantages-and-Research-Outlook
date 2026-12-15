# DISC-003 — Decoupling Generation and Qualification

**Structural Intelligence: Comparative Advantages and Research Outlook (SI-CARO)**  
Version: v0.1.0 | Discussion archive | Conceptual synthesis and open research hypotheses

## 1. Origin of the discussion

The comparative-advantage discussion raised a question about the organization of intelligence production rather than the performance of a particular algorithm: must the same intelligence mechanism that discovers a possible method also implement it, establish its correctness, demonstrate its efficiency, and decide whether it should be adopted?

The original observation was motivated by the contrast between exploratory human intelligence and the requirements commonly imposed on mature digital computation. Human researchers frequently propose an analogy, a partial construction, or a plausible direction before they possess a complete implementation or proof. Other activities subsequently transform the proposal into an operational method, expose its limitations, or reject it. The functional division of these activities is a useful source of inspiration for SI. It is not a claim about a particular anatomical division of the brain.

A conventional demand for correctness, convergence, complexity bounds, generality, robustness, and scalability is entirely reasonable when evaluating a mature algorithm. The research concern is that concentrating all these demands at the moment of method generation may prematurely eliminate promising intelligence seeds. Conversely, allowing a promising seed to acquire operational authority merely because it is creative would be equally problematic.

The resulting research direction is to distribute responsibilities across stages, specialized Intelligence Units (IUs), Flow Intelligence Units (FIUs), and participating researchers. Each responsibility can have its own methods, learning process, evidence requirements, and failure feedback.

This archive reconstructs the intellectual direction of the discussion; it is not a verbatim transcript or an experimental report.

## 2. From a mature-algorithm benchmark to a production-lifecycle benchmark

The initial criticism is directed at the timing and allocation of requirements, not at mathematical rigor itself. An exact solver should still satisfy its declared mathematical contract. A safety-critical action should still require appropriate authorization. The question is whether every candidate must satisfy the complete contract of its eventual application before it can even enter research.

Consider three different objects: a proposed method, an executable implementation of that method, and a qualified method asset. A proposal may specify a structural relationship without supplying executable details. An implementation may realize that relationship while exposing resource or correctness problems. A qualified asset includes evidence and an applicability boundary sufficient for a particular promotion decision. These objects are related but are not interchangeable.

This distinction expands the comparative benchmark from the quality of an individual algorithm to the lifecycle cost and quality of producing successive algorithms. Relevant outcomes include discovery yield, cost per qualified method, time to diagnose failure, reuse across tasks, and the rate at which unsuitable candidates are excluded. Failed candidates can produce useful residual knowledge without being promoted as methods.

The expanded benchmark is particularly relevant to growing intelligence systems, in which the population of methods changes over time. It does not imply that an SI architecture necessarily outperforms conventional development, formal methods, or existing automated synthesis systems.

## 3. Decoupled responsibilities

The discussion initially emphasized generation and qualification. Its engineering elaboration distinguishes implementation as a third major responsibility and further decomposes the production flow.

| Responsibility | Principal output | Independent learning opportunity |
|---|---|---|
| Localization | Relevant assets, constraints and residuals | Learn where and how to search |
| Proposal | Candidate method and assumptions | Learn to generate promising alternatives |
| Implementation | Executable artifact and realization record | Learn to realize and adapt methods |
| Validation | Observations against declared criteria | Learn discriminating tests and verification methods |
| Diagnosis | Failure localization and qualified residuals | Learn to distinguish representation, method and execution failures |
| Promotion | Scoped acceptance, restriction, revision or rejection | Learn evidence requirements and qualification policies |
| Distribution | Versioned asset, contract and lineage | Learn where qualified intelligence can be reused |

These responsibilities need not be seven separate processes or agents. A small implementation may use one program with distinct interfaces and records. A larger system may assign them to specialized IUs or recursively composed FIUs. Independence means that a proposal cannot establish its own validity solely by asserting it; it does not necessarily require physically separate machines.

The division also permits learning to occur at multiple levels. A proposal unit can learn which structures generate useful candidates. An implementation unit can learn transformations that reduce realization cost. A qualification unit can learn which inexpensive probes are predictive of later failures. A production FIU can learn how to organize these units. The authority to promote an asset remains subject to independently specified evidence and policy.

## 4. Progressive Qualification of Intelligence

The central research principle can be expressed as follows:

> Intelligence does not have to be mature at birth. It needs a viable path to maturity.

A candidate production funnel is:

```mermaid
flowchart TD
    A[Seed Generation] --> B[Pre-Qualification]
    B --> C[Implementation and Testing]
    C --> D[Qualification]
    D --> E[CDE Promotion Gate]
    E --> F[Scoped Method Asset]
    B --> R[Residual and Rejection Record]
    C --> R
    D --> R
    E --> R
    R --> A
```

The funnel represents a proposed organization, not a validated implementation. Seed generation admits weakly supported ideas with explicit provenance and assumptions. Pre-qualification excludes clearly incompatible, infeasible, or redundant candidates using inexpensive checks. Implementation and testing convert selected candidates into inspectable artifacts. Qualification compares their behavior against criteria, constraints, and baselines. The CDE Publication Gate determines whether and within what scope an asset can enter the growing method repository.

The gate may promote, restrict, request revision, or reject. A rejection does not erase the candidate's lineage or useful counterevidence. Promotion does not imply universal correctness or permission to execute in an unrelated environment.

Minimum entry requirements remain necessary: an intelligible proposal, a stated target, provenance, known constraints, and some plausible route to investigation. Exploration must remain within applicable resource and safety limits. The guiding policy is wide but bounded entry, low-cost exclusion, progressively stronger verification, strict promotion, and continuous learning.

The qualification stages in this funnel should not be confused with the SI-CARO E0–E5 evidence maturity scale. Evidence maturity describes support for a particular claim and scope; operational authorization is a separate decision. A formal proof may establish a mathematical property without establishing practical scalability, while an executable MVP may demonstrate feasibility without proving general correctness.

## 5. Weak evidence, inheritance, and the cantilever analogy

NCII provides a complementary research direction: a new method may inherit part of an existing method under weak or conditional evidence. The donor's identity, version, inherited component, applicability assumptions, and unresolved differences should remain explicit. Weak evidence may justify proposing a transfer; it does not automatically qualify the transfer.

The Gaps Cantilever Engineering analogy makes the temporal organization of research particularly clear. An incomplete construction can be extended using provisional supports. In research, these supports may be partial proofs, simulations, analogous methods, local observations, or independently qualified components. Their purpose is to make the next investigative step possible, not to conceal the gap.

A support record should state what it supports, what remains unresolved, and what observation would invalidate it. Active support may reduce uncertainty or make a test feasible. Only evidence addressing the actual gap can justify declaring it resolved. A Relay researcher can inherit the support record and continue from the frontier rather than repeating the entire construction.

This is also a rationale for retaining failed proposals and diagnostic residuals in a structured repository. They can guide future localization and low-cost exclusion, provided their scope is preserved. Uncontrolled accumulation, however, can burden retrieval and propagate obsolete assumptions; UTN organization and lineage management are therefore important complementary mechanisms.

## 6. LLM-SI co-development and learning how to qualify intelligence

LLMs are plausible leading contributors to candidate generation, analogy, implementation assistance, and test proposal. Their fluency does not establish correctness. An LLM-generated explanation, code artifact, or self-critique should be evaluated according to the relevant contract rather than treated as independent confirmation of another output from the same model.

SI may provide explicit organization, constraints, evidence records, and reusable qualification procedures around such generation. Conversely, LLMs may assist in discovering better qualification methods and in distilling recurring failure patterns into candidate rules or FIUs. Both directions require independent assessment; agreement among models with correlated training or shared context is not equivalent to independent evidence.

The deeper research opening is **Learning How to Qualify Intelligence**. Instead of treating verification as a permanently fixed external activity, a growing system could learn which tests to select, which residuals warrant investigation, and which candidate families require specialized evidence. Qualification policies themselves then become versioned intelligence assets.

This creates a recursive risk: a system could learn to make its own tests easier rather than its methods better. Frozen evaluation sets, external acceptance criteria, audit trails, and independent review are therefore needed when evaluating learned qualification policies. Learning a verifier does not authorize it to change the standards against which its own success is measured.

## 7. Bottom-up illustration and discriminating experiment

The repository's progressive method qualification example uses a small resource-constrained scheduling problem. A dependency-only repair is a plausible seed, but it can fail when a resource conflict is introduced. A resource-aware repair can restore feasibility without necessarily attaining the best makespan. Exact finite enumeration can provide a reference for the bounded example. These distinctions expose separate residuals in feasibility and optimization quality.

The example illustrates why a method may deserve further development even when its first realization fails a stronger criterion. It also illustrates why a feasible implementation must not be labeled optimal without an appropriate comparison. The example is not evidence that staged qualification improves general intelligence production.

A discriminating MVP should compare an integrated proposal-and-verification workflow against a staged workflow with explicit contracts and independent acceptance tests. Both should receive comparable candidate-generation budgets, task distributions, tools, and access to mature baselines. A second factor can distinguish fixed qualification procedures from learned procedures, yielding a four-arm design. Repeated tasks should include familiar cases, shifted constraints, and genuinely infeasible instances.

Measure qualified-method yield, false promotion, false rejection, total lifecycle cost (including human review), diagnostic usefulness, and transfer to held-out tasks. Report uncertainty and negative results. A staged workflow that increases overhead without improving these outcomes would weaken the proposed comparative advantage. A learned verifier that improves internal scores but degrades external acceptance is a failure, not progress.

The experiment should predeclare the acceptance criteria, cost accounting, task splits, and stopping rule. Safety-sensitive execution is outside the scope of this scheduling illustration.

## 8. Relationship to existing research and open boundaries

The functional separation of hypothesis generation and testing is familiar in science; variation and selection are familiar in evolutionary computation; implementation and testing are familiar in software engineering; generator-verifier architectures and counterexample-guided synthesis already provide important precedents. The discussion does not claim novelty for separation alone.

The distinctive SI research hypothesis concerns a multi-granularity, recursively composable, independently learnable and openly inheritable production infrastructure. The proposed contribution must be evaluated against strong existing systems, including those that already separate generation and verification. The burden of evidence is to demonstrate where explicit structural organization, residual inheritance, and growing FIUs provide additional value.

Decoupling also creates costs: coordination latency, incompatible interfaces, loss of context, duplicated effort, and fragmented accountability. Excessive specialization may prevent the generator from learning from its verifier. The complementary principle developed in the subsequent collective-learning discussion is therefore decoupled responsibilities with co-evolving intelligence. Shared learning is desirable; shared authority to waive acceptance criteria is not.

Open Relay questions include how to determine minimum sufficient pre-qualification, how to allocate verification budgets across candidate families, how to learn qualification without circularity, how to retain useful negative results, and how to coordinate independently evolving production units. A valuable negative result would identify conditions under which an integrated workflow is preferable.

## 9. Retained understanding and research navigation

The high-water mark of this discussion is a change in the organization of research responsibility: creativity and rigor need not be concentrated in the same mechanism at the same moment. Their coordination can itself become a subject of method learning. This remains a conceptual and engineering research direction, not an established comparative advantage.

> Freedom in generation, rigor in qualification, and continuity in evolution.

Related research assets:

- [DISC-001 — Original Research Outline](DISC-001-Original-Research-Outline.md)
- [DISC-002 — Comparative Advantage Synthesis](DISC-002-Comparative-Advantage-Synthesis.md)
- [SI-CARO-016 — Decoupling and Progressive Qualification](../papers/SI-CARO-016-Decoupling-and-Progressive-Qualification.md)
- [SI-CARO-022 — Decoupled Responsibilities and Co-Evolution](../papers/SI-CARO-022-Decoupled-Responsibilities-and-Co-Evolution.md)
- [SI-CARO-008 — Method Learning and Intelligence Production](../papers/SI-CARO-008-Method-Learning-and-Intelligence-Production.md)
- [SI-CARO-010 — Residual, Inheritance and Proliferation](../papers/SI-CARO-010-Residual-Inheritance-and-Proliferation.md)
- [EX-005 — Progressive Method Qualification](../examples/EX-005-Progressive-Method-Qualification.md)
- [Claims and Evidence](../research/CLAIMS-AND-EVIDENCE.md) — SI-CLAIM-019
- [Testable Hypotheses](../research/TESTABLE-HYPOTHESES.md) — SI-HYP-005
- [Research Guidance Principles](../research/RESEARCH-GUIDANCE-PRINCIPLES.md) — SI-GUIDE-013 and 014
- [Research High-Water Marks](../research/RESEARCH-HIGH-WATER-MARKS.md) — SI-HWM-013
- [Open Residuals and Relay](../research/OPEN-RESIDUALS-AND-RELAY.md) — SI-RES-019
- [Authors' Research Compass](../AUTHORS-RESEARCH-COMPASS.md)

This archive introduces no new evidence grade or operational authorization and does not modify the registry. Its proposed experiment and production funnel are retrospective engineering elaborations of the discussion.
