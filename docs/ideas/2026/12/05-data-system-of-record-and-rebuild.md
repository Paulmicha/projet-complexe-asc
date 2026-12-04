# Data — system of record and rebuild

- **Status:** idea (foundations focused note)
- **Date:** 2026-12-04
- **Scope:** Files vs derived stores, decision log, indexes, traces retention, rebuild drills. Prefer folder-2 **synthesis** rulings over overruled body sketches.
- **Sources:** [Data shelf synthesis, especially §§2.1, 4 and 10.1](05-source-and-coverage-register.md#research-shelves), and [Revival v6 §2 and §§12.5–12.6](<../../../../data/research/Projet Complexe 2026 Revival (v6) - ASC, Projet Complexe and Projet Complexe ASC.md>).

## Evidence vs proposal

Amended D06 and D51–D58 are **`REVIEW-REC`** (folder-2 synthesis). **Acceptance signal: none found.** No `brain/events`, Claim files tree, or Meilisearch runtime in this instance.

## Amended D06 (synthesis wording — proposed)

Files are SoR for: (a) **bytes** (sources/extracts); (b) **knowledge-state events** (decision log) and Claim/Gap/Term/Source files under `pc/` written together; (c) **traces**. Postgres, Meilisearch, pgvector caches, CodeGraph, DuckDB, wiki projections = **derived** with `derived_state` and rebuild drills. Exception: `boundary.redaction_map` is Postgres-native (encrypted backup), not rebuildable from corpus alone.

Earlier “export Claims on schedule while Postgres remains SoR” (file 01) was **refused** the same day by synthesis — treat as historical.

Revival v6 §2 leaves the option of Postgres open once it earns its keep. The synthesis goes further by assigning canonical history to the file log and current content to the Claim file even when Postgres is present. A files-first trial can inform that choice. Test how a retry handles an interrupted event or file write and how a discrepancy is surfaced before deciding which record wins. A common Git commit captures the pair after the fact. It does not make the working-tree writes atomic.

## Decision log and roles (`REVIEW-REC`)

- Append-only `brain/events/YYYY/MM/DD[.<writer>].jsonl`; single-writer precondition; ULID order; `brain.transition()` host-only.
- DB roles: `host` / `worker` / `reader` + `boundary_hook` (D55) for encrypted redaction values.
- Bi-temporal: world `valid_during` + belief `sys_period`; accepted Claims immutable → supersession; triggers-only history refused.

## Indexes and embeddings (`REVIEW-REC`)

- Meilisearch: `chunks` + `code`; tenant tokens for scope (D27); Claims/traces **not** in Meili.
- Vectors: archive in Postgres; **no chunk ANN stage 1**; serve via Meili `userProvided`; immutable embedding **spaces** (D53); selection policy YAML.
- CodeGraph SQLite under state dir; refuse `.pc/` inside client repos.
- `derived_state`: OK / STALE / DRIFT / DIVERGED; evals refuse non-OK.

**Overruled sketch:** file 02 HNSW-on-chunks as stage 1 — synthesis prefers Meili path first.

## Wiki layout vs graph DB

- Flat `pc/claims|links|gaps|terms|sources|views/` Obsidian-readable; `pc` only writer of accepted state (`REVIEW-REC`).
- IBIS as view/lint, not new kinds; Neo4j refused stages 1–2; Arango **parked** behind triggers (D58: confrontation scheduled, emergence not promised).
- Zotero bibliographic SoR; BBT citekey = doc_id (D57).

## Traces and forgetting (`REVIEW-REC`)

Revival v6 §12.5 starts with a host thread record and a later short per-call trace. The shelf catalogue is a richer proposal. §12.6 limits episodic search to approved fields, with transcript and prompt-window bodies outside the index.

- One envelope + catalogue (D56); model never writes a line (D22).
- DuckDB over JSONL/Parquet; refuse Langfuse/collector/Grafana on laptop.
- Field-level retention; scope delete verifies zero count across stores; window content short retention.
- Knowledge plane ≠ harness plane (see [knowledge model](05-knowledge-model-claims-and-provenance.md)).

## Rebuild drills (D34 amended — proposed)

| Level | Intent |
|---|---|
| L1 weekly | Indexes only, &lt;20 min |
| L2 monthly | Truncate + replay Postgres from log |
| L3 quarterly | Fresh Compose from files only (closability) |

Failed drill = incident blocking harness merge (**proposed** acceptance test). Snapshot: restic for sources/extracts/traces; rebuild brain/harness; never backup Meili dumps as SoR.

## Instance tracking notes (`IMPLEMENTED`)

- `.gitignore` ignores `/data/*` with exceptions; `data/ideas` and `data/research` are force-tracked historically.
- `docs/ideas/` was untracked local research shelf at wave time.
- Empty `changelog/` scaffold under instance; app has its own changelog inside nested repo.
- No PC Compose / dumps beyond placeholders.

## Prefer chapters

Data-stores combined MD/PDF (2026-11-16) miss 2026-11-18 AG-UI addenda on chapters 00/05. Cite **chapter files**.

## Open questions

- Owner acceptance of amended D06/D54 and format register D51 (use the shelf synthesis crosswalk and cite the originating section).
- First L1 drill without full Claim store (indexes-only path).
- Whether `data/research` remains SoR for research prose vs future `brain/` layout.

## Local links

- [Knowledge model](05-knowledge-model-claims-and-provenance.md)
- [Ops backups](05-operations-privacy-and-infrastructure.md)
- [Contradictions](05-contradictions-and-open-questions.md) §2, §9
- [Specification readiness](05-specification-readiness.md)
