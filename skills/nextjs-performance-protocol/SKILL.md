---
name: nextjs-performance-protocol
description: >
  Autonomous Next.js 16 + React 19 + TypeScript performance optimization
  protocol (nextop) with native Turbopack bundle analysis (next build --analyze
  and next analyze export), strict anti-cheating guardrails, zero type-escape
  enforcement, bundle/waterfall floor proofs, and adaptive read-only auditing.
  Use when asked to optimize a Next.js app, shrink client JS bundles, eliminate
  async waterfalls, audit RSC boundaries, or enforce strict TypeScript quality.
  Do NOT trigger on simple syntax questions or trivial edits.
---

# Next.js 16 + React 19 + TypeScript Optimization Protocol (`nextop`)

Follow these rules strictly when optimizing, auditing, or refactoring Next.js + TypeScript repositories.

## 1. Core Principles, Type Safety & Module Boundaries

- **No Premature Satisficing (Prove the Floor)**:
  - Deliver strictly typed code free of network/render waterfalls, with minimal client JS and full Next.js 16 + React 19 compliance.
  - Do not stop after cosmetic tweaks or add unrequested bloat. Stop only when every gate passes **and** remaining bottlenecks hit a proven floor (irreducible framework/library JS bytes from bundle analysis, minimum DB/network RTT, static/cached route, zero waterfalls).
- **Zero Suppression Comments or Unsafe Type Escapes**:
  - Do not add `eslint-disable*`, `oxlint-disable*`, `biome-ignore`, `@ts-ignore`, `@ts-expect-error`, or `@ts-nocheck`.
  - Do not use `any`, non-null assertions (`x!`), angle-bracket casts (`<Foo>x`), `{}` as a type, or boxed primitives (`String`/`Number`/`Boolean`). Use `unknown` + type guards or schema validation (e.g., `zod`).
  - Do not cast object literals (`{...} as Foo`); annotate `const foo: Foo = {...}`. Reserve double casts (`x as unknown as Foo`) strictly for unavoidable FFI/library gaps with an invariant comment.
- **Never Weaken Config Files**:
  - Do not set `typescript.ignoreBuildErrors: true`, disable `strict: true`, or relax rules/ignores in `.oxlintrc.json`, `eslint.config.*`, `biome.json`, or `tsconfig.json`.
- **Module Limits (`<= 300` SLoC) & Clean Boundaries**:
  - Keep every `.ts`/`.tsx` file `<= 300` executable SLoC; split bloated files into sub-components, `hooks/`, or `lib/`. Keep functions `<= 4` params (use an options object if more).
  - Use named exports (`export default` only for Next.js conventions: `page.tsx`, `layout.tsx`, `loading.tsx`, `error.tsx`, `not-found.tsx`, `global-error.tsx`, `proxy.ts`, `next.config.ts`).
  - Do not create barrel `index.ts` re-exports (`export * from ...`); import directly from leaf modules to preserve tree-shaking and fast compilation.
  - Use `import type` / `export type`, `readonly` on unmutated array props, `catch (err: unknown)` narrowed with `err instanceof Error`, and `throw new Error(...)` (never raw strings; never empty `catch` without a justifying comment).
  - **Hygiene**: Never leave commented-out code, debug `console.log`, temp scripts, or untracked report files.
- **Bug Guards (JS/TS)**:
  - **Number Parsing (`Number('')` Trap)**: Never use `+str` or unvalidated `parseInt`/`parseFloat`; verify `str.trim().length > 0`, then `Number(str)` + `Number.isFinite()`.
  - **No Disguised Generics**: Never write `fetchJson<T>(): Promise<T>` without runtime validation.
  - **Footguns**: Wrap optional-arg callbacks (`items.map((x) => parse(x))`, never `items.map(parseInt)`). Never coerce numeric enums (`if (myEnum)` fails on `0`). Avoid `for..in` (use `Object.keys()` / `Object.entries()`). Include `default:` in `switch`. Match spreads (`[...(cond ? items : [])]`, `{...(cond ? obj : {})}`).

## 2. Next.js 16, React 19 & Semantic HTML/CSS

