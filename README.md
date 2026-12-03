# <img src="https://raw.githubusercontent.com/imazen/zenwasm/main/assets/icon.svg" width="32" height="32" align="absmiddle" alt=""> zenwasm

<!-- crates.io:skip-start -->
[![CI](https://img.shields.io/github/actions/workflow/status/imazen/zenwasm/ci.yml?branch=main&style=flat-square&label=CI)](https://github.com/imazen/zenwasm/actions/workflows/ci.yml)
[![Plugin MSRV](https://img.shields.io/badge/plugin%20MSRV-1.95-52525b?style=flat-square)](https://github.com/imazen/zenwasm/blob/main/zenwasm-abi/Cargo.toml)
<!-- crates.io:skip-end -->

<a href="#license--support">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://www.imazen.io/badges/zenwasm-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://www.imazen.io/badges/zenwasm-light.svg">
    <img alt="Imazen-Supported zenwasm spec plate" src="https://www.imazen.io/badges/zenwasm.svg">
  </picture>
</a>

zenwasm runs sandboxed WASM modules — compiled C/C++ codecs, image filters, anything untrusted — from a Rust host **without linking [wasmtime](https://wasmtime.dev/) into your application binary**. wasmtime lives behind a `cdylib` plugin you load at runtime; your app depends only on a small host loader (`libloading` + `thiserror`). Reads out of WASM linear memory are zero-copy. The shared-types crate is `no_std` + `#![forbid(unsafe_code)]`; the host loader and plugin confine `unsafe` to the FFI boundary.

## Quick start

```toml
[dependencies]
zenwasm-api = "0.1.0"   # host loader — no wasmtime in your dependency tree
```

Build `zenwasm-abi` into a plugin (`libzenwasm_abi.so` / `.dll` / `.dylib`) and ship it next to your binary, then load it and run a module:

```rust
use zenwasm_api::{WasmRuntime, WasmCodec};

// Load the plugin once at startup. wasmtime lives inside the cdylib, not your app.
let runtime = WasmRuntime::load("libzenwasm_abi.so")?;

// Load a sandboxed module — e.g. a codec compiled from C with -msimd128.
let wasm = std::fs::read("heic_decoder.wasm")?;
let module = runtime.load_module(&wasm)?;

// Decode through the codec convenience wrapper.
let codec = WasmCodec::new(module);
let info = codec.probe(&heic_bytes)?;                  // ImageInfo { width, height, channels, .. }
let (pixels, w, h, channels) = codec.decode(&heic_bytes)?;
```

The loader checks the plugin's `ABI_VERSION` on `load()` and refuses a mismatched one, so a stale `.so` fails loudly instead of corrupting memory.

For a custom module ABI, drop to the low-level path — one host→WASM copy on the way in, zero-copy on the way out:

```rust
let module = runtime.load_module(&wasm)?;
let in_off = module.write_bytes(&input)?;                    // the only copy: host → WASM memory
let out = module.call_func("filter_process", &[in_off as i64, w as i64, h as i64, 4], 1)?;
let out_off = out[0] as u32;
let pixels: &[u8] = module.memory_slice(out_off, out_len)?;  // zero-copy read from WASM memory
```

## Why

[wasmtime](https://wasmtime.dev/) is a solid way to sandbox untrusted C/C++ (codecs, user-submitted filters), but it adds several megabytes to whatever links it. If your application already has a plugin architecture, you don't want that weight compiled into the main binary.

zenwasm puts wasmtime behind a `cdylib`. Your application links only `zenwasm-api` (just `libloading` + `thiserror`); the wasmtime-bearing plugin is loaded at runtime via `dlopen`. The boundary is a small, versioned C ABI — the host checks `ABI_VERSION` on load and refuses a mismatched plugin.

The output path is **zero-copy**: the host gets a direct pointer into WASM linear memory via `memory_slice()`, so decoded pixels are read in place. The only copy is the input write (host buffer → WASM memory), which is unavoidable.

```
Write:   1 memcpy   (host → WASM linear memory)
Compute: 0 copies   (the module works in its own memory)
Read:    0 copies   (host reads in place via memory_base + offset)
```

> **Lifetime note:** a zero-copy slice borrows the module and is valid only until
> the next `alloc`, `write_bytes`, `call_func`, or drop — any of which may grow and
> relocate WASM memory. Copy it out (`.to_vec()`) if you need to keep the data.

## Crates

| Crate | Type | Role |
|-------|------|------|
| [`zenwasm-api`](https://crates.io/crates/zenwasm-api) | lib | **Host loader — depend on this.** `libloading` + `thiserror`, no wasmtime. |
| [`zenwasm-abi`](https://crates.io/crates/zenwasm-abi) | `cdylib` | **The plugin.** Wraps wasmtime behind a C ABI; build and ship the `.so` / `.dll` / `.dylib`. |
| [`zenwasm-types`](https://crates.io/crates/zenwasm-types) | lib (`no_std`) | Shared `#[repr(C)]` types + WASM export-name conventions. `#![forbid(unsafe_code)]`. |

All three are versioned together (currently `0.1.0`). The plugin uses Wasmtime 48.

## WASM module convention

A module the plugin can host must export a small allocator so the host can place input bytes:

- `wasm_alloc(size: u32) -> u32` — allocate in WASM linear memory
- `wasm_dealloc(offset: u32, size: u32)` — free an allocation
- `abi_version() -> u32` — *optional*; if present, it's checked against the host's `ABI_VERSION`

On top of that, codec modules export `codec_probe`, `codec_decode`, and `codec_encode`; filter modules export `filter_process`. The exact signatures and the shared `#[repr(C)]` structs (`ImageInfo`, `WasmBuffer`, `DecodeOutput`, `EncodeOutput`, `ErrorCode`) live in [`zenwasm-types`](https://github.com/imazen/zenwasm/blob/main/zenwasm-types/src/lib.rs) — mirror them in your C header.

Compile image-processing modules with SIMD128:

```sh
clang --target=wasm32-wasi -O3 -msimd128 -o codec.wasm codec.c
```

## Building

```sh
cargo build --release
```

produces `target/release/libzenwasm_abi.so` (the plugin to ship) and makes `zenwasm-api` available to downstream crates. Building the plugin requires Rust 1.95. The host loader and shared types require Rust 1.91.

## Binary sizes

Approximate, release build, stripped:

| Artifact | Size |
|----------|------|
| `libzenwasm_abi.so` (wasmtime inside) | ~10 MB |
| Host application (with `zenwasm-api` only) | ~350 KB |
| Typical `.wasm` module | ~1 MB |

wasmtime's footprint is paid once, in a plugin loaded on demand, instead of being compiled into every build of your application.

## License & Support
Dual-licensed: [AGPL-3.0](https://github.com/imazen/zenwasm/blob/main/LICENSE-AGPL3) or [commercial](https://github.com/imazen/zenwasm/blob/main/LICENSE-COMMERCIAL).

I've maintained and developed open-source image server software — and the 40+
library ecosystem it depends on — full-time since 2011. Fifteen years of
continual maintenance, backwards compatibility, support, and the (very rare)
security patch. That kind of stability requires sustainable funding, and
dual-licensing is how we make it work without venture capital or rug-pulls.
Support sustainable and secure software; swap patch tuesday for patch leap-year.

[Our open-source products](https://www.imazen.io/open-source)

**Your options:**

- **Startup license** — $1 if your company has under $1M revenue and fewer
  than 5 employees. [Get a key →](https://www.imazen.io/pricing)
- **Commercial subscription** — Governed by the Imazen Site-wide Subscription
  License v1.1 or later. Apache 2.0-like terms, no source-sharing requirement.
  Sliding scale by company size.
  [Pricing & 60-day free trial →](https://www.imazen.io/pricing)
- **AGPL v3** — Free and open. Share your source if you distribute.

See [LICENSE-COMMERCIAL](https://github.com/imazen/zenwasm/blob/main/LICENSE-COMMERCIAL) for details.

## Part of the Imazen Ecosystem

| | |
|:--|:--|
| **Codecs** ¹ | [zenjpeg] · [zenpng] · [zenwebp] · [zengif] · [zenavif] · [zenjxl] · [zenjxl-decoder] · [jxl-encoder] · [zenbitmaps] · [zentiff] · [ultrahdr] |
| Internals & compression | [rav1d-safe] · [zenavif-parse] · [zenavif-serialize] · [zenav1-svt] · [zenflate] · [zenzstd] · [zenhash] |
| Processing & color | [zenresize] · [zenquant] · [zenblend] · [zenfilters] · [zensally] · [zentone] · [zenpixels] · [zenpixels-convert] · [linear-srgb] · [garb] · [zenyuv] · [lcms] |
| Pipeline, metrics & ML | [zenpipe] · [zencodec] · [zencodecs] · [zenlayout] · [zennode] · **zenwasm** · [zensim] · [zensim-regress] · [fast-ssim2] · [butteraugli] · [zenanalyze] · [zenpredict] · [zenpicker] · [zenanalyze-api] · [imazen-26] |
| Rust foundations | [archmage] · [magetypes] · [magemath] · [enough] · [how-far] · [how-far-really] · [whereat] · [zenbench] · [winarm-cpufeatures] · [cargo-copter] · [cargo-read] |
| Products & catalog | [Imageflow] ([.NET][imageflow-dotnet] · [Node][imageflow-node] · [Go][imageflow-go]) · [Imageflow Server] · [ImageResizer] (C#) · [All 80+ crates & support tiers](https://www.imazen.io/open-source) · [All Products Pack](https://www.imazen.io/pricing) |

<sub>¹ 100% safe, pure-Rust codecs</sub>

[Imazen Open Source](https://www.imazen.io/open-source) · [All Products Pack ($1+)](https://www.imazen.io/pricing) · [@imazen](https://github.com/imazen) · [@lilith](https://github.com/lilith) · [lib.rs/~lilith](https://lib.rs/~lilith)

[zenjpeg]: https://github.com/imazen/zenjpeg
[zenpng]: https://github.com/imazen/zenpng
[zenwebp]: https://github.com/imazen/zenwebp
[zengif]: https://github.com/imazen/zengif
[zenavif]: https://github.com/imazen/zenavif
[zenjxl]: https://github.com/imazen/zenjxl
[zenjxl-decoder]: https://github.com/imazen/zenjxl-decoder
[jxl-encoder]: https://github.com/imazen/jxl-encoder
[zenbitmaps]: https://github.com/imazen/zenbitmaps
[zentiff]: https://github.com/imazen/zenextras
[ultrahdr]: https://github.com/imazen/ultrahdr
[rav1d-safe]: https://github.com/imazen/rav1d-safe
[zenavif-parse]: https://github.com/imazen/zenavif
[zenavif-serialize]: https://github.com/imazen/zenavif
[zenav1-svt]: https://github.com/imazen/zenav1-svt
[zenflate]: https://github.com/imazen/zenflate
[zenzstd]: https://github.com/imazen/zenzstd
[zenhash]: https://github.com/imazen/zenhash
[zenresize]: https://github.com/imazen/zenresize
[zenquant]: https://github.com/imazen/zenquant
[zenblend]: https://github.com/imazen/zenblend
[zenfilters]: https://github.com/imazen/zenpipe
[zensally]: https://github.com/imazen/zensally
[zentone]: https://github.com/imazen/zentone
[zenpixels]: https://github.com/imazen/zenpixels
[zenpixels-convert]: https://github.com/imazen/zenpixels
[linear-srgb]: https://github.com/imazen/linear-srgb
[garb]: https://github.com/imazen/garb
[zenyuv]: https://github.com/imazen/zenjpeg
[lcms]: https://github.com/imazen/lcms
[zenpipe]: https://github.com/imazen/zenpipe
[zencodec]: https://github.com/imazen/zencodec
[zencodecs]: https://github.com/imazen/zenpipe
[zenlayout]: https://github.com/imazen/zenpipe
[zennode]: https://github.com/imazen/zennode
[zensim]: https://github.com/imazen/zensim
[zensim-regress]: https://github.com/imazen/zensim
[fast-ssim2]: https://github.com/imazen/fast-ssim2
[butteraugli]: https://github.com/imazen/butteraugli
[zenanalyze]: https://github.com/imazen/zenanalyze
[zenpredict]: https://github.com/imazen/zenanalyze
[zenpicker]: https://github.com/imazen/zenanalyze
[zenanalyze-api]: https://github.com/imazen/zenanalyze
[imazen-26]: https://github.com/imazen/imazen-26
[archmage]: https://github.com/imazen/archmage
[magetypes]: https://github.com/imazen/archmage
[magemath]: https://github.com/imazen/archmage
[enough]: https://github.com/imazen/enough
[how-far]: https://github.com/imazen/how-far
[how-far-really]: https://github.com/imazen/how-far
[whereat]: https://github.com/lilith/whereat
[zenbench]: https://github.com/imazen/zenbench
[winarm-cpufeatures]: https://github.com/imazen/winarm-cpufeatures
[cargo-copter]: https://github.com/imazen/cargo-copter
[cargo-read]: https://github.com/imazen/cargo-read
[Imageflow]: https://github.com/imazen/imageflow
[Imageflow Server]: https://github.com/imazen/imageflow-dotnet-server
[ImageResizer]: https://github.com/imazen/resizer
[imageflow-dotnet]: https://github.com/imazen/imageflow-dotnet
[imageflow-node]: https://github.com/imazen/imageflow-node
[imageflow-go]: https://github.com/imazen/imageflow-go
