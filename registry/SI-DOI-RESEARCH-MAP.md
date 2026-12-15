# SI DOI Research Map

**Registry:** SI-CARO / cross-repository research localization layer  
**Version:** v0.1.0 — candidate editorial map  
**Status:** Selective research navigation; bibliographic and evidence audit pending  
**Companions:** [Core Concepts](SI-CORE-CONCEPTS-REGISTRY.md) · [Structures and Algorithms](SI-STRUCTURES-AND-ALGORITHMS-REGISTRY.md)

## 1. Purpose

A research repository is more than a document container. It may contain observations, candidate mechanisms, specifications, examples, counterexamples, experimental designs and unresolved residuals. This map organizes representative SI research families so that these assets can be located across repository boundaries, compared at compatible granularity and conditionally inherited. It is a first implementation-oriented design for SI for SI Research, not a complete bibliography of the SI program.

The map separates source identity, intellectual contribution, computational asset identity and evidence. A DOI identifies a registered object; it does not establish correctness, priority, implementation maturity or comparative superiority. A repository URL is not a DOI. A chapter's discussion of a source is not an independent replication of that source.

## 2. Registration and provenance contract

Use `SI-SOURCE-*` as candidate local source-family identifiers. These are not DOI strings and must not be used as external citation identifiers. Each record includes a working label, research axes, chapter anchors, computational asset associations and a research contribution to investigate. A family may contain multiple releases and multiple DOI records. Preserve the family ID while registering individual versions separately. A Relay Piece may have no independent DOI; retain its parent repository and path once verified.

| Field | Interpretation |
|---|---|
| source_id | Stable candidate family identity |
| source_kind | Repository family, Relay Piece, or synthesis |
| working_label | Navigation label; not necessarily canonical publication title |
| repository_url | Known locator where available; not live-verified here |
| concept_doi / version_doi | Null until verified against the authoritative record |
| version / release_date | Null until verified |
| chapter_ids / asset_ids | Editorial localization associations |
| source_path / claim_id | Specific passage and claim, to be added during audit |
| evidence_level / outcome | Separate claim-level fields; unknown by default |
| review_state | Candidate, source-checked, corrected, or superseded |

All records below are candidate editorial records. No source is assigned a repository-wide evidence grade. The working labels of EFI, GSTFI, SP-READTI, CEVI and some Relay Pieces deliberately avoid asserting an unverified canonical expansion. The list includes both DOI-oriented research and subordinate research pieces; it must not be interpreted as a count of minted DOIs.

## 3. Three research axes

- **A — Structural Computation:** CCC, metric views, differential organization, localization, comparison and distributed computation.
- **B — Intelligence Organization:** UTN, identity, Subject-SOS perspectives, interfaces, control planes and calling structures.
- **C — Growing Intelligence:** method learning, residuals, conditional inheritance, qualification, collective learning and evolution.

Axes are overlapping research views rather than exclusive classes. Assigning a source to an axis is a navigation judgment, not a claim that the source implements every mechanism of that axis.

## 4. Representative source-family records

### SI-SOURCE-MET — Method Evolution and Transfer

