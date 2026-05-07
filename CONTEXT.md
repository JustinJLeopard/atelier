# Public Capture Context

> Working accumulation surface for the eventual public release of the harness.
> Slug TBD. Sessions doing related work funnel notes here. By the time phase 2
> formally begins, this doc should be half-populated.

**Started:** 2026-05-06
**Owner:** Justin Leopard
**Status:** Phase 0 — accumulation only. No structure imposed yet.
**Rename target:** `naasi` | `harness` | `the-harness` | `substrate` | TBD

---

## Phases (forecast)

1. Naming + scaffold + accumulation surface (← we are here)
2. Component inventory — what actually makes up the system
3. Role-by-role usage docs — how each agent surface is meant to be worked with
4. Install bootstrapping — deps, models, services, configs
5. One-line install && run
6. Public release

---

## Accumulating notes

### Confirmed components (incomplete; fills in over time)

- Local LLM serving: Lemonade (Windows-side, llamacpp-rocm b1231 for gfx1151)
- Routing: LiteLLM
- Continuous-mode local agent: Lem (Python, systemd, ~/.lem state)
- Memory store: claude-flow memory (~/.swarm/memory.db, vector + key-value)
- Hydration patterns layer: regex → semantic (v3 active, v4 contemplated)
- Dispatch tooling: cdx, af-do, cowork-bridge MCP
- Notification: BurntToast (Windows toasts) via cowork-notify
- Public-facing artifact: harness-pulse (live operational dashboard) + delegateandorchestrate.com/pulse

### Confirmed agent surfaces (six total)

- Lem — continuous local watcher
- Cloud orchestrator (Cowork-equivalent)
- Local execution worker (Codex CLI-equivalent)
- Annotated reviewer surface (Codex App-equivalent, browser-based annotation)
- Peer CLI orchestrator (Claude Code CLI-equivalent)
- Subagent layer (af-do equivalent — role-typed task dispatcher)

> Public version naming: capability-led (above) rather than vendor-led, per
> white-label posture. Vendor-specific instructions can live in a private
> install-helper layer.

### Postures/principles already pinned

- TRUTH-OVER-PERFORMANCE — probe before claiming, surface mismatches honestly
- OWNERSHIP-DEFAULT — decide, execute, report; don't ask permission by default
- WHITE-LABEL — sole principal in public artifacts; no AI vendor names externally
- CONFIDENCE-SIGNAL — 0.00–1.00 reading in every consequential response
- SACRED RULE — designated original bytes require proposal+plan+e2e-test+approval

### Architecture stratification (from harness-pulse work)

Four layers, one direction:
- Observation (Lem)
- Rendering (the page, or any artifact that reads structured ticks)
- Design vision (multimodal review loop)
- Direction (operator)

### Style (from harness-pulse work)

- Operator's Notebook aesthetic: warm cream paper, serif lede, ALL-CAPS mono marginalia, olive-moss accent used three times max, tabular numerals, dashed dividers
- Light-mode default (cream paper); dark-mode aware
- No chart junk, no theming framework, just looking hard

---

## Open questions for future sessions

- Final slug + repo name
- License (MIT? Apache 2.0? Custom?)
- Whether the install bootstrapping targets one platform first (Windows + WSL2 likely) or platform-agnostic from day one
- How to handle proprietary model dependencies in the public install path
- Whether the harness-pulse artifact ships in the public repo as a reference implementation, or sits separately

---

*Last updated: 2026-05-06.*
