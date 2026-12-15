# EX-006 — Growing UTN for SI Research

**Project:** Structural Intelligence: Comparative Advantages and Research Outlook (SI-CARO)  
**Version:** v0.1.0  
**Status:** Executed deterministic micro-example; proposed comparative research lab  
**Research axis:** B — Intelligence Organization, connected to A and C

## 1. Research objective

CCC makes intelligence computable. UTN makes intelligence organizable. Method Learning makes intelligence growable. These statements express complementary research roles, not established performance guarantees. Universal Type and Name (UTN) is proposed as an organizational infrastructure for diverse, evolving intelligence assets, rather than a single universal taxonomy imposed on every discipline.

This example closes the six-example series by applying UTN to SI research itself. It asks whether a research organization can retain stable asset identities while learning better ways to distinguish, locate, combine and qualify those assets. It uses the existing [machine-readable registry](../registry/SI-RESEARCH-ASSETS.json) as a read-only seed and constructs an isolated experimental overlay. No production registry change is authorized.

## 2. Starting assets and five organizational capabilities

| Capability | Minimal realization | Open research extension |
|---|---|---|
| Static UTN | Typed persistent ID and preferred label | Federated identity resolution |
| Structural UTN | Typed relations and perspective-qualified organization | Differential trees of related assets |
| Computational UTN | Contracts and invocation metadata | Capability-aware method localization |
| Growing UTN | Reviewed split, merge, rename and lineage | Residual-driven organization proposals |
| Evolutionary UTN | Versioned organization policies | Learning how to organize intelligence |

These are proposed capability categories, not validated maturity levels. The seed contains 61 concepts and 59 computational assets, with separate source, alias and relation records. Concepts, realizations and research sources must not be collapsed into one identity merely because they share a label. For example, `SI-CONCEPT-CCC` and `SI-STRUCT-CCC` refer to different organizational objects. `SI-CONCEPT-UTN` supplies the conceptual anchor for this experiment.

A Transformer may occupy the role of Link or SOS-O, implement an Intelligence Unit, and contain a Graph internally. Role, mechanism, composition, capability and granularity are orthogonal descriptors; a change of viewpoint alone does not require a new persistent identity.

## 3. Bottom-up scenario: a research residual exposes a missing distinction

In [EX-002](EX-002-Cross-DOI-Intelligence-Inheritance.md), a dependency-only scheduling repair misses an independent task sharing the same machine. [EX-005](EX-005-Progressive-Method-Qualification.md) further distinguishes feasible local repair from optimal repair. These are reasons to refine the organization of candidate methods, not reasons to erase earlier records.

The overlay begins with an intentionally underspecified candidate named Local repair. A reviewed rename preserves its ID. A differential split then distinguishes dependency-only repair from dependency-and-resource repair. Both children can be retrieved using the label Repair, but the label cannot select between them. The old parent remains available for historical research; it is not an automatically callable general method.

| Operation | Example identity | Required boundary |
|---|---|---|
| Register | EX006-REPAIR | Candidate only; explicit provenance |
| Rename | EX006-REPAIR | Same referent, historical label retained |
| Split | EX006-DEP / EX006-RESOURCE | Distinct contracts and parent lineage |
| Specialize | Resource repair variant | Preserve source and applicability |
| Merge proposal | EX006-MERGE | Contract alignment and independent review |
| Reject | EX006-BAD | Incompatible contracts; no identity collapse |

The example IDs belong to an experimental namespace, not the canonical SI registry. The variant is registered with a parent reference; this alone does not establish semantic equivalence or inherited evidence.

## 4. Identity operations and qualification policy

A rename preserves identity only after referent review. A clarification preserves identity if the referent is unchanged and records the semantic revision. A substantive change of scope may require a new identity. Split creates distinct descendants and preserves the original. Merge creates a new candidate with multiple parents, without deleting or silently redirecting either parent. Deprecation removes a record from default selection without erasing history. These rules extend the [terminology and alias policy](../registry/SI-TERMINOLOGY-AND-ALIASES.md).

Alias matching is localization, not equivalence. An unresolved abbreviation, contextual label or proposed translation must not authorize substitution. In particular, the canonical expansions of unresolved SI terms must not be invented. A merge requires evidence of compatible meaning, units, constraints, behavior, version and intended perspective. Equality of short contract strings in the micro-example is only a deliberately narrow precondition, not a sufficient real-world semantic test.

## 5. Executable micro-lab

Save the following Python block as a script and set the registry path to the repository's `registry/SI-RESEARCH-ASSETS.json` (the absolute path below was used in the generation environment). Run with Python 3; no external libraries are required. The script uses an in-memory overlay, a minimal review flag, exact case-insensitive alias lookup and a transactional split. It does not write to the source registry. Assertions are demonstration checks, not production security controls; run without Python's `-O` flag.

