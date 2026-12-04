# Concept and boundary crosswalk

- **Status:** idea (crosswalk; not a glossary ratification)
- **Date:** 2026-12-04
- **Scope:** Named concepts, which layer owns them, where they appear in docs, what is implemented vs proposed, open questions, and candidate next documents.
- **Evidence:** [Source register](05-source-and-coverage-register.md).

## Layer cut (stable framing)

| Concept | Layer | Current docs | Implementation evidence | Open question | Candidate next doc |
|---|---|---|---|---|---|
| ASC execution vocabulary | ASC | mother README; `README.asc.md`; draft `docs/specs/asc/agent-*.md` | pivots/hooks/make; thread subsystem real | Which draft specs become `current`? | mother task (not instance) |
| PCA allowlists / packing / locale / killswitch | PCA (proposed) | note 17; shelves; Revival | extend/ cognition pack exists; packing YAML **not** in repo | Does cognition pack count as PCA? | instance README / decision |
| Task, Requirement, Alternative, Completion | PC | [Task and knowledge orientations](04-tasks-and-knowledge-orientations.md) | Proposed objects | How do we bind acceptance to an observed run and its environment? | Read-only tracer |
| PC interpretive objects | PC | Revival v5 §4; shelves 03/04 | **no** Claim store / HITL UI beyond early shell | When do Claims earn Postgres? | knowledge-model note (this set) |
| Coupling is the product | PC↔ASC | Revival v5/v6 couplet | framing only | Formal decision record? | `docs/decisions/` if owner accepts |

## Knowledge and provenance

| Concept | Layer | Docs | Evidence | Open | Next |
|---|---|---|---|---|---|
| Claim / Link / KnowledgeGap | PC | v5; shelf `[04]` memory; data-stores wiki | schemas illustrative; no runtime Claims | Field names + HITL UI | draft Claim schema when accepted |
| Promotion ladder L0→L3; HITL only L2→L3 | PC/PCA | shelf memory | `REVIEW-REC` | DB roles enforce? | data SoR note |
| Trace ≠ Claim | ASC/PC | Revival v6; shelf traces | no first-class traces yet | stage-1 JSONL vs Postgres jobs | agents + data notes |
| Terms (locale labels) | PC | shelf language; D46 | none implemented | First 20 Terms? | retrieval note |
| IEML as compass not runtime | PC | v5 glossary D08 | deferred | Any IR before stage 2? | purpose note |
| System of record (files vs Postgres) | PC | amended D06 (folder 2); v6 “files until then” | **no** `brain/events` on disk | Accept amended D06? | data note · contradictions |

## Retrieval and evaluation

| Concept | Layer | Docs | Evidence | Open | Next |
|---|---|---|---|---|---|
| Lexical-first; Stage S no embedder | PCA | shelf retrieval; D16 | no Meilisearch in instance | Meili hybrid vs pgvector A/B | retrieval note |
| Packing recipe as data; packer as code | PCA | shelf packing; D16 | illustrative only | serving tokenizer | retrieval note |
| CLR / window measurement | PCA | CLR note; shelf packing; D36 | no waffle/instrument | Tracer 0 first? | path forward |
| Graph walk over accepted Links (hop ≤2) | PC | shelf retrieval | no graph | edge weights | knowledge + retrieval |
| Eval plane / golden set | PCA | D41; shelf 06 | illustrative `evals/` templates | fixtures in repo | readiness |
| fr / en / pt Requirements | PC/PCA | OWNER-INTENT; D07; shelf language | policy only | fertility φ_ℓ measured? | retrieval note |

## Agents and control

