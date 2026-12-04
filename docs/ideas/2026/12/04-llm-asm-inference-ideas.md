# llm.asm — inference implementation and low-level experiment ideas

- **Status:** idea (exploration; not a decision, not adoption)
- **Date:** 2026-12-04
- **Scope:** Assess [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) **components separately** for Projet Complexe local-model / provider / isolation ideas. Inference implementation layer — not research workflow, not Claim curation.
- **Out of scope:** Build, weight download, QEMU boot, eBPF load, remote inference, private content to external providers.
- **Companion notes:** [Hyperresearch](04-hyperresearch-research-workflow.md) · [DSPy](04-dspy-model-programs.md) · [comparison hub](04-hyperresearch-dspy-llm-asm-comparison.md)

## Authority cut

| Layer | Owns | Does not own |
|---|---|---|
| **Projet Complexe** | Whether a model output is useful meaning; HITL | Provider CLIs; kernel hooks |
| **PCA** | Whether a model may see packed material; locale | Generic ASC vocabulary |
| **ASC** | Provider / Technology lifecycle; localhost sockets; threads | Brand of a LAN box; Claim meaning |

## Source links and inspected versions

| Item | Value |
|---|---|
| Upstream repo | https://github.com/alesha-pro/llm.asm |
| Inspected revision | `2e5203d79786854dc5388ff23b22050958cd31f4` (2026-12-03T15:43:10Z) — re-checked 2026-12-04 |
| Tags / Releases | **None** at access time (`gh` tags/releases length 0) |
| License | MIT |
| Method | Public GitHub API + raw README Markdown at that revision. **No clone/build/run.** |
| Related fork (context only) | https://github.com/jpr5/llm.asm — separate candidate if ever compared |

