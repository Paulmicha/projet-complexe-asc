# Projet Complexe documentation foundations — overview

- **Status:** idea (foundations set; not a decision record, not an approval to build)
- **Date:** 2026-12-04
- **Scope:** Navigable map of what the 2026-12-04 research wave established about Projet Complexe (PC), Projet Complexe ASC (PCA), and ASC — purpose, concepts, evidence depth, open tensions, and next steps.
- **Out of scope:** Implementation, install, deploy, data migration, ASC mother edits, AI Reviews corpus edits, git write operations.

## How to read this set

| If you need… | Start here |
|---|---|
| One-page orientation | This file |
| What was audited and how deeply | [Source and coverage register](05-source-and-coverage-register.md) |
| Concept ↔ layer ↔ evidence | [Concept and boundary crosswalk](05-concept-and-boundary-crosswalk.md) |
| Competing statements left open | [Contradictions and open questions](05-contradictions-and-open-questions.md) |
| What could become a spec / anti-pattern | [Specification readiness](05-specification-readiness.md) |
| Purpose, ecology, owner intent | [Purpose and principles](05-purpose-and-principles.md) |
| Task intentions, two orientations, and the first end-to-end slice | [Tasks and knowledge orientations](04-tasks-and-knowledge-orientations.md) |
| Claims, Links, Gaps, provenance | [Knowledge model](05-knowledge-model-claims-and-provenance.md) |
| Retrieval, packing, eval | [Research, retrieval, evaluation](05-research-retrieval-and-evaluation.md) |
| Harness, threads, HITL, ASC stubs | [Agents, execution, control](05-agents-execution-and-control.md) |
| Canonical records, projections and rebuild | [Data system of record](05-data-system-of-record-and-rebuild.md) |
| Places, privacy, mesh, backups | [Operations, privacy, infrastructure](05-operations-privacy-and-infrastructure.md) |
| Dependency-aware next steps | [Path forward](05-path-forward.md) |
| Instance docs map | [docs/README.md](../../../README.md) |
| External tool explorations | [Hyperresearch](04-hyperresearch-research-workflow.md) · [DSPy](04-dspy-model-programs.md) · [llm.asm](04-llm-asm-inference-ideas.md) · [comparison](04-hyperresearch-dspy-llm-asm-comparison.md) |

Evidence tags used throughout: `OWNER-INTENT`, `REVIEW-REC`, `SOURCE-CLAIM`, `PRIMARY`, `IMPLEMENTED`, `PROPOSED`, `INFERENCE`, `UNKNOWN`. Decision-register **D-items** and shelf “recommended stacks” are **not** accepted decisions unless an explicit acceptance signal is cited.

## PC vs PCA vs ASC

| Layer | Owns (proposed / restated) | Does not own |
|---|---|---|
| **Projet Complexe (PC)** | Interpretation: Task, Claim, Link, KnowledgeGap, HITL commit of knowledge, UI meaning | ASC execution vocabulary; model-server lifecycle |
| **Projet Complexe ASC (PCA)** | Thin bridge: allowlists, packing recipes, locale Requirements, router / killswitch, domain catalogs | Generic ASC package; Claim meaning |
| **ASC** | Execution vocabulary: pivots, hooks, threads, make entry, Technology lifecycle, files as bytes SoR where ASC records process | Product conversation store; Claim SoR |