```python
import json, hashlib, copy
from pathlib import Path
p=Path('/mnt/data/registry/SI-RESEARCH-ASSETS.json')
raw=p.read_bytes(); base=json.loads(raw)
records={x['id']:x for k in ('concepts','assets') for x in base[k]}
assert len(records)==120
class Lab:
    def __init__(self):
        self.items={}; self.events=[]
    def register(self, key, label, contract, parents=()):
        assert key.startswith('EX006-') and key not in self.items
        assert all(x in self.items or x in records for x in parents)
        self.items[key]={'id':key,'label':label,'version':1,'contract':contract,'parents':list(parents),'aliases':[],'status':'candidate','evidence_level':None,'authorization':False}
        self.events.append(('register',key))
    def rename(self,key,label,reviewed=False):
        if not reviewed: raise ValueError('referent review required')
        r=self.items[key]; r['aliases'].append(r['label']); r['label']=label; r['version']+=1
        self.events.append(('rename',key))
    def resolve(self,label):
        return sorted(k for k,r in self.items.items() if label.casefold() in [s.casefold() for s in [r['label'],*r['aliases']]])
    def merge(self,key,a,b,reviewed=False):
        if not reviewed or self.items[a]['contract']!=self.items[b]['contract']:
            raise ValueError('merge not qualified')
        self.register(key,'Unified repair candidate',self.items[a]['contract'],(a,b))
    def split(self,parent,children):
        trial=copy.deepcopy(self)
        for key,label,contract in children: trial.register(key,label,contract,(parent,))
        self.items,self.events=trial.items,trial.events

def rejects(fn):
    try: fn()
    except (ValueError,AssertionError): return True
    return False

lab=Lab(); parent='EX006-REPAIR'; a='EX006-DEP'; b='EX006-RESOURCE'; c='EX006-RESOURCE-COPY'
lab.register(parent,'Local repair','scope unspecified',('SI-CONCEPT-UTN',))
lab.rename(parent,'Local schedule repair',reviewed=True)
assert lab.resolve('Local repair')==[parent] and lab.items[parent]['version']==2
lab.split(parent,[(a,'Repair','dependency only'),(b,'Repair','dependency and shared resource')])
assert lab.resolve('Repair')==[a,b]
assert rejects(lambda:lab.merge('EX006-BAD',a,b,reviewed=True))
lab.register(c,'Resource repair variant','dependency and shared resource',(b,))
assert rejects(lambda:lab.merge('EX006-MERGE',b,c))
lab.merge('EX006-MERGE',b,c,reviewed=True)
assert lab.items['EX006-MERGE']['parents']==[b,c]
assert all(x['evidence_level'] is None and not x['authorization'] for x in lab.items.values())
assert rejects(lambda:lab.register(parent,'Duplicate','other'))
assert p.read_bytes()==raw
print('Base records:',len(records),'Overlay records:',len(lab.items),'Events:',len(lab.events))
print('Eight assertions passed; base SHA256:',hashlib.sha256(raw).hexdigest())
```

## 6. Observed micro-example results

The script was executed against the existing v0.1.0 seed. It read 120 concept/asset records, created five overlay records and recorded six events. Eight top-level assertions passed, including stable rename identity, ambiguous alias retrieval, rejection of incompatible merge, rejection of unreviewed merge, preservation of merge parents, absence of evidence promotion, duplicate-ID rejection and unchanged source bytes. The initial record-count assertion also passed. The output is deterministic for this seed.

This establishes only that the illustrated data operations behave as specified on these inputs. It does not establish semantic correctness of the candidate methods, superiority over ontology management, autonomous type discovery or actual learning. The review flag is a simulated decision, not independent human review. The overlay has no persistent transaction log or concurrent writer protection. Production implementations require explicit exceptions, access control, durable versioning and validation of all reference types.

## 7. Candidate machine-readable change record

```json
{
  "event_id": "EX006-EVENT-SPLIT-001",
  "operation": "split",
  "parent_id": "EX006-REPAIR",
  "child_ids": ["EX006-DEP", "EX006-RESOURCE"],
  "perspective": "repair impact localization",
  "reason": "dependency-only localization misses shared-resource effects",
  "source_refs": ["EX-002", "EX-005"],
  "review_status": "candidate",
  "evidence_level": null,
  "operational_authorization": false,
  "rollback_policy": "retain parent and mark children inactive if rejected"
}
```

This proposed event contract separates a change proposal from its acceptance. A production record should additionally retain parent versions, source digests, actor, timestamp, validation protocol, competing proposals, license constraints and disposition. Rollback must preserve the audit trail and invalidate dependent caches, not silently delete descendants. Cross-namespace alignment should preserve original IDs and record mappings with scope, confidence and provenance. Conditional inheritance is a typed relation, not a shortcut to equivalence.

## 8. Growing organization FIU

The candidate Organization FIU takes a research question, existing registry snapshot, observed retrieval or reuse residual, and declared perspective as inputs. It localizes affected records through UTN, CCC similarity, differential trees and source links. It generates competing organizational proposals, including the option to make no change. A separate implementation responsibility prepares a reversible overlay; a qualification responsibility tests retrieval, semantic boundaries, referential integrity and downstream reuse. A promotion responsibility decides whether to accept, restrict, revise or reject the proposal through a CDE gate. A distribution responsibility publishes qualified versions and preserves aliases and lineage.

