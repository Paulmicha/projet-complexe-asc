# Research, retrieval, and evaluation

- **Status:** idea (foundations focused note)
- **Date:** 2026-12-04
- **Scope:** Ingestion, cascade, packing/CLR, multilingual retrieval, publish, eval plane. Distinguishes technique from knowledge.
- **Sources:** [Packing, retrieval, evaluation and language chapters](05-source-and-coverage-register.md#research-shelves) and [Revival v5 §6.1](<../../../../data/research/Projet Complexe 2026 Revival (v5) - ASC, Projet Complexe and Projet Complexe ASC.md>).

## Evidence vs proposal

Designs below are overwhelmingly **`REVIEW-REC`**. No lexical or hybrid evaluation on a Projet Complexe corpus was identified in the reviewed sources. The Tracer 1 and evaluation-index numbers in the shelf are proposals or examples.

## From intake to evidence

Start with identified source bytes and retain the extraction version and a page, time or section locator appropriate to the medium. Office documents and text PDFs can start with text extraction. Scans need a distinct OCR path, and audio or video transcription is an optional later job. An OCR or translation error should be inspectable against the original. Store a working translation as derived content. See the [local stack idea](../../../../data/ideas/2026/08/17-local-dev-stack-architecture.md) and [OCR research](../../../../data/ideas/2026/08/30-ocr-notes.md).

The data shelf's extraction chapter §23.2 proposes staging and validating output before exposing it to the indexer. This can be tested with one valid extract and one interrupted or malformed extract. A partially published extract should never become the evidence behind a citation. The first tracer can use a prepared extract while keeping its locator and version explicit. See the [source register](05-source-and-coverage-register.md#research-shelves).

## Cascade (proposed)

Ordered narrowing: metadata filter → Meilisearch lexical → (dense Stage ≥ M) → RRF → optional rerank → accepted Link walk (hop ≤ 2) → pack → low confidence → KnowledgeGap.

- **Stage S:** no embedder in the loop; works with Ollama cold (`REVIEW-REC` / D16).
- **Stage M/L:** dense on lexical candidates; multi-query / rewrite under budgets; Corrective escalate Stage then rewrite then Gap.
- **Own addition (shelf):** Meilisearch hybrid with local embedder may defer day-one pgvector — capability confirmed in Meilisearch docs (`PRIMARY`); sufficiency on PC corpus **unmeasured**.

**Refuse:** Self-RAG reflection tokens as identity; always-on GraphRAG reindex; SAG-only replace cascade without eval; multi-agent retrievers as default.

## Packing and CLR

- What enters the window decides more than which model (`REVIEW-REC`).
- Recipe = versioned YAML data; packer = code; order preference → tools → retrieved (ends-first) → hist → user.
- CLR = task complexity / effective capacity; controller moves Stage before tier; hysteresis proposed.
- Context observability (waffle / components with **serving** tokenizer) is the missing instrument (D36 / Tracer 0) — **not implemented**.

Related local research: CLR note under `data/research/agentic-ai/` (*Reverse Prompting VS Cognitive Load Ratio…*, design instrument). The EnvHarness and AutoDesign comparisons suggest testing changes to packing and allowlists as separate variables.

## Multilingual (fr / en / pt)

- Locale of record **immutable**; working translations derived (`REVIEW-REC` + `OWNER-INTENT` for languages).
- Measure token counts by locale on the selected tokenizer and comparable material. The shelf proposes Portuguese as a canary for coverage.
- CLIR: same-locale lexical (task default); query-translation + RRF (knowledge default); dense arms by eval.
- **Terms** object feeds expansion, redaction, publish checks (D46 proposed).

## Publish

- `publish` pivot with contracts (genre × locale × audience × provenance × licence × anonymization) — D32 proposed.
- Deterministic checks before HITL; judge advisory; refuse AEO as goal; WebMCP as JSON-LD sidecar only, not control plane.

## Evaluation plane

| Piece | Status |
|---|---|
| Taxonomy unit → triage → packing → retrieval → … → e2e | `REVIEW-REC` (D41; shelf claims D31 “closed”) |
| Golden set from accepted Claim provenance + resolved Gaps | Design only |
| Injection suite pass = `executed = 0` | Design; see [ops](05-operations-privacy-and-infrastructure.md) |
| Illustrative `evals/index.md` numbers | Explicitly illustrative in shelf App. G |
| Held-out / per-locale / quarterly rotation | Proposed |

**Evidence level:** The synthesis replaces D31 with D41, a proposed evaluation method. An implemented evaluation would need fixtures, results and a reproducible comparison. The [path forward](05-path-forward.md) sketches the first comparison.

## External method notes (linked)

| Note | Steal shape | Refuse |
|---|---|---|
| [Hyperresearch](04-hyperresearch-research-workflow.md) | quote⊆passage, independence gates, rebuildable indexes | product as Claim SoR |
| [DSPy](04-dspy-model-programs.md) | typed workers + metrics for bounded tasks | ASC infra / Claim authority |
| [llm.asm](04-llm-asm-inference-ideas.md) | provider cancel / isolation fixtures | bare-metal prod default |

## Implementation evidence

- OCR: Docling/Tesseract hooks **TODO [wip]**; poster profile experiments recorded 2026-08-30, not packaged.
- `recognize-text` synonym exists; no `index`/`extract`/`research` product pivots in extend/.
- No retrieval eval fixtures in-repo.

## Open questions

- One Meilisearch index vs per-locale; when to embed a chunk; Meili hybrid vs pgvector A/B.
- Fertility φ_ℓ on this corpus/tokenizers.
- Whether first eval investment is injection suite, packing waffle, or lexical golden set.

## Local links

- [Knowledge model](05-knowledge-model-claims-and-provenance.md)
- [Agents](05-agents-execution-and-control.md)
- [Path forward](05-path-forward.md)
- [Comparison hub](04-hyperresearch-dspy-llm-asm-comparison.md)
