# EX-003 — Research High-Water-Mark Recovery

**Series:** Structural Intelligence: Comparative Advantages and Research Outlook (SI-CARO)  
**Version:** v0.1.0  
**Date:** 2026-12-14  
**Status:** Bottom-up worked example; executable local recovery demonstration, not comparative validation.

## 1. Research objective

A researcher returns to Growing Method Learning after an interval spent investigating other problems. The immediate question is not simply where the previous papers are stored, but what was understood, what distinctions were established, what was rejected, and what remains worth investigating.

This example follows [EX-001](EX-001-New-Research-Topic-Localization.md) and [EX-002](EX-002-Cross-DOI-Intelligence-Inheritance.md). Localization finds candidate intelligence; inheritance determines what can be transferred; high-water-mark recovery reconstructs the retained understanding needed to make either process useful. These operations can be interleaved rather than imposed as a rigid sequence.

The working question is: **How can a system learn to produce qualified methods, rather than repeatedly generate solutions to individual problems?**

The local corpus is the SI-CARO synthesis, particularly the [twenty research high-water marks](../research/RESEARCH-HIGH-WATER-MARKS.md). References to earlier DOI families are navigation leads. Their primary texts, versions and implementation evidence must be checked before making historical or empirical claims about them.

## 2. Recovery is not ordinary retrieval

| Operation | Output | Failure to avoid |
|---|---|---|
| Document retrieval | Relevant passages and source identities | Mistaking relevance for correctness |
| Understanding recovery | Retained distinctions and mechanism relationships | Losing qualifications during summarization |
| Evidence recovery | Claim-level evidence and counterevidence | Treating repeated summaries as independent evidence |
| Residual recovery | Unresolved questions and failed approaches | Reopening a question without its prior context |
| Research continuation | Candidate next experiment and its prerequisites | Promoting an untested proposal as established knowledge |

A high-water mark is perspective-dependent and revisable. It is not necessarily the newest text, the longest explanation or the most confident formulation. A counterexample may invalidate a formerly useful formulation. Competing high-water marks may coexist until a discriminating experiment resolves their differences.

The recovered research state should include the question, scope, retained understanding, boundary, open residual, source anchors, candidate qualification, evidence status and any competing formulation. UTN provides identity continuity; CCC supplies candidate comparison views; neither establishes truth.

## 3. Worked research localization

Use the question above to construct several candidate perspectives: method production, independent qualification, recursive learning, residual-driven adaptation and reusable intelligence organization. The perspectives are complementary, not independent votes for the same claim.

| Recovery anchor | Contribution to the question |
|---|---|
| SI-HWM-008 | Growing method learning skeleton |
| SI-HWM-013 | Decoupling and progressive qualification |
| SI-HWM-010 | Residuals, weak inheritance and proliferation |
| SI-HWM-011 | Recursive production and evolutionary freedom |
| SI-HWM-012 | Industrialization of intelligence production |
| SI-HWM-003 | UTN organization of reusable intelligence |
| SI-HWM-020 | SI for SI Research |

These are curated seed anchors for this worked example, not the output of an independently evaluated retrieval model. In an actual system, lexical retrieval, semantic or CCC retrieval, UTN identity lookup, structural traversal and residual localization should each contribute candidates. A channel may abstain when its representation is unsuitable. Preserve source lineage and deduplicate common ancestors before aggregating evidence.

The relevant chapter anchors include [method learning](../papers/SI-CARO-008-Method-Learning-and-Intelligence-Production.md), [progressive qualification](../papers/SI-CARO-016-Decoupling-and-Progressive-Qualification.md), [evolutionary intelligence](../papers/SI-CARO-011-Evolutionary-and-Recursive-Intelligence.md) and [SI for SI Research](../papers/SI-CARO-030-SI-for-SI-Research.md).

## 4. Reconstruct the retained understanding

The following synthesis is a candidate interpretation of the selected local records, not a new evidence grade.

**Object level:** A method solves a task under declared conditions. A reusable method must preserve its contract, applicability, implementation, verification and failure boundaries. A generated answer alone is not a qualified method asset.

**Production level:** Localization, proposal, implementation, execution, comparison, qualification and distribution can form a method-production skeleton. Each responsibility can be specialized and improved independently. A FIU can organize a composite workflow without making every constituent unit responsible for every decision.

**Recursive level:** Methods for generating, selecting, adapting and qualifying methods may themselves become learning objects. The learning of production methods must be evaluated on held-out tasks, not inferred from increasing repository size.

**Control level:** Early seeds may be explored under limited conditions. Promotion requires independent qualification. Exploration permission is not deployment authorization. Preserve failed candidates and their residuals rather than silently removing them.

**Organization level:** Stable UTN identities, versioned contracts, conditional inheritance and explicit lineage support reuse. Similarity alone does not establish applicability. A donor method may be partly inherited, adapted, or rejected.

