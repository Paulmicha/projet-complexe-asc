# Contradictions and open questions

- **Status:** idea (register of competing statements; not a resolution log)
- **Date:** 2026-12-04
- **Scope:** Material tensions from the research wave. Types: **contradiction**, **change over time**, **abstraction difference**, **staleness**, **unclear**. Each row says what would resolve it.
- **Rule:** Do not invent consensus. D-items remain `REVIEW-REC` unless acceptance is cited.

## Material tensions (keep visible)

### 1. Decision-register vs acceptance

| Competing statements | Dates | Type | Resolve by |
|---|---|---|---|
| Shelves present D01–D73 with “confirmed / amended / closed” language | 2026-09 → 11 | abstraction | Treat as **review operationalization** until owner acceptance (registry-path style) or `docs/decisions/` |
| Revival v5/v6: “not a spec / not an approval to build”; §0.2 “still unapproved” | 2026-08 / 11 | OWNER-INTENT | Prefer status words in Revival over shelf “confirmed” |

### 2. System of record for knowledge state

| Competing statements | Dates | Type | Resolve by |
|---|---|---|---|
| v5 / early folder-2: Postgres SoR for decided Claims; files for bytes | 2026-08 | OWNER-INTENT / REVIEW-REC | — |
| Folder-2 file 01: export Claims to JSONL on schedule | 2026-09-02 | REVIEW-REC | **Refused** same day by synthesis 06 |
| Folder-2 synthesis amended D06 + D54: files SoR for decision log + Claim files; Postgres projection | 2026-09-02 | REVIEW-REC | Owner accept/refuse amended D06/D54 |
| Revival v6: Claims in Postgres when earned; **files until then** | 2026-11-11 | OWNER-INTENT lean | Align stage-1 with files; reopen Postgres when earned |

### 3. D24 procedural source of truth

| Competing statements | Dates | Type | Resolve by |
|---|---|---|---|
| YAML `able` → emit SKILL.md / schemas | v5 / early shelf 01 | REVIEW-REC | — |
| Empty able stubs; live SoT = hand-written SKILL.md + Make pivots | 2026-11-09 addenda; v6 §10 | change over time | Accept stage-1 skills SoT; optional stage-2 projector |
| Shared skills exist as hand-written files | 2026-12-04 | source observation | Check actual producers and readers before specifying any YAML exporter. |

### 4. D31 is replaced by D41 in the shelf

| Competing statements | Dates | Type | Resolve by |
|---|---|---|---|
| Map/register: evals named in passing (gap) | 2026-09 | REVIEW-REC | — |
| Agentic synthesis 10 §§2.6 and 3: D41 replaces D31 with a proposed evaluation method. Appendix G illustrates a future index. | 2026-09 | revision within the shelf | Draft fixtures and verify a baseline before claiming an evaluation capability. |

### 5. Chat retention: pointer vs ASC archive

| Competing statements | Dates | Type | Resolve by |
|---|---|---|---|
| Revival v6 / early mother ideas: ASC keeps pointer, not transcript copy | 2026-11-11 | OWNER-INTENT / PROPOSED | — |
| Mother `13-local-action-records.md`: ASC-handled Markdown archive under `data/agent/chats/` | 2026-11-13 | change over time (proposal) | Owner pick; update Revival language; neither is implemented |

### 6. ASC host sync “complete” vs stub

| Competing statements | Dates | Type | Resolve by |
|---|---|---|---|
| Mother README checklist marks sync entry points complete | ~2026-12 | contradiction (doc vs code) | Uncheck / reword, or implement |
| `asc/host/asc_core_sync.sh` ends in `# TODO` | 2026-12-04 | IMPLEMENTED (as unfinished) | Use `core-upgrade` + manual merge |

### 7. Combined shelf exports vs chapters

| Competing statements | Dates | Type | Resolve by |
|---|---|---|---|
| Combined MD/PDF dated 2026-11-16 | 2026-11-16 | staleness | Prefer chapter files |
| Chapter addenda 2026-11-18 (AG-UI) on agentic/data/devops maps | 2026-11-18 | change over time | Regenerate combined or stamp “as of 11-16” |

### 8. Engine identity (search / graph)

| Competing statements | Dates | Type | Resolve by |
|---|---|---|---|
| Early notes / note 18: Solr / Arango in diagrams | 2026-08-18 | change over time | Rewrite stale Related sections |
| Note 17 update + v3+: Meilisearch + Postgres; Arango parked | 2026-08-30+ | OWNER-INTENT / REVIEW-REC | Read them as candidate engines. The lexical baseline and evidence model can be designed before choosing either. |