| Concept | Layer | Docs | Evidence | Open | Next |
|---|---|---|---|---|---|
| Thread / session / model server | ASC / PC / external | Revival v6 | thread YAML capability; sessions external | chat pointer vs archive | agents note · contradictions |
| Harness (PCA over ASC) | PCA/ASC | shelf harness | hooks contracts proposed | fail-closed fixtures | agents note |
| Lethal trifecta / catalogs | PCA | D27; shelves 01/07 | not coded | catalog YAML | ops + agents |
| Router / cascade tiers T0–T3 | PCA | shelf routing | `pca/router/` **absent** | measured p̂ | ops note |
| Skills: SKILL.md SoT (stage-1) | ASC | v6 amendment; D24 revisited | four skills present; 0 `*.able.yml` | revive able projector? | agents note |
| `plan-is 'ready'` ≠ authorisation | ASC | v6; mother ideas | no `plan/is.sh` | go-ahead | readiness |
| Hold file vs orientation killswitch | PCA/ASC | v6 | none | naming + behaviour | agents note |
| Agent extension pivots | ASC | stubs + draft specs | 75/99 empty; ignored by default | enablement policy | agents note |
| Run outcome and optional AG-UI projection | PC desktop / PCA bridge / ASC host | [Run outcome draft](../../../specs/run-outcome-display.md), v6 §8.4 | Prior isolated SDK fixture, no integration | Which query can identify the same host invocation? | [Run outcome anti-pattern](../../../anti-patterns/projet-complexe/stream-completion-as-work-completion.md) |

## Data and rebuild

| Concept | Layer | Docs | Evidence | Open | Next |
|---|---|---|---|---|---|
| Decision log `brain/events/` | PC | folder 2 synthesis D54 | none on disk | accept D54? | data note |
| `derived_state` / rebuild L1–L3 | PC/PCA | D52/D34 amended | none | drill calendar | data note |
| Embedding space immutability | PCA | D53 | none | dual-space eval | data note |
| Zotero bibliographic SoR | PC | D57 | UNKNOWN wiring | BBT citekey join | data note |
| Format register | PC | D51 | none | ID collisions | contradictions |
| Boundary `redaction_map` | PCA | D55 | none | age-encrypted dump | ops + data |

## Operations and places

| Concept | Layer | Docs | Evidence | Open | Next |
|---|---|---|---|---|---|
| Places: laptop / lan / dedi | ASC/PC | D59–D60; devops shelves; v6 | proposed topology with dated host observations | verify only the places needed for the next slice | ops note |
| Expose-nothing / WireGuard mesh | OPS | D61–D63 | proposed; recon 2026-09-03 | current public surfaces | ops note |
| SOPS+age+KSOPS | ASC/OPS | D64 | remediation proposed | purge done? | ops note |
| Closability / Illich / Monnin | PURPOSE/OPS | D29/D34; ecology notes | doctrine; drills not run | first L3 drill | purpose + ops |
| Refuse-list as identity | PC | D35; shelf 09 | YAML not in repo | land tests | readiness |

## External tool-class notes (04-*)

| Source | Closest analogue | Must not become |
|---|---|---|
| Hyperresearch | research workflow / evidence gates | Claim store; ASC control plane |
| DSPy | bounded LM worker programs + metrics | ASC infrastructure; Claim authority |
| llm.asm | provider checklist / isolation fixtures | host OS; default Ollama replacement |

See [comparison hub](04-hyperresearch-dspy-llm-asm-comparison.md). Assessments in those notes are **not rewritten** here.

## Boundary summary (must not cross)

| Boundary | Rule (status) |
|---|---|
| Meaning vs execution | PC commits Claims; ASC records process (`OWNER-INTENT`) |
| Process vs conversation vs model | no merged central store (`PROPOSED` lean in v6) |
| Derived vs SoR | indexes deletable/rebuildable (`REVIEW-REC`) |
| Knowledge vs harness | traces ≠ Claims (`REVIEW-REC` / Pavlyshyn via shelves) |
| Transport vs control | MCP/AG-UI/WebMCP ≠ control plane (`REVIEW-REC`) |
| Instance vs mother docs | do not edit replaced trees for instance policy (`IMPLEMENTED` install) |

## Local links

- [Overview](05-foundations-overview.md)
- [Knowledge model](05-knowledge-model-claims-and-provenance.md)
- [Agents](05-agents-execution-and-control.md)
- [Data](05-data-system-of-record-and-rebuild.md)
- [Contradictions](05-contradictions-and-open-questions.md)
