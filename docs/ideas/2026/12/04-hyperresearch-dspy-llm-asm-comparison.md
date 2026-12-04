# Comparing Hyperresearch, DSPy, and llm.asm for Projet Complexe

- **Status:** idea (comparison hub; not a decision record, not an adoption plan)
- **Date:** 2026-12-04
- **Scope:** Relate three external sources to Projet Complexe / PCA / ASC **without treating them as interchangeable**. Prioritize what to explore, keep for later, or set aside. Research and documentation only.
- **Focused notes:** [Hyperresearch — research workflow](04-hyperresearch-research-workflow.md) · [DSPy — model programs](04-dspy-model-programs.md) · [llm.asm — inference ideas](04-llm-asm-inference-ideas.md)
- **Working-note hygiene:** Prior `_work-*.md` scratch under this directory was absorbed into the focused notes and deleted after self-review (2026-12-04).

## Authority cut (unchanged)

| Layer | Owns |
|---|---|
| **Projet Complexe** | Meaning: Task, Claim, Link, KnowledgeGap, HITL curation |
| **Projet Complexe ASC (PCA)** | Allowlists, packing, locale, router / killswitch |
| **ASC** | Execution vocabulary, threads, Technology / provider lifecycle, files as bytes SoR |

## How the three sources relate

They sit on **different layers**. Sharing “LLM” does not make them substitutes.

```text
Research workflow / evidence handling     →  Hyperresearch
Model-program composition / evaluation    →  DSPy
Inference implementation / low-level ops  →  llm.asm
```

| Source | Primary job | Closest PC / PCA / ASC analogue | Must not become |
|---|---|---|---|
| **Hyperresearch** | Multi-step research procedure, vault, structural citation / independence gates | `research` pivot procedures; draft-note ship gates; rebuildable indexes | Claim store; ASC control plane; MCP vocabulary |
| **DSPy** | Typed LM programs, metrics, prompt/demo optimizers | Optional **worker** experiment harness behind PCA | ASC infrastructure; Claim authority; retrieval SoR |
| **llm.asm** | Tiny/static inference, bare-metal/GPU demos, eBPF exfil experiment | Provider **checklist** + isolation **fixtures**; possible niche CLI Technology | Host OS; production LSM; replacement for Ollama by default |

**Inference:** Hyperresearch answers “how do we gather and gate evidence before a human?” DSPy answers “how do we define and score a narrow LM worker?” llm.asm answers “what must a local inference provider expose, and what isolation tests look like?” Mixing them without a named problem creates a second product stack.

## Inspected versions (hub summary)

Re-checked 2026-12-04 via `gh` / PyPI (no installs, no live experiments):

| Source | Version / revision | Notes |
|---|---|---|
| Hyperresearch | PyPI/release **0.13.3** (2026-11-16); `main` tip `397ef0b2fe9f` (2026-12-03) | Tip ahead of release (WebRouter etc.) |
| DSPy | PyPI/release **3.5.0** (2026-11-10); `main` tip `e014d6766b38` (2026-12-03) | Still Alpha classifier |
| llm.asm | Tip `2e5203d79786854dc5388ff23b22050958cd31f4` (2026-12-03); **no tags/releases** | Assess components separately |

Unrun marketing scores (DRACO 77.7, optimizer dollar FAQs, eBPF recall figures, tok/s tables) stay labeled **source claims** in the focused notes.

## Local architecture alignment

| Local material | What this comparison must respect |
|---|---|
| [17-local-dev-stack](../../../../data/ideas/2026/08/17-local-dev-stack-architecture.md) | Three-project cut; lexical-first; Ollama as Technology; HITL Claims |
| [14-proposed-architecture](../../../../data/ideas/2026/08/14-proposed-architecture.md) | ASC control plane; Tauri thin adapter |
| [Revival v6](../../../../data/research/Projet%20Complexe%202026%20Revival%20%28v6%29%20-%20ASC,%20Projet%20Complexe%20and%20Projet%20Complexe%20ASC.md) | Trace ≠ Claim; untrusted retrieved fields; Illich; research-eval holdouts |
| [Overlap with OpenResearch](../../../../data/research/agentic-ai/Overlap%20with%20OpenResearch.md) | Steal contracts; refuse paper-mill / product identity |
| [agent-models.md](../../../specs/asc/agent-models.md) / [agent-plans.md](../../../specs/asc/agent-plans.md) | Draft stubs only; isolation modes proposed |

**Contradiction / drift to report (do not silently rewrite):** The August local-dev note still links Revival paths under `asc/data/ideas/…`. In this instance, Revival Markdown is under `data/research/`. Treat the older relative links as **stale path claims** until a human reconciles them. Specs may also point at mother-only idea paths (e.g. `13-agent-stubs-and-retrieval.md` in Documents/asc) that do not exist under this instance’s `docs/ideas/`.

---

## Combinations — only where a concrete problem exists

Do **not** assume the three tools need combining. Examine only concrete seams; state what to verify first.