Component READMEs (pinned revision): [root](https://github.com/alesha-pro/llm.asm/blob/2e5203d79786854dc5388ff23b22050958cd31f4/README.md) · [01 CPU](https://github.com/alesha-pro/llm.asm/blob/2e5203d79786854dc5388ff23b22050958cd31f4/01-qwen3-inference/README.md) · [00 engine](https://github.com/alesha-pro/llm.asm/blob/2e5203d79786854dc5388ff23b22050958cd31f4/00-engine/README.md) · [HTTP server](https://github.com/alesha-pro/llm.asm/blob/2e5203d79786854dc5388ff23b22050958cd31f4/00-engine/runtime/http-server/README.md) · [05 eBPF](https://github.com/alesha-pro/llm.asm/blob/2e5203d79786854dc5388ff23b22050958cd31f4/05-ebpf-jev/README.md)

Earlier in-repo assessments of llm.asm: **none found** before this research wave.

## Local context

| Material | Role |
|---|---|
| [README.md](../../../../README.md) | Instance stub |
| [14-proposed-architecture.md](../../../../data/ideas/2026/08/14-proposed-architecture.md) | Streams for agent tokens; ASC control plane |
| [17-local-dev-stack-architecture.md](../../../../data/ideas/2026/08/17-local-dev-stack-architecture.md) | Ollama on host; modest hardware; FR/EN/PT |
| [Revival v6](../../../../data/research/Projet%20Complexe%202026%20Revival%20%28v6%29%20-%20ASC,%20Projet%20Complexe%20and%20Projet%20Complexe%20ASC.md) | Thread vs chat vs model server; Illich; provider pivots |
| [agent-models.md](../../../specs/asc/agent-models.md) | Draft `model/*` / empty `agent/provider/*` stubs |
| [agent-plans.md](../../../specs/asc/agent-plans.md) | Proposed `bwrap` isolation modes |
| Mother idea (outside instance) | `Documents/asc/docs/ideas/2026/11/13-agent-stubs-and-retrieval.md` — provider ≠ model ≠ agent |

## Evidence vs inference vs proposal

| Label | Meaning |
|---|---|
| **Evidence** | Stated in inspected upstream docs or local architecture notes |
| **Inference** | Reading against this host / stage-1 needs |
| **Proposal** | Possible use or experiment; not authorized |
| **Not verified** | Not run or measured here |

Upstream tok/s, parity, and eBPF metrics are **upstream-reported**, not re-run.

---

## Component assessments (keep separate)

### A. CPU inference (`01-qwen3-inference`)

| Topic | Finding | Kind |
|---|---|---|
| Hardware | x86-64 AVX2+FMA+F16C default; optional AVX1 | Evidence |
| This host | Architecture notes: i7-8750H — Coffee Lake likely OK; **CPUID not checked** | Not verified |
| Format / model | Custom `.asmbin`; primary **Qwen3-0.6B**; ~0.4–0.65 GiB weights; ~33 KB static ELF | Evidence |
| Runtime | CLI only in `01/` (prompt/chat/stream); no HTTP | Evidence |
| FR/PT quality | Samples EN/RU; **no FR/PT eval** in docs | Not verified |

**Inference:** Speed claims do not imply useful quality for packing, Claim drafting, or multilingual helpers. Niche only after a human names a tiny graded task. Custom format + dual stacks cost more than ELF size suggests.

**Provider fit:** Subprocess CLI candidate, not a durable model server. Gaps vs draft [agent-models.md](../../../specs/asc/agent-models.md): no pull/list, thin cancel/failure contract. Ollama already occupies the observed loopback slot.

### B. GPU engine (`00-engine`)

Production matrix centers on **NVIDIA Ampere SM86**. Local notes: **GTX 1050 Mobile 4 GB** (Pascal) — wrong generation/size. HTTP/SSE + `CANCEL` ABI is interesting as a **checklist**, not as something to adopt on this laptop.

**Addresses a real stage-1 need?** **No** (inference).

### C. Bare-metal / zero-app OS (`02`, `06`, UEFI side of `00`)

Replaces a general-purpose OS with a model appliance. ASC runs on Debian; PCA allowlists pivots; Tauri is a thin adapter.

**Addresses a real need?** **No.** Teaching metaphor only.

### D. eBPF-Jev (`05`)

21 KB INT8 RNN in Linux **6.12** eBPF LSM hooks scoring exfil risk. Host kernel series matches (`6.12.118+deb13-amd64`); **CONFIG_BPF_LSM / live attach not verified**. Upstream metrics are bounded synthetic results — **not** a security guarantee for PCA secrets.

**Useful without adopting:** Scenario catalog for isolation **fixtures** (allow vs deny ports, cgroup taint, swarm red-team) aimed at [agent-plans.md](../../../specs/asc/agent-plans.md) `bwrap` work — as tests, not as production LSM.

### E. Training / Ring −1 (`03`, `04`)

Research demos. **No fit** for curation, locale packing, or provider stubs.

---

## Size reality check

| Layer | Magnitude (upstream docs) | Takeaway |
|---|---|---|
| ELF / EFI / server | Tens–hundreds of **KB** | “Tiny LLM” marketing is the **loader** |
| Weights | ~0.4 GiB → tens of GiB | Dominates disk/RAM/VRAM |
| Ops already on host | Ollama + models (Revival v6) | New stack must beat Ollama on a **named** task |

---

## Promising ideas (mostly without adopting)

### 1. Provider contract checklist (stream / cancel / failure)

- **Problem / boundary:** ASC draft model/provider actions need named streaming, cancellation, lifecycle, and failure reporting before wrapping new binaries (ASC). PCA decides whether packed material may be sent.
- **Source provides:** HTTP server docs — SSE, disconnect → `CANCEL`, `/v1/models`, abort counters, BEGIN/NEXT/END/ERROR.
- **Possible use:** Checklist when specifying the future provider interface (**Ollama first**).
- **Reject:** Adopting `asm-llm-server` for SSE aesthetics alone.
- **Optional experiment (against Ollama, not llm.asm):** Document whether client disconnect cancels generation. Success = work stops within N seconds. Reject = orphan load remains. Safety: no private prompts required.

### 2. Exfiltration / isolation fixture catalog

- **Problem / boundary:** Proposed `bwrap` isolation needs tests; unattended runs stay restricted until isolation is verified (Revival v6 §13).
- **Source provides:** Scripted allow/deny paths, dual-stack edges, multi-agent swarm roles, egress arena ideas.
- **Possible use:** Harmless fixtures (dummy secret, loopback sinks). Human reviews false-deny budget.
- **Reject:** Loading unsigned LSM into the daily kernel as a research side effect.
- **Optional experiment:** Baseline = proposed `bwrap` profile. Success = dummy secret + unapproved loopback connect blocked **or** clearly logged; legitimate extract/editor paths work. Reject = false denies on normal paths, or root LSM required.

### 3. Narrow 0.6B CLI only after quality gates (low priority)

- **Problem / boundary:** Tiny classify worker without waking large Ollama weights (PCA locale still applies).
- **Source provides:** Static ELF + `.asmbin` Qwen3-0.6B + upstream parity claims on an English technical prompt.
- **Possible use:** Only if a human names workload + graded FR/EN/PT fixtures. ASC wraps CLI as one Implementation.
- **Alternatives:** Existing Ollama small tags / `llama.cpp` / stock GGUF.
- **Reject if:** Speed-only argument, or FR/PT fixtures fail. **Requires later authorization** — this note does not authorize builds or weight pulls.

### 4. Executable ≠ model; model server ≠ host

Use llm.asm’s extreme size split as **documentation honesty** when writing provider specs. Reject booting the laptop into an llm.asm OS for daily work.

---

## Explicit non-fits

| Component | Fit |
|---|---|
| CPU 0.6B CLI | Possible niche **after** quality gates |
| GPU Ampere / large GGUF bare-metal | **No** on GTX 1050 / stage-1 |
| Bare-metal / zero-app OS | **No** |
| Mini-GPT / Ring −1 | **No** |
| eBPF-Jev as production LSM | **No**; scenario ideas **yes** |
| Replace Ollama with llm.asm | **Not supported** by inspected evidence |

## Open questions

1. Does this CPU expose F16C for the default Phase 01 binary?
2. Clean non-interactive cancel/exit codes for ASC hooks without the `00` HTTP server?
3. Qwen3-0.6B FR/PT on packing-like tasks?
4. Is `CONFIG_BPF_LSM` enabled, and is LSM attach even desirable under project policy?
5. How should ASC name subprocess-CLI vs HTTP OpenAI providers without confusing lifecycle verbs (Revival lean: provider lifecycle on `llm-*`)?

## What was not verified

- No build, boot, weight export, latency, RSS, or FR/EN/PT quality
- No Ollama vs asm-llm head-to-head
- No eBPF load or GPU ioctl path on 1050
- Upstream metrics copied as upstream-reported only

## Short takeaway

**llm.asm** is a strong source of **ideas** (provider cancel/stream checklist; isolation fixtures; executable-vs-weight honesty) and a poor default **dependency**. Phase 01 is a tiny-CLI niche at best after quality gates; GPU/bare-metal/training/kernel phases do not match stage-1; eBPF metrics are not security guarantees.