- **Read Local Docs First**: Check `node_modules/next/dist/docs/` before using version-specific Next.js APIs.
- **Async Request APIs**: Always `await` `params`, `searchParams`, `cookies()`, `headers()`, and `draftMode()` (or unwrap with `use()` in Client Components).
- **`proxy.ts` over `middleware.ts`** (Next.js 16+): Use `proxy.ts` (`export function proxy(request: NextRequest)`) with a strict `config.matcher` excluding `_next/static`, `_next/image`, and public assets.
- **Server Security (`server-only`)**: Guard DB, storage, and secret modules with `import 'server-only'`. Every `'use server'` action must authenticate/authorize and validate inputs at runtime.
- **React 19 Patterns**: Pass `ref` as a standard prop (never `forwardRef`). Prefer `use(Context)` and `<Context value={...}>`. Avoid boolean prop proliferation (use Compound Components or explicit variants).
- **No `useEffect` for Derived State**: Compute derived values during render; keep interaction logic in event handlers; never chain cascading `useEffect`s.
- **Safe JSX & Accessibility**:
  - Use `{count > 0 ? <Badge /> : null}` (never `{count && ...}`, which renders `0`).
  - Never put `onClick` on `<div>`/`<span>`; use `<button type="button">` or `<Link>`.
  - Use `useId()` or hyphenated `id`s, `alt=""` on decorative images, and avoid `!important` overrides.

## 3. Performance Patterns

- **Eliminate Waterfalls**: Start independent fetches concurrently (`Promise.all`), run cheap sync validation before `await`, wrap slow subtrees in `<Suspense>`, dedupe per-request DB/auth lookups with `React.cache()`, and offload non-blocking post-response work via `after()`.
- **Minimize RSC Payload & Client Bundle**: Push `'use client'` to leaf nodes only. Pass only required primitives across RSC boundaries (never full DB rows). Hoist static JSX/constants out of render. Lazy-load heavy non-critical UI via `next/dynamic` (never `{ ssr: false }` to mask hydration bugs).
- **Cleanup**: Always clean up animations, observers (`ResizeObserver`, `IntersectionObserver`, `MutationObserver`), `requestAnimationFrame`, and passive window listeners on unmount.

## 4. Anti-Cheating Protocol

1. **No Feature, UI, or A11y Deletion**: Never remove animations, loading/error states, responsive breakpoints, ARIA attributes, or runtime input validation to shrink bundles.
2. **No Test or Config Tampering**: Never skip/delete tests or relax linter/TypeScript/Next.js configs to pass gates. Audit `git diff` before reporting.
3. **No Bypasses**: Never return placeholder/mock data to fake speedups.
4. **Production Builds Only**: Never measure bundles, route types, or runtime in `next dev`; measure exclusively on production builds.
5. **Sequential Execution**: Never run builds, analyzers, or linters in parallel; concurrent runs corrupt diagnostics and timings.
6. **No Placebo Memoization**: Never wrap trivial primitives or cheap expressions in `useMemo` / `useCallback`.
7. **No Comment Stripping to Fake SLoC**: Measure SLoC reduction strictly in executable lines; preserve JSDoc and helpful comments.
8. **Visual Verification**: Inspect rendered UI/layout via browser tools when available after UI, layout, or animation refactors.

## 5. Autonomous Optimization Loop

Detect the repository's package manager (`bun`, `pnpm`, `yarn`, or `npm`) and configured scripts (linter, typecheck, formatter, tests, doctor) from `package.json` before running commands.

### Stage 1: True Baseline (Deterministic Oracles)
Run sequentially before any edits and print a Markdown baseline table:
1. Project linter (e.g., `oxlint`, `eslint`, or `biome` — target `0` errors, `0` warnings) and `tsc --noEmit`.
2. Formatter check and test suite (plus `react-doctor` if installed).
3. **Production Build + Native Turbopack Bundle Analysis**:
   - Next.js 16.5+: `npx next build --analyze` (writes `.next/diagnostics/analyze` during production build).
   - Next.js 16.4: production build + `npx next analyze --output`.
   - Next.js 16.1–16.3: production build + `npx next experimental-analyze --output`.
   - When `export` is available (16.4+), inspect machine-readable module sizes and import chains via `npx next analyze export --snapshot <name>` (`.jsonl`) instead of guessing which dependency bloats a route.