| Concrete problem | Possible seam | Verify first | Risk if rushed |
|---|---|---|---|
| Agent draft notes cite extracts they never contain | Hyperresearch-style **quote⊆passage** gate (code), optionally scored with a DSPy-like metric loop | Offline gate on local extracts **without** Claude/Codex; held-out bad quotes | LLM cite-check treated as Claim accept |
| Long `research` jobs lose state / balloon spend | Hyperresearch-style **run manifest** as ASC trace sidecar | Manifest ≠ plan file ≠ Claim; killswitch still works | Second plan schema |
| Packed retrieved web text hijacks the worker | Hyperresearch **untrusted fences** + PCA packing policy | Fence does not break Meilisearch / citation UX | Private corpus sent to hosted Deep |
| Narrow classify/extract helper needs repeatable eval | DSPy **method** (or schema+metric without DSPy) on Ollama | XML/JSON adapter reliability on installed models; train/val/test split | Optimizer spend; Claim accept as metric |
| Provider stub needs cancel/stream contract | llm.asm HTTP ABI as **checklist** against **Ollama** | Disconnect cancels generation | Adopting custom ELF/server for aesthetics |
| Isolation before unattended agents | llm.asm eBPF **scenario names** → `bwrap` fixtures | False-deny budget on extract/editor paths | Production LSM / unsigned kernel ML |

**No clear joint product:** “Run Hyperresearch inside DSPy on llm.asm” is not a Projet Complexe problem statement.

---

## Prioritized comparison

### Explore now (ideas / small optional experiments — still gated)

Safety and holdouts are **gates**, not tradable scores. No private project content to external providers.

1. **Structural citation / quote integrity for draft research notes** (Hyperresearch pattern; implementable without adopting Hyperresearch)  
   - **Why now:** Directly protects the PC curation boundary; matches Revival “model evaluator is not ground truth” and OpenResearch “status is not evidence.”  
   - **Baseline:** Current draft notes / agent reports without structural gate.  
   - **Success:** Held-out planted bad quotes and unbound `[N]` fail closed; good quotes pass.  
   - **Reject:** Gate requires hosted Deep, or humans start treating green checks as Claim commits.  
   - **Uncertainty:** Medium — code path is clear; offline coverage vs LLM cite-check unknown.

2. **Untrusted-retrieved-text fencing in packing experiments** (Hyperresearch pattern)  
   - **Why now:** Revival already requires untrusted retrieved fields; cheap policy test.  
   - **Success / reject:** See focused Hyperresearch note.  
   - **Uncertainty:** Low–medium.

3. **Metric-first worker cards for one narrow PCA task** (DSPy *method*; library optional)  
   - **Why now:** Prevents vibes-based prompt churn before any optimizer. Prefer schema + code metric; introduce DSPy only if baseline fails.  
   - **Success:** Clearer failures on fr/en/pt held-out set; no Claim auto-accept.  
   - **Reject:** Stack cost with no accuracy gain over hand prompt.  
   - **Uncertainty:** Medium — local adapter reliability unverified.

4. **Ollama disconnect/cancel checklist** (llm.asm idea applied to existing Technology)  
   - **Why now:** Unblocks honest provider stub drafting without new binaries.  
   - **Uncertainty:** Low for the checklist; medium for Ollama’s actual cancel behavior.

### Keep for later

| Item | Why later | Uncertainty |
|---|---|---|
| Resumable `research` run manifests | Needs a real multi-step `research` pivot and trace home decision (`data/` vs plans) | Medium |
| Independence clustering for web aggregation | Local shelf / Docling-first corpus is the stage-1 default; web syndication is secondary | Medium |
| OA recovery disclosure patterns | Align when biblio/OA fetch is an active extract path | Low–medium |
| DSPy Bootstrap / MIPRO / GEPA compiles | Needs labeled sets, holdouts, and a proven metric; cloud compile conflicts with exposure posture | High |
| llm.asm Phase 01 0.6B CLI niche | Only after FR/EN/PT quality gates and ops cost vs Ollama small tags | High |
| eBPF-Jev **fixture catalog** port to `bwrap` tests | After isolation modes in agent-plans move beyond draft | Medium |
| Mother `model-prompt` ↔ DSPy caller relationship | Specs are stubs; do not design a competing stack early | High |

### No clear fit (reject as identity / default dependency)

| Item | Reason |
|---|---|
| Hyperresearch (or OpenResearch-like) product as research control plane | ASC + PCA already own control; Claude/Codex-as-brain conflicts |
| Hyperresearch vault / `claims` table as PC Claims | HITL boundary; naming collision |
| Hosted Hyperresearch Deep / remote MCP as default | Data exposure; attachment; closability |
| DSPy as ASC vocabulary or Claim commit path | Wrong layer |
| llm.asm GPU / bare-metal / zero-app OS / Ring −1 / trainer | Wrong hardware and wrong layer vs ASC-on-Debian |
| eBPF-Jev as production security control | Upstream synthetic metrics ≠ guarantee |
| Replacing Ollama with llm.asm because the ELF is small | Weights dominate; no quality evidence for FR/PT |

---

## Evidence / inference / proposal (hub)

| Kind | Content |
|---|---|
| **Evidence** | Three distinct upstream projects with the inspected versions above; local architecture already separates Claims, traces, Technologies, and allowlists |
| **Inference** | Highest near-term value is **process hygiene** (Hyperresearch patterns) and **eval discipline** (DSPy method), applied to existing ASC/PCA surfaces; llm.asm informs contracts/tests more than runtimes |
| **Proposal** | Prefer optional experiments listed under “Explore now”; do not authorize installs or integrations from this hub alone |

## What this hub did not verify

- Any end-to-end Hyperresearch, DSPy, or llm.asm run on this host
- Quality lift on Projet Complexe corpora
- DRACO / eBPF / tok/s upstream numbers
- Whether combining any two libraries is operationally cheaper than stealing patterns

## Short conclusion

Treat Hyperresearch, DSPy, and llm.asm as **three different tool classes**. Explore **evidence gates and packing fences** now; keep **optimizers and custom inference** for later labeled niches; refuse **product identity, Claim automation, and bare-metal/kernel dependencies** as stage-1 fits. Combinations only after the single-layer experiment for that problem succeeds.
