# SI Terminology and Aliases

**Registry:** SI-CARO / UTN semantic alignment layer  
**Version:** v0.1.0 — initial candidate registry  
**Status:** Editorial vocabulary and resolution policy; not a validated ontology  
**Scope:** Core papers 001–030 and the companion registries

## 1. Purpose and research principle

**Stable Identity, Evolvable Semantics.** A research vocabulary is not a fixed dictionary. New perspectives expose distinctions that earlier labels concealed; new mechanisms may realize an old concept without replacing it. UTN should preserve the identity and provenance of research assets while permitting qualified changes to their descriptions, scope and relationships. A name is an access path to intelligence, not the intelligence itself.

This registry complements the [Core Concepts Registry](SI-CORE-CONCEPTS-REGISTRY.md), [Structures and Algorithms Registry](SI-STRUCTURES-AND-ALGORITHMS-REGISTRY.md), [DOI Research Map](SI-DOI-RESEARCH-MAP.md) and [Mutual Reinforcement Matrix](SI-MUTUAL-REINFORCEMENT-MATRIX.md). The first defines conceptual records; the second registers computational assets; the third identifies research sources; the fourth organizes candidate interactions. The present layer resolves terminology across these layers without collapsing their distinct identities. It prepares the machine-readable `SI-RESEARCH-ASSETS.json`.

## 2. Alias semantics and resolution contract

| Relation | Meaning | Resolution policy |
|---|---|---|
| preferred_label | Current editorial display name | Resolve within declared namespace and version |
| abbreviation | Short label | Resolve only when context disambiguates |
| spelling_variant | Orthographic variation | Normalize for retrieval, preserve original |
| translation_candidate | Proposed bilingual label | Human review before claiming semantic equivalence |
| contextual_label | Label useful in a limited perspective | Retrieve candidate, not automatic substitution |
| historical_label | Documented earlier name | Preserve source, date and version |
| related_not_equivalent | Related concept or realization | Navigate, never merge automatically |
| unresolved | Meaning or expansion not confirmed | Preserve literal and open a residual |

The following lookup table intentionally mixes abbreviations, spelling variants and contextual search labels. These are **candidate retrieval keys**, not an assertion that every label is an exact synonym or historically attested. Chinese labels are proposed editorial translations. Exact alias types must be qualified individually before automated substitution. Canonical English labels are copied from the current concept registry, not independently redefined here.

## 3. Concept terminology index