The central retained distinction is between producing a solution, producing a qualified reusable method, and improving the process that produces qualified methods. These are separate evaluation targets.

## 5. Recover boundaries and negative directions

The following are candidate exclusions derived from the retained conceptual boundaries, not claims that historical experiments have disproved these alternatives.

| Tempting shortcut | Boundary to recover | Next check |
|---|---|---|
| Count generated programs as learned methods | Generation is not qualification | Test reuse on independent tasks |
| Treat all parameter learning as irrelevant | Parameter learning may support method learning | Compare hybrid and explicit methods |
| Let the generator certify its own outputs | Independent qualification is needed | Freeze a separate evaluator |
| Reuse any similar method | Similarity does not imply applicability | Check constraints and counterexamples |
| Grow the method library without limits | Proliferation can increase cost and error | Measure maintenance and false promotion |
| Equate latest revision with highest understanding | Later summaries can omit critical distinctions | Compare versions and preserve dissent |

A recovery system that retrieves only favorable claims may be worse than ordinary search. The recovered boundaries should be evaluated separately from the positive synthesis. Missing a safety-critical constraint cannot be compensated for by retrieving more supporting text.

## 6. Recover residuals and generate a continuation

The primary residual in SI-HWM-008 asks whether method production can improve across task families rather than merely memorize solutions. SI-HWM-013 asks whether decoupling can increase useful exploration without increasing unsafe or low-quality promotion. These questions are related but require different comparisons.

A small continuation experiment can reuse the scheduling setting of EX-001 and EX-002. Generate chronological task instances with resource outages, dependency changes and shared-resource conflicts. Retain a versioned repair method only after independent feasibility checks. Hold out a family of disruptions that was not used to learn the production policy.

Compare a fixed repair library, fresh generation, qualified method reuse and learned method production. Keep the execution verifier identical. Measure feasibility, held-out success, cumulative generation and qualification cost, false promotion, and adaptation cost. A learned production policy that merely remembers earlier instances should fail the family holdout.

The experiment is a candidate support for the residual, not its resolution. NCII may inherit a repair skeleton conditionally; RDI localizes the new mismatch; Gaps Cantilever Engineering supplies a limited support such as an explicit resource-conflict check. The remaining generalization question stays open. Record the proposed experiment against the [hypotheses](../research/TESTABLE-HYPOTHESES.md) and [open residuals](../research/OPEN-RESIDUALS-AND-RELAY.md) without changing their evidence status.

## 7. Minimal executable recovery demonstration

The following standard-library Python example reads the actual local HWM Markdown file, extracts seven curated records, retains all four essential fields and source anchors, and computes a digest of each source record. It is a deterministic extraction and completeness check, not semantic retrieval or a truth verifier. Save the code as a script and run it from the repository root.

```python
from pathlib import Path
import hashlib
import json
import re

path = Path('research/RESEARCH-HIGH-WATER-MARKS.md')
raw = path.read_text(encoding='utf-8')
pattern = r'^### (SI-HWM-\d{3}) — ([^\n]+)\n(.*?)(?=^### |^## |\Z)'
records = {i: (title, body) for i, title, body in
           re.findall(pattern, raw, re.M | re.S)}
seeds = [8, 13, 10, 11, 12, 3, 20]
fields = ['Retained understanding', 'Boundary to preserve',
          'Open residual', 'Candidate qualification']

def recover(key):
    title, body = records[key]
    result = {'id': key, 'title': title, 'source': str(path),
              'record_sha256': hashlib.sha256(body.encode()).hexdigest(),
              'evidence_level': None, 'status': 'candidate'}
    for field in fields:
        match = re.search(r'^\*\*' + re.escape(field) +
                          r'\.\*\* (.+)$', body, re.M)
        if not match:
            raise ValueError(f'{key}: missing {field}')
        result[field] = match.group(1)
    result['anchors'] = re.findall(r'\]\(([^)]+)\)', body)
    if not result['anchors']:
        raise ValueError(f'{key}: no source anchors')
    for anchor in result['anchors']:
        if not (path.parent / anchor).is_file():
            raise ValueError(f'{key}: unresolved anchor {anchor}')
    return result

packet = [recover(f'SI-HWM-{n:03d}') for n in seeds]
assert len(packet) == len({r['id'] for r in packet}) == 7
assert all(r['evidence_level'] is None for r in packet)
print(json.dumps(packet, indent=2, ensure_ascii=False))
```

The digest identifies the extracted record body, not the primary DOI publication or a signed provenance certificate. In production, also retain repository commit, exact source spans, retrieval configuration, reviewer identity and the version of the recovery method. A changed digest should trigger review rather than automatic rejection or promotion.

## 8. Candidate recovery FIU and output contract

A candidate Research Recovery FIU accepts a question, perspective, corpus snapshot and resource budget. It invokes identity lookup, retrieval, relationship traversal, source extraction, boundary recovery and independent review. It returns a packet rather than a single confident answer.