The Mother FIU may generate Child FIUs for alias resolution, split detection, alignment and regression testing. Each child has its own contract and qualification scope. The mother must not change the evaluation standard to make its children appear successful. Research residuals from rejected changes remain available for subsequent organization-method learning.

A practical first implementation should use a JSON or SQLite snapshot, deterministic lookup and a versioned event log. Existing ontology tools, schema registries and version-control mechanisms should be inherited wherever sufficient. The SI research question is how organization methods themselves can be selected, qualified and improved, not whether a custom registry can reproduce standard CRUD operations.

## 9. Comparative experiment design

| Group | Organization mechanism |
|---|---|
| G0 | Mature versioned ontology or schema registry with tuned search |
| G1 | Fixed UTN identities, aliases and typed relations |
| G2 | G1 plus reviewed residual-driven split/merge proposals |
| G3 | G2 plus learned selection of organization methods |

Use the same initial corpus, incoming change requests, review budget and downstream tasks. Include ambiguous labels, renamed assets, incompatible contracts, version drift, missing sources and independently authored namespaces. Split data by research topic and time; reserve future changes and downstream reuse tasks for independent evaluation. G3 may learn on development changes only; freeze its policy before held-out evaluation. Compare against a strong baseline that also supports versioning and manual corrections, not a deliberately static straw man.

Primary endpoints should be qualified downstream reuse success at a fixed review budget and incorrect identity resolution rate. Secondary endpoints include candidate recall, review time, orphaned references, rollback cost, negative inheritance, registry growth and maintenance effort. Measure the costs of false splits and false merges separately. Report uncertainty across independent change sequences; predeclare practical effect thresholds and non-inferiority constraints before running the study. An inconclusive outcome is not evidence of improvement.

The key hypothesis is that residual-driven organization reduces downstream reuse errors without disproportionate maintenance cost. Reject or restrict this claim if the effect disappears under matched review budgets, if false merges increase beyond the declared limit, or if simpler established organization tools perform equally well. This connects to the UTN hypothesis SI-HYP-003 and the recursive production hypothesis SI-HYP-012 in the [hypothesis registry](../research/TESTABLE-HYPOTHESES.md).

## 10. Failure modes and open Relay

An attractive label can conceal incompatible contracts; an overactive splitting policy can create a fragmented registry; a merge can erase a critical distinction; shared learning can amplify a mistaken classification. An LLM may propose plausible aliases or categories but cannot establish their equivalence by fluency alone. Treat missing evidence as unknown, not as proof of incompatibility or permission to reuse.

Open Relay directions include learning the cost of alternative organizational changes, multi-perspective Subject-SOS role-tree alignment, reversible federated mappings, active probing of ambiguous identities, conditional evidence inheritance across versions, and differential organization of organization methods. A further experiment should test whether organization policies transfer between SI research, market informetrics and spatial intelligence without imposing one domain's vocabulary on another.

## 11. Integration with the SI for SI Research loop

The six examples form a candidate research production chain: EX-001 localizes a new topic; EX-002 proposes conditional inheritance; EX-003 recovers retained understanding and residuals; EX-004 studies growing interfaces; EX-005 qualifies candidate methods; EX-006 organizes the resulting intelligence and its lineage. The chain is not a mandatory linear workflow. Each unit may be called independently, and a new residual may return control to any appropriate unit.

The organization loop should preserve the distinction between research understanding, empirical evidence and operational authorization. High-water marks can guide localization without being treated as proof. NCII can suggest inheritance without copying evidence levels. FIU can organize candidate workflows without granting execution authority. These boundaries make UTN a potential enabler of open collective learning rather than a mechanism for uncontrolled proliferation.

## 12. Research continuation and references

**Learning How to Organize Intelligence** is the next research opening. An evolving registry should eventually support learning which distinctions matter, which organizational methods are effective, and when an existing structure should be retained. This is a hypothesis requiring independent longitudinal comparison, not a capability demonstrated by the script.

> Preserve identity, evolve semantics, qualify organizational changes, and learn how to organize the next generation of intelligence.

Read alongside [UTN and Growing Intelligence Organization](../papers/SI-CARO-003-UTN-and-Growing-Intelligence-Organization.md), [SI for SI Research](../papers/SI-CARO-030-SI-for-SI-Research.md), [Core Concepts](../registry/SI-CORE-CONCEPTS-REGISTRY.md), [Structures and Algorithms](../registry/SI-STRUCTURES-AND-ALGORITHMS-REGISTRY.md), [Open Residuals and Relay](../research/OPEN-RESIDUALS-AND-RELAY.md), [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md), and [Research Priorities](../research/RESEARCH-PRIORITIES.md). The example belongs primarily to MVP-B, with future connections to MVP-G. No canonical registry records have been modified.
