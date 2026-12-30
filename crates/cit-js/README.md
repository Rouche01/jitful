# cit-js

Multi-tier native and WebAssembly 2.0 (`v128` SIMD128) JIT compiler for the [Boa JavaScript engine](https://github.com/boa-dev/boa) (`boa_engine`), built on [`cit`](https://crates.io/crates/cit) and Cranelift.

Targets 64-bit `x86_64`, `aarch64`, `riscv64`, and `s390x` across Linux, macOS, Windows (`msvc`/`gnu`), Android, FreeBSD, OpenBSD/NetBSD/DragonFly, and illumos/Solaris (Tier 1 copy-and-patch stencils on Unix `x86_64`/`aarch64`; ABI-safe Tier 2 Cranelift on all supported OSes and CPUs, including Windows), plus **`wasm32-unknown-unknown`** (live Tier 2 WebAssembly 2.0 + `v128` SIMD128 JIT via `cit::wasm::JS_HOST_BRIDGE_ESM`) and **`wasm32-wasip1`** (automatic Boa Tier 0 fallback when no dynamic Wasm compiler is installed). Requires Rust 1.97 or newer.

## Overview

`cit-js` is a **Boa JIT**, not a standalone JavaScript engine replacement. It embeds directly around `boa_engine::Context` via `BoaJitEngine` so full ES2024+ compatibility (`async`/`await`, `Promise`, `Proxy`, `Map`/`Set`, `RegExp`, `JSON`, `using`, classes, and custom Rust `NativeFunction`s) stays backed by Boa while hot functions and scripts compile to native machine code or dynamic WebAssembly 2.0 + `v128` SIMD128 modules:

- **Tier 0 (Boa Interpreter)**: Standard `boa_engine` execution for cold scripts, full ECMAScript built-ins, and exact fail-closed fallback on any deoptimization bailout.
- **Tier 1 (`X86_64CnpBackend` / `AArch64CnpBackend`)**: Copy-and-patch baseline compiler using pre-verified per-opcode stencils for low-latency native startup.
- **Tier 2 (`CraneliftBackend` on 64-bit native / `WasmBackend` on `wasm32`)**: Optimizing SSA compiler with Scalar Replacement of Aggregates (`sra`, `sra_phi`), 2-level constant and triangular loop-nest unrolling (`opt::loops::unroll`), Loop-Invariant Code Motion and load-store promotion (`licm`), dominator-tree Scoped Value Numbering (`cse`), self and mutual tail-call fusion (`tco`), polymorphic inline caches, IEEE-754-exact `F64X2`/`I32X4` SIMD (`simd_opt` on native; structured `br_table`-free CFG + `v128` `f64x2`/`i32x4` elementwise & `i32x4` reduction SIMD in `WasmBackend` on `wasm32`), L1 `DirectMappedCache` + byte-budgeted BLAKE3 `CompileCache`, and unconditional 20-pass pure-Rust interval overflow/bounds discharge (plus optional runtime-`dlopen` Z3 SMT fallback via the `smt` feature). On `wasm32-unknown-unknown` in Node.js v24.22.1 (V8), `WasmBackend` compiles hot loops, recursive multi-value `CallDirect` callees, dense arrays, polymorphic PIC objects, and `v128` `Float64Array`/`Int32Array` loops live inside V8 (`129x–329x` faster than Boa-in-Wasm in steady state on a 50,000-iteration loop, `0.072–0.277 ms/run` vs. `23.64–35.81 ms/run`, cold compile `2.23–4.67 ms`).
- **`BoaJitEngine` (`engine`)**: Drop-in `boa_engine::Context` embedding layer supporting both whole-script fast-path execution and selective per-function Tier-1/Tier-2 JIT inside arbitrary ES2024+ scripts with transactional shadow-copy marshaling and exact Boa fallback.
- **JS Mutator JIT (`jit::mutator_jit`, feature `lua-mutator`)**: Compiles standalone JavaScript buffer transforms (`function mutate(buf, max_size) { ... }`) to relocation-free Cranelift machine code.

All emitted code is published through `cit` W^X slabs and `MemfdExecAllocator` with guard pages (where OS-supported) and forward-edge `CodePointerTable` checks.

## Native JIT Coverage & Known Limitations

`cit-js` preserves full `boa_engine` ECMAScript compatibility by failing closed to Tier 0 (Boa interpreter) on any unsupported syntax or runtime guard miss. Know what runs natively vs. on Boa before benchmarking or embedding:

- **Compiled natively in Tier 1 / Tier 2**: `i32`/`f64` arithmetic & bitwise ops, comparisons, `if`/`else`, `for`/`while`/`do..while`, `switch` (`===`), labeled `break`/`continue`, `&&`/`||`/`??`/`?.`, destructuring & default params, direct & recursive functions (with self & mutual TCO), object literals & static shapes (up to 8-way PIC), fixed-size arrays & `new Array(n)` (`0 <= n <= 16,384`), literal `Array.prototype.{forEach,map,filter,reduce}`, all 9 numeric TypedArrays (`Int8Array`/`Uint8Array`/`Uint8ClampedArray`/`Int16Array`/`Uint16Array`/`Int32Array`/`Uint32Array`/`Float32Array`/`Float64Array`), general `I32X4` SIMD sum/dot-product reductions, `Math.{abs,sqrt,imul,clz32,fround,sign,hypot,floor,ceil,round,trunc,min,max}` plus 21 transcendental functions (`sin`, `cos`, `tan`, `asin`, `acos`, `atan`, `atan2`, `sinh`, `cosh`, `tanh`, `asinh`, `acosh`, `atanh`, `log`, `log2`, `log10`, `log1p`, `exp`, `expm1`, `cbrt`, `pow`), `Number.{isNaN,isFinite,isInteger,isSafeInteger}`, and constant-folded string equality/length.
- **Delegates to Boa Tier 0 interpreter (not natively JIT-compiled)**: escaping closures & mutable captured upvalues, `class` constructors/inheritance/`super`/`#private`, `try`/`catch`/`finally`/`throw`, `async`/`await` & `Promise`, generators (`function*`/`yield`), dynamic string concatenation & `String.prototype.*`, `RegExp`, `Map`/`Set`/`WeakMap`/`WeakSet`, `BigInt`, `Symbol`, `Proxy`/`Reflect`, `JSON`, `Date`, `DataView`, dynamic `obj[key]` string indexing, and `Array.prototype.{push,pop,sort,slice,splice}`.
- **Runtime boundaries**: No On-Stack Replacement (OSR) for single-run hot loops, no mid-execution GC (fixed `2 MiB` nursery + `65,536` live-object ceiling before bailing to Boa), and deoptimization replays the unit on Boa from the start.
- **`BoaJitEngine` selective JIT criteria**: Accelerates pure top-level `function` declarations with `<= 6` primitive, dense numeric array, or supported TypedArray parameters (using zero-copy borrowing for read-only and statically bailout-free mutable TypedArrays, and reusable thread-local scratch / transactional copy-back otherwise) that do not invoke Boa closures or host `NativeFunction`s.
- **About the 20-workload suite**: `benches/js_suite/01_matrix_mul.js` .. `20_json_serialization.js` are closed-world numeric/object/loop micro-kernels designed to stress Tier-2 optimization passes (SRA, LICM, CSE, TCO, PICs, SIMD) rather than full-spec JS applications (many files simulate algorithms like async queues, iterators, or regex scans using plain arrays/objects). Workloads outside the native subset execute at Boa's interpreter speed.

## Installation

```toml
[dependencies]
# Lean JavaScript JIT (`constant-blinding` enabled; zero Lua or Z3 dependency by default):
cit-js = "0.1"

# Optional: add runtime-dlopen Z3 (`smt`) or standalone JS/Lua byte-buffer mutators (`lua-mutator`):
# cit-js = { version = "0.1", features = ["smt", "lua-mutator"] }
```

## Getting Started

### Embedding `BoaJitEngine` (Full ECMAScript + Per-Function Selective JIT)

```rust
use cit_js::{BoaJitConfig, BoaJitEngine};

let mut engine = BoaJitEngine::with_config(
    BoaJitConfig::new().with_tier1_threshold(1).with_tier2_threshold(2),
);
engine.set_global("scale", 1_i32).unwrap();

// Full ES2024+ features (`Map`, `JSON.stringify`) run on `boa_engine::Context`
// while hot top-level functions (`dot`) promote automatically to native Tier 2:
let out = engine.eval_string(r#"
    function dot(a, b) {
        let sum = 0;
        for (let i = 0; i < a.length; i++) sum += a[i] * b[i];
        return sum;
    }
    const cache = new Map();
    for (let k = 1; k <= 4; k++) {
        cache.set(k, dot([k, k + 1, k + 2], [2, 3, 4]) * scale);
    }
    JSON.stringify([...cache.values()])
"#).unwrap();
assert_eq!(out, "[20,29,38,47]");
assert!(engine.stats().per_fn_tier2_calls > 0);
```

### Whole-Script `TieringRuntime` Execution

```rust
use cit_js::differential::run_jit_with;
use cit_js::jit::tiering::TieringRuntime;

let rt = TieringRuntime::new(1, 2);
let src = r#"
    function sum_squares(n) {
        var total = 0;
        for (var i = 1; i <= n; i = i + 1) {
            total = total + i * i;
        }
        return total;
    }
    sum_squares(100)
"#;

for _ in 0..4 {
    let _warmup = run_jit_with(&rt, src);
}
let (_res, deopted, _tier) = run_jit_with(&rt, src);
assert!(!deopted);
```

### JavaScript Byte-Buffer Mutators

```rust
# #[cfg(feature = "lua-mutator")]
# {
use cit_js::jit::mutator_jit::compile_js_mutator;

let mutator = compile_js_mutator(r#"
    function mutate(buf, max_size) {
        if (buf.length < 4) return buf;
        for (let i = 0; i < 4; i++) {
            buf[i] = (buf[i] ^ 0x5a) & 0xff;
        }
        return buf;
    }
"#).unwrap();

let mut data = b"test".to_vec();
let mut seed = 1_u64;
mutator.mutate_vec_in_place(&mut data, 1024, &mut seed, 50_000, &[]).unwrap();
assert_eq!(data, [b't' ^ 0x5a, b'e' ^ 0x5a, b's' ^ 0x5a, b't' ^ 0x5a]);
# }
```

## Benchmarks

Measured on `x86_64` Linux (Intel Xeon @ 2.60 GHz, `opt-level = 3`, `codegen-units = 1`, Node.js `v24.22.1`, upstream `boa_engine 0.22`):

### Honest Cross-Engine & WebAssembly Suite (`just bench-honest-js`)

Runtime-opaque arguments, fair warmup (V8 60 calls, persistent pre-parsed Boa `Context`), median of 5 timed batches, bit-for-bit verified outputs across every engine:

| Workload                 | Mode   |  Boa Native | `cit-js` Native | Node.js V8 |  Boa (Wasm) | `cit-js` (Wasm) | Wasm vs. Boa | Wasm / Native |
| :----------------------- | :----- | ----------: | --------------: | ---------: | ----------: | --------------: | -----------: | ------------: |
| `sum_xor_loop` (n=50k)   | T2     |   `7.90 ms` |       `77.4 µs` | `137.1 µs` |  `23.78 ms` |      `105.3 µs` |       `226x` |       `1.36x` |
| `fib_rec` (n=26)         | T2     | `124.41 ms` |       `1.34 ms` |  `2.03 ms` | `318.25 ms` |       `1.74 ms` |       `183x` |       `1.30x` |
| `sieve_primes` (n=10k)   | T2     |  `10.74 ms` |       `70.1 µs` |  `88.0 µs` |  `31.04 ms` |       `89.8 µs` |       `346x` |       `1.28x` |
| `mandelbrot_f64` (64x64) | T2     |  `19.21 ms` |      `689.3 µs` | `530.1 µs` |  `83.49 ms` |      `544.0 µs` |       `153x` |       `0.79x` |
| `quicksort_i32` (n=1.5k) | T2     |   `6.58 ms` |      `175.0 µs` | `181.9 µs` |  `19.30 ms` |      `229.2 µs` |      `84.2x` |       `1.31x` |
| `saxpy_f64_simd` (4,096) | T2     |   `1.84 ms` |       `2.68 µs` |  `14.4 µs` |   `4.33 ms` |       `4.81 µs` |       `899x` |       `1.80x` |
| `dot_i32_simd` (4,096)   | T2     |   `1.31 ms` |       `1.84 µs` |  `22.9 µs` |   `3.71 ms` |       `5.05 µs` |       `735x` |       `2.75x` |
| `mixed_es2024_fallback`  | Boa-T0 |   `1.98 ms` |       `1.85 ms` |  `55.4 µs` |   `4.60 ms` |       `4.82 ms` |      `0.96x` |       `2.60x` |

- **Native Tier-2 geomean (`7` JIT-eligible workloads)**: **`133.1x`** faster than upstream Boa, **`2.10x`** vs. warm Node.js V8 (`dot_i32_simd` **`12.5x`**, `saxpy_f64_simd` **`5.37x`**, `sum_xor_loop` **`1.77x`**, `fib_rec` **`1.51x`**, `sieve_primes` **`1.26x`**, `quicksort_i32` **`1.04x`**).
- **Wasm Tier-2 geomean (`7` JIT-eligible workloads)**: **`275.9x`** faster than Boa-in-Wasm (`899x` on `saxpy_f64_simd`, `735x` on `dot_i32_simd`); Wasm `cit-js` ran at **`1.42x`** of native `x86_64` `cit-js`.
- **Honest fallback (`mixed_es2024_fallback`)**: `Map`/`String`/`JSON`-heavy code stays cleanly on Boa Tier 0 (`1.07x` native / `0.96x` Wasm vs. raw Boa).

### Criterion & 20-Workload Kernel Suite

- **Criterion steady-state `i32_hot_loop_exec` (30,000 iterations)**: Tier 1 copy-and-patch `131.1 µs`, Tier 2 Cranelift `23.96 µs` (`5.47x` Tier 2 over Tier 1), `tier2_simd_loops/i32x4_1024` `4.63 µs`, `cross_runtime_compile_cache/shared_blake3_cache_hit` `41.7 ns` (`29.5 µs` fresh-runtime 30k-iter execution hit), and `js_mutator_jit` `82.8 ns` warm cache hit / `157.6 ns` 4 KiB buffer mutation.
- **20-workload JavaScript suite (`benches/js_suite/01_matrix_mul.js` .. `20_json_serialization.js`)**: `20/20` compiled and executed natively in Tier 2 (`0` deopts, `20/20` exact differential matches against Boa, `20/20` wins against Node.js V8), `441.9 µs` total steady-state JIT time vs. `282.4 ms` Boa interpreter (`540.2x` geometric mean / `974.6x` arithmetic mean speedup) and `1,014.4 µs` warm V8 (`2.41x` geometric mean ratio, `2.30x` `ΣV8 / ΣJIT`).

Representative workloads from `run_benchmark_suite`:

| Workload                     |  Boa Interp | Cold Compile | `cit-js` (T2) | Node.js (V8) |  vs. Boa |  vs. V8 |
| :--------------------------- | ----------: | -----------: | ------------: | -----------: | -------: | ------: |
| `01_matrix_mul.js`           | `24,198 µs` |   `17.51 ms` |    `10.49 µs` |   `41.88 µs` | `2,306x` | `3.99x` |
| `02_mandelbrot.js`           |  `6,659 µs` |    `5.74 ms` |    `67.51 µs` |  `146.49 µs` |    `99x` | `2.17x` |
| `03_nbody.js`                | `36,855 µs` |   `21.95 ms` |    `21.61 µs` |   `41.23 µs` | `1,705x` | `1.91x` |
| `05_quicksort.js`            | `80,429 µs` |   `11.77 ms` |    `28.02 µs` |   `96.29 µs` | `2,871x` | `3.44x` |
| `11_functional_pipeline.js`  |  `8,243 µs` |    `8.00 ms` |    `12.74 µs` |   `84.23 µs` |   `647x` | `6.61x` |
| `12_closures_memoize.js`     | `30,673 µs` |   `11.80 ms` |     `9.90 µs` |   `50.12 µs` | `3,099x` | `5.06x` |
| `15_generators_iterators.js` |  `8,004 µs` |    `4.01 ms` |     `6.47 µs` |   `32.13 µs` | `1,237x` | `4.96x` |
| `19_typed_arrays_dsp.js`     | `22,006 µs` |   `14.87 ms` |    `34.88 µs` |   `98.85 µs` |   `631x` | `2.83x` |

## CLI and Benchmark Commands

```bash
# Evaluate a JS file or expression through the CLI
cargo run --release -p cit-js --bin cit-js -- -e "1 + 2 * 3"

# Run Criterion micro-benchmarks
cargo bench -p cit-js --bench jit_bench

# Run the full 20-workload JS benchmark suite against Boa and Node.js
cargo run --release -p cit-js --features dev-bins --bin run_benchmark_suite

# Run CPT, NaN-boxing, JS Tier-2, and Lua Tier-A micro-benchmarks
cargo run --release -p cit-js --features dev-bins,lua-mutator --bin profile_bench

# Inspect SSA IR lowering and Tier-2 Cranelift emission
cargo run --release -p cit-js --features dev-bins --bin debug_lowering -- crates/cit-js/benches/js_suite/01_matrix_mul.js
```

## Cargo Features

- `constant-blinding` (default): XOR-blinds user-supplied immediate constants in Tier 1 stencils using per-process OS entropy. By default `cit-js` pulls zero Lua or Z3 dependencies.
- `smt`: Enables the optional runtime-`dlopen` `libz3` SMT verification fallback. The 20-pass pure-Rust interval verifier (bounds-check elimination, overflow discharge, packed stack arrays, and SIMD) runs unconditionally even without `smt`.
- `lua-mutator`: Enables the optional `cit-lua` dependency, `cit_js::lua` re-export, and `jit::mutator_jit` byte-buffer mutator compiler.
- `slh`: Emits architectural speculative load hardening after array bounds checks.
- `dev-bins`: Enables developer benchmark, diagnostic, and differential fuzzing binaries (`run_benchmark_suite`, `profile_bench`, `debug_lowering`, `debug_fuzzer_step`, `fuzz_daemon`, `libafl_spec_fuzzer`, `state_of_the_art_fuzzer`).

## License

Dual-licensed under [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE), at your option.
