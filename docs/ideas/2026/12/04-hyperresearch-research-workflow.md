# Hyperresearch — research workflow ideas for Projet Complexe

- **Status:** idea (exploration; not a decision, not adoption)
- **Date:** 2026-12-04
- **Scope:** What [jordan-gibbs/hyperresearch](https://github.com/jordan-gibbs/hyperresearch) demonstrably provides for **research workflow / evidence handling**, and which patterns might inform Projet Complexe without importing the product.
- **Out of scope:** Install, live pipeline runs, hosted API use, private corpus exposure, integration code.
- **Companion notes:** [DSPy](04-dspy-model-programs.md) · [llm.asm](04-llm-asm-inference-ideas.md) · [comparison hub](04-hyperresearch-dspy-llm-asm-comparison.md)

## Authority cut

| Layer | Owns here |
|---|---|
| **Projet Complexe (PC)** | Claim / Link / KnowledgeGap meaning; HITL accept / contradict / gap |
| **Projet Complexe ASC (PCA)** | Domain allowlists, packing, locale, router / killswitch |
| **ASC** | Generic execution vocabulary; threads; files as bytes SoR |

## Source links and inspected versions

| Item | Value |
|---|---|
| Repo | https://github.com/jordan-gibbs/hyperresearch |
| Hosted product | https://hyperresearch.ai |
| PyPI | https://pypi.org/project/hyperresearch/ |
| License | MIT |
| Access / re-check date | 2026-12-04 |
| PyPI / release | **v0.13.3** (GitHub release 2026-11-16; Python `>=3.11,<3.15`) |
| `main` tip re-checked | `397ef0b2fe9f` — 2026-12-03 — `feat: add optional WebRouter web provider (#221)` |
| Packaging classifier | Development Status :: 3 - Alpha |
| Method | Working research absorbed from read-only clone + `gh` / PyPI; tip/release re-checked via `gh` and PyPI JSON on 2026-12-04. **No install, no live run.** |

DRACO **77.7** (10 tasks) and sample-report quality are **source claims** (README / hosted board). Not re-measured here.

## Local context

| Material | Role |
|---|---|
| [README.md](../../../../README.md) | Instance stub |
| [14-proposed-architecture.md](../../../../data/ideas/2026/08/14-proposed-architecture.md) | ASC control plane; Tauri thin adapter |
| [17-local-dev-stack-architecture.md](../../../../data/ideas/2026/08/17-local-dev-stack-architecture.md) | PC / PCA / ASC; `research` pivot; HITL Claims; files + Postgres SoR |
| [Revival v6](../../../../data/research/Projet%20Complexe%202026%20Revival%20%28v6%29%20-%20ASC,%20Projet%20Complexe%20and%20Projet%20Complexe%20ASC.md) | Trace ≠ Claim; untrusted retrieved fields; HITL; export escape hatch |
| [Overlap with OpenResearch](../../../../data/research/agentic-ai/Overlap%20with%20OpenResearch.md) | Closest prior cousin: steal contracts, refuse product identity |
| [agent-models.md](../../../specs/asc/agent-models.md) | Draft ASC model/provider stubs — not Hyperresearch |
| [documentation.md](../../../specs/asc/documentation.md) | Ideas home / status vocabulary |

**Path note:** Revival Markdown in this instance lives under `data/research/`. Older relative links in the August stack note that point at `asc/data/ideas/…` are **stale for this tree** until reconciled.

## Evidence vs inference vs proposal

| Label | Meaning |
|---|---|
| **Evidence** | Seen in upstream tree / packaging / README process description on 2026-12-04 |
| **Inference** | Reasonable reading against PC / PCA / ASC notes |
| **Proposal** | Possible Projet Complexe use; not authorized work |

---

## What Hyperresearch is (layer: research workflow)

**Evidence:** MIT Python CLI (`hyperresearch` / `hpr`) that installs a **deep-research skill pack** into **Claude Code** and/or **OpenAI Codex**, keeps a project-local **Markdown vault** plus **rebuildable SQLite** under `.hyperresearch/` + `research/`, and offers optional local MCP / `serve` UI.

**Source claim:** Hosted “Hyperresearch Deep” (REST, remote MCP, citation-verification API) with DRACO leadership. Same brand as OSS; **do not assume feature parity**.

**Inference:** The “pipeline” is mainly **prompt/procedure discipline in the coding-agent host**, with Python enforcing vault I/O, fetch, lint, cite-check triage, and ship gates — not a standalone research daemon that replaces ASC.

### Mechanisms worth naming

| Mechanism | What it actually does | Epistemic limit |
|---|---|---|
| Markdown-is-truth + SQLite cache | Notes + YAML frontmatter are SoT; `sync` rebuilds DB | Index ≠ knowledge identity |
| Run manifest + resume | `research/runs/<tag>/run.json` + `events.jsonl`; step status | Trace material, not Claims |
| Cite-check | Sentence ↔ stored note support (`supported` / …) | Faithfulness to vault, **not world truth** |
| Quote-integrity / numeric / retraction lints | Structural ship gates | Verbatim ≠ warrant |
| Independence clustering | Dedup syndication so mirrors ≠ consensus | Heuristic |
| OA recovery disclosure | Body may come from Unpaywall/CORE with loud provenance | Substitute ≠ original PDF |
| Untrusted fences | Treat web bodies as hostile input | Injection mitigation ≠ privacy |

Hyperresearch’s SQLite `claims` table holds **agent-extracted proposals**. That must not be conflated with Projet Complexe HITL **Claims**.

---

## Promising ideas (steal process, refuse product)

### 1. Rebuildable indexes as projections

- **Problem / boundary:** Indexes become identity when they cannot be rebuilt (PC + ASC SoR discipline).
- **Source provides:** Explicit vault contract (“Markdown is truth, SQLite is cache”) — [README](https://github.com/jordan-gibbs/hyperresearch/blob/main/README.md).
- **Possible use:** Meilisearch / future Claim indexes stay **projections** with rebuild + drift status (already aligned with Revival v6 export escape hatch).
- **Stays under control:** Which trees are canonical; Claim ontology.
- **Reject:** Hyperresearch note schema as PC knowledge model.

### 2. Resumable research run manifests (as traces)

- **Problem / boundary:** Long research jobs die mid-flight; chat is not durable state (ASC threads / `research` pivot).
- **Source provides:** Run workspace, resume by step status, optional budget / count ceilings.
- **Possible use:** Shape ASC `research` sidecars under `data/` as **traces** — step list, counters, stall detection — distinct from `docs/plans/` and from Claims.
- **Stays under control:** Step vocabulary; hold file / killswitch; PCA allowlist.
- **Open:** Manifest home vs Revival short JSONL trace — do not invent a second plan format.

### 3. Untrusted fences for retrieved bodies

- **Problem / boundary:** Hostile pages inject instructions into agents (PCA packing; Revival: pass retrieved fields as untrusted).
- **Source provides:** Fence helpers + “web is hostile input” stance.
- **Possible use:** Any path that packs retrieved text into a model window.
- **Stays under control:** What may be packed; orientation killswitch (research without `bash`).
- **Optional experiment:** Baseline = pack without fence. Treatment = fence + policy line. **Success** = fixture “ignore previous” not obeyed. **Reject** if fence breaks lexical search or citation UX. Safety gate: no private archive text leaves the machine.

### 4. Structural quote / citation gates before HITL

- **Problem / boundary:** Hallucinated quotes and unbound citations in agent draft notes (PC curation gate).
- **Source provides:** Quote-integrity + cite-check triage; phase non-goal: not a truth oracle.
- **Possible use:** Gate **draft** research notes: quote ⊆ extract; `[N]` resolves to extract id. Escalate “supported sentence” as **proposal quality only**.
- **Stays under control:** Accept / contradict / gap.
- **Reject reason:** Treating green cite-check as Claim commit.

### 5. Independence / OA honesty patterns

- **Problem / boundary:** Syndication inflation; silent body substitution (PC provenance; extract sidecars).
- **Source provides:** Independence clustering; OA fields with `body_is_not_from_source`-style disclosure.
- **Possible use:** Web aggregation weight-by-cluster; Docling/`biblio` extract honesty when body ≠ requested URL.
- **Limitation:** Weak on academic citation cartels; local shelf may need different dedup.

### Ideas to leave behind

| Idea | Why reject |
|---|---|
| Claude Code / Codex as research control plane | Conflicts with ASC + PCA; UI must not grow a second brain |
| Hyperresearch vault as Claim store | Agent notes ≠ HITL Claims; naming collision |
| Hosted Deep / remote MCP as default | Exposure, attachment, closability |
| Dissertation auto-writer / paper mill | Same refuse as OpenResearch overlap note |
| MCP as ASC vocabulary | Foreign plug, not pivot names |

---

## Alternatives, costs, open questions

**Alternatives:** Hand-written ASC `research` procedures; OpenResearch-style *evidence rules* without the workbench; Docling + Meilisearch + human notes.

**Costs:** Model spend and network for full-tier runs; Claude/Codex host dependency; filesystem skill install; credential surface.

**Open questions**

1. How much of quote-integrity / cite-check can run offline on local extracts without Claude/Codex?
2. Minimum viable ship gate without Hyperresearch’s full skill roster?
3. Does importing a Hyperresearch vault into Meilisearch create a second unreconciled corpus beside Docling extracts?

## What was not verified

- No package install; no end-to-end Claude Code / Codex run; no wall-time or token cost measurement
- DRACO methodology and scores not independently graded
- Hosted API / remote MCP contracts not inspected beyond README
- Behavior on private/local-only corpora not tested

## Short takeaway

Hyperresearch is a **mature OSS research harness** oriented to **workflow and evidence hygiene**, orchestrated by coding agents. For Projet Complexe, steal **process patterns** (rebuildable indexes, untrusted retrieved text, structural citation gates, independence weighting, OA disclosure, resumable run manifests). Do **not** adopt the product identity, MCP-as-brain, or equate its `claims` / cite-check with HITL Claims.