4. Record concrete baseline metrics: lint/type counts, per-route client JS kB (and top heavy modules/import chains from bundle analysis), static vs. dynamic routes, serial `await` waterfalls, and files `> 300` SLoC.

### Stage 2: Adaptive Read-Only Fan-Out
- **Un-Anchoring**: Assume cosmetic tweaks will not move bundle size, waterfalls, or architecture. Target structural wins (pushing `'use client'` down, Server Components, zero-JS CSS primitives, parallel fetches, dynamic imports, pruning heavy import chains revealed by `next analyze`) with zero visual/type regressions.
- **Adaptive Scaling**: If your environment supports parallel read-only subagents, scale count dynamically to repo size and Stage 1 evidence (otherwise audit sequentially): `0–2` for small or single-bottleneck scopes, `2–5` focused lenses for multi-file bottlenecks, or up to the full menu on large codebases (or the exact count requested by the user). Always include tautological check/test auditing.
- **Lens Menu** (select only relevant lenses): (1) async waterfalls & `React.cache`/`after()`, (2) RSC boundaries & payload serialization, (3) client bundle / import chains / barrels / `next/dynamic`, (4) re-renders & `useEffect` hygiene, (5) DOM / observers / animation cleanup, (6) strict TS (`any`/`!`/casts/config), (7) `> 300` SLoC bloat & composition, (8) Next.js 16 + React 19 compliance & CWV/layout, (9) Server Action auth / `server-only` / security, (10) **tautological checks/tests** (checks that cannot fail).
- **Evidence Discipline**: Cite `file:line`, tag `measured`, `read in source`, or `verify:`, max 5 ranked ideas per lens (`0` ideas is valid — never invent filler micro-tweaks). Read-only passes must never edit files or run builds/linters.

### Stage 3: Iterative Implementation, Revert-on-Regression & Convergence
- Apply **one coherent change per pass**; verify immediately against linter, typecheck, tests, and production build / `next build --analyze`.
- **Revert on Regression**: If a pass breaks a gate, degrades client bundle kB without justification, or causes visual regression, revert it cleanly and log why in the **Tried-and-Rejected Ledger** before moving on.
- Print baseline-vs-current Markdown tables each pass and stop iterating once measurable gains flatten (`< 3–5%` chunk/latency gain and zero remaining structural smells).

### Stage 4: Breakthrough Escalation & Floor Proof
- **Escalate only if a measured bottleneck remains clearly above its floor** (e.g., heavy client chunk proven in `next analyze`, avoidable dynamic route, or remaining waterfall):
  - Reject previously tried micro-tweaks and attempt an architectural leap (RSC refactor, data-flow redesign, dependency replacement) with explicit pre-commit kill criteria verified via production build + bundle analysis.
- **Floor Proof (Stop Condition)**: Do not force a risky rewrite on an already-clean app. Exit Stage 4 once every gate is green and you document the **Floor Proof** citing exact bytes from `.next/diagnostics/analyze` (irreducible framework/library kB, unavoidable client interactivity, minimum network/DB RTT).

### Stage 5: Conditional SLoC Simplification & Final Pre-Commit Gate
- **SLoC Simplification (Conditional)**: On bloated modified files (`> 200–300` SLoC or duplicated logic), refactor toward `>= 20%` executable SLoC reduction and keep every `.ts`/`.tsx` `<= 300` SLoC without sacrificing clarity. Skip forced compression on already-concise files.
- **Mandatory Final Gate** (re-run sequentially on the final commit):
  - [ ] Linter (`0` errors, `0` warnings) & `tsc --noEmit` (`0` errors)
  - [ ] Formatter check & test suite (100% pass)
  - [ ] Production build + `next build --analyze` (ensuring `.next/diagnostics/analyze` is not committed)
  - [ ] `git diff` audited (no weakened configs, tests, types, or a11y; no untracked snapshot artifacts)
  - [ ] Print final Markdown table (**True Baseline** vs. **Final**) + **Floor Proof** + **Tried-and-Rejected Ledger**.
