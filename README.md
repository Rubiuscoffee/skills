# perf-skills

[![skills.sh](https://skills.sh/b/Rubiuscoffee/perf-skills)](https://skills.sh/Rubiuscoffee/perf-skills)

Autonomous performance engineering skills for AI coding agents — built around **deterministic oracles**, **anti-cheating guardrails**, **adaptive read-only auditing**, and **hardware/bundle floor proofs**.

Compatible with **Claude Code**, **Cursor**, **Codex**, **Antigravity**, **Windsurf**, and **GitHub Copilot** via the [skills.sh](https://skills.sh) ecosystem.

## Quick Install

Install all skills in this repository:

```bash
npx skills add Rubiuscoffee/perf-skills
```

Or install a single skill:

```bash
# Rust performance optimization protocol (Criterion + Floor Proofs)
npx skills add Rubiuscoffee/perf-skills --skill rust-performance-protocol

# Next.js 16 + React 19 performance optimization protocol (Turbopack analyze + Floor Proofs)
npx skills add Rubiuscoffee/perf-skills --skill nextjs-performance-protocol
```

## Why These Skills Exist

Most optimization prompts fail in one of two ways:

1. **Premature satisficing**: Asking an agent to "make this faster" stops after the first obvious tweak.
2. **Reward hacking**: Asking for "100x faster" without guardrails causes agents to weaken benchmarks, skip tests, strip features/validation, or rely on invalid compiler flags.

Every skill in `perf-skills` solves both failure modes with four mechanisms:

- **Deterministic Oracles**: Real `--release` `criterion` benchmarks for Rust; native Next.js 16 `next build --analyze` + `next analyze export` (`.jsonl`) for Next.js.
- **Strict Anti-Cheating**: Audits `git diff` on tests, benchmarks, and config files; flags suspicious `> 100x` or $O(1)$ scaling bugs; forbids `-C target-cpu=native` cheating, `next dev` measurements, and placebo memoization.
- **Prove the Floor**: An agent cannot give up early or hallucinate impossibility — it must either hit the target or prove the physical/algorithmic/bundle lower bound using measured data.
- **One Change per Pass + Revert on Regression**: Atomic iterations tracked in a **Tried-and-Rejected Ledger** so agents never oscillate or stack broken refactors.

## Included Skills

| Skill | Target Stack | Deterministic Oracles | Key Guardrails |
| --- | --- | --- | --- |
| [`rust-performance-protocol`](skills/rust-performance-protocol/SKILL.md) | Rust crates & WASM | `criterion --release`, `cargo clippy -D warnings`, differential parity tests | No `benches/`/`tests/` edits, no `unsafe` by default, suspicious `> 100x` audit, no `target-cpu=native` |
| [`nextjs-performance-protocol`](skills/nextjs-performance-protocol/SKILL.md) | Next.js 16, React 19, TypeScript | `next build --analyze`, `next analyze export`, `tsc`, linter | No UI/a11y/validation deletion, no `any`/`@ts-ignore`/`*-disable`, no `next dev` benchmarks |

## License

MIT
