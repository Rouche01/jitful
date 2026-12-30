# jitful — plan & handoff

Living document. Current status, decisions, milestones and how to resume.
Last updated: 2026-12-30 (scaffold + M0 done; M1 next; M5 confirmed in scope).

## What this is

`jitful` is an experimental JavaScript runtime:

- **Engine:** Boa 0.22 (pure Rust, ~95.6% test262, interpreter with inline caches, no JIT).
- **JIT:** a **vendored, patched `cit-js` 0.1.0** (`crates/cit-js`) — Tier-1 copy-and-patch +
  Tier-2 Cranelift, wrapping `boa_engine` 0.22. Vendored from upstream cit-js commit
  `aaff1bc5445be1c6b0c8e943e9b59413ad1f919b` (recorded in `crates/cit-js/.cargo_vcs_info.json`);
  use that sha as the base when diffing our patches or rebasing onto a newer upstream.
- **Host:** our own `crates/jitful` (binary `jitful`) — `console.log`, `readFile`,
  `setTimeout` + event loop, Promises/microtasks (engine-side, host pumps `run_jobs`),
  ES modules (`SimpleModuleLoader`), plus CLI modes.

It grew out of the `research-lab` thread `js-runtime-lab` (Project C). The lab keeps the study
notes, findings and history: `../research-lab/js-runtime-lab/notes/`
(`cit-js-jit-limits.md`, `step3-jit-decision.md`, `results.md`, `study-guide.md`).

**Disclaimer:** not affiliated with boa-dev. `crates/cit-js` is a vendored copy of cit-js 0.1.0
(MIT OR Apache-2.0; license files kept); Boa is Unlicense OR MIT.

## Goal + scorecard

Narrow, honest goal: **a working host + properly-fixed JIT, matching or beating Bun on our
numeric scorecard.** No claims of general-JS-speed parity.

Same machine, whole-process wall time, median of 3 (Bun numbers from the lab's benchmark;
reproduce with `python3 ../research-lab/js-runtime-lab/scratch/bench/run.py --kernel sieve`, same
for `--kernel fib`; per-kernel implementations live next to it under `scratch/bench/{rust,go,js,py}`):

| Metric | jitful | Bun | Verdict |
|---|---:|---:|---|
| startup (`hello`) | **4.9 ms** | 11.0 ms | we win ~2× |
| fib(35), single call (Tier-1 compile + run) | 144.5 ms | 59 ms | Bun ~2.4× faster |
| fib(35), warm Tier-2 steady | **≈ 64.1 ms/call** | 59 ms total (~48 ms compute) | Bun ~1.1–1.3× faster |
| sieve 5M, single call (Tier-1 compile + run) | 0.72–0.93 s | 52 ms (Node) / 25 ms (Bun) | includes compile |
| sieve 5M, warm Tier-2 steady | **31–39 ms/call** | 25 ms | Bun ~1.3–1.6× faster |
| artifact size | **15 MB** | 83 MB (compiled) / system install | we win ~5× |

Reference baselines (lab): plain Boa fib(35) 3.803 s, sieve 5M 1.637 s; Rust 11 ms / Go 15 ms on
sieve; Node 52 ms on sieve; Bun 25 ms on sieve.

## Findings that drive the plan (from the lab)

1. Boa 0.22 is a *slow* interpreter: fib 3.803 s / sieve 1.637 s; startup 4.9 ms, binary 8.7 MB.
2. cit-js is a huge lever when it engages: fib 25.8× (Tier-1), sieve ~42× warm (Tier-2).
3. cit-js coverage limits (all reproduced in `bench/probes/`):
   - `TypedArray.fill()` unsupported → whole function falls back to Boa.
   - Typed-array lengths must be integer-typed — a float from `Math.floor(Math.sqrt(n))` makes it
     decline the function; `| 0` was the workaround.
   - `new TypedArray(len)` capped at **16,384 elements** (`MAX_NEW_ARRAY_LEN`, defined at
     `crates/cit-js/src/jit/ir_lower/mod.rs:188`, used by `lower_new_typed_array_len` in
     `crates/cit-js/src/jit/ir_lower/calls_and_inlining/mod.rs` → `force_i32_narrowing_deopt`).
     Larger lengths compile then bail at runtime. Cap exists by design: no mid-run GC, 2 MiB
     nursery/65,536 live-object ceiling, bounded generated code, fail-closed philosophy.
   - Scripts that call host `NativeFunction`s (`console.log`, `readFile`, `setTimeout`) fall back
     to the interpreter (`fallbacks=1`).
   - ES modules bypass cit-js's JIT wrapper (Boa-only via `Module::parse`/`load_link_evaluate`).