- **Kind:** Research family
- **Axes:** C
- **Chapter localization:** [008](../papers/SI-CARO-008-Method-Learning-and-Intelligence-Production.md), [011](../papers/SI-CARO-011-Evolutionary-and-Recursive-Intelligence.md), [013](../papers/SI-CARO-013-Industrialization-of-Intelligence-Production.md), [024](../papers/SI-CARO-024-Strategic-Transitions-of-Intelligence.md), [030](../papers/SI-CARO-030-SI-for-SI-Research.md)
- **Asset associations:** `SI-METHOD-ML`, `SI-METHOD-EVOLUTION`
- **Research contribution and boundary:** Methods as learning and transfer objects; distinguish execution from production learning.
- **Repository locator:** [GitHub](https://github.com/sizhet/Method-Evolution-and-Transfer) (supplied locator; not live-verified)
- **DOI/version/evidence:** Unverified; no maturity assignment.

### SI-SOURCE-DGML-IFL — Dynamic Growing Method Learning and Iterative Localization

- **Kind:** Research family
- **Axes:** A,C
- **Chapter localization:** [004](../papers/SI-CARO-004-Multi-Channel-Localization-Intelligence.md), [008](../papers/SI-CARO-008-Method-Learning-and-Intelligence-Production.md), [010](../papers/SI-CARO-010-Residual-Inheritance-and-Proliferation.md), [026](../papers/SI-CARO-026-Limitations-Risks-and-Challenges.md), [028](../papers/SI-CARO-028-Hypotheses-Baselines-and-MVP-Roadmap.md)
- **Asset associations:** `SI-METHOD-DGML`, `SI-METHOD-ML`, `SI-METHOD-RDI`
- **Research contribution and boundary:** Counterexamples guide iterative localization and method-family revision; test against repeated global search.
- **Repository locator:** [GitHub](https://github.com/sizhet/Dynamic-Growing-Method-Learning-and-Iterative-Localization) (supplied locator; not live-verified)
- **DOI/version/evidence:** Unverified; no maturity assignment.

### SI-SOURCE-MES-SI — Mountain-Echo Search and Structural Intelligence

- **Kind:** Research family
- **Axes:** A,B
- **Chapter localization:** [004](../papers/SI-CARO-004-Multi-Channel-Localization-Intelligence.md), [009](../papers/SI-CARO-009-Multi-Perspective-and-Scoring-Intelligence.md), [020](../papers/SI-CARO-020-Systemic-Mutual-Reinforcement.md), [030](../papers/SI-CARO-030-SI-for-SI-Research.md)
- **Asset associations:** `SI-METHOD-MES`, `SI-METHOD-2PHASE`, `SI-STRUCT-CONTROL`
- **Research contribution and boundary:** Calling, echoing and grouping; distributed weak evidence and multi-plane organization.
- **Repository locator:** [GitHub](https://github.com/sizhet/Mountain-Echo-Search-and-Structural-Intelligence) (supplied locator; not live-verified)
- **DOI/version/evidence:** Unverified; no maturity assignment.

### SI-SOURCE-IBMT — Imitation-Based Method Transfer

- **Kind:** Research family
- **Axes:** C
- **Chapter localization:** [007](../papers/SI-CARO-007-Fundamental-Intelligence-Primitives.md), [012](../papers/SI-CARO-012-Organization-Transfer-and-Inheritance.md), [017](../papers/SI-CARO-017-Co-Evolutionary-Familiarity-Intelligence.md), [021](../papers/SI-CARO-021-Complementarity-and-Co-Evolutionary-Capital.md)
- **Asset associations:** `SI-METHOD-IMITATION`, `SI-METHOD-NCII`
- **Research contribution and boundary:** Imitation and conditional method transfer; distinguish behavioral resemblance from transferable mechanism.
- **Repository locator:** [GitHub](https://github.com/sizhet/Imitation-Based-Method-Transfer) (supplied locator; not live-verified)
- **DOI/version/evidence:** Unverified; no maturity assignment.

### SI-SOURCE-GRMI — Growing Rule and Method Intelligence

- **Kind:** Research family
- **Axes:** A,C
- **Chapter localization:** [007](../papers/SI-CARO-007-Fundamental-Intelligence-Primitives.md), [009](../papers/SI-CARO-009-Multi-Perspective-and-Scoring-Intelligence.md), [010](../papers/SI-CARO-010-Residual-Inheritance-and-Proliferation.md), [012](../papers/SI-CARO-012-Organization-Transfer-and-Inheritance.md)
- **Asset associations:** `SI-METHOD-RULE`, `SI-STRUCT-SCORE`, `SI-METHOD-TWC`
- **Research contribution and boundary:** Rule growth, bidirectional candidate generation and confidence organization; test calibration and dependence.
- **Repository locator:** [GitHub](https://github.com/sizhet/Growing-Rule-and-Method-Intelligence) (supplied locator; not live-verified)
- **DOI/version/evidence:** Unverified; no maturity assignment.

### SI-SOURCE-LMSI — Language-Mediated Structural Intelligence

- **Kind:** Research family
- **Axes:** B,C
- **Chapter localization:** [003](../papers/SI-CARO-003-UTN-and-Growing-Intelligence-Organization.md), [006](../papers/SI-CARO-006-LLM-SI-Co-Development.md), [012](../papers/SI-CARO-012-Organization-Transfer-and-Inheritance.md), [030](../papers/SI-CARO-030-SI-for-SI-Research.md)
- **Asset associations:** `SI-STRUCT-UTN`, `SI-METHOD-DISTILL`, `SI-UNIT-MESSENGER`
- **Research contribution and boundary:** Language Scaling, explicit organization and language-mediated intelligence transfer.
- **Repository locator:** [GitHub](https://github.com/sizhet/Language-Mediated-Structural-Intelligence) (supplied locator; not live-verified)
- **DOI/version/evidence:** Unverified; no maturity assignment.

### SI-SOURCE-MSCWEA — Metric Space CCC Words Encoding and Applications

- **Kind:** Research family
- **Axes:** A
- **Chapter localization:** [002](../papers/SI-CARO-002-Metric-Space-and-CCC-Intelligence.md), [004](../papers/SI-CARO-004-Multi-Channel-Localization-Intelligence.md), [006](../papers/SI-CARO-006-LLM-SI-Co-Development.md), [015](../papers/SI-CARO-015-In-Situ-Computing-and-Asset-Inheritance.md)
- **Asset associations:** `SI-METHOD-ENC`, `SI-METHOD-2PHASE`, `SI-STRUCT-CCC`
- **Research contribution and boundary:** Encoding distortion, two-phase localization and residual-driven refinement.
- **Repository locator:** [GitHub](https://github.com/sizhet/Metric-Space-CCC-Words-Encoding-and-Applications) (supplied locator; not live-verified)
- **DOI/version/evidence:** Unverified; no maturity assignment.

### SI-SOURCE-CICWE — Comparative Intelligence of CCC Encoding and Word Encoding

- **Kind:** Research family
- **Axes:** A,B
- **Chapter localization:** [002](../papers/SI-CARO-002-Metric-Space-and-CCC-Intelligence.md), [005](../papers/SI-CARO-005-Per-Node-and-Distributed-Intelligence.md), [006](../papers/SI-CARO-006-LLM-SI-Co-Development.md), [019](../papers/SI-CARO-019-Structural-Unification-and-Specialization.md)
- **Asset associations:** `SI-METHOD-ENC`, `SI-UNIT-NODE`, `SI-METHOD-TWC`
- **Research contribution and boundary:** Compare encoding objects, caller intelligence and per-node mechanisms without assuming representational equivalence.
- **Repository locator:** [GitHub](https://github.com/sizhet/Comparative-Intelligence-of-CCC-Encoding-and-Word-Encoding) (supplied locator; not live-verified)
- **DOI/version/evidence:** Unverified; no maturity assignment.

### SI-SOURCE-RDI — Residual and Directional Intelligence

- **Kind:** Research family
- **Axes:** A,C
- **Chapter localization:** [010](../papers/SI-CARO-010-Residual-Inheritance-and-Proliferation.md), [015](../papers/SI-CARO-015-In-Situ-Computing-and-Asset-Inheritance.md), [025](../papers/SI-CARO-025-Pre-Research-and-Evidence-Maturity.md), [029](../papers/SI-CARO-029-Integrated-Research-Systems.md)
- **Asset associations:** `SI-METHOD-RDI`, `SI-METHOD-SISQL`
- **Research contribution and boundary:** Historical observations, directional residual localization and in-situ computation.
- **Repository locator:** [GitHub](https://github.com/sizhet/Residual-and-Directional-Intelligence) (supplied locator; not live-verified)
- **DOI/version/evidence:** Unverified; no maturity assignment.

### SI-SOURCE-MI-SESI — Market Informetrics and Structural Intelligence

- **Kind:** Research family
- **Axes:** A,C
- **Chapter localization:** [008](../papers/SI-CARO-008-Method-Learning-and-Intelligence-Production.md), [015](../papers/SI-CARO-015-In-Situ-Computing-and-Asset-Inheritance.md), [028](../papers/SI-CARO-028-Hypotheses-Baselines-and-MVP-Roadmap.md), [029](../papers/SI-CARO-029-Integrated-Research-Systems.md)
- **Asset associations:** `SI-METHOD-TCHANNEL`, `SI-METHOD-CURVENORM`, `SI-METHOD-ML`
- **Research contribution and boundary:** Market event and trajectory laboratory; distinguish predictive evidence from trading profitability.
- **Repository locator:** [GitHub](https://github.com/sizhet/Market-Informetrics-and-Structural-Intelligence) (supplied locator; not live-verified)
- **DOI/version/evidence:** Unverified; no maturity assignment.

### SI-SOURCE-TCI — Trajectory Channel Intelligence

- **Kind:** Research family
- **Axes:** A,C
- **Chapter localization:** [002](../papers/SI-CARO-002-Metric-Space-and-CCC-Intelligence.md), [004](../papers/SI-CARO-004-Multi-Channel-Localization-Intelligence.md), [008](../papers/SI-CARO-008-Method-Learning-and-Intelligence-Production.md), [029](../papers/SI-CARO-029-Integrated-Research-Systems.md)
- **Asset associations:** `SI-STRUCT-TCHANNEL`, `SI-METHOD-TCHANNEL`, `SI-STRUCT-VSBI`
- **Research contribution and boundary:** Cross-sections, channel selection, branching and variable-size indexing.
- **Repository locator:** [GitHub](https://github.com/sizhet/Trajectory-Channel-Intelligence) (supplied locator; not live-verified)
- **DOI/version/evidence:** Unverified; no maturity assignment.

### SI-SOURCE-MCN-MLP — Market Curve Normalization and Method Learning Proliferation

- **Kind:** Research family
- **Axes:** A,B,C
- **Chapter localization:** [008](../papers/SI-CARO-008-Method-Learning-and-Intelligence-Production.md), [009](../papers/SI-CARO-009-Multi-Perspective-and-Scoring-Intelligence.md), [010](../papers/SI-CARO-010-Residual-Inheritance-and-Proliferation.md), [013](../papers/SI-CARO-013-Industrialization-of-Intelligence-Production.md), [029](../papers/SI-CARO-029-Integrated-Research-Systems.md)
- **Asset associations:** `SI-METHOD-CURVENORM`, `SI-METHOD-PROLIFERATION`, `SI-STRUCT-CONTROL`
- **Research contribution and boundary:** Bottom-up normalization, anchor/framing alternatives and controlled method proliferation.
- **Repository locator:** [GitHub](https://github.com/sizhet/Market-Curve-Normalization-and-Method-Learning-Proliferation) (supplied locator; not live-verified)
- **DOI/version/evidence:** Unverified; no maturity assignment.

### SI-SOURCE-FIU — Flow Intelligence Units

- **Kind:** Research family
- **Axes:** B,C
- **Chapter localization:** [008](../papers/SI-CARO-008-Method-Learning-and-Intelligence-Production.md), [013](../papers/SI-CARO-013-Industrialization-of-Intelligence-Production.md), [018](../papers/SI-CARO-018-Per-Link-Intelligence-and-Growing-Interfaces.md), [022](../papers/SI-CARO-022-Decoupled-Responsibilities-and-Co-Evolution.md), [027](../papers/SI-CARO-027-Task-Graph-and-Task-Intelligence.md), [030](../papers/SI-CARO-030-SI-for-SI-Research.md)
- **Asset associations:** `SI-UNIT-FIU`, `SI-METHOD-MOTHERFIU`, `SI-METHOD-DELTAREUSE`, `SI-STRUCT-LINEAGE`
- **Research contribution and boundary:** Recursive composition, mother-child production and delta-aware reuse.
- **Repository locator:** Pending source audit
- **DOI/version/evidence:** Unverified; no maturity assignment.

### SI-SOURCE-NCII — Node CCC Intelligence Inheritance

- **Kind:** Research family
- **Axes:** A,C
- **Chapter localization:** [010](../papers/SI-CARO-010-Residual-Inheritance-and-Proliferation.md), [012](../papers/SI-CARO-012-Organization-Transfer-and-Inheritance.md), [018](../papers/SI-CARO-018-Per-Link-Intelligence-and-Growing-Interfaces.md), [025](../papers/SI-CARO-025-Pre-Research-and-Evidence-Maturity.md), [030](../papers/SI-CARO-030-SI-for-SI-Research.md)
- **Asset associations:** `SI-METHOD-NCII`, `SI-METHOD-GAPS`, `SI-METHOD-RDI`
- **Research contribution and boundary:** Weak evidence, partial and conditional inheritance, active support of gaps.
- **Repository locator:** Pending source audit
- **DOI/version/evidence:** Unverified; no maturity assignment.

### SI-SOURCE-EFI — Evolutionary intelligence research (EFI)

- **Kind:** Research family
- **Axes:** C
- **Chapter localization:** [011](../papers/SI-CARO-011-Evolutionary-and-Recursive-Intelligence.md), [024](../papers/SI-CARO-024-Strategic-Transitions-of-Intelligence.md), [026](../papers/SI-CARO-026-Limitations-Risks-and-Challenges.md), [028](../papers/SI-CARO-028-Hypotheses-Baselines-and-MVP-Roadmap.md), [030](../papers/SI-CARO-030-SI-for-SI-Research.md)
- **Asset associations:** `SI-METHOD-EVOLUTION`, `SI-METHOD-PROLIFERATION`, `SI-PRINCIPLE-OCE`
- **Research contribution and boundary:** Evolutionary freedom and evolution of learning mechanisms; test for degeneration.
- **Repository locator:** Pending source audit
- **DOI/version/evidence:** Unverified; no maturity assignment.

### SI-SOURCE-GSTFI — Structure Transformer research (GSTFI)

- **Kind:** Research family
- **Axes:** A,B
- **Chapter localization:** [009](../papers/SI-CARO-009-Multi-Perspective-and-Scoring-Intelligence.md), [019](../papers/SI-CARO-019-Structural-Unification-and-Specialization.md), [020](../papers/SI-CARO-020-Systemic-Mutual-Reinforcement.md), [027](../papers/SI-CARO-027-Task-Graph-and-Task-Intelligence.md)
- **Asset associations:** `SI-METHOD-CWSSI`, `SI-STRUCT-GLINK`, `SI-STRUCT-SCORE`
- **Research contribution and boundary:** Contextual whole-structure scoring; separate standard Transformer mechanisms from proposed structural extensions.
- **Repository locator:** Pending source audit
- **DOI/version/evidence:** Unverified; no maturity assignment.

### SI-SOURCE-SP-READTI — Confidence and competitive response research (SP-READTI)

- **Kind:** Research family
- **Axes:** A,B
- **Chapter localization:** [009](../papers/SI-CARO-009-Multi-Perspective-and-Scoring-Intelligence.md), [010](../papers/SI-CARO-010-Residual-Inheritance-and-Proliferation.md), [026](../papers/SI-CARO-026-Limitations-Risks-and-Challenges.md)
- **Asset associations:** `SI-STRUCT-SCORE`, `SI-STRUCT-CONTROL`
- **Research contribution and boundary:** Confidence-based selection and competing candidates; calibration remains a separate test.
- **Repository locator:** Pending source audit
- **DOI/version/evidence:** Unverified; no maturity assignment.

### SI-SOURCE-CEVI — Comparative equality research (CEVI)

- **Kind:** Research family
- **Axes:** A
- **Chapter localization:** [002](../papers/SI-CARO-002-Metric-Space-and-CCC-Intelligence.md), [007](../papers/SI-CARO-007-Fundamental-Intelligence-Primitives.md), [023](../papers/SI-CARO-023-Comparative-Computing-and-AI-Paradigms.md)
- **Asset associations:** `SI-STRUCT-CCC`, `SI-METHOD-TWC`
- **Research contribution and boundary:** Comparison and equality boundaries; avoid conflating similarity with equivalence.
- **Repository locator:** Pending source audit
- **DOI/version/evidence:** Unverified; no maturity assignment.

### SI-SOURCE-SCI-CON — Structural Intelligence and Consciousness

- **Kind:** Research family
- **Axes:** C
- **Chapter localization:** [011](../papers/SI-CARO-011-Evolutionary-and-Recursive-Intelligence.md), [024](../papers/SI-CARO-024-Strategic-Transitions-of-Intelligence.md), [026](../papers/SI-CARO-026-Limitations-Risks-and-Challenges.md)
- **Asset associations:** `SI-METHOD-EVOLUTION`
- **Research contribution and boundary:** Research opening concerning learning and consciousness; no consciousness inference from method learning alone.
- **Repository locator:** Pending source audit
- **DOI/version/evidence:** Unverified; no maturity assignment.

### SI-SOURCE-OCSRE — Object-Centric Structural Reasoning and Evolution

- **Kind:** Research family
- **Axes:** A,B,C
- **Chapter localization:** [005](../papers/SI-CARO-005-Per-Node-and-Distributed-Intelligence.md), [011](../papers/SI-CARO-011-Evolutionary-and-Recursive-Intelligence.md), [019](../papers/SI-CARO-019-Structural-Unification-and-Specialization.md)
- **Asset associations:** `SI-UNIT-NODE`, `SI-STRUCT-GLINK`, `SI-METHOD-EVOLUTION`
- **Research contribution and boundary:** Object-centric reasoning and evolution as a navigation direction; recover source-specific definitions.
- **Repository locator:** Pending source audit
- **DOI/version/evidence:** Unverified; no maturity assignment.

### SI-SOURCE-RP-001-BU — Bottom-Up method-learning Relay Piece

- **Kind:** Relay Piece
- **Axes:** A,C
- **Chapter localization:** [004](../papers/SI-CARO-004-Multi-Channel-Localization-Intelligence.md), [008](../papers/SI-CARO-008-Method-Learning-and-Intelligence-Production.md), [028](../papers/SI-CARO-028-Hypotheses-Baselines-and-MVP-Roadmap.md)
- **Asset associations:** `SI-METHOD-BUDT`, `SI-METHOD-ML`
- **Research contribution and boundary:** Bottom-up grouping and method-learning loop; local piece number is not globally unique.
- **Repository locator:** Pending source audit
- **DOI/version/evidence:** Unverified; no maturity assignment.

### SI-SOURCE-RP-001-MP — Multi-plane organizational intelligence Relay Piece

- **Kind:** Relay Piece
- **Axes:** B
- **Chapter localization:** [009](../papers/SI-CARO-009-Multi-Perspective-and-Scoring-Intelligence.md), [020](../papers/SI-CARO-020-Systemic-Mutual-Reinforcement.md), [022](../papers/SI-CARO-022-Decoupled-Responsibilities-and-Co-Evolution.md)
- **Asset associations:** `SI-STRUCT-CONTROL`, `SI-STRUCT-PERSPECTIVE`
- **Research contribution and boundary:** Cross-plane evidence and residual Relay; distinguish from the other RP-001.
- **Repository locator:** Pending source audit
- **DOI/version/evidence:** Unverified; no maturity assignment.

### SI-SOURCE-RP-002 — Generative Method Control Engineering Relay Piece

- **Kind:** Relay Piece
- **Axes:** B,C
- **Chapter localization:** [009](../papers/SI-CARO-009-Multi-Perspective-and-Scoring-Intelligence.md), [016](../papers/SI-CARO-016-Decoupling-and-Progressive-Qualification.md), [022](../papers/SI-CARO-022-Decoupled-Responsibilities-and-Co-Evolution.md)
- **Asset associations:** `SI-PRINCIPLE-DPQ`, `SI-STRUCT-CONTROL`, `SI-METHOD-CDE`
- **Research contribution and boundary:** Decoupled method control and qualification; source parent requires verification.
- **Repository locator:** Pending source audit
- **DOI/version/evidence:** Unverified; no maturity assignment.

### SI-SOURCE-RP-003 — Method-learning engineering Relay Piece

- **Kind:** Relay Piece
- **Axes:** C
- **Chapter localization:** [008](../papers/SI-CARO-008-Method-Learning-and-Intelligence-Production.md), [013](../papers/SI-CARO-013-Industrialization-of-Intelligence-Production.md), [028](../papers/SI-CARO-028-Hypotheses-Baselines-and-MVP-Roadmap.md)
- **Asset associations:** `SI-METHOD-ML`, `SI-UNIT-FIU`
- **Research contribution and boundary:** Engineering laboratories and method-learning validation; exact source title pending.
- **Repository locator:** Pending source audit
- **DOI/version/evidence:** Unverified; no maturity assignment.

### SI-SOURCE-RP-004 — Calling Path Intelligence and Granularity Relay

- **Kind:** Relay Piece
- **Axes:** B,C
- **Chapter localization:** [005](../papers/SI-CARO-005-Per-Node-and-Distributed-Intelligence.md), [018](../papers/SI-CARO-018-Per-Link-Intelligence-and-Growing-Interfaces.md), [027](../papers/SI-CARO-027-Task-Graph-and-Task-Intelligence.md)
- **Asset associations:** `SI-STRUCT-CALLGRAPH`, `SI-UNIT-PATH`, `SI-METHOD-RECOVERY`
- **Research contribution and boundary:** Calling path learning and recursive granularity expansion.
- **Repository locator:** Pending source audit
- **DOI/version/evidence:** Unverified; no maturity assignment.

### SI-SOURCE-SI-CARO — Structural Intelligence: Comparative Advantages and Research Outlook

- **Kind:** Synthesis
- **Axes:** A,B,C
- **Chapter localization:** [001](../papers/SI-CARO-001-Expanding-Digital-Computing-Benchmarks.md), [003](../papers/SI-CARO-003-UTN-and-Growing-Intelligence-Organization.md), [020](../papers/SI-CARO-020-Systemic-Mutual-Reinforcement.md), [025](../papers/SI-CARO-025-Pre-Research-and-Evidence-Maturity.md), [028](../papers/SI-CARO-028-Hypotheses-Baselines-and-MVP-Roadmap.md), [030](../papers/SI-CARO-030-SI-for-SI-Research.md)
- **Asset associations:** `SI-STRUCT-UTN`, `SI-STRUCT-CLAIMS`, `SI-METHOD-HWM`, `SI-METHOD-SIRESEARCH`
- **Research contribution and boundary:** Comparative synthesis and research navigation; this repository is not independent evidence for its source claims.
- **Repository locator:** Pending source audit
- **DOI/version/evidence:** Unverified; no maturity assignment.

## 5. Reverse localization by research question

| Research question | Starting source families | Follow-up qualification |
|---|---|---|
| How can comparable representations be constructed? | MSCWEA, CICWE, TCI | Units, perspective, distortion, held-out retrieval |
| How can distributed localization improve? | MES-SI, DGML-IFL, TCI | Recall, message cost, update cost, fallback |
| How can methods become learning objects? | MET, DGML-IFL, IBMT, FIU | Reuse, adaptation cost, independent tests |
| How can weak evidence support inheritance? | NCII, RDI, GRMI | Negative transfer, conditional scope, active probes |
| How can organization scale? | LMSI, FIU, RP-001-MP | Identity resolution, interface cost, compatibility |
| How can whole structures be evaluated? | GSTFI, GRMI, SP-READTI | Calibration, correlated errors, local versus global scoring |
| How can methods proliferate responsibly? | MCN-MLP, FIU, EFI | Qualified yield, budget, pruning, rollback |
| How can domain systems inherit mechanisms? | MI-SESI, RDI, TCI, MCN-MLP | Temporal or spatial holdouts, domain-specific constraints |
| How can research itself learn? | SI-CARO, LMSI, NCII, MET, FIU | Independent question sets, evidence fidelity, longitudinal benefit |

These routes are seeds for retrieval, not exhaustive answer sets. A negative search result may indicate a missing alias, missing source, incompatible granularity or a genuine research gap. Preserve that distinction.

## 6. Candidate cross-source relations

| From | To | Candidate relation | Discriminating question |
|---|---|---|---|
| MSCWEA | CICWE | Representation comparison | Does explicit comparison improve distortion diagnosis? |
| MES-SI | DGML-IFL | Localization support | Can structured echoes reduce iterative search cost? |
| MET | FIU | Method encapsulation | Can a learned method be reproduced as a reusable flow? |
| IBMT | NCII | Conditional transfer | Which transferred components remain valid under changed constraints? |
| GRMI | GSTFI | Scoring complementarity | Does contextual scoring add value beyond calibrated local scores? |
| RDI | NCII | Residual-to-inheritance | Can a qualified gap identify useful inherited support? |
| TCI | MCN-MLP | Trajectory representation | Can channel information improve normalization or method selection? |
| MCN-MLP | MI-SESI | Candidate domain integration | Does controlled proliferation improve held-out market tasks? |
| LMSI | FIU | Language-mediated production | Can implicit methods be distilled into reproducible flows? |
| FIU | EFI | Recursive production | Does learning production methods improve future qualified yield? |
| SI-CARO | All mapped families | Research navigation | Does the map improve source-grounded research without circular validation? |

Edges are directional hypotheses or editorial associations, not verified historical dependencies. The reverse edge requires its own justification. The companion Mutual Reinforcement Matrix will describe mechanisms, prerequisites, possible negative interactions and test designs in greater detail.

## 7. Multi-channel research localization

A candidate research FIU starts with a question, perspective, constraints and permitted sources. It searches by UTN identity, preferred names and aliases, semantic similarity, structural asset associations, chapter links and typed source relations. A first stage retrieves broad candidates; a second stage inspects original passages, source versions and evidence. The output is a ranked set of source passages with explicit reasons for inclusion and exclusion, not a generated bibliography detached from its evidence.

For example, a question about recovering a failed workflow may first locate FIU, NCII, RDI and RP-004. The second stage should distinguish interface failure, invalid inherited assumptions, unavailable execution resources and wrong task decomposition. A proposed alternative path must be independently qualified. The map helps generate candidates; it cannot establish that the replacement works.

## 8. High-water-mark recovery and cross-DOI inheritance

Recover the strongest source-grounded understanding of a question, including distinctions, failed alternatives, assumptions, unresolved residuals and evidence boundaries. A later document may refine an earlier observation without superseding all of it. Keep both source versions and the reason for any proposed supersession. Do not equate the newest document with the strongest evidence.

An inheritance record should identify source asset, destination task, transferable component, assumptions, changed constraints, proposed adaptation, independent test and decision. Partial inheritance is legitimate; copying an entire research framework is not required. For weak evidence, prioritize low-cost discriminating probes and record rejected candidates. A source map must preserve negative results and disagreements as first-class navigation targets.

## 9. Bibliographic audit and lifecycle

Before public release, verify each canonical title, author list, repository owner, release tag, concept DOI and version DOI against the original record. Verify whether a Relay Piece belongs to a parent repository and whether it has a separate registration. Record the exact source path, commit or release and access date. Do not infer a DOI from a repository name, chronology or DOI count. Unresolved entries remain explicitly unknown. Public accessibility and reuse permission are separate fields; do not expose private material or infer licensing from availability.

Maintain append-only change history for identity merges, splits, alias corrections and supersession. When two sources share a local identifier such as RP-001, qualify by parent and topic; do not silently merge them. The machine-readable registry should preserve null values and typed relations rather than fabricate metadata to satisfy a schema.

## 10. Candidate MVP and acceptance criteria

Compare a conventional hybrid retrieval baseline with (G2) source-family and UTN navigation, (G3) typed cross-source relations and source-passage verification, and (G4) residual-driven research FIU adaptation. Match corpus, model access, compute and reviewer effort. Use held-out questions with independently annotated relevant passages, including questions for which no adequate source exists. Measure recall, citation precision, unsupported-claim rate, time to recover distinctions, reviewer correction cost and cross-source transfer success. Report negative outcomes and confidence intervals where appropriate. No experiments have been executed for this map.

A useful map must reduce navigation cost without increasing false source attribution. If added relations improve recall but degrade evidence fidelity, retain the baseline and revise relation qualification. If maintenance costs exceed benefits, simplify the schema. Registration is a means to improve research, not a target to maximize.

## 11. Open Relay and companion navigation

Contributions may add verified bibliographic records, correct aliases, propose new relations, recover omitted source passages, challenge inheritance claims or supply reproducible comparative tests. Keep source correction separate from claim promotion. The initial map is deliberately selective; omitted historical families are not judged less important.

- [Core Concepts Registry](SI-CORE-CONCEPTS-REGISTRY.md)
- [Structures and Algorithms Registry](SI-STRUCTURES-AND-ALGORITHMS-REGISTRY.md)
- [Mutual Reinforcement Matrix](SI-MUTUAL-REINFORCEMENT-MATRIX.md) — planned companion
- [Terminology and Aliases](SI-TERMINOLOGY-AND-ALIASES.md) — planned companion
- [Machine-readable research assets](SI-RESEARCH-ASSETS.json) — planned companion
- [025](../papers/SI-CARO-025-Pre-Research-and-Evidence-Maturity.md), [028](../papers/SI-CARO-028-Hypotheses-Baselines-and-MVP-Roadmap.md), [029](../papers/SI-CARO-029-Integrated-Research-Systems.md), [030](../papers/SI-CARO-030-SI-for-SI-Research.md) — evidence, validation, integrated systems and recursive research.

> Locate the source, recover the mechanism, qualify the inheritance, and preserve the residual.

This map is an organizational projection of SI research, not a substitute for reading its sources or independently testing its claims.
