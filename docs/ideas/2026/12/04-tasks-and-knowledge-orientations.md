# Tasks and knowledge orientations

- **Status:** idea
- **Date:** 2026-12-04
- **Sources:** [Product README](../../../../app/README.md#2026-revival-15-years-later), [Revival v5 §§1, 4.1 and 6.1](<../../../../data/research/Projet Complexe 2026 Revival (v5) - ASC, Projet Complexe and Projet Complexe ASC.md>), [Revival v6 §§7 and 9](<../../../../data/research/Projet Complexe 2026 Revival (v6) - ASC, Projet Complexe and Projet Complexe ASC.md>) and [UI ideas §§2 and 8](../../../../data/ideas/2026/08/17-ui-design-ideas.md).

The two orientations let a person ask different questions about the same work. In task orientation, they ask what outcome is needed, under which constraints and which action is available. In knowledge orientation, they inspect the evidence, disagreement and gaps that bear on that action. The UI proposal keeps the current coordinate and changes the projection. Its coordinate format and switching rules are open.

| Proposed Projet Complexe concept | Question it helps answer | Boundary to retain |
|---|---|---|
| Task and Requirement | What should happen, and what conditions must an approach satisfy? | A Task can refer to a plan or an action. The Task remains meaningful across tools and hosts. |
| Alternative, Implementation and Environment | Which approach can satisfy the Requirement here? | PCA picks a compatible composition. ASC resolves and executes its entry points. Keep compatibility with the chosen environment explicit. |
| Actor and Completion | Who can decide or act, and what evidence shows the intended outcome? | The host reports an observed result. Projet Complexe interprets that result against the Requirement. |
| KnowledgeGap, Evidence and Claim | What is missing, what evidence did we find, and what can a human accept? | A proposed Claim and an operational trace have separate lifecycles. See the [knowledge model](05-knowledge-model-claims-and-provenance.md). |

The “mutual killswitch” in the product README is a policy about when to shift attention. A missing premise can suspend a Task and focus inquiry on one gap. Sufficient evidence or a spent research budget can end inquiry and return the decision to the Task. This leaves permission to execute, process stopping and target verification with their owning actions. See the [execution note](05-agents-execution-and-control.md).

## A first slice to discuss

Use one public or synthetic document. The Task asks for a specific fact with its page or section as evidence. Start with a prepared extract and lexical search. Inspect a matching passage, or record one concrete gap if the evidence is absent. A user can then accept the supported conclusion or leave it open.

For a later terminal and desktop comparison, invoke the same useful read-only ASC pivot and compare the source reference and outcome in both views. Use an absent or conflicting result as a second case. The task and its evidence should remain recognizable when the view changes, and the interface should preserve uncertainty if the host result cannot be confirmed. The current desktop handler is a placeholder, so this is a proposed acceptance exercise. See the [path forward](05-path-forward.md) and [run outcome draft](../../../specs/run-outcome-display.md).

Before freezing fields, ask which Requirement expressions are needed by this slice, how the same Task refers to a revised Plan or source, and what counts as Completion when a command exits successfully without finding relevant evidence.
