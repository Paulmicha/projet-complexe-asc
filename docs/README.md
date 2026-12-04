# Projet Complexe — documentation map

Instance-owned map of documentation for this ASC project checkout. Shared ASC package docs under `docs/specs/asc/` and `docs/anti-patterns/{asc,general,python}/` are **upstream-synced** and replaced on upgrade — do not put instance policy there.

## Entry points

| Doc | Role |
|---|---|
| [Root README](../README.md) | Project introduction and links |
| [AGENTS.md](../AGENTS.md) | Local agent entry → [AGENTS.asc.md](../AGENTS.asc.md) |
| [README.asc.md](../README.asc.md) | Portable ASC recap (synced from mother) |
| This file | Instance documentation map |
| [Foundations overview](ideas/2026/12/05-foundations-overview.md) | 2026-12-04 documentation-foundation set |

The [product README](../app/README.md) in the nested app checkout describes the original concerns and the three project scopes.

## What lives where

| Home | Purpose | Authority |
|---|---|---|
| `docs/ideas/YYYY/MM/DD-subject.md` | Exploration, questions, proposals | Idea — not a decision |
| `docs/plans/…` | Task plans (create when needed) | Plan status ≠ authorization |
| `docs/decisions/…` | Significant accepted decisions (create when needed) | Decision status |
| `docs/specs/subject.md` | Instance-owned living contracts | Spec — distinguish observed vs required |
| `docs/specs/asc/subject.md` | **Shared ASC** contracts (synced) | Mother / upstream |
| `docs/anti-patterns/{asc,general,python}/` | Shared anti-patterns (synced) | Mother / upstream |
| `docs/anti-patterns/projet-complexe/` | Instance failure modes | Instance |
| `docs/guides/…` | Optional how-tos | Instance |
| `data/ideas/`, `data/research/` | Architecture notes, Revival, theory, ecology | Research instruments — check each file’s status words |
| AI Reviews (Nextcloud) | Long literature shelves | Project-authored reviews; prefer **chapter** files over 2026-11-16 combined exports |

Convention reference (synced): [docs/specs/asc/documentation.md](specs/asc/documentation.md).

## Idea vs spec vs anti-pattern

- **Idea** — explores choices and records the basis for each recommendation.
- **Spec** — describes an enduring contract. A draft can make open premises explicit for review. ASC shared specs stay under `specs/asc/`.
- **Anti-pattern** — reusable failure mode with context, consequences, better approach, evidence. Prefer instance path `anti-patterns/projet-complexe/` for PC-only modes; do not fork mother ASC anti-patterns in place.

Decision-register **D-items** in AI Reviews / Revival are **not** accepted decisions unless an explicit acceptance signal exists.

## Foundations set (2026-12-04)

Start: [05-foundations-overview.md](ideas/2026/12/05-foundations-overview.md)

| Note | Topic |
|---|---|
| [05-source-and-coverage-register.md](ideas/2026/12/05-source-and-coverage-register.md) | Audit coverage |
| [05-concept-and-boundary-crosswalk.md](ideas/2026/12/05-concept-and-boundary-crosswalk.md) | Concepts × layers |
| [05-contradictions-and-open-questions.md](ideas/2026/12/05-contradictions-and-open-questions.md) | Open tensions |
| [05-specification-readiness.md](ideas/2026/12/05-specification-readiness.md) | Spec / AP readiness |
| [Purpose and principles](ideas/2026/12/05-purpose-and-principles.md) | Purpose, ecology |
| [Tasks and knowledge orientations](ideas/2026/12/04-tasks-and-knowledge-orientations.md) | Task model and its relationship to inquiry |
| [05-knowledge-model-claims-and-provenance.md](ideas/2026/12/05-knowledge-model-claims-and-provenance.md) | Claims / Gaps |
| [05-research-retrieval-and-evaluation.md](ideas/2026/12/05-research-retrieval-and-evaluation.md) | Retrieval / eval |
| [05-agents-execution-and-control.md](ideas/2026/12/05-agents-execution-and-control.md) | Harness / ASC stubs |
| [05-data-system-of-record-and-rebuild.md](ideas/2026/12/05-data-system-of-record-and-rebuild.md) | SoR / rebuild |
| [05-operations-privacy-and-infrastructure.md](ideas/2026/12/05-operations-privacy-and-infrastructure.md) | Places / privacy |
| [05-path-forward.md](ideas/2026/12/05-path-forward.md) | Next steps |

### Draft specification and anti-pattern

- [Run outcome display](specs/run-outcome-display.md) specifies proposed trial cases for the desktop.
- [Treating stream completion as work completion](anti-patterns/projet-complexe/stream-completion-as-work-completion.md) records the concrete failure mode.

### External tools

| Note | Topic |
|---|---|
| [04-hyperresearch-research-workflow.md](ideas/2026/12/04-hyperresearch-research-workflow.md) | Research workflow ideas |
| [04-dspy-model-programs.md](ideas/2026/12/04-dspy-model-programs.md) | Model-program ideas |
| [04-llm-asm-inference-ideas.md](ideas/2026/12/04-llm-asm-inference-ideas.md) | Inference / isolation ideas |
| [04-hyperresearch-dspy-llm-asm-comparison.md](ideas/2026/12/04-hyperresearch-dspy-llm-asm-comparison.md) | Comparison hub |

## Ownership note (writers)

| Class | Paths | Rule |
|---|---|---|
| Replaced on upgrade | `asc/`; `docs/specs/asc/`; `docs/anti-patterns/{asc,general,python}/`; shared skills; `README.asc.md`; `AGENTS.asc.md` | No instance-only policy |
| Preserved | Root `README.md`, `AGENTS.md`, active Makefile / `.gitignore` / `.asc_extensions_ignore` | Merge from `*.asc-upstream-copy` manually |
| Instance code and docs | `scripts/asc/extend/`, `docs/ideas/`, `docs/plans/`, `docs/decisions/`, and local specs and anti-patterns | Projet Complexe and PCA |
| Host sync script | `asc/host/asc_core_sync.sh` | **Stub** — use `core-upgrade` / install + manual merge |

The [ASC documentation skill](../.agents/skills/asc-author-docs/SKILL.md) and the [portable recap](../README.asc.md) cover installed documentation. This instance’s shared instructions still reference a missing `asc-upstream-sync` skill. The inspected [installer](../asc/core/install.sh) no longer lists that skill. Shared drafts can also contain links that only resolve in the mother checkout.

## Revival and research corpus

- [Revival v5](<../data/research/Projet Complexe 2026 Revival (v5) - ASC, Projet Complexe and Projet Complexe ASC.md>) for the conceptual model.
- [Revival v6](<../data/research/Projet Complexe 2026 Revival (v6) - ASC, Projet Complexe and Projet Complexe ASC.md>) for run boundaries, records and open choices.
- [Source register](ideas/2026/12/05-source-and-coverage-register.md) for the relevant AI Reviews chapters and evidence limits.