| Concept ID | Preferred English label | Candidate lookup labels | Chinese navigation label |
|---|---|---|---|
| `SI-CONCEPT-SI` | Structural Intelligence | SI | 结构智能 |
| `SI-CONCEPT-DBM` | DBM | DBM | DBM |
| `SI-CONCEPT-MTE` | MTE | MTE | MTE |
| `SI-CONCEPT-METRIC` | Metric-Space-Based Computation | Metric Space Computing | 度量空间计算 |
| `SI-CONCEPT-CCC` | CCC | CCC | CCC |
| `SI-CONCEPT-TWC` | Two-Ways CCC | Two-Way CCC; TWC | 双向 CCC |
| `SI-CONCEPT-UTN` | Universal Type and Name | UTN | 通用类型与名称 |
| `SI-CONCEPT-IDENTITY` | Persistent Asset Identity | Asset Identity | 资产身份 |
| `SI-CONCEPT-PERSPECTIVE` | Perspective | Research Perspective | 研究视角 |
| `SI-CONCEPT-SOS` | Subject-Operation-Subject (SOS) | SOS; Subject-SOS | 主体—操作—主体 |
| `SI-CONCEPT-DT` | Differential Tree | DT | 差分树 |
| `SI-CONCEPT-LOCALIZATION` | Localization Intelligence | Localization | 定位智能 |
| `SI-CONCEPT-MES` | Mountain-Echo Search | MES; Mountain Echo Search | 喊山搜索 |
| `SI-CONCEPT-ENCODING` | CCC and Word Encoding | CCC Encoding; Word Encoding | CCC 编码与词编码 |
| `SI-CONCEPT-NODE` | Per-Node Intelligence | Node Intelligence | 节点智能 |
| `SI-CONCEPT-LINK` | Per-Link Intelligence | Link Intelligence | 链接智能 |
| `SI-CONCEPT-PATH` | Per-Path Intelligence | Path Intelligence | 路径智能 |
| `SI-CONCEPT-GRAPH` | Per-Graph Intelligence | Graph-level Intelligence | 图级智能 |
| `SI-CONCEPT-GLINK` | Generalized Intelligence Link | Generalized Link | 广义智能链接 |
| `SI-CONCEPT-TRANSFORMER` | Transformer | Transformer | Transformer |
| `SI-CONCEPT-IU` | Intelligence Unit | IU | 智能单元 |
| `SI-CONCEPT-FIU` | Flow Intelligence Unit | FIU | 流程智能单元 |
| `SI-CONCEPT-CALLGRAPH` | Calling Graph | Call Graph | 调用图 |
| `SI-CONCEPT-PRIMITIVE` | Intelligence Primitive | Intelligence Primitives | 智能原语 |
| `SI-CONCEPT-ML` | Method Learning | ML; Growing Method Learning | 方法学习 |
| `SI-CONCEPT-PRODUCTION` | Intelligence Production | Intelligence Production | 智能生产 |
| `SI-CONCEPT-DPQ` | Decoupling and Progressive Qualification | DPQ | 责任解耦与渐进式资格验证 |
| `SI-CONCEPT-QUAL` | Qualification | Qualification | 资格验证 |
| `SI-CONCEPT-CDE` | CDE Publication Gate | CDE Gate | CDE 晋升门 |
| `SI-CONCEPT-CONTROL` | Multi-Control-Plane Intelligence | Multi-Plane Control | 多控制平面智能 |
| `SI-CONCEPT-SCORE` | Scoring Tree and Forest | Scoring Tree; Scoring Forest | 评分树与评分森林 |
| `SI-CONCEPT-CWSSI` | Contextual Whole-Structure Scoring Intelligence | CWSSI | 上下文整体结构评分智能 |
| `SI-CONCEPT-RESIDUAL` | Residual Intelligence | Residual Intelligence | 残差智能 |
| `SI-CONCEPT-RDI` | Residual and Directional Intelligence | RDI | 残差与方向智能 |
| `SI-CONCEPT-WEAK` | Weak Evidence | Weak Evidence | 弱证据 |
| `SI-CONCEPT-NCII` | Node CCC Intelligence Inheritance | NCII | 节点 CCC 智能继承 |
| `SI-CONCEPT-GAPS` | Gaps Cantilever Engineering | Gaps Cantilever | 缺口悬臂梁工程 |
| `SI-CONCEPT-PROLIFERATION` | Controlled Intelligence Proliferation | Controlled Proliferation | 受控智能增殖 |
| `SI-CONCEPT-EVOLUTION` | Evolutionary Intelligence | Evolutionary Intelligence | 演化智能 |
| `SI-CONCEPT-EFI` | Evolutionary Freedom of Intelligence | EFI | 智能演化自由度 |
| `SI-CONCEPT-LINEAGE` | Intelligence Lineage | Lineage | 智能谱系 |
| `SI-CONCEPT-COLLECTIVE` | Collective Learning | Collective Learning | 集体学习 |
| `SI-CONCEPT-CEFI` | Co-Evolutionary Familiarity Intelligence | CEFI | 共同演化熟悉性智能 |
| `SI-CONCEPT-CAPITAL` | Co-Evolutionary Capital | Co-Evolutionary Capital | 共同演化资本 |
| `SI-CONCEPT-INTERFACE` | Growing Interface Intelligence | Growing Interface | 生长性接口智能 |
| `SI-CONCEPT-OCE` | Open Co-Evolution | OCE | 开放共同演化 |
| `SI-CONCEPT-DCE` | Decoupled Responsibilities and Co-Evolving Intelligence | DCE | 责任解耦与智能共演 |
| `SI-CONCEPT-INSITU` | In-Situ Computing | In Situ Computing | 原位计算 |
| `SI-CONCEPT-SISQL` | SI-SQL | SI SQL | SI-SQL |
| `SI-CONCEPT-LLMSI` | LLM-SI Co-Development | LLM-SI | LLM-SI 共同发展 |
| `SI-CONCEPT-LANG` | Language Scaling | Language Scaling | 语言扩展 |
| `SI-CONCEPT-DISTILL` | Bidirectional Distillation | Two-Way Distillation | 双向蒸馏 |
| `SI-CONCEPT-TASK` | Task Intelligence | Task Intelligence | 任务智能 |
| `SI-CONCEPT-TASKGRAPH` | Task Graph | Task Graph | 任务图 |
| `SI-CONCEPT-ACTIONGRAPH` | Action Graph | Action Graph | 行动图 |
| `SI-CONCEPT-EVIDENCE` | Evidence Maturity | Evidence Maturity | 证据成熟度 |
| `SI-CONCEPT-HWM` | Research High-Water Mark | HWM; High-Water Mark | 研究最高水位线 |
| `SI-CONCEPT-MESSENGER` | AI Messenger | AI Messenger | AI 信使 |
| `SI-CONCEPT-RESEARCH` | SI for SI Research | SI for SI Research | 运用 SI 研究 SI |
| `SI-CONCEPT-RELAY` | Open Research Relay | Open Relay | 开放研究接力 |
| `SI-CONCEPT-REINFORCE` | Structural Intelligence Reinforcement Loop | SI Reinforcement Loop | 结构智能相互强化闭环 |

