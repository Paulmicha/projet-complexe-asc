# Path forward

- **Status:** idea
- **Date:** 2026-12-04

Use a small terminal workflow to test the boundaries in the [foundations overview](05-foundations-overview.md). The [readiness register](05-specification-readiness.md) lists what can already be drafted and what evidence would change the order.

1. **Describe one task and evidence fixture.** Projet Complexe defines the question, expected passage, a no-evidence or conflicting-evidence case and the criterion for human acceptance. Start with a prepared public or synthetic extract. Identify the source version and record what would falsify the answer. See [task and knowledge orientations](04-tasks-and-knowledge-orientations.md).
2. **Exercise a lexical baseline at the terminal.** PCA selects the bounded operation and ASC supplies the execution entry point. Verify the named result, passage location, failure handling and environmental constraints. The first run can use a flat-file search and a short local record. Add a comparable case in French, English and Portuguese before inferring multilingual coverage. Decide on indexing or packing from observed misses and cost. See [research and evaluation](05-research-retrieval-and-evaluation.md).
3. **Try one client view over the same operation.** Compare its evidence reference with the terminal result. If a run stops reporting progress, the view carries uncertainty until the host confirms a result for that invocation. Verify whether the existing record can identify it before expanding supervision or selecting AG-UI. See the [run outcome draft](../../../specs/run-outcome-display.md).
4. **Decide what should persist after the trial.** For Projet Complexe, compare a human-reviewed file and replayable decision-event proposal with the alternatives in the [data note](05-data-system-of-record-and-rebuild.md). Try an interrupted write and a rebuild on a synthetic fixture before proposing a storage contract. ASC’s own chat retention and general thread control remain separate upstream questions.

If a baseline undercounts useful passages, compare one retrieval or packing change against the same cases and separate holdouts. Record the failure, changed component, versions, per-case results, time or cost, and human keep/reject decision. Keep source-level relevance separate from passage support and keep unauthorized effects as hard failures. This follows the proposed comparison in [Revival v6 §9.3a](<../../../../data/research/Projet Complexe 2026 Revival (v6) - ASC, Projet Complexe and Projet Complexe ASC.md>).

Infrastructure, provider selection and additional protocols become useful when the trial names a constraint that the small local path cannot meet. The [external tools comparison](04-hyperresearch-dspy-llm-asm-comparison.md) lists components worth revisiting at that point.