**Evidence:** The three-layer split is stated in the [product README](../../../../app/README.md#three-projects), [Revival v5 §1](<../../../../data/research/Projet Complexe 2026 Revival (v5) - ASC, Projet Complexe and Projet Complexe ASC.md>) and the [local stack idea](../../../../data/ideas/2026/08/17-local-dev-stack-architecture.md#three-projects-on-one-laptop). It is project framing. Concrete storage, activation, and API choices are still open.

Second couplet (Revival v6, 2026-11-11): ASC records the process; the product records the conversation; the model server records neither; refuse a central store that merges the three. Status of v6 itself: *architecture note / design instrument (**not a spec, not an implementation plan, not an approval to build**).*

## What the foundations imply

1. **Start from the work.** A Task sets an outcome and its constraints. A KnowledgeGap can justify inquiry. Evidence lets a person return to the task or keep the question open. PCA exposes an operation and ASC runs it. See the [worked example](04-tasks-and-knowledge-orientations.md).
2. **Measure before tuning.** The packing and evaluation reviews propose measuring what reaches the model, what it costs and which mistakes recur before changing routing or buying hardware. See [retrieval and evaluation](05-research-retrieval-and-evaluation.md).
3. **Knowledge ≠ retrieval ≠ traces** — Claims are HITL-promoted; RAG/index is technique; traces are harness evidence. GraphRAG community summaries and chat transcripts must not become Claim SoR. (`OWNER-INTENT` + `REVIEW-REC`)
4. **Rebuildability is a design test.** The data shelf proposes files for sources, knowledge history and current content, with databases and indexes rebuilt from them. Revival leaves more room for a later Postgres role. The [data note](05-data-system-of-record-and-rebuild.md) records the choice and its implications.
5. **Structural privacy over prompt defenses** — lethal trifecta (private data, untrusted content and outbound communication combined). Judge the protection by observed unauthorized effects, including unauthorized disclosure. See the [privacy note](05-operations-privacy-and-infrastructure.md#llm-boundary).
6. **ASC has thread recording and logging code.** Agent actions are largely stubs and the local ignore file disables the extension. The [execution note](05-agents-execution-and-control.md#asc-code-and-limits) distinguishes inspected source from verified runtime behavior.
7. **The desktop implementation is early.** Tauri registers a placeholder `greet` command. The first product milestone remains a useful operation invoked through the same ASC pivot from terminal and desktop. See the [product README](../../../../app/README.md#first-milestone) and [Tauri source](../../../../app/src-tauri/src/lib.rs).
8. **Prefer chapter files over 2026-11-16 combined shelf exports** — combined MD/PDF miss 2026-11-18 AG-UI addenda on multiple shelves. See the [source register](05-source-and-coverage-register.md#research-shelves).

## Authority and ownership (writers)

- **Instance-owned:** this foundations set, `docs/ideas/**`, root `README.md`, `AGENTS.md`, `scripts/asc/extend/`, local data/research.
- **Mother-synced (do not impose instance policy):** `docs/specs/asc/*`, `docs/anti-patterns/{asc,general,python}/*`, `README.asc.md`, `AGENTS.asc.md`, shared skills — replaced on upgrade.
- **Corpus outside git:** AI Reviews under Nextcloud; cite paths; do not edit.
- For ownership details, see [docs/README.md](../../../README.md) and [path forward](05-path-forward.md).

## Source links (anchors)

| Material | Path / note |
|---|---|
| Revival v6 | `data/research/Projet Complexe 2026 Revival (v6) - ASC, Projet Complexe and Projet Complexe ASC.md` (Date 2026-11-11; addenda through 2026-11-18) |
| Revival v5 | same directory, Date 2026-08-28 |
| Local stack idea | `data/ideas/2026/08/17-local-dev-stack-architecture.md` |
| AI Reviews shelves | `/mnt/78D4D83ED4D7FBF6/Nextcloud/AI Reviews/` (agentic, data stores, devops filled; design/ecology/theory empty) |
| ASC mother | `/home/paul/Documents/asc` HEAD `8116d3bc` (2026-12-03) as of research |
| Instance | `/home/paul/Documents/projet-complexe` HEAD `83931229` (2026-12-04) as of research |

## Local links

- [Source and coverage register](05-source-and-coverage-register.md)
- [Concept and boundary crosswalk](05-concept-and-boundary-crosswalk.md)
- [Contradictions](05-contradictions-and-open-questions.md)
- [Specification readiness](05-specification-readiness.md)
- [Path forward](05-path-forward.md)
- [docs/README.md](../../../README.md)