## 4. Cross-layer names are not identity equivalences

A shared label may denote a concept, a structure, a method, an intelligence unit or a research source. The resolver must retain these distinctions. For example, CCC as a concept is not identical to a particular CCC representation; a paper on NCII is not an executable NCII method. The following index is derived from the companion asset registry and preserves its identifiers and preferred labels. It is a namespace-aware lookup aid, not a new asset inventory.

| Asset ID | Registered label |
|---|---|
| `SI-STRUCT-CCC` | CCC representation |
| `SI-METHOD-CCCGEN` | CCC generation |
| `SI-METHOD-TWC` | Two-Ways CCC |
| `SI-STRUCT-DT` | Differential Tree |
| `SI-METHOD-BUDT` | Bottom-Up differential grouping |
| `SI-METHOD-TDDT` | Top-Down incremental localization |
| `SI-METHOD-ENC` | CCC encoding and word encoding |
| `SI-METHOD-2PHASE` | Two-phase localization |
| `SI-METHOD-MES` | Mountain-Echo Search |
| `SI-STRUCT-VSBI` | Variable-Size Block Index |
| `SI-STRUCT-TCHANNEL` | Trajectory Channel |
| `SI-METHOD-TCHANNEL` | Trajectory channel localization and switching |
| `SI-METHOD-CURVENORM` | Bottom-Up curve normalization |
| `SI-STRUCT-UTN` | UTN asset registry |
| `SI-STRUCT-SOS` | Subject-SOS role organization |
| `SI-STRUCT-PERSPECTIVE` | Perspective registry and lifecycle |
| `SI-STRUCT-CONTROL` | Multi-control-plane organization |
| `SI-STRUCT-SCORE` | Confidence scoring tree and forest |
| `SI-METHOD-CWSSI` | Contextual whole-structure scoring |
| `SI-STRUCT-CALLGRAPH` | Calling Graph |
| `SI-STRUCT-TASKGRAPH` | Task Graph |
| `SI-STRUCT-ACTIONGRAPH` | Action Graph |
| `SI-STRUCT-LINEAGE` | Differential and generational lineage |
| `SI-UNIT-IU` | Intelligence Unit |
| `SI-UNIT-FIU` | Flow Intelligence Unit |
| `SI-METHOD-MOTHERFIU` | Mother-child FIU generation |
| `SI-METHOD-DELTAREUSE` | Delta-aware intermediate reuse |
| `SI-UNIT-NODE` | Per-Node Intelligence |
| `SI-UNIT-LINK` | Per-Link Intelligence |
| `SI-UNIT-PATH` | Per-Path Intelligence |
| `SI-UNIT-GRAPH` | Per-Graph Intelligence |
| `SI-STRUCT-GLINK` | Generalized Intelligence Link |
| `SI-METHOD-INTERFACE` | Growing interface adaptation |
| `SI-METHOD-RECOVERY` | Calling path functional recovery |
| `SI-METHOD-ML` | Growing Method Learning |
| `SI-METHOD-PRIMITIVE` | Intelligence primitive composition |
| `SI-METHOD-RULE` | Growing rule learning |
| `SI-METHOD-IMITATION` | Imitation-based method transfer |
| `SI-METHOD-DGML` | Counterexample-driven iterative localization |
| `SI-PRINCIPLE-DPQ` | Decoupling and Progressive Qualification |
| `SI-METHOD-CDE` | CDE Publication Gate |
| `SI-METHOD-PROLIFERATION` | Controlled method proliferation |
| `SI-METHOD-RDI` | Residual and Directional Intelligence |
| `SI-METHOD-NCII` | Node CCC Intelligence Inheritance |
| `SI-METHOD-GAPS` | Gaps Cantilever Engineering |
| `SI-METHOD-EVOLUTION` | Recursive method-production learning |
| `SI-METHOD-CEFI` | Co-evolutionary familiarity learning |
| `SI-STRUCT-CAPITAL` | Co-evolutionary capital record |
| `SI-PRINCIPLE-OCE` | Open Co-Evolution |
| `SI-PRINCIPLE-DCE` | Decoupled Responsibilities and Co-Evolving Intelligence |
| `SI-METHOD-DISTILL` | Bidirectional LLM-SI distillation |
| `SI-METHOD-BASEGUEST` | Base-Guest distillation |
| `SI-METHOD-SISQL` | SI-SQL in-situ hybrid computation |
| `SI-METHOD-REINFORCE` | Structural Intelligence Reinforcement Loop |
| `SI-STRUCT-CLAIMS` | Claims and Evidence Registry |
| `SI-METHOD-HWM` | Research high-water-mark recovery |
| `SI-UNIT-MESSENGER` | AI Messenger |
| `SI-METHOD-RELAY` | Open research Relay workflow |
| `SI-METHOD-SIRESEARCH` | SI for SI Research loop |

