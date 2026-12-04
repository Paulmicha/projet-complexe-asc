# DSPy — model-program composition and evaluation ideas

- **Status:** idea (exploration; not a decision, not adoption)
- **Date:** 2026-12-04
- **Scope:** Whether [DSPy](https://dspy.ai/) (Stanford NLP) helps Projet Complexe’s **bounded LM worker tasks** (typed I/O, metrics, optimizers) without becoming ASC infrastructure or the Claim path.
- **Out of scope:** Package install, optimizer runs with project content, cloud compile against private archives, integration code.
- **Companion notes:** [Hyperresearch](04-hyperresearch-research-workflow.md) · [llm.asm](04-llm-asm-inference-ideas.md) · [comparison hub](04-hyperresearch-dspy-llm-asm-comparison.md)

## Authority cut

| Layer | Owns here |
|---|---|
| **Projet Complexe (PC)** | Claim commit; whether a worker score is useful meaning |
| **Projet Complexe ASC (PCA)** | Allowlists; which tools a program may call; locale Requirements |
| **ASC** | Threads, Technology/provider lifecycle; pivots |

## Source links and inspected versions

| Item | Value |
|---|---|
| Docs | https://dspy.ai/ · https://dspy.ai/current/ |
| Repo | https://github.com/stanfordnlp/dspy |
| PyPI | https://pypi.org/project/dspy/ |
| Core / MIPRO / GEPA papers | https://arxiv.org/abs/2310.03714 · https://arxiv.org/abs/2406.11695 · https://arxiv.org/abs/2507.19457 |
| License | MIT |
| Access / re-check date | 2026-12-04 |
| PyPI / GitHub release | **3.5.0** (published 2026-11-10) |
| `main` tip re-checked | `e014d6766b38` — 2026-12-03 |
| Classifier | Development Status :: 3 - Alpha; Python `>=3.10,<3.16` |
| Method | Docs + release notes + public source via working research; tip/release re-checked via `gh` / PyPI. **No install, no compile run.** |

**Hosted vs OSS:** DSPy is OSS. Tutorials lean on cloud LMs; local paths (`ollama_chat/…`, OpenAI-compatible `api_base`) are documented. No DSPy-owned hosted control plane is required for the APIs inspected.

Dollar/token figures in FAQs and optimizer guides are **illustrative source claims**, not measurements for this host.

## Local context

| Material | Role |
|---|---|
| [README.md](../../../../README.md) | Instance stub |
| [14-proposed-architecture.md](../../../../data/ideas/2026/08/14-proposed-architecture.md) | ASC control plane |
| [17-local-dev-stack-architecture.md](../../../../data/ideas/2026/08/17-local-dev-stack-architecture.md) | Ollama as Technology; fr/en/pt; lexical-first |
| [Revival v6](../../../../data/research/Projet%20Complexe%202026%20Revival%20%28v6%29%20-%20ASC,%20Projet%20Complexe%20and%20Projet%20Complexe%20ASC.md) | Illich unplug; HITL; research-eval addendum |
| [Revival v5](../../../../data/research/Projet%20Complexe%202026%20Revival%20%28v5%29%20-%20ASC,%20Projet%20Complexe%20and%20Projet%20Complexe%20ASC.md) | Technology / harness / frozen-model preference |
| [07-host-needs-overlap…](../../../../data/ideas/2026/11/07-host-needs-overlap-deer-flow-llm-space-meta-n.md) | Precedent: compare stacks without adopting as ASC |
| [agent-models.md](../../../specs/asc/agent-models.md) | Draft `model-prompt` / provider stubs |
| [documentation.md](../../../specs/asc/documentation.md) | Ideas conventions |

**Instance gap:** Specs may link mother idea `docs/ideas/2026/11/13-agent-stubs-and-retrieval.md`; that file lives in **Documents/asc**, not under this instance’s `docs/ideas/` (verified present in the mother checkout on 2026-12-04).

## Evidence vs inference vs proposal

| Label | Meaning |
|---|---|
| **Evidence** | Documented APIs / modules / release notes inspected 2026-12-04 |
| **Inference** | Fit judgment against PC worker needs |
| **Proposal** | Possible experiment harness use; not authorized |

---

## What DSPy is (layer: model-program composition / evaluation)

**Evidence (capability inventory, not quality lift):**

1. **Signatures** declare typed I/O; modules (`Predict`, `ChainOfThought`, `ReAct`, …) turn them into LM calls. Adapters (`XMLAdapter` default in 3.5, `ChatAdapter`, `JSONAdapter`) format/parse fields.
2. **Metrics + `Evaluate`** score programs; optimizers search demos and/or instructions (optionally finetune) against a metric.
3. **Optimizer family** includes BootstrapFewShot, MIPROv2, GEPA, COPRO, Ensemble, etc. Docs warn: demo-tuning **tends to overfit**; instruction-tuning **tends to generalize**; heavy optimizers can be expensive.
4. **`Module.save` / `.load`** (JSON preferred); API keys not serialized; unsafe LM state flags documented.
5. **Local wiring:** `ollama_chat/…`; OpenAI-compatible via `api_base`. Docs: provider failures do **not** auto-switch backends. **`JSONAdapter` discouraged** for small Ollama models lacking native structured output ([adapters docs](https://raw.githubusercontent.com/stanfordnlp/dspy/main/docs/docs/learn/programming/adapters.md)).
6. Helpers such as `answer_passage_match`, `CompleteAndGrounded`, `MultiChainComparison`, experimental `Citations` (provider-native citation APIs; lm15 gaps documented) — all **worker / eval** tools, not Claim stores.
7. Built-in retrievers lean ColBERT/Weaviate/embeddings demos — **not** Meilisearch/Postgres.

**Inference:** Best fit is **narrow** workers (span labels, triage, quote-in-passage) with **code metrics**, not open-ended research narration and not Claim authority.

---

## Fit to Projet Complexe worker tasks

| Task family | Draft fit | Boundary |
|---|---|---|
| Multilingual extraction helpers | Promising **if** labels + deterministic checks exist | Docling / extract-once remain ASC jobs |
| Classification / triage | Promising | PCA owns allowlists; model does not invent pivots |
| Retrieval support scoring | Partial | Lexical index outside DSPy |
| Citation checking | Split: code `quote ⊆ passage` strong; LLM judge advisory | HITL still commits Claims |
| Claim comparison | Careful: MultiChainComparison = proposal aid | Consensus ≠ truth |

### When DSPy adds value — and when it is unwarranted

**Adds:** Separation of task contract from prompt surface; shared eval loop; searchable prompt/demo space; saveable artifacts.

**Unwarranted when:** A fixed prompt + few lines of Python already work across fr/en/pt; labels are tiny; the job is ASC process control; optimizer budgets violate modest-hardware economics; the desired outcome is a **committed Claim**.

---

## Promising ideas

### 1. Signature-like task cards without importing DSPy

- **Problem / boundary:** Prompt strings bury field contracts; PCA already wants inspectable schemas (YAML `able` → JSON Schema).
- **Source provides:** Declarative Signatures ([docs](https://raw.githubusercontent.com/stanfordnlp/dspy/main/docs/docs/learn/programming/signatures.md)).
- **Possible use:** Mirror worker I/O in YAML/schema; human reviews fields; ASC runs without DSPy.
- **Reject DSPy if:** The only win is typed fields already available via PCA contracts.
- **Optional experiment:** Baseline = fixed prompt + jsonschema on ~30 fr/en/pt snippets. Success = clearer failures and ≥ baseline accuracy. Reject if schema alone matches `Predict` without optimizer.

### 2. Explicit metrics before “smarter prompting”

- **Problem / boundary:** Optimization without a metric is vibes; **Claim accept must not be the metric** (PC).
- **Source provides:** Metrics patterns + `Evaluate`.
- **Possible use:** Code metrics (language ID, required keys, quote-in-passage). Store scores beside experiment notes.
- **Optional experiment:** Citation-support prompt-and-test on held-out set. Success = metric separates good/bad quotes. Reject LM-judge if it disagrees with containment on clear cases. Safety: hold out eval material; never optimize against Claim accept rate.

### 3. Compile-once instruction artifacts as reviewable text

- **Problem / boundary:** Optimizer spend only pays if artifacts are saved, diffed, and re-scored after model upgrades (ASC Technology swap).
- **Source provides:** save/load JSON; compile-once messaging.
- **Possible use:** If an experiment uses DSPy, commit **only** JSON instructions/demos (no keys/endpoints); human reviews like a skill patch.
- **Optional experiment:** Tiny BootstrapFewShot on local model vs hand prompt. Success = held-out Δ **and** readable instructions. Reject on overfitting / opaque demos.

### 4. Groundedness as pre-Claim filter; multi-attempt as proposal aid

- Prefer deterministic quote⊆passage; LLM groundedness advisory only.
- MultiChainComparison may surface deltas for humans / KnowledgeGaps — never auto-accept.

### Ideas useful without DSPy as infrastructure

Train/val/test splits; metric-first culture; diffable instruction files; adapter awareness for weak local models; pin model id + eval-set hash; keep Meilisearch outside the LM framework; treat optimizers like gated harness patches (Revival / AutoDesign lineage).

---

## Alternatives, costs, open questions

**Alternatives:** pytest fixture packs; hand prompts; DeerFlow/LLM Space-style rubrics (Nov-07 host-needs note); mother `model-prompt` stubs if they become real callers.

**Costs:** Python stack; labeled curation time; optimizer tokens (docs: cents → hundreds of USD for heavy compiles); cache/version drift.

**Open questions**

1. Does XMLAdapter-default 3.5 parse reliably on this host’s Ollama models for fr/en/pt?
2. Minimum labeled set before Bootstrap/MIPRO beats a careful hand prompt on *this* corpus?
3. Should PCA express worker signatures in YAML `able` and treat DSPy Signatures as a disposable projection?
4. If mother `model-prompt` lands, is DSPy a caller behind it or a competing stack? (**Open; no implementation.**)

## What was not verified

- No `pip install`, no import smoke test, no optimizer run, no Ollama call from DSPy
- No quality lift on Projet Complexe corpora
- No Tiiny / LAN endpoint trial
- FAQ dollar figures not re-benchmarked

## Short takeaway

DSPy is a **borrowable method** (and at most a **sandboxed experiment Implementation**) for narrow PCA-gated workers: typed task cards, explicit metrics, saveable instruction artifacts. It is **not** ASC, **not** the Claim institution, and **not** a substitute for lexical retrieval or extract-once. Prefer prompt-and-test + code metrics until labeled sets and held-out gains justify optimizers.
