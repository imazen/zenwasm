# Dispatch & Size Benchmarks — `zenwasm` (2026-11-23)

- **Host / CPU:** `r5600g` (AMD Ryzen 5 5600G, Zen 3), single-thread execution pinned to CPU 4 (`taskset -c 4`, `nice -n 19`, `--release`, no `-C target-cpu=native`)
- **Tool:** `zenbench 0.1.11` (`Iterate`, 30 rounds), `strip` + `size`

## Changes Measured
1. Workspace `[profile.release]` (`lto = true`, `codegen-units = 1`, `strip = true`) in root `Cargo.toml`.
2. Stack `[Val; 8]` fast path for params & results (`n_params <= 8 && n_res <= 8`) in `zenwasm-abi/src/lib.rs` (`zenwasm_call`), eliminating 2 heap `Vec<Val>` allocations per FFI call while preserving arbitrary-arity `Vec<Val>` fallback.
3. Private `ModuleHandle::call_func_1` stack single-result helper in `zenwasm-api/src/lib.rs` used by `WasmCodec::{probe, decode}`.

## BEFORE vs AFTER

### Shared Library Size (`target/release/libzenwasm_abi.so`)

| Metric | BEFORE | AFTER | Delta |
|---|---:|---:|---:|
| Unstripped `.so` | `14,566,320 B` | `9,461,720 B` | `-5,104,600 B` (`-35.0%`) |
| Stripped `.so` | `10,620,040 B` | `9,461,720 B` | **`-1,158,320 B` (`-10.9%`)** |
| ELF `.text` | `10,389,824 B` | `9,339,541 B` | `-1,050,283 B` (`-10.1%`) |

### FFI Call Overhead (`cargo bench -p zenwasm-api --bench call_overhead`)

| Benchmark | BEFORE (mean ±mad) | AFTER (mean ±mad) | Speedup |
|---|---:|---:|---:|
| `zenwasm_call/call_func/add2` | `302 ±11 ns` (`3.31 Mops/s`) | `231 ±7 ns` (`4.33 Mops/s`) | **`1.31x` (`-23.5%`)** |
| `zenwasm_call/call_func/sum8` | `534 ±23 ns` (`1.87 Mops/s`) | `333 ±14 ns` (`3.01 Mops/s`) | **`1.60x` (`-37.6%`)** |
| `zenwasm_call/dealloc_typed` | `27 ±0 ns` (`37.3 Mops/s`) | `17 ±1 ns` (`59.2 Mops/s`) | **`1.59x` (`-37.0%`)** |