## 5. Research-source labels

Research acronyms are frequently used as shorthand for a mechanism and for the research collection that discusses it. The source namespace disambiguates these uses. The source labels below reproduce the current DOI Research Map; provisional titles remain provisional. A source identifier does not assert that a DOI has been issued.

| Source ID | Registered source label |
|---|---|
| `SI-SOURCE-MET` | Method Evolution and Transfer |
| `SI-SOURCE-DGML-IFL` | Dynamic Growing Method Learning and Iterative Localization |
| `SI-SOURCE-MES-SI` | Mountain-Echo Search and Structural Intelligence |
| `SI-SOURCE-IBMT` | Imitation-Based Method Transfer |
| `SI-SOURCE-GRMI` | Growing Rule and Method Intelligence |
| `SI-SOURCE-LMSI` | Language-Mediated Structural Intelligence |
| `SI-SOURCE-MSCWEA` | Metric Space CCC Words Encoding and Applications |
| `SI-SOURCE-CICWE` | Comparative Intelligence of CCC Encoding and Word Encoding |
| `SI-SOURCE-RDI` | Residual and Directional Intelligence |
| `SI-SOURCE-MI-SESI` | Market Informetrics and Structural Intelligence |
| `SI-SOURCE-TCI` | Trajectory Channel Intelligence |
| `SI-SOURCE-MCN-MLP` | Market Curve Normalization and Method Learning Proliferation |
| `SI-SOURCE-FIU` | Flow Intelligence Units |
| `SI-SOURCE-NCII` | Node CCC Intelligence Inheritance |
| `SI-SOURCE-EFI` | Evolutionary intelligence research (EFI) |
| `SI-SOURCE-GSTFI` | Structure Transformer research (GSTFI) |
| `SI-SOURCE-SP-READTI` | Confidence and competitive response research (SP-READTI) |
| `SI-SOURCE-CEVI` | Comparative equality research (CEVI) |
| `SI-SOURCE-SCI-CON` | Structural Intelligence and Consciousness |
| `SI-SOURCE-OCSRE` | Object-Centric Structural Reasoning and Evolution |
| `SI-SOURCE-RP-001-BU` | Bottom-Up method-learning Relay Piece |
| `SI-SOURCE-RP-001-MP` | Multi-plane organizational intelligence Relay Piece |
| `SI-SOURCE-RP-002` | Generative Method Control Engineering Relay Piece |
| `SI-SOURCE-RP-003` | Method-learning engineering Relay Piece |
| `SI-SOURCE-RP-004` | Calling Path Intelligence and Granularity Relay |
| `SI-SOURCE-SI-CARO` | Structural Intelligence: Comparative Advantages and Research Outlook |