```json
{
  "packet_id": "EX-003-PACKET-001",
  "question": "How can qualified method production improve?",
  "anchor_ids": ["SI-HWM-008", "SI-HWM-013"],
  "retained_distinction": "Solution generation is not qualified method production.",
  "boundary": "Independent qualification and held-out evaluation are required.",
  "residual": "Generalization across task families remains open.",
  "next_test": "Chronological method reuse and production-policy comparison",
  "evidence_level": null,
  "authorization": "not_assessed",
  "status": "candidate"
}
```

This abbreviated packet illustrates the contract; it is not the complete seven-record output of the script. The packet identity is local to the example and is not registered globally. A production contract should additionally carry source versions, conflicts, uncertainty, rejected alternatives and reviewer disposition. The proposal FIU may use an LLM to synthesize the packet, but qualification should check the actual source passages and reject unsupported additions.

## 9. Comparative experiment: recovery quality and continuation utility

Use the four groups in the SI for SI Research architecture. G1 is a strong hybrid retrieval plus LLM baseline; G2 adds UTN and structural multi-channel localization; G3 adds explicit HWM recovery and conditional inheritance; G4 adds FIU-based residual feedback and research-method learning. Give all groups access to the same underlying source corpus, including the HWM texts, so that access to additional information is not confused with a mechanism advantage. Freeze model versions and account for indexing, curation, human review and inference costs.

Construct held-out research questions with independently prepared reference packets. Include changed terminology, contradictory versions, missing evidence, and questions for which the corpus cannot support an answer. Keep the reference packets inaccessible to the systems. Use blinded reviewers and a predefined rubric. For G4, separate the learning episodes from final evaluation and test whether improvement survives new research families.

Primary endpoint: fraction of required, source-supported understanding elements recovered, at a fixed total resource budget and a predefined maximum rate of unsupported assertions. Secondary endpoints: boundary recall, residual recall, source attribution accuracy, contradiction detection, time to a qualified continuation proposal, and reviewer effort. Report abstentions and missing source coverage separately.

A useful continuation proposal must identify a genuine unresolved question, a feasible discriminating experiment, an appropriate comparator and a qualification criterion. It must not merely repeat the recovered text. Evaluate this outcome independently of retrieval quality.

Preregister sample size, minimum meaningful effect, error ceilings and uncertainty analysis. The hypothesis is weakened if structured recovery fails to improve the primary endpoint at matched cost, or if it improves recall while violating the error ceiling. No numerical comparative result is claimed here. This protocol addresses SI-HYP-017 and contributes to the research-system evaluation in SI-CARO-030.

## 10. Failure cases and corrective relay

A missing anchor is a provenance residual, not permission to invent a citation. Conflicting records should be retained as competing branches with their scopes and versions. A stale record should be marked for review; a newer record should not automatically overwrite it. A source-supported but experimentally untested assertion should remain a candidate. A negative result should be retained even when it conflicts with the preferred research direction.

If recovery repeatedly misses qualifications, learn a boundary-extraction method and test it independently. If it retrieves too many redundant records, improve lineage-aware localization. If the continuation proposals are weak despite accurate recovery, localize the residual to proposal generation rather than retrieval. These are different learning targets, and their separation is essential for meaningful diagnosis.

The recovery FIU can therefore become a research asset whose own methods evolve. Use the [guidance principles](../research/RESEARCH-GUIDANCE-PRINCIPLES.md), [comparison baselines](../research/BASELINES-AND-RELATED-WORK.md) and [MVP roadmap](../research/MVP-VALIDATION-ROADMAP.md) to qualify each change. Preserve independent research routes so that familiarity with the existing synthesis does not suppress alternatives.

## 11. AI messenger and portable research continuity

An AI messenger may help explain a research asset, recover its context and guide a reader toward relevant distinctions. Its usefulness should not depend exclusively on one model instance retaining an undocumented conversation. Versioned recovery packets, UTN identities, source anchors, counterarguments and residuals make the research state more portable. An independent reader or another AI system should be able to reconstruct and challenge the packet from the same sources.

This is a candidate infrastructure for collective research continuity, not a claim that a packet captures every aspect of human understanding or that different AI systems will interpret it identically. Measure portability through independent reconstruction and compare the cost and fidelity of continuation.

## 12. Open research direction

**Learning How to Recover Research Understanding** is itself a candidate method-learning problem. The system should learn which perspectives recover useful distinctions, which channels miss boundaries, which source conflicts require human review, and which recovery formats best support subsequent experiments. Changes to the recovery method require independent qualification just as changes to a domain method do.

> Recover the understanding, preserve the boundaries, challenge the inheritance, and continue from the residual.

The example demonstrates a small extraction mechanism and a proposed research workflow. It does not demonstrate that high-water-mark recovery outperforms conventional retrieval, that the donor DOI mechanisms are implemented, or that recursive method production has been empirically established. The existing registry is not modified.
