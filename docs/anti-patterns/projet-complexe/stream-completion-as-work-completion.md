---
description: Reporting a host operation as complete when only its progress stream has ended
---

# Treating stream completion as work completion

A desktop client starts an ASC operation and receives progress over a channel or stream. If the channel closes, the client may show success, mark a Task complete, or offer a retry before the host’s disposition is known. Even a valid producer success event may describe only a model turn.

In the isolated November 18 check recorded in Revival v6 §8.4, the AG-UI TypeScript client 1.0.5 resolved its promise after receiving `RUN_STARTED` followed by end of stream, without a terminal event. A UI using promise resolution as its success condition would have displayed a false result. The protocol treats a missing terminal event as truncation. [Revival v6 §8.4](<../../../data/research/Projet Complexe 2026 Revival (v6) - ASC, Projet Complexe and Projet Complexe ASC.md>) · [AG-UI HTTP/SSE](https://docs.ag-ui.com/spec/1.0/basic/transports/http-sse)

Display uncertainty and read the host’s result for the same invocation. If the only available record belongs to a later launch, leave the earlier outcome unknown. Ask separately whether the host-observed result meets the Task requirement. The [run outcome draft](../../specs/run-outcome-display.md) captures these cases for a future desktop trial.
