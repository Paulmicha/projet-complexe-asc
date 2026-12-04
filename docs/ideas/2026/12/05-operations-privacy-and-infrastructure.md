# Operations, privacy, and infrastructure

- **Status:** idea (foundations focused note)
- **Date:** 2026-12-04
- **Scope:** Places (laptop / lan / dedi), expose-nothing networking, secrets, backups/drills, LLM boundary, modest hardware. Configs in shelves are **`PROPOSED`** unless runtime-verified.
- **Sources:** [Topology, security, operations and boundary reviews](05-source-and-coverage-register.md#research-shelves) and [Revival v6 §13](<../../../../data/research/Projet Complexe 2026 Revival (v6) - ASC, Projet Complexe and Projet Complexe ASC.md>).

## Evidence vs proposal

Devops shelf files end with “Nothing in this file was applied.” Recon facts dated **2026-09-03** may be stale. Live re-measure before treating remediations as current incidents.

## What runs where (`REVIEW-REC` / D59)

| Place | Role for PC |
|---|---|
| **Laptop** | Authoritative SoR + derived stores + Tauri + T1 Ollama + workers |
| **LAN box** | Stateless T2 inference (weights only); buy-nothing until acceptance tests |
| **dedi-2025** | Utility: bare git remotes, restic target, Syncthing/photos, bounded batch — **never** second brain / interactive inference / Meilisearch replica |

“The authoritative copy is where the human is” (D59 proposed). Immich/Nextcloud on dedi are **other** family infra; Nextcloud is not PC transport (synthesis ruling).

Places use `place:` / P1–P2–P3 — **not** folder-1 S/M/L contract letters (D60).

## Networking (`REVIEW-REC` — D61–D63)

- Governing rule: **nothing of the brain is public**.
- Hand WireGuard mesh; Tailscale refused for brain (coordination server / region terms); Headscale fallback with written trigger.
- Tunnel identifies the **machine**; service authenticates the **caller** (D62).
- nftables own table; Compose binds loopback; worker `internal: true` + egress allowlist (trifecta).
- After change: public surface ideally 80/443 + WG only (recon claimed broader exposure in 2026-09 — **UNKNOWN** today).

## Secrets and host (`REVIEW-REC` — D64, D72)

- One secrets primitive: age + SOPS + KSOPS; Sealed Secrets refused for rebuild-from-laptop story.
- Boundary hooks / redaction keys laptop-only; dedi holds ciphertext at most.
- FDE before first client corpus (D72); TPM auto-unlock refused.
- Supply chain: digests + Renovate; skills as code; agents must not edit harness paths.

The shelf records dated observations about secret handling. Establish current state separately before planning remediation.

## Backups and observability (`REVIEW-REC` — D67–D69)

- restic; four repos by retention; 3-2-1 per class; dedi disks ≠ copy 3.
- Drills are the proof: boundary restore; bare-laptop; bare-dedi (needs Git+SOPS first).
- Observability = questions first; Gatus + ntfy; Prometheus parked; Loki/SIEM refused on household scale.
- Velero refused for this topology (hostPath / no CSI).

## LLM boundary

This is a proposed policy drawn from the boundary chapter in the [source register](05-source-and-coverage-register.md#research-shelves).

- Failure classes: leak, injection-acting, vendor retention, publish disclosure, supply compromise.
- Doctrine: **structural** not detective; no prompt-level defense is reliable alone.
- Redaction levels L0–L3 by tier; secrets = **refusal**, not redaction; mapping stays local.
- In negative cases, require zero unauthorized host actions and zero transmissions of protected data. In positive controls, verify that permitted actions and permitted requests still work.
- Traces are personal data: hashes/counts by default.
- See [agents](05-agents-execution-and-control.md) for catalog/HITL; [04-llm-asm](04-llm-asm-inference-ideas.md) for isolation fixture ideas.

## Modest hardware / energy

- Environment assumptions (date-sensitive): Debian 13 laptop i7-8750H, 32 GB, GTX 1050 4 GB Pascal; dedi Start-1-L for services.
- T1: 1.5B–4B Q4 interactive; 7B on 1050 wrong spend; one GPU model at a time.
- `nvidia-smi power.draw` measured N/A on this GPU (2026-09) → calibrated `wh_method` (D44 amended).
- Embeddings may dominate monthly Wh vs chat (`REVIEW-REC`).

## Data rights and retention

The shelf proposes scoped export and deletion. The current checkout has no verified product path for either. A prototype can check that deletion reaches derived indexes and cached copies. Applicable roles, retention periods and transfer rules depend on the corpus and deployment and require their own review.

## ASC instance ops ownership

- Upgrade replaces shared package trees; preserve Makefile / `.gitignore` / `.asc_extensions_ignore` with `*.asc-upstream-copy`.
- `asc_core_sync.sh` is a **stub** — do not document as working bidirectional sync ([contradictions](05-contradictions-and-open-questions.md) §6).
- Instance gitignore diverges from upstream-copy (e.g. `/app` vs `/site`; frozen-test allowlist).

## Implementation evidence (2026-12-04)

- No instance-owned Compose stack for this design was identified. A host model process alone does not establish a project integration.
- Refuse-list / router YAML paths from reviews: **absent**.
- Nested app binary built 2026-08; no mesh/`pca/mesh.yml` on disk.

## Open questions

- Refresh only the host facts needed for a concrete deployment or restoration decision. Check the deployed versions and exposure at that time.
- Tiiny / lan-box delivery and H1–H9 tests.
- First closability drill worth scheduling without full PC stack (Ollama stop + extract path; Illich).

## Local links

- [Purpose](05-purpose-and-principles.md)
- [Agents](05-agents-execution-and-control.md)
- [Data](05-data-system-of-record-and-rebuild.md)
- [Path forward](05-path-forward.md)
