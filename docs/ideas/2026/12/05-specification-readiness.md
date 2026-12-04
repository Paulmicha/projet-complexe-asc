# Specification readiness

- **Status:** idea
- **Date:** 2026-12-04

A draft is useful when the actor, boundary, observable result and unresolved dependencies can be stated concretely. The [documentation convention](../../../specs/asc/documentation.md#status-and-authority) distinguishes reviewing that contract from authorizing execution.

| Candidate | State and owner | Next evidence or decision |
|---|---|---|
| Desktop run outcome | [Draft](../../../specs/run-outcome-display.md), Projet Complexe desktop with PCA/ASC input | Exercise one read-only pivot and show that terminal and desktop reference the same outcome. Demonstrate behavior after a dropped stream and a replacement record. Identity and stop semantics remain open. |
| Task, Requirement, Completion | [Exploratory](04-tasks-and-knowledge-orientations.md), Projet Complexe | Use a real example that distinguishes an exit code from evidence satisfying a Requirement. Decide what is portable across environments. |
| Source and citation references | Candidate to draft after the first corpus fixture, Projet Complexe and PCA | Choose a source/version locator and exercise exact quote, supporting passage, stale source and no evidence. Include French, English and Portuguese. See [research and evaluation](05-research-retrieval-and-evaluation.md). |
| Lexical search and packing | Exploratory, PCA | Compare a flat-file baseline with one candidate using known passages and held-out cases. Introduce an engine or serving tokenizer when a specific measurement calls for it. |
| Claim promotion and canonical storage | Open decision, Projet Complexe | Decide authority for current content and history. Exercise a review, supersession, retry after interrupted publication and rebuild. See [data and rebuild](05-data-system-of-record-and-rebuild.md). |
| Provider routing, redaction and access | Exploratory, PCA | Define allowed data and destinations for the selected task. Collect one prohibited and one legitimate case. Defer the tier catalogue, redact-and-map store and hardware policy until the target is clear. |
| Thread identity, chat retention and plan readiness | ASC upstream drafts | Verify the installed producers and consult [thread](../../../specs/asc/agent-threads.md), [chat](../../../specs/asc/agent-chats.md) and [plan](../../../specs/asc/agent-plans.md) drafts. A new isolated check answers a narrower question than a complete agent run. |
| Trace and rebuild contracts | Exploratory, Projet Complexe and ASC for their respective records | Capture a short trace needed to explain one actual result. Use measured replay and retention needs to decide about a richer schema, a ledger or restore cadence. |

The reviewed AG-UI example supports an instance [anti-pattern about stream completion](../../../anti-patterns/projet-complexe/stream-completion-as-work-completion.md). The existing [upstream-synced edits record](../../../anti-patterns/general/upstream_synced_edits.md) already covers where shared guidance belongs. Other candidates, such as mistaking a literature review register for approval or a filename inventory for working functionality, stay in the [open questions](05-contradictions-and-open-questions.md) until there is a concrete need for separate guidance.

Continue with the [path forward](05-path-forward.md).