### 9. pgvector / Stage M dense path

| Competing statements | Dates | Type | Resolve by |
|---|---|---|---|
| Folder-2 file 02: HNSW on chunks stage 1 | 2026-09-02 | REVIEW-REC | Superseded within the shelf by its synthesis |
| Synthesis / indexes file: no chunk ANN stage 1; Meili `userProvided`; Claims may keep HNSW | 2026-09-02+ | change over time | Establish a lexical baseline. Compare dense retrieval only if actual misses justify the extra store or index. |

### 10. Multi-agent / second context

| Competing statements | Dates | Type | Resolve by |
|---|---|---|---|
| Refuse swarm/debate as ontology; second agent only when Requirement forbids | early shelf | REVIEW-REC | — |
| Also when **window** forbids (isolate + derived summary) | 2026-09-03 | abstraction refinement | Adopt revised wording; keep swarm refuse |
| Dissent Requirement (independent axes) ≠ vote | shelf 09 | abstraction | Keep D47 as capability isolation, not topology default |

### 11. D14 harness-only vs adapter door (D42)

| Competing statements | Dates | Type | Resolve by |
|---|---|---|---|
| Prefer harness over weight training | v5 | OWNER-INTENT / REVIEW-REC | — |
| Versioned removable adapters/classifiers under gates | shelf routing | proposed amendment | Owner accept/reject D42 |

### 12. Naming collisions

| Collision | Notes | Resolve by |
|---|---|---|
| Hyperresearch `claims` vs PC Claims | 04-hyperresearch warns | Refuse product identity |
| Folder-1 S/M/L stages vs folder-3 place letters | D60 → use `place:` P1/P2/P3 | Never use S/M/L for places |
| `agent-stop` unloads model vs stop run | v6 | Rename model pivots to `llm-*` (unapproved lean) |
| Some early data chapters reused identifiers | register hygiene | Cite the chapter and section. The synthesis §3 and §9 crosswalk reconcile IDs within that shelf. |
| ASC “control plane” in the desktop architecture note vs “generic execution” in Revival | abstraction | Phrase: ASC executes; PCA allowlists; PC interprets |

### 13. UI vision vs shipped chrome

| Competing statements | Dates | Type | Resolve by |
|---|---|---|---|
| Owner: dual mode, coordinate, rich chrome | 2026-08-17 | OWNER-INTENT | North-star |
| App changelogs: tabs + theme only; codec/modes out of scope | 2026-08-17/18 | staged delivery | Treat changelogs as accepted first engineering slice |

### 14. Ecology shelves empty vs vocabulary in use

| Competing statements | Dates | Type | Resolve by |
|---|---|---|---|
| Maps hand Wh/gCO₂e interpretation to folder 4; theory to folder 5 | 2026-09+ | coverage gap | Write shelves or re-home hand-offs to `data/research/` |
| Dirs empty; Michalet/Social media/Revival already apply concepts | 2026-12-04 | abstraction | Do not block ops on empty shelves |

### 15. Mother ideas missing from instance

| Competing statements | Dates | Type | Resolve by |
|---|---|---|---|
| Selected shared files such as the thread code match the mother at the inspected revisions | 2026-12-04 | source comparison | A match does not establish installation or runtime acceptance. |
| Mother agent ideas and plans are absent from the installed instance | 2026-12-04 | distribution boundary | The [installer](../../../../asc/core/install.sh) ships shared specs and selected assets. Follow mother-only references from the mother checkout. |

### 16. Display success vs host evidence

The AG-UI lifecycle records the producer’s outcome. Revival v6 §8.4 requires host read-back after a stream gap, and the current ASC entry-keyed record cannot necessarily distinguish two launches. The [run outcome draft](../../../specs/run-outcome-display.md) treats uncorrelated results as unknown and leaves the identity API open.

## Open questions (priority)

1. Which D-items (if any) get explicit owner acceptance, and in what form?
2. Stage-1 Claim/decision SoR path: files-only vs wait for Postgres?
3. Chat: pointer-only vs ASC Markdown archive?
4. First measurable instruments: window waffle, injection `executed=0`, rebuild L1?
5. Live host recon (secrets, listeners, LUKS, K3s pin) since 2026-09-03?
6. Does existing `scripts/asc/extend/cognition` count as PCA or legacy domain pack?
7. When (if ever) enable ASC `agent` extension?

## Local links

- [Overview](05-foundations-overview.md)
- [Specification readiness](05-specification-readiness.md)
- [Path forward](05-path-forward.md)
- [Data SoR](05-data-system-of-record-and-rebuild.md)
- [Agents](05-agents-execution-and-control.md)
