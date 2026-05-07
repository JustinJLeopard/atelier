# atelier

> A local agentic-engineering workshop, captured as a public reference.
>
> Six named agents — Lem, Iain, Hex, Guin, Otto, Mura — coordinated by one operator.
> Built on AMD Ryzen AI XDNA NPU + Radeon iGPU on a single workstation.
> Public over time.

This repo is the slow capture of how that workshop is built. It is not a turn-key install today.
It is an accumulation surface — a working document that compounds across sessions until it can
plausibly be reproduced by a stranger with similar hardware and a weekend.

The starting state is in [`CONTEXT.md`](./CONTEXT.md). It has structure, a phase plan, and a
component inventory in progress.

---

## Why atelier

A studio. A workshop. A place where craft is practiced and finished work is made visible. The
agentic-system-as-atelier framing matters because the harness is not a product — it is a place
where real engineering happens, and atelier carries that without leaning on industry vocabulary.

Naming alternatives considered: substrate (philosophical, in-vocabulary), ensemble (six-agent
roster), the-harness (literal), forge (action-feel). Atelier won on craft-signal.

---

## Six agents

| name | role |
|---|---|
| Lem | continuous local watcher (ticks every ~30s, structured surfaces) |
| Iain | cloud-side orchestrator (strategy, design, conversational) |
| Hex | local execution worker (gets things done) |
| Guin | annotated reviewer (line-level red-line on rendered artifacts) |
| Otto | peer CLI orchestrator (backup hand) |
| Mura | subagent dispatcher (role-typed task fan-out) |

The operator is Justin Leopard. That is not a role; that is the person.

---

## Phase plan

This is a multi-month accumulation. Phases:

1. **P1** — naming + scaffold + accumulation surface (we are here)
2. **P2** — component inventory: what makes up the system, formalized from `CONTEXT.md`
3. **P3** — role-by-role usage docs: one per agent
4. **P4** — install bootstrapping (deps, models, services, configs)
5. **P5** — one-line install + run
6. **P6** — public release when reproducible

---

## Status today

Started 2026-05-06 EOD. Initial scaffold draws from a substantial day of v2 NPU adoption +
public portfolio work. See `CONTEXT.md` for what is already known about the system.

Public artifacts already shipped that this repo will eventually point to:

- delegateandorchestrate.com/pulse — live operational dashboard (the harness-pulse artifact)
- delegateandorchestrate.com/pulse/philosophy — four-layer architecture essay
- delegateandorchestrate.com/blog/what-lem-sees — Notes #03
- github.com/JustinJLeopard/iain — artifact pattern reference implementation
- github.com/JustinJLeopard/justai-design-system — Operator Notebook brand bible

---

## License

MIT. See [`LICENSE`](./LICENSE).

---

*— Justin Leopard. Built in the harness, captured slowly.*
