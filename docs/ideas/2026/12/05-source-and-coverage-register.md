# Source and coverage register

- **Status:** idea and reading record
- **Date:** 2026-12-04
- **Scope:** Source locations and the depth that supports this foundations set. This review re-read the passages identified below. The earlier pass reported broader chapter coverage, but its numbered working notes are unavailable in this checkout.

## Research shelves

The shelf paths are relative to the local mount `/mnt/78D4D83ED4D7FBF6/Nextcloud/AI Reviews`. The number identifies the Markdown chapter within the named folder. Use the chapter and section together, especially when following a decision-register identifier. The combined exports predate some November addenda.

| Folder | Chapters and sections to consult | Depth and use in this review |
|---|---|---|
| `agentic-ai, rag, retrieval, packing, workflow, anonymization` | 00, map and §12 decision register; 10, §§2, 5 and addenda §§23–24; 06, §§15, 17.2a and 31; 01, §§34–35 | Map, headings, selected evaluation and harness passages, cross-checked with Revival v6 §§8.4 and 9.3a. Grounds the [retrieval and evaluation ideas](05-research-retrieval-and-evaluation.md) and [agent boundaries](05-agents-execution-and-control.md). Chapters 02–05 and 07–09 remain topical pointers rather than independently audited conclusions. |
| `data stores, databases, wiki, plain file storage (md, json, yaml)` | 06, §2.1 and §10.1 on the decision log, §2.2 on embeddings, §4 on rebuild, §13.1 on extraction; 01, §23.2; 05, §22 | Read the current-state/history ruling, writer precondition, extraction publication proposal and AG-UI addendum. These are recommendations and a recorded isolated protocol check. See [data and rebuild](05-data-system-of-record-and-rebuild.md). Chapters 02–04 explain the candidate stores, indexes and wiki. |
| `devops, linux, servers, networking, hosting, security, privacy` | 00, map; 06, §§1, 3 and addenda §§14–15; 04, §19 on the trust boundary | Map and selective review. Use for [operational hypotheses](05-operations-privacy-and-infrastructure.md). Host observations and technology pins are dated. Remeasure the relevant environment before acting. |
| Design, ecology and theory | The shelf maps refer to further folders. Use the project materials below for foundations covered here. | No separate synthesis of those shelves is claimed. The ecology/theory notes are relevant to the project regardless of the shelf structure. |

The D-identifiers are useful as finding aids. They do not establish that the owner accepted a design. Where two chapters reuse an identifier, cite the chapter and section as well. See the [open questions](05-contradictions-and-open-questions.md).

## Project material and prior reviews

| Material | Reading depth | What it supports |
|---|---|---|
| [Product README](../../../../app/README.md), [UI ideas](../../../../data/ideas/2026/08/17-ui-design-ideas.md), [local stack](../../../../data/ideas/2026/08/17-local-dev-stack-architecture.md), [desktop boundary](../../../../data/ideas/2026/08/14-proposed-architecture.md) | Product framing, orientations, scope, ownership and terminal/desktop parity passages | [Purpose](05-purpose-and-principles.md) and [task model](04-tasks-and-knowledge-orientations.md). The nested app checkout is needed for links into `app/`; the older architecture notes are available in this repo. |
| [Revival v5](<../../../../data/research/Projet Complexe 2026 Revival (v5) - ASC, Projet Complexe and Projet Complexe ASC.md>) and [Revival v6](<../../../../data/research/Projet Complexe 2026 Revival (v6) - ASC, Projet Complexe and Projet Complexe ASC.md>) | v5 §§0–2, 4 and 6–9 selectively. v6 status, §§0, 2, 4, 8.4, 9.3a, 12.5–12.6 and 14–15 | Project design and dated observations. Cite the editable Markdown and pinpoint the section. Carry the November additions together with their declared limits. |
| [Ecological redirection](<../../../../data/research/ecological-redirection/What is Ecological Redirection.md>), [Michalet study note](<../../../../data/research/ecological-redirection/Paul Michalet - Standing on the Shoulders of Giant Zombies (2021 MA dissertation).md>), [Morin study note](<../../../../data/research/theory/Edgar Morin - La Méthode.md>), [Foucault study note](<../../../../data/research/theory/Michel Foucault - l'Archéologie du Savoir.md>) | Project research and pointers to deeper material. The foundations notes use selected concepts through these notes and Revival. | [Purpose](05-purpose-and-principles.md) and [knowledge model](05-knowledge-model-claims-and-provenance.md). Treat these as readings and project applications. |
| [External tools comparison](04-hyperresearch-dspy-llm-asm-comparison.md) | Existing instance research with recorded upstream revisions | Comparative ideas. Each focused note documents its own evidence limits. |
| November 17 and 18 research chats, “Assess paper against AI notes” and “Review arXiv paper updates” | Retrieved turn conclusions, checked against Revival v6 §§8.4 and 9.3a and data shelf 05 §22 | A bounded, human-reviewed harness comparison and a prior isolated AG-UI check. The proposed live desktop trial is still open. |
| December ASC chats, “Rewrite README.asc guidance” and “Prompt active tree optimization agents” | Retrieved selected turns, then checked current source and relevant revision | Earlier fixture failures and results are historical. The current installer’s inclusion list has changed since the missing-skill install failure. The combined disposable-clone run reached a separate `next_steps` failure. That is a dated result for the tested candidate and environment. |

## What was checked in source

- Instance `83931229`, mother checkout `8116d3bc`, nested desktop `2ae2c04`. The [instance installer](../../../../asc/core/install.sh) shows what it replaces, and [portable ASC guidance](../../../../README.asc.md) explains the intended ownership. Existing shared spec links to mother-only documents can fail in the instance.
- [Thread writer](../../../../asc/thread/thread.inc.sh), [wrapper](../../../../asc/thread/thread.wrap.sh), [log hook](../../../../asc/log/storage.hook.sh) and [thread draft](../../../specs/asc/agent-threads.md) show the current path split and entry-keyed records. The [local extension ignore list](../../../../.asc_extensions_ignore) disables the agent extension by default.
- The mother’s December 3 hook-cache experiment passed its parity checks but lost all ten cold paired comparisons against the baseline. The plan records a production no-go at the inspected revision (`docs/plans/2026/12/02-active-tree-hook-cache-presetting.md`, Wave 3). For Projet Complexe this is an example of checking the whole operation before promoting an optimization. The installed [test archive spec](../../../specs/asc/test-archive.md) describes the SUT-qualified batch paths and the separate interrupted-publication cases.
- [Desktop command registration](../../../../app/src-tauri/src/lib.rs) shows the placeholder command. The [AG-UI HTTP/SSE binding](https://docs.ag-ui.com/spec/1.0/basic/transports/http-sse#no-resumption) and [run lifecycle](https://docs.ag-ui.com/spec/1.0/events/lifecycle) were checked against the local protocol review. This pass used static reads. Earlier fixture results are attributed to that review.

## Where the evidence stops

This audit does not establish current host settings, deployment, hardware performance, corpus quality, or legal obligations. Some book and paper claims are available only through shelf reviews. Treat the shelf's illustrative evaluation counts, topology, version pins, proposed schemas and threshold values as hypotheses until there is an applicable result. Start with the [overview](05-foundations-overview.md) and follow the [readiness register](05-specification-readiness.md) to see which questions can advance.
