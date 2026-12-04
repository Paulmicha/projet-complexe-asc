# Knowledge model — Claims, Links, Gaps, provenance

- **Status:** idea (foundations focused note)
- **Date:** 2026-12-04
- **Scope:** Interpretive objects, promotion, disagreement, forgetting, relation to traces and indexes. Not a schema ratification.
- **Sources:** [Revival and theory sources](05-source-and-coverage-register.md#project-material-and-prior-reviews) and the [memory, retrieval and wiki chapters](05-source-and-coverage-register.md#research-shelves).

## Evidence vs proposal

Almost all Claim/Link/Gap field shapes below are **`REVIEW-REC`** or Revival **`PROPOSED` leans**. The [inspected desktop handler](../../../../app/src-tauri/src/lib.rs) exposes a placeholder command. No Claim store or acceptance interface was identified in this checkout.

## Objects (PC)

| Object | Role (as restated) | Status |
|---|---|---|
| **Claim** | Atomic knowledge unit with polarity, provenance, bi-temporal validity; not a summary | Proposed; v5 lists fields |
| **Link** | Typed relation (`supports`, `contradicts`, …) with rationale | Proposed; clash before generation |
| **KnowledgeGap** | First-class missing evidence / blocked research; types proposed | Proposed; D05 |
| **Evidence** | Grounds with offsets; Web Annotation **export-only** | Proposed |
| **Term** | Preferred labels per locale; feeds pack/redaction/publish | Proposed as D46 |
| **Source** | Independently identifiable document or source version. Zotero is a bibliographic catalog candidate (D57) | Proposed |

**Refuse (`REVIEW-REC`):** summaries as memory; GraphRAG community summaries as Claims; agent auto-commit of consensus triplets; Hermes MEMORY.md / MemGPT ungated archival as SoR; calibrated model probability as a Claim.

## Promotion and HITL

- Ladder L0 raw → L1 extractive → L2 structured proposed → L3 accepted (`REVIEW-REC`, shelf memory).
- **Only HITL** crosses L2→L3; worker DB role must not touch `accepted_*` (proposed RLS).
- Consensus among extractors may raise confidence, never `status` (D12).
- Hyperresearch-style cite/independence gates are process steals for **proposal quality**, not Claim commit — see [04-hyperresearch](04-hyperresearch-research-workflow.md). Naming collision: Hyperresearch `claims` ≠ PC Claims.

## Disagreement and uncertainty

- Unresolved `contradicts` raises priority / reconciliation Task; packer fences both sides (`REVIEW-REC`).
- Binary uncertainty from AI-Supervisor paper adapted then **refused** for auto-commit; PC wants richer fields (`PRIMARY` spot-check of paper Limitations + review refuse).
- Reading priority Factor \(P(s)\) must not prefer English, citation count, or recency alone (epistemic constraint, `REVIEW-REC`).

## System of record (tension — keep open)

| Position | Date | Class |
|---|---|---|
| Files for sources and extracts, with Postgres proposed for Claims when warranted | v5 §4.1 and §6 | Project design |
| Amended D06: files SoR for bytes + decision log + Claim files; Postgres projection | folder-2 synthesis 2026-09-02 | REVIEW-REC |
| v6: Postgres when earned; **files until then** | 2026-11-11 | OWNER-INTENT lean |

**Acceptance of amended D06/D54:** none found. See [contradictions](05-contradictions-and-open-questions.md) §2 and [data note](05-data-system-of-record-and-rebuild.md).

## Knowledge plane vs harness plane

- Traces / envelopes / spend events are harness instrumentation, not knowledge objects (`REVIEW-REC`, Pavlyshyn addendum).
- AG-UI stream is presentation, not evidence of filesystem side effects or accepted Claims (2026-11-18 addenda).
- Revival: Trace ≠ Claim; export escape hatch required so the store cannot become identity (`PROPOSED`; `pc forget` named, not implemented).

## Theory constraints (study notes)

- Foucault study note (`OWNER-INTENT` for app constraints): refuse history-of-ideas ontology; énoncé ≠ chunk; monument discipline.
- Morin study note: **RAG ≠ knowledge** without named *computo* / verifiers (`OWNER-INTENT` app restatement).
- Lefèvre: incompleteness productive → KnowledgeGap constitutive; autonomy is coupling (`OWNER-INTENT` via Revival test).

## Implementation evidence (`IMPLEMENTED` / absence)

- No `pc/claims` tree, no decision-log JSONL, no HITL queue in this checkout.
- Early UI shell does not surface Claims.
- No instance-owned index or database configuration for these objects was identified in the inspected tree.

## Open questions

- Exact Claim file front-matter schema vs Postgres DDL when first store lands.
- Polarity reliability fr/pt on small models.
- Whether IBIS lints (orphan Issue / unargued Position / unconfronted pair) ship before any graph DB (D58: confrontation scheduled; graph DB parked).

## Local links

- [Retrieval and evaluation](05-research-retrieval-and-evaluation.md)
- [Data SoR](05-data-system-of-record-and-rebuild.md)
- [Agents](05-agents-execution-and-control.md)
- [04-hyperresearch](04-hyperresearch-research-workflow.md)