## 6. High-priority semantic boundaries

| Terms requiring distinction | Resolution rule |
|---|---|
| CCC / encoding / metric | A representation, its encoding and a comparison function are different objects; a similarity score is not necessarily a metric. |
| Two-Ways CCC / inverse function | Reverse candidate generation need not be a unique mathematical inverse; Boolean combinations remain a research extension. |
| UTN / ontology / namespace | UTN is a proposed growing organizational framework; existing type systems and ontologies are potential inheritance sources, not synonyms. |
| Perspective / control plane | A perspective defines a view; a control plane organizes decisions and constraints. Neither implies the other. |
| Subject-SOS / generic taxonomy | Preserve the source-specific role-tree organization; do not substitute generic Type, Operation, Constraints and Procedure trees. |
| Node / Link / Graph / Transformer | Structural role, computational mechanism and internal organization are orthogonal descriptions. |
| IU / FIU / Agent | A flow intelligence unit is a proposed structured intelligence asset; an agent is not automatically a FIU. |
| Parameter Learning / Method Learning | Parameter updates can support method learning, but do not alone establish explicit reusable method production. |
| Qualification / CDE / authorization | Evidence assessment, promotion and permission to execute are distinct decisions. |
| Residual / error / noise | A discrepancy is not necessarily a meaningful intelligence gap. |
| Weak Evidence / inheritance | Weak evidence can support candidate generation, not automatic acceptance or transfer. |
| Familiarity / complementarity / capital | Learned coordination, functional fit and retained co-evolutionary assets are distinct. |
| Decoupling / isolation | Independent responsibilities need not prevent shared learning. |
| Task Graph / Calling Graph / Action Graph | Task organization, intelligence invocation and action realization are distinct graph roles. |
| Language Scaling / model scaling | Language-mediated capability expansion is a research perspective, not an established parameter-scaling law. |
| Research High-Water Mark / Evidence Maturity | Reach of understanding and support for a specific claim must be assessed separately. |
| Relay / inheritance | A research contribution or continuation does not automatically qualify a transferred mechanism. |

## 7. Ambiguity and unresolved historical terminology

- **ML:** may mean machine learning in external literature or Method Learning in SI. Never globally replace it.
- **DT:** may mean decision tree, digital twin or Differential Tree. Require domain context.
- **FIU, NCII, RDI, EFI:** may resolve to a concept, mechanism or research source. Use typed identifiers.
- **RP-001:** at least two distinct Relay Piece contexts exist in the source registry; require parent source or full identifier.
- **Transformer:** distinguish the standard computational architecture, the GSTFI research direction and the generalized link role. Do not equate them.
- **DBM, MTE, CCC, CDE:** retain literal abbreviations when canonical expansion has not been verified against the original source.
- **三猫推理, 迁越:** preserve original expressions and source context. A convenient English paraphrase is not a verified canonical translation. Do not assign new concept IDs solely to fill a vocabulary gap.
- **GSTFI, SP-READTI, CEVI:** use the registered source labels pending original title confirmation.

