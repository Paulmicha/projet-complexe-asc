---
status: draft
---

# Run outcome display

This instance scope covers the first Projet Complexe desktop trial of one read-only ASC operation. The host supplies execution status and any verified result. The desktop displays these observations. The trial can use a native Tauri channel, with an optional AG-UI projection. See [Revival v6 §8.4](<../../data/research/Projet Complexe 2026 Revival (v6) - ASC, Projet Complexe and Projet Complexe ASC.md>) and the [task example](../ideas/2026/12/04-tasks-and-knowledge-orientations.md).

## Proposed contract

- Associate progress and any outcome with the invocation the user started. A provider session ID identifies conversation state. An ASC action name identifies an entry point. Neither alone identifies a specific launch.
- Treat a dropped stream as an unknown outcome pending an authorized status or result read. Update the display when host evidence can be tied to the same invocation. Keep the outcome unknown while that correlation is unavailable.
- Display a process exit, a tool or protocol outcome, and a verified task result according to what each establishes. A verified result for the trial includes the source version and passage reference. A stop request remains pending until its disposition is confirmed by the host.
- Preserve partial output with its status. A reconnect reads status. Starting the operation again is a separate user action.

| Trial case | Expected observation |
|---|---|
| The terminal and desktop read the same successful result | Both identify the same source version and passage. |
| Progress ends before a terminal result arrives | The desktop shows an unknown outcome. Confirmed host evidence may update it later. |
| A second launch replaces the action-keyed status record | The first launch remains unknown unless another source can identify its outcome. |
| The command exits cleanly without evidence for the question | The process may be reported as successful. The task still displays missing evidence. |
| Stop request sent, no host confirmation yet | The UI shows a pending request and leaves the outcome unconfirmed. If a stop path is unavailable, leave this acceptance case open. |

## Evidence and open dependency

The current [Tauri handler](../../app/src-tauri/src/lib.rs) registers a placeholder. The [ASC thread writer](../../asc/thread/thread.inc.sh) stores one record per entry point. The trial needs a result or status reference scoped to its invocation, or a demonstrated single-invocation fixture that cannot accidentally read a later result. Identifier format, retention and stop semantics are open. See [the stream completion anti-pattern](../anti-patterns/projet-complexe/stream-completion-as-work-completion.md).
