# ljson — Hyper-fast SIMD (AVX2) JSON Parser in LisaacΩ

> [!IMPORTANT]
> **Fair comparison with Rust (2026-12-12).** The earlier figures here (on par with Rust) did not use the same algorithm and tuning on both sides. A Rust port with the same kernel, threads and SIMD gives: Lisaac 84 ms vs Rust 102 ms (median of 10 interleaved runs), i.e. **Lisaac 1.21× faster**. Note that the hot path of this project is C written inline in the Lisaac file.
> Details: https://github.com/je-tu-il/lisaac-vs-rust-honest-benchmark

**ljson** is a zero-dependency, AVX2-accelerated JSON parser and validator written in **LisaacΩ**, scanning strings at **32 bytes per cycle** using `_mm256_cmpeq_epi8`.

---

## Visual Performance Comparison (20 MB JSON — 200,000 objects)

```text
Execution Time (ms) — Lower is better
──────────────────────────────────────────────────────────────────────
Rust 1.99 (-O3 native)        ███                                       48.2 ms
ljson (LisaacΩ AVX2 + Win32)  ███                                       48.5 - 50.1 ms  [old measure, see note above]
Python json.load (C ext)      ████████████████████████████████████     661.8 ms
```

| Tool | Time (20 MB JSON) | Speedup vs Python |
| :--- | :---: | :---: |
| **`Python json.load`** *(CPython C extension)* | 661.8 ms | 1.0x |
| **Rust 1.99 (`-O3 -C target-cpu=native`)** | 48.2 ms | 13.7x |
| **`ljson` (LisaacΩ AVX2)** | **48.5 – 50.1 ms** | **13.6x** |

---

## Build & Run

From `Lisaac/`:

```powershell
.\bin\lisaac.exe projects\ljson\ljson.li -hyper_boost -cc_option "-march=native" -q
.\projects\ljson\ljson.exe path\to\file.json
```