4. Workaround rules used in the current kernels: no `.fill()` (loop init), `| 0` on lengths,
   arrays ≤ 16,384 (segmented sieve). These should disappear as M1/M2/M5 land.

## Architecture

```
crates/jitful/                 host + CLI (binary: jitful)
  src/main.rs                  engine setup, host functions, event loop, modes
  modules-example/             main.mjs / lib.mjs fixtures
crates/cit-js/                 vendored cit-js 0.1.0 (our JIT fixes live here)
bench/
  bench_step1.py, bench_step4.py
  probes/                      one-feature JS probes (+ README index)
  results/                     raw JSON results
docs/                          jit-limits.md, step3-jit-decision.md
```

Key host pieces in `crates/jitful/src/main.rs`:

- `js_log`, `js_read_file`, `js_set_timeout` — native functions registered via Boa
  `NativeFunction` / `ObjectInitializer` / `register_global_builtin_callable`.
- `run_event_loop` — loop: `context.run_jobs()` (microtasks) → earliest due timer → callback →
  repeat. Timer queue is a thread-local `Vec<Timer>`.
- `run_module` — `Source::from_filepath` → `Module::parse` → `load_link_evaluate` → `run_jobs`.
- Engine built with `Context::builder().module_loader(SimpleModuleLoader::new("."))` then
  `BoaJitEngine::from_context(ctx, BoaJitConfig::new().with_tier1_threshold(1).with_tier2_threshold(2))`.
- Stats on stderr: `compiled_functions`, `native_calls`, `tier1`, `tier2`, `fallbacks`.

CLI modes: `hello`, `fib N`, `fib-warm N` (3 calls — reaches Tier-2), `sieve N`,
`sieve-warm N` (6 calls), `eval '<js>'`, `runfile <path.js>`, `module <file.mjs>`
(run `module` from `crates/jitful/` so relative imports resolve).

## Milestones

| # | What | Status | Acceptance |
|---|---|---|---|
| M0 | Measure fib(35) at Tier-2 | **done** — ≈64.1 ms/call (`bench/results/results-m0-fib-tier2.json`) | — |
| M1 | Proper `ToIndex` for typed-array lengths: accept any JS number (truncate toward zero, NaN→0, negative/too large → RangeError/TypeError per spec), runtime guard + bailout on edge cases | **next** | `bench/probes/m1_sqrt_typed.js` goes native **without** `| 0`; probes `m1b/m1c` not needed; semantic tests (`new Uint8Array(1.9)`, `NaN`, `"5"`, `-1`) pass |
| M2 | Lower `TypedArray.prototype.fill` (or fast path) | todo | original loopless sieve (`sieve.fill(1)`) JITs; `crates/jitful` `sieve` mode can drop loop init |
| M3 | Host utilities on our terms: `--allow-read`-style permissions, `writeFile`, `setInterval`, `fetch` via event loop, clean CLI errors (no panics) | todo | permission denied error without flag; async fetch resolves through the loop; tests |
| M4 | Route ES modules through the JIT path (currently Boa-only) | todo | module code shows tier1/tier2 stats / no longer interpreter-only |
| M5 | Large typed arrays beyond 16,384 (runtime allocator/Boa heap, dynamic length guards, deopt) | **todo — in scope** (decided 2026-12-30; the sieve-parity move) | `sieve 5000000` without segmentation matches/beats Bun (~25 ms) and Rust-vs-JS gap narrows |
| M6 | Host-call awareness: don't bail the whole function just because it calls a host `NativeFunction` (stretch) | optional | a function calling `console.log` once still JITs its hot loop |

