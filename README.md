# Secure Boot Cryptographic Performance Analysis & Optimization

**A performance analysis project evaluating SHA-384 and RSA-PSS verification for Secure Boot, built on Intel's IPP Cryptography (IPPCP) library.**

> ⚠️ **Important note on repo contents:** This repository currently contains the full Intel® Cryptography Primitives Library (IPPCP) source, which is **not my work** — it's Intel's official open-source library, included here as the target of my analysis. My own contribution is the benchmarking methodology, performance measurements, and optimization evaluation described below. See [Attribution](#attribution) for the original library.

---

## Project Context

This project was completed as a minor project problem statement provided by **Honeywell**, undertaken as part of the **ISEA (Information Security Education and Awareness) bootcamp, Government of India**. The problem statement asked: *how can cryptographic verification during Secure Boot be optimized on modern Intel hardware, and where are the actual bottlenecks in the boot flow?*

Rather than implementing SHA-384/RSA-PSS from scratch, I was provided Intel's IPPCP reference implementation (which already includes SHA-NI hardware-accelerated hashing) and tasked with **profiling, analyzing, and optimizing** its use in a Secure Boot verification flow.

## What I Actually Did

- Profiled SHA-384 hashing and RSA-PSS signature verification performance using **RDTSC cycle-level measurement**, isolating exactly where cryptographic verification time is spent during boot
- Identified that **SHA-384 hashing accounts for roughly 80% of total cryptographic boot latency**, with RSA-PSS verification contributing the remaining ~20% — meaning optimization effort should focus on hashing, not signature verification
- Measured a **2.77x throughput gain (reaching 1388 MB/s)** from IPPCP's built-in SHA-NI hardware acceleration compared to software-only execution paths
- Evaluated **15 distinct boot-flow optimization techniques** (RSA context caching, software prefetching, double buffering, compiler-level optimizations, cache-line alignment, OS priority/affinity tuning, and more) to determine which were genuinely effective versus which added overhead without benefit
- Found that **RSA context caching gave a reliable +2.4% improvement** with no downside, while **software prefetching and double buffering degraded performance by up to 11.7%** in this CPU-bound workload — a result that contradicts naive intuition about these optimizations, and is arguably the most interesting finding of the project
- Concluded that in a CPU-bound (not I/O-bound) verification path, techniques designed to hide I/O latency actively hurt performance by adding overhead without addressing the actual bottleneck

## Key Takeaway

> While many optimization techniques exist on paper, only a handful provide real, measurable benefit for Secure Boot verification on this hardware. The most effective approach observed was simple: let SHA-NI hardware acceleration handle the dominant hashing workload, and add RSA context caching — more complex optimizations frequently added overhead exceeding their benefit.

## Methodology

- **Measurement:** RDTSC (Read Time-Stamp Counter) cycle counting for high-precision, low-overhead timing of cryptographic operations
- **Baseline:** Intel IPPCP reference implementation, exercising both SHA-NI hardware-accelerated and software-only code paths
- **Evaluation approach:** Each of the 15 optimization techniques was measured independently against the baseline to isolate its individual effect, rather than assuming compounding benefits from stacking optimizations together

## Repository Structure

```
├── sources/, include/, doc/, examples/   <- Intel IPPCP library (unmodified, see Attribution)
├── analysis/                             <- My benchmarking scripts and test harness (add here)
├── results/                              <- Raw RDTSC measurement data / logs (add here)
└── report/                               <- Full write-up of methodology and findings (add here)
```

*(If you're viewing this and the `analysis/`, `results/`, or `report/` folders aren't populated yet — that's the cleanup in progress. The library folders above are Intel's, included as the analysis target, not authored by me.)*

## Attribution

This project analyzes and optimizes usage of the **Intel® Cryptography Primitives Library (IPPCP)**, Intel's official open-source cryptography library. The library itself is not my work.

- Original repository: [github.com/intel/ipp-crypto](https://github.com/intel/ipp-crypto)
- License: Apache License 2.0 (see `LICENSE` in the library source)

## Tech Stack

C, Intel IPP Cryptography (IPPCP), AVX2/SHA-NI hardware instructions, RDTSC profiling
