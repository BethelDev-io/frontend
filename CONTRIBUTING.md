# Contributing to Zenith Frontend

Thanks for contributing. This document covers the development workflow, CI
pipeline, and branch protection setup.

## Contents

- [Getting started](#getting-started)
- [Security researchers & bug bounty program](#security-researchers--bug-bounty-program)
- [Development workflow](#development-workflow)
- [CI pipeline](#ci-pipeline)
- [Bundle budgets](#bundle-budgets)
- [Branch protection setup](#branch-protection-setup)
- [Next.js config file (next.config.js is live)](#nextjs-config-file-nextconfigjs-is-live)
- [TypeScript strictness](#typescript-strictness)
- [Reporting a security vulnerability](#reporting-a-security-vulnerability)

---

## Security researchers & bug bounty program

If you have discovered a security vulnerability or potential defect affecting vault custody, smart contracts, backend APIs, or client signing surfaces:

- **DO NOT open public GitHub issues or pull requests.**
- Submit your finding confidentially via a **GitHub Private Security Advisory** on this repository or email encrypted reports to `security@zenith-options.org`.
- Zenith maintains an active, public **Bug Bounty Program** with rewards up to **$25,000 USD / USDC** and full **Safe Harbour** protection for good-faith researchers.
- Read the complete scope, asset inventory, and triage SLAs in [`docs/security/bug-bounty-program.md`](docs/security/bug-bounty-program.md) and [`SECURITY.md`](SECURITY.md).

---

## Getting started

```bash
# Node version is pinned in .nvmrc — use nvm or volta to match it
nvm install   # reads .nvmrc automatically

npm install
cp .env.local.example .env.local

npm run dev   # http://localhost:3000
```

Run the [backend](https://github.com/Zenith-options/backend) alongside it
(`cargo run`, default port 8081) for account/positions/history/watchlist/
alerts/live spot to actually load.

---

## Development workflow

| Command | What it does |
|---|---|
| `npm run dev` | Next.js dev server with hot reload |
| `npm run lint` | ESLint via `next lint` — advisory, warnings are allowed |
| `npm run typecheck` | `tsc --noEmit` — no emit, just types |
| `npm test` | Vitest — runs all unit suites once (same as `vitest run`) |
| `npm run test:watch` | Vitest in watch mode — re-runs affected suites on file save |
| `npm run build` | Production build (`next build`) |
| `npm run start` | Serve the production build |

### `npm run lint` and CI strictness

`npm run lint` runs `next lint` and allows warnings — it exits zero even with
warnings. CI runs the same ESLint configuration with `--max-warnings 0`, so
warnings are treated as errors there and exit non-zero.

**CI is the strict gate.** The `lint` job in `ci.yml` runs lint with
`--max-warnings 0`, so a PR that introduces any ESLint warning will fail CI
even if it passes locally with `npm run lint`.

Before opening a PR, reproduce the CI check exactly:

```bash
npx next lint --max-warnings 0
```

If that exits non-zero, fix or suppress (with an inline `eslint-disable`
comment and a reason) every reported issue before pushing.

---

## Scripts

### `scripts/ts-ext-loader.mjs` and `scripts/register.mjs`

These two files implement a Node.js ES module loader hook that resolves
extensionless relative imports (e.g. `import foo from "./foo"`) to their
`.ts` counterpart at runtime. This lets TypeScript source be executed directly
by `node --test` without a prior compile step.

**How to use them**

Pass `register.mjs` via Node's `--import` flag when running TypeScript files
directly under Node:

```bash
node --import ./scripts/register.mjs --test src/**/*.test.ts
```

`register.mjs` calls `register()` from `node:module` to activate
`ts-ext-loader.mjs` as the resolver; you should never need to reference
`ts-ext-loader.mjs` directly.

**Current status**

As of this writing neither file is wired up in `package.json` scripts or any
CI workflow — `npm test` uses Vitest, which handles TypeScript natively.
They are retained for contributors who want to run Node's built-in test runner
against `.ts` files. If you add such a workflow, update the relevant
`package.json` script to include `--import ./scripts/register.mjs`.

---

## CI pipeline

Every pull request targeting `main` triggers two workflows:

### `ci.yml` — main gate

Four jobs run in **parallel**. All four must pass before a PR can be merged.

```
┌─────────┐  ┌────────────┐  ┌─────────────┐  ┌───────┐
│  lint   │  │ typecheck  │  │    unit     │  │ build │
│         │  │            │  │ (coverage)  │  │       │
└─────────┘  └────────────┘  └─────────────┘  └───────┘
```

| Job | Command | Failure condition |
|---|---|---|
| **lint** | `npx next lint --max-warnings 0` | Any ESLint error or warning |
| **typecheck** | `npm run typecheck` | Any TypeScript error |
| **unit** | `npm test` | Any failing test |
| **build** | `npm run build` | Build failure |

A coverage report artifact is uploaded on every run (14-day retention).

The build job restores `.next/cache` between runs for fast incremental builds,
and uploads the built `.next/` as an artifact so the bundle job can use it.

### `bundle.yml` — bundle size gate

Runs on every PR. Builds the PR branch, measures gzip sizes with
[size-limit](https://github.com/ai/size-limit), and posts a comment to the
PR with the full budget table. It also builds the base branch to show a diff.

The job **fails if any budget is exceeded**, blocking the merge.

Example PR comment:

```
## ✅ Bundle budgets passed

|   | Name                               | Size (gzip) | Limit  | Diff vs base |
|---|---|---|---|---|
| ✅ | Shared vendor bundle (largest chunk) | 211.2 kB   | 280 kB | —            |
| ✅ | React framework chunk              | 45.2 kB     | 60 kB  | —            |
| ✅ | Page: / (home)                     | 5.2 kB      | 10 kB  | —            |
| ✅ | Page: /options                     | 0.1 kB      | 5 kB   | —            |
| ✅ | Page: /portfolio                   | 25.6 kB     | 35 kB  | —            |
| ✅ | Page: /history                     | 5.8 kB      | 10 kB  | —            |
```

### `storybook.yml` — component tests (path-filtered)

Runs when `src/components/**`, `src/lib/**`, or `.storybook/**` change.
Builds Storybook, runs interaction + a11y tests, runs visual regression tests,
and publishes to GitHub Pages on `main`.

---

## Bundle budgets

Budgets are defined in the `"size-limit"` section of `package.json`.
Each entry is the **gzip size** of a specific chunk in the Next.js output.

To check sizes locally:

```bash
npm run build    # must run first — size-limit reads .next/
npx size-limit
```

To see what changed:

```bash
# Before your change
git stash
npm run build
npx size-limit --json > /tmp/base.json
git stash pop

# After your change
npm run build
npx size-limit --json > /tmp/pr.json

# Compare
diff /tmp/base.json /tmp/pr.json
```

### Raising a limit

If a budget legitimately needs to increase (e.g. a new required dependency),
update the relevant entry in `package.json → "size-limit"` in the same PR.
Include a brief justification in the PR description.

### Reducing the vendor bundle

The largest chunk (`~211 kB` gzip, budget `280 kB`) is the shared vendor
bundle. It currently includes:

- `@stellar/stellar-sdk` — the main driver; explore dynamic imports if possible
- `@creit.tech/stellar-wallets-kit`
- Zustand, React, Next.js internals

Use `ANALYZE=true npm run build` with `@next/bundle-analyzer` (add it as a dev
dep) to visualise the tree map.

---

## Branch protection setup

The following GitHub branch protection settings are recommended for `main`.
A repo admin can apply them at:

**Settings → Branches → Add branch protection rule → `main`**

### Recommended rules

| Setting | Value | Why |
|---|---|---|
| Require a pull request before merging | ✅ | No direct pushes to `main` |
| Required approvals | **1** (or 2 for prod-sensitive changes) | Peer review |
| Dismiss stale reviews on new push | ✅ | Re-review after each fixup |
| Require status checks to pass before m

/* … truncated 4895 chars — edit only what you need near the top … */