M1/M2 live in `crates/cit-js/src/jit/ir_lower/` (+ runtime helpers). M3 is pure host work.
M4 is host/wrapper work. M5 touches cit-js's lowering + nursery/allocation assumptions — do it
last and carefully; keep patches small and PR-ready for upstream.

## How to work in this repo

Toolchain on the machine where M0 was measured: `rustc 1.99.1` (released 2026-10-13),
`aarch64-apple-darwin`; minimum is 1.97. Bench scripts need `python3`.

This file is the single source of truth for status, scorecard numbers, limits and roadmap;
`README.md` is the short front page and should link here rather than copy tables.

```bash
cargo build --release -p jitful
./target/release/jitful hello
./target/release/jitful fib 35
./target/release/jitful fib-warm 35
./target/release/jitful sieve-warm 5000000
./target/release/jitful runfile bench/probes/m1_sqrt_typed.js
(cd crates/jitful && ../../target/release/jitful module modules-example/main.mjs)
python3 bench/bench_step1.py      # host modes + kernels
python3 bench/bench_step4.py      # kernels vs plain-Boa baseline
```

- Probes index: `bench/probes/README.md`. One feature per probe; stats on stderr.
- Results go in `bench/results/`; update the scorecard table above when numbers change.
- Keep `crates/cit-js` patches minimal and separate from host changes where possible.

### Tests / check gate

There is no CI yet, so run the gate yourself before calling a change done:

```bash
cargo test -p jitful                         # host crate
cargo test -p cit-js --test acceptance       # public-API invariants, CLI, differential
cargo test -p cit-js --test test262 -- --nocapture   # JIT-vs-interpreter no-regression
```

- `crates/cit-js/tests/` holds 38 integration test files (differential, parity, security,
  stress, tier coverage). `cargo test -p cit-js` runs all of them and is slow — use it before a
  JIT-lowering change, targeted `--test <name>` while iterating.
- `test262` looks for a corpus at `../v8/test/test262/data` (override with `TEST262_DIR`) and
  panics if `TEST262_DIR` is set to a bad path. Without a corpus it runs self-contained
  conformance checks instead, so it is still a valid gate in this checkout.
- Any change that adds or alters an opcode lowering may also need the committed Tier-1 stencils
  under `crates/cit-js/stencils/{x86_64,aarch64}/` regenerated (manifests + `.c` sources; see
  `crates/cit-js/build.rs` and `ops/*.ops` — the build script fails loudly on a malformed op
  table). Tier-2-only changes do not.

## Open decisions / questions

- Project license for our code (currently `MIT OR Apache-2.0` in `crates/jitful/Cargo.toml` — confirm).
- Whether to publish the cit-js fork upstream as PRs, and how to track patches (one branch per fix?).
- Repo remote / CI (not set up yet — maybe a GitHub Actions job that runs probes + bench smoke).
- ~~M5 in scope?~~ **Yes** (decided 2026-12-30): make the JIT handle our sieve properly rather
  than accepting the segmentation workaround. Still open: *which* design — patch cit-js's
  `MAX_NEW_ARRAY_LEN`/nursery handoff vs. implement large arrays as Boa-heap allocations with
  dynamic length guards. Investigate before coding.

## Handoff / resume checklist

1. `git status` — make sure scaffold + M0 are committed (or commit them).
2. Read `README.md`, this file, `docs/jit-limits.md`, `bench/probes/README.md`.
3. Confirm the toolchain: rustc ≥1.97 (cit-js rust-version), macOS arm64 (also builds where
   Cranelift stencils support; x86_64 Linux/macOS fine).
4. Start **M1**: write failing test (probe `m1_sqrt_typed.js` without `| 0`), patch
   `lower_new_typed_array_len` in `crates/cit-js/src/jit/ir_lower/calls_and_inlining/mod.rs`,
   run probes + `bench_step1.py`/`bench_step4.py`, update results.
   Then **M5 is confirmed in scope** — sketch the allocation design (`MAX_NEW_ARRAY_LEN` lift vs.
   Boa-heap handoff) before writing lowering code, since it touches nursery assumptions and the
   deopt story.
5. Keep the lab thread linked: `research-lab/js-runtime-lab/README.md` should point here as
   graduated once the repo has a remote.
