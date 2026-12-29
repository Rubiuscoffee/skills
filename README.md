# skills

[![skills.sh](https://skills.sh/b/Rubiuscoffee/skills)](https://skills.sh/Rubiuscoffee/skills)

Autonomous performance engineering skills for AI coding agents — built around **deterministic oracles**, **anti-cheating guardrails**, **adaptive read-only auditing**, and **hardware/bundle floor proofs**.

Compatible with **Claude Code**, **Cursor**, **Codex**, **Antigravity**, **Windsurf**, and **GitHub Copilot** via the [skills.sh](https://skills.sh) ecosystem.

## Quick Install

Install all skills in this repository:

```bash
npx skills add Rubiuscoffee/skills
```

Or install a single skill:

```bash
# Rust performance optimization protocol (Criterion + Floor Proofs)
npx skills add Rubiuscoffee/skills --skill rust-performance-protocol

# Next.js 16 + React 19 performance optimization protocol (Turbopack analyze + Floor Proofs)
npx skills add Rubiuscoffee/skills --skill nextjs-performance-protocol

# Three.js & WebGL/WebGPU performance optimization protocol (renderer.info + Visual Parity + Floor Proofs)
npx skills add Rubiuscoffee/skills --skill threejs-performance-protocol
```

## Why These Skills Exist

Most optimization prompts fail in one of two ways:

1. **Premature satisficing**: Asking an agent to "make this faster" stops after the first obvious tweak.
2. **Reward hacking**: Asking for "100x faster" without guardrails causes agents to weaken benchmarks, skip tests, strip features/validation, or rely on invalid compiler flags.

Every skill in this repository solves both failure modes with four mechanisms:

- **Deterministic Oracles**: Real `--release` `criterion` benchmarks for Rust; native Next.js 16 `next build --analyze` + `next analyze export` (`.jsonl`) for Next.js; production `renderer.info`, frame-time `p50/p95/p99`, TTFF, VRAM leak checks, and desktop/mobile visual parity screenshots for Three.js.
- **Strict Anti-Cheating**: Audits `git diff` on tests, benchmarks, and config files; flags suspicious `> 100x` or $O(1)$ scaling bugs; forbids `-C target-cpu=native` cheating, `next dev` measurements, and placebo memoization.
- **Prove the Floor**: An agent cannot give up early or hallucinate impossibility — it must either hit the target or prove the physical/algorithmic/bundle lower bound using measured data.
- **One Change per Pass + Revert on Regression**: Atomic iterations tracked in a **Tried-and-Rejected Ledger** so agents never oscillate or stack broken refactors.

## Included Skills

| Skill | Target Stack | Deterministic Oracles | Key Guardrails |
| --- | --- | --- | --- |
| [`rust-performance-protocol`](skills/rust-performance-protocol/SKILL.md) | Rust crates & WASM | `criterion --release`, `cargo clippy -D warnings`, differential parity tests | No `benches/`/`tests/` edits, no `unsafe` by default, suspicious `> 100x` audit, no `target-cpu=native` |
| [`nextjs-performance-protocol`](skills/nextjs-performance-protocol/SKILL.md) | Next.js 16, React 19, TypeScript | `next build --analyze`, `next analyze export`, `tsc`, linter | No UI/a11y/validation deletion, no `any`/`@ts-ignore`/`*-disable`, no `next dev` benchmarks |
| [`threejs-performance-protocol`](skills/threejs-performance-protocol/SKILL.md) | Three.js, WebGL & WebGPU | `renderer.info`, TTFF, idle/stress `p50/p95/p99` frame time, leak delta, screenshots | No silent DPR/shadow/material downgrade, zero coplanar Z-fighting, `0` unmount VRAM leaks, production builds only |

## Real-World Run: `rust-performance-protocol`

Measured on a production Rust computer-vision pipeline (image resampling, photometry, and segmentation post-processing) on an Intel Core i5-7360U (2C/4T, x86_64 SSE2), `--release`, **zero `unsafe`**, and an empty `git diff benches/`:

| Benchmark | True Baseline | Final (Isolated) | Delta | Speedup |
| --- | ---: | ---: | ---: | ---: |
| `letterbox_2048x1536_scratch` | `6.1557 ms` | `1.9179 ms` | `-68.8%` | **3.21x** |
| `analyze_photometry_2048x1536` | `435.62 µs` | `164.68 µs` | `-61.8%` | **2.65x** |
| `hierarchical_wbf_v2_60` | `7.1176 µs` | `4.3719 µs` | `-35.9%` | **1.63x** |
| `decode_candidates_v2_21504` | `27.368 µs` | `21.195 µs` | `-17.9%` | **1.29x** |
| `letterbox_640x480_scratch` | `1.7771 ms` | `1.4218 ms` | `-20.0%` | **1.25x** |
| `decode_cropped_mask_geometry` | `89.407 µs` | `77.810 µs` | `-14.5%` | **1.15x** |

### Sample Floor Proof (Why the Agent Stopped)

- **`letterbox_2048x1536_scratch` (`1.9179 ms`)**: `9.44 MB` RGB read + `12.58 MB` NCHW write + `12.58 MB` write-allocate RFO = `34.60 MB` DRAM traffic (`18.04 GB/s` on LPDDR3-2133 ~`18 GB/s`) — **~99% of the safe DRAM RFO floor** (non-temporal `movntps` stores require `unsafe`).
- **`decode_cropped_mask_geometry` (`77.810 µs`)**: `PROTO_PLANE_LEN = 2^18 B` (`256 KiB`) matches the Kaby Lake 16-way L3 way size (`4 MiB / 16`), causing all 32 channels to alias into the same L3 sets and evict to DRAM (`1.30 MB / 77.8 µs = 16.7 GB/s` single-core DRAM floor).
- **End-to-end bound**: Prebuilt C++ ONNX Runtime FP32 inference accounts for `~97%` of wall time; combined Rust pre/post-processing dropped to `< 5 ms` (`< 0.5%` of E2E).

### Sample Tried-and-Rejected Ledger (Reverted on Regression)

| Module | Experiment | Result vs. Prior | Why Rejected |
| --- | --- | ---: | --- |
| `decoder.rs` | Channel-outer 1024-anchor `if v > *acc` | `33.94 µs` (`+31%`) | Signed-zero blocked SSE2 `maxps` auto-vectorization; lost 5x MLP |
| `photometry.rs` | 4x4 `f32` batch + `rayon::join` | `484.9 µs` (`+16.5%`) | Scalar inner unroll + 48 bounds-checked `cvtsi2ss` gathers |
| `mask.rs` | `rayon::join` split on mask moments | `97.02 µs` (`+25%`) | Thread wakeup + L3 alias contention exceeded `77 µs` compute |

**Verification**: `23/23` release tests passed (including 5 new differential/adversarial parity tests), `0` `clippy -D warnings` lints, `0` `unsafe` occurrences, `git diff benches/` empty, and host contention from an external `ffmpeg` process was flagged instead of reporting tainted E2E numbers.

## License

MIT
