# jitful

An experimental JavaScript runtime: **Boa 0.22** (pure-Rust JS engine) + a patched **cit-js**
(multi-tier JIT: copy-and-patch Tier-1, Cranelift Tier-2) + our own **first-class host**
(`console.log`, `readFile`, `setTimeout` + event loop, ES modules, …).

> **Not affiliated with boa-dev.** `crates/cit-js` is a vendored copy of cit-js 0.1.0
> (MIT OR Apache-2.0) used as the base for JIT fixes; Boa is Unlicense OR MIT. Upstream
> license files are kept in `crates/cit-js/`.

Grew out of the `research-lab` `js-runtime-lab` thread (Project C). The study notes, findings
and measurements stay there; this repo is where the code lives now.

**Status, roadmap and handoff guide: [PLAN.md](PLAN.md).**

## Goal + scorecard

Make the host and the JIT properly usable — and see how close we can get to Bun on a narrow,
honest scorecard (same machine, whole-process wall time, median):

| Metric | jitful (current) | Bun | Status |
|---|---:|---:|---|
| startup (`hello`) | **4.9 ms** | 11.0 ms | we win ~2× |
| fib(35) | 0.142–0.188 s single (Tier-1) · **≈64 ms/call warm (Tier-2)** | 0.059 s | single ~2.4× behind; warm ≈1.1–1.3× behind Bun (compute vs total) |
| sieve 5M (warm) | 31–39 ms | 25 ms | Bun ~1.3–1.6× faster |
| artifact size | **15 MB** | 83 MB (compiled) | we win ~5× |

"Match or beat Bun on the numeric scorecard" — **no general-JS-speed claims**: JIT coverage
ends at pure numeric functions today (host calls fall back to the interpreter, modules bypass
the JIT). Raw data: `bench/results/`. Status, limits and roadmap are maintained in
[PLAN.md](PLAN.md) — this section is a summary of it.

## Layout

```
crates/jitful/        the host + CLI (binary: jitful)
crates/cit-js/        vendored cit-js 0.1.0 — our JIT fixes live here
bench/                benchmark scripts, probes, raw result JSONs
docs/                 jit-limits.md, step3-jit-decision.md
```

## Quick start

```bash
cargo build --release -p jitful

./target/release/jitful hello
./target/release/jitful fib 35
./target/release/jitful sieve 5000000        # single call (includes first-call JIT compile)
./target/release/jitful sieve-warm 5000000   # ×6 — steady Tier-2 ≈ 31 ms/call
./target/release/jitful eval 'console.log("hi")'
./target/release/jitful runfile bench/probes/m1_sqrt_typed.js
cd crates/jitful && ../../target/release/jitful module modules-example/main.mjs
```

Stats go to stderr: `compiled_functions`, `native_calls`, `tier1`, `tier2`, `fallbacks`.

## Roadmap

**M0 done, M1 next.** Milestones, acceptance criteria, open decisions and the resume checklist
live in [PLAN.md](PLAN.md#milestones) — don't duplicate them here.

Details of the current JIT limits and why they exist: [docs/jit-limits.md](docs/jit-limits.md).
The path that led to cit-js: [docs/step3-jit-decision.md](docs/step3-jit-decision.md).
