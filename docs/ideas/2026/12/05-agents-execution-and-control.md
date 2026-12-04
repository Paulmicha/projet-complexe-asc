# Agents, execution, and control

- **Status:** idea (foundations focused note)
- **Date:** 2026-12-04
- **Scope:** Harness, threads vs sessions vs model servers, HITL, skills, ASC stubs vs capability, UI adapter. Labels stub ≠ capability.
- **Sources:** [Revival v6 §§2, 4 and 8–10](<../../../../data/research/Projet Complexe 2026 Revival (v6) - ASC, Projet Complexe and Projet Complexe ASC.md>), [research shelves and checkout snapshot](05-source-and-coverage-register.md).

## Evidence discipline

| Label | Meaning here |
|---|---|
| **capability** | Implementation inspected in source. Runtime evidence is recorded separately. |
| **stub** | Empty or placeholder action. Enablement is a separate question. |
| **PROPOSED** | Plan/idea/review without go-ahead |
| **OWNER-INTENT** | Owner-authored project framing or a directly attributable statement |

## Three things called “an agent running” (Revival v6)

1. **Thread** — ASC process record (only this gets ASC YAML today).
2. **Session / chat** — product conversation (Cursor/Codex/…); ASC must not become the transcript DB by default (lean; see chat archive tension).
3. **Model server** — probe/provider; LAN box is a **provider**, not the host.

Refuse a central store that merges the three (`PROPOSED` lean, v6). Status of v6: *not an approval to build*.

## Harness (`REVIEW-REC`)

- Loop stations: triage → gather → pack → call → parse/validate → act → observe; HITL after; `pre_llm` / `post_llm` wrap.
- Host executes; model proposes; allowlisted tools (D22).
- Lethal trifecta as **type rule** on catalogs (D27): private read ∧ untrusted read ∧ outbound write → inadmissible. Remote call = outbound.
- Gates fail closed; `on_hitl` never auto-accepts.
- Multi-agent: not topology-as-ontology; second context when Requirement **or** window forbids (isolate), with traced summary.
- Always-on gateway / messenger-as-host: refused (closability + trifecta + D26).

## Skills and SoT (change over time)

| Era | Claim | Evidence 2026-12-04 |
|---|---|---|
| v5 / early shelf | YAML `able` SoT; optional SKILL.md emit | — |
| 2026-11-09 / v6 | Stage-1 SoT = hand-written `.agents/skills/*/SKILL.md` + Make pivots | [Shared ASC instructions](../../../../AGENTS.asc.md) reference maintained, hand-written skills. |
| Skill **actions** `asc/skill/*.sh` | Proposed install/activate CLI | **0-byte stubs** |

Procedures in `SKILL.md` have their own lifecycle. The planned skill actions would manage installation and activation.

## ASC code and limits

| Surface | Source evidence at the reviewed instance revision |
|---|---|
| Thread and log records | The [thread writer](../../../../asc/thread/thread.inc.sh) keys the record by entry under `data/threads/`. The [log hook](../../../../asc/log/storage.hook.sh) puts new logs under `data/log/`. The distributed `data/thread/` directory name does not describe what the current producer writes. |
| Agent action stubs | The [agent models draft](../../../specs/asc/agent-models.md) documents the unforwarded arguments and empty provider actions. The [ignore list](../../../../.asc_extensions_ignore) disables the extension. |
| Readiness and approval | [The plan draft](../../../specs/asc/agent-plans.md) distinguishes checking whether a named step can start from granting permission. This is a draft contract. |
| Supervisor exit | The [wrapper](../../../../asc/thread/thread.wrap.sh) names `u_thread_supervisor_exit` in its trap. The [thread include](../../../../asc/thread/thread.inc.sh) defines `f_thread_supervisor_exit`. This is a static discrepancy. Verify the effective exit path in the target configuration before relying on it. |

The current entry-keyed record can be replaced by a later invocation. Host liveness checks and authorization need their own evidence. The [thread draft](../../../specs/asc/agent-threads.md) records the known limits.

## Chat pointer vs archive (open)

- v6 / early ideas: pointer + turn result, no transcript copy.
- Mother 2026-11-13 idea: ASC Markdown archive for ASC-handled turns.
- Neither implemented; Revival text not updated. See [contradictions](05-contradictions-and-open-questions.md) §5.

## Routing / inference (`REVIEW-REC`)

- Composed router + cascade on checkable failure; policy refusal → Gap, never bigger model.
- T1 on Pascal GTX 1050: small Q4 interactive; one GPU model; embeddings dominate Wh (derived numbers — date-sensitive).
- Illustrative `pca/router/policy.yml` / refuse-list YAML: **absent** from repo → `PROPOSED`.
- See [04-llm-asm](04-llm-asm-inference-ideas.md) for provider checklist ideas (not adoption).

## Desktop view

- The nested Tauri and Solid app has a workspace shell. Its [registered native handler](../../../../app/src-tauri/src/lib.rs) is `greet`.
- No ASC spawn/IPC product path; no mode switch / hash codec (explicitly out of scope in app changelogs).
- The [first milestone](../../../../app/README.md#first-milestone) is a useful ASC operation shared with the terminal. Revival v6 §8.4 proposes a native-channel comparison with an optional AG-UI projection. A prior isolated SDK check motivates the [run outcome draft](../../../specs/run-outcome-display.md).

## HITL and learning

- HITL is the institution for Claim commit and harness patches (D28); anti-reverse-centaur: batch caps, show catches (`REVIEW-REC`).
- GEPA-shaped harness learning under HITL (D50): one file/round; evals read-only to agents; refuse unattended (`REVIEW-REC` + GEPA abstract `PRIMARY`).
- DSPy as optional worker method: [04-dspy](04-dspy-model-programs.md).

## Open questions

- Enable `agent` extension when? After thread-control gate?
- Accept v6 cheap recommendations (run_id/host/offset; systemd-run trial; thread-stop after cgroup)?
- Reconcile `chat-create` stubs vs `chat-new` design names before coding.

## Local links

- [Overview](05-foundations-overview.md)
- [Ops / boundary](05-operations-privacy-and-infrastructure.md)
- [Retrieval](05-research-retrieval-and-evaluation.md)
- [04-comparison](04-hyperresearch-dspy-llm-asm-comparison.md)