An unresolved label is a research residual, not a defect to conceal. Store the original string, source location, candidate meanings, distinguishing question and review status. Never manufacture a historical expansion or infer a DOI from an acronym.

## 8. Growing identity and semantic evolution

The following operations are proposed for a future UTN resolver:

| Operation | Identity policy | Qualification requirement |
|---|---|---|
| Rename | Retain ID, record old label | Confirm unchanged referent |
| Clarify | Retain ID, increment semantic version | Record boundary and source |
| Narrow or broaden | Retain ID only if continuity is defensible | Compare old and new scope |
| Split | Create distinct IDs; preserve predecessor | Explain discriminating properties |
| Merge | Preserve old IDs as redirects or historical records | Demonstrate identity equivalence, not merely similarity |
| Specialize | Create typed child or perspective record | Declare inherited and new properties |
| Deprecate | Preserve ID and history | Explain reason and replacement if any |

No historical identifier should be silently recycled. A semantic change that invalidates previous claims must trigger claim-level review, rather than transferring their evidence grades to the new meaning. Federated research groups may retain different labels and perspectives; alignment can be partial, conditional and reversible. UTN universality concerns the ability to organize diverse intelligence, not enforcement of a single global vocabulary.

## 9. Candidate machine-readable alias record

```json
{
  "target_id": "SI-CONCEPT-ML",
  "label": "ML",
  "language": "en",
  "relation_type": "abbreviation",
  "scope": "SI-CARO method-learning context",
  "status": "candidate",
  "source_ref": "SI-CARO-008",
  "source_span": null,
  "historical_attestation": null,
  "valid_from": null,
  "valid_to": null,
  "requires_disambiguation": true,
  "review_notes": "May denote machine learning outside this context."
}
```

This is a proposed record example, not a published schema. Source references locate relevant research context; they do not certify the historical occurrence of the alias. Null means unknown, not false. The future JSON registry should preserve these distinctions and validate referential integrity against the concept, asset and source registries.

## 10. Resolution workflow and research qualification

1. Preserve the original query, language and source context.
2. Normalize case, punctuation and spacing for candidate retrieval only.
3. Retrieve candidate identifiers across typed namespaces and perspectives.
4. Compare scope, mechanism, provenance and version; use CCC similarity as weak evidence rather than proof of identity.
5. Resolve only when the evidence and requested use justify it; otherwise return alternatives or abstain.
6. Record corrections, ambiguous matches and negative examples as residuals.
7. Qualify proposed alias updates independently before promotion; preserve rollback history.

A minimal experiment compares exact-string lookup, normalized lookup, context-aware typed lookup, and typed lookup with residual-driven alias learning. Use the same corpus and held-out queries, including multilingual labels, abbreviations, historical versions and deliberately ambiguous cases. Measure top-k recall, correct resolution, false merges, appropriate abstention, correction cost and provenance recovery. Keep a separate test set to prevent memorized corrections from masquerading as generalization. A simpler lookup baseline may be preferable if the additional complexity does not improve qualified outcomes.

## 11. Open Relay and maintenance

Priority contributions include canonical source verification, bilingual terminology review, historical name recovery, namespace collision tests, semantic split/merge proposals, and negative examples of misleading similarity. Contributors should identify the target ID, proposed change, supporting source, scope, affected records and review status. Preserve disagreements as alternative perspectives until evidence supports resolution.

This layer is a candidate implementation direction for SI for SI Research, not a demonstrated semantic resolver. It supports AI-mediated research transmission by making the meaning and provenance of a term recoverable without depending on a particular model instance. The AI messenger should expose uncertainty and source boundaries rather than inventing a fluent definition.

> Preserve the identity, qualify the meaning, retain the lineage, and learn the alignment.

## 12. Editorial status

The concept, asset and source indexes reproduce the local companion registry identifiers and labels. Lookup labels and Chinese translations are initial editorial proposals, not an audited historical terminology corpus. No external DOI metadata or original-source terminology has been independently verified in this edition. The proposed resolver and experiment have not been implemented or run. The next registry layer should preserve these candidate statuses rather than convert them into validated equivalences.
