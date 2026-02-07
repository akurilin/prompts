# Passive Developer Guardrails Blueprint

This document captures the passive, automated tooling patterns used in the OpenClaw repository and turns them into a reusable blueprint you can apply in other codebases.

## How to Use This Blueprint

For each category below:
- Copy the **tooling pattern**.
- Adapt the **example implementation** to your stack.
- Keep the **"why this is valuable"** section intact as your decision rationale.

---

## 1) Commit-Time Local Automation (No Manual Discipline Required)

### 1.1 Pre-commit framework (`pre-commit` via `prek`)

**What OpenClaw does**
- Uses a `.pre-commit-config.yaml` that runs hygiene, lint, security, and workflow checks automatically before commit.
- Hooks include:
  - `trailing-whitespace`
  - `end-of-file-fixer`
  - `check-yaml`
  - `check-added-large-files`
  - `check-merge-conflict`
  - `detect-secrets`
  - `shellcheck`
  - `actionlint`
  - `zizmor`
  - local hooks for `oxlint`, `oxfmt`, `swiftlint`, `swiftformat`

**Why this is valuable**
- Prevents low-value issues from ever entering history.
- Reduces CI churn by failing fast locally.
- Standardizes quality checks across all contributors.

**How to replicate**
1. Add `pre-commit` config at repo root.
2. Define hygiene + security + lint hooks.
3. Document one install command (e.g., `prek install` or `pre-commit install`).
4. Keep local hooks aligned with CI commands to avoid “works locally, fails in CI”.

---

### 1.2 Git pre-commit auto-format hook

**What OpenClaw does**
- Uses `git-hooks/pre-commit` to auto-run formatting on staged files and re-stage results.
- `package.json` `prepare` script automatically sets `core.hooksPath` to `git-hooks`.

**Why this is valuable**
- Developers don’t need to remember formatting commands.
- Keeps style drift out of reviews.

**How to replicate**
1. Store hooks in-repo (e.g., `git-hooks/`).
2. Use a `prepare` script to auto-wire hooks.
3. Format only staged files for speed.

---

## 2) Static Analysis and Formatting Guardrails

### 2.1 TypeScript linting (`oxlint --type-aware`)

**What OpenClaw does**
- Runs strict typed linting in scripts and pre-commit.
- Uses `.oxlintrc.json` with explicit categories (`correctness`, `perf`, `suspicious`) and rule tuning.

**Why this is valuable**
- Catches correctness issues early with high signal.
- Typed linting prevents subtle runtime bugs.

**How to replicate**
1. Add a typed lint command (`lint`).
2. Configure rule categories as errors for bug-prone classes.
3. Use pre-commit + CI enforcement.

---

### 2.2 TypeScript formatting (`oxfmt`)

**What OpenClaw does**
- Runs `oxfmt --check` in CI and `--write` for fix mode.
- Uses `.oxfmtrc.jsonc` for import/script sorting and ignore patterns.

**Why this is valuable**
- Eliminates formatting debates.
- Keeps diffs focused on behavior.

**How to replicate**
1. Add `format` and `format:fix` scripts.
2. Run `format` in CI as a required check.
3. Add pre-commit formatter hook.

---

### 2.3 Swift lint/format (for mixed-language repos)

**What OpenClaw does**
- Uses `swiftlint` and `swiftformat --lint` for Apple code.
- Keeps style and complexity constraints in `.swiftlint.yml` and `.swiftformat`.

**Why this is valuable**
- Prevents quality blind spots in non-TS parts of monorepo.
- Enforces consistent style and maintainability limits.

**How to replicate**
1. Treat each language as first-class in quality gates.
2. Add language-specific lint/format scripts.
3. Run them in both pre-commit (if local) and CI.

---

### 2.4 Docs linting (`markdownlint-cli2`)

**What OpenClaw does**
- Lints docs with markdownlint.
- Maintains explicit `.markdownlint-cli2.jsonc` rules and allowed Mintlify/MDX elements.

**Why this is valuable**
- Prevents docs entropy.
- Ensures docs platform compatibility and consistent readability.

**How to replicate**
1. Add `lint:docs` and optional `lint:docs:fix` scripts.
2. Define docs-specific lint config.
3. Include docs checks in CI.

---

## 3) Secret and Workflow Security Automation

### 3.1 Secret scanning (`detect-secrets`)

**What OpenClaw does**
- Runs `detect-secrets` in pre-commit and CI.
- Uses `.secrets.baseline` to track approved findings.
- Documents exclusion rationale in `.detect-secrets.cfg` and/or pre-commit args.

**Why this is valuable**
- Stops accidental credential leaks before merge.
- Provides a repeatable, auditable baseline approach.

**How to replicate**
1. Initialize a baseline (`.secrets.baseline`).
2. Run scan in CI as a hard fail.
3. Run same scan in pre-commit for earlier feedback.
4. Keep excludes narrow and documented.

---

### 3.2 GitHub Actions linting (`actionlint`)

**What OpenClaw does**
- Lints workflow syntax and semantics via pre-commit.
- Maintains `.github/actionlint.yaml` for known runner labels and limited ignore rules.

**Why this is valuable**
- Catches CI definition bugs before they break pipelines.
- Improves workflow reliability and maintainability.

**How to replicate**
1. Add `actionlint` to pre-commit and/or CI.
2. Keep config minimal and explicit.

---

### 3.3 GitHub Actions security analysis (`zizmor`)

**What OpenClaw does**
- Runs `zizmor` in pre-commit with severity/confidence thresholds.
- Uses a `zizmor.yml` for deliberate, documented rule exceptions.

**Why this is valuable**
- Flags risky CI patterns (permissions, action pinning, token handling).
- Helps harden supply-chain attack surface in workflows.

**How to replicate**
1. Add `zizmor` in pre-commit and/or CI.
2. Use a config file for explicit risk acceptance decisions.

---

## 4) CI as Enforcement Backbone

### 4.1 Multi-job CI gates (build/lint/test/protocol/security)

**What OpenClaw does**
- Runs matrix jobs for:
  - Type checks / `tsgo`
  - tests (Node and Bun paths)
  - protocol drift checks
  - lint + format (always)
  - secrets scan
  - platform jobs (Windows/macOS/Android)

**Why this is valuable**
- Creates consistent, non-bypassable quality enforcement.
- Verifies cross-platform behavior.

**How to replicate**
1. Separate CI into focused jobs.
2. Keep lint/format as required checks.
3. Add platform-specific checks where relevant.

---

### 4.2 Coverage thresholds (`vitest` + V8)

**What OpenClaw does**
- Enforces minimum coverage thresholds in Vitest configuration.

**Why this is valuable**
- Prevents silent test coverage regressions.
- Encourages adequate verification for new logic.

**How to replicate**
1. Set realistic initial thresholds.
2. Enforce in CI.
3. Raise thresholds over time.

---

### 4.3 Parallel test orchestration script

**What OpenClaw does**
- Uses a custom test runner script (`scripts/test-parallel.mjs`) to shard/schedule suites and tune workers by OS/CI context.

**Why this is valuable**
- Keeps CI fast while controlling flaky worker behavior.
- Makes resource usage predictable.

**How to replicate**
1. Split suites by concern.
2. Introduce deterministic worker/shard config.
3. Keep gateway/integration suites serialized when needed.

---

### 4.4 Installer smoke tests in CI

**What OpenClaw does**
- Runs install smoke workflow (`.github/workflows/install-smoke.yml`) to verify installer behavior end-to-end.

**Why this is valuable**
- Catches breakages in onboarding/install paths that unit tests miss.

**How to replicate**
1. Add at least one install/bootstrap smoke job.
2. Run on PRs and main.

---

### 4.5 Protocol/generated-artifact drift checks

**What OpenClaw does**
- `protocol:check` regenerates artifacts and fails if git diff is non-empty.

**Why this is valuable**
- Prevents stale generated code/spec files.
- Forces reproducible generation.

**How to replicate**
1. Add generator command + diff check.
2. Run in CI required checks.

---

### 4.6 Workflow sanity checks

**What OpenClaw does**
- Separate workflow (`workflow-sanity.yml`) fails if tabs appear in workflow files.

**Why this is valuable**
- Prevents subtle YAML formatting mistakes in critical automation definitions.

**How to replicate**
1. Add simple CI hygiene checks for workflow files.
2. Keep these checks extremely fast.

---

## 5) Dependency and Supply-Chain Guardrails

### 5.1 Dependabot across ecosystems

**What OpenClaw does**
- Weekly Dependabot updates for:
  - npm
  - GitHub Actions
  - Swift Package Manager
  - Gradle
- Groups patch/minor updates and applies PR limits/cooldown.

**Why this is valuable**
- Keeps dependencies fresh with controlled review load.
- Reduces exposure window for known vulnerabilities.

**How to replicate**
1. Enable Dependabot for every ecosystem in your monorepo.
2. Group low-risk updates.
3. Limit PR volume and set cooldown.

---

### 5.2 Package age delay (`pnpm.minimumReleaseAge`)

**What OpenClaw does**
- Requires packages to age before adoption (`minimumReleaseAge: 2880`).

**Why this is valuable**
- Reduces risk from compromised or quickly-yanked fresh releases.

**How to replicate**
1. Configure package-manager-level minimum age policy.
2. Use exceptions only when necessary.

---

### 5.3 Install/build script allowlists

**What OpenClaw does**
- Restricts install-time script execution to explicit package allowlists via `.npmrc`, `pnpm-workspace.yaml`, and package config.

**Why this is valuable**
- Limits supply-chain execution surface during install.

**How to replicate**
1. Default-deny lifecycle scripts where possible.
2. Explicitly allow only required packages.

---

### 5.4 Frozen lockfile installs in CI

**What OpenClaw does**
- Uses `pnpm install --frozen-lockfile` in CI jobs.

**Why this is valuable**
- Guarantees reproducible dependency graph.
- Prevents accidental lockfile drift.

**How to replicate**
1. Enforce frozen lockfile installs in CI.
2. Block merges on lockfile mismatch.

---

## 6) Repository Process Automation (Developer Assist)

### 6.1 Auto-labeling PRs/issues

**What OpenClaw does**
- Uses `.github/workflows/labeler.yml` + `.github/labeler.yml` to auto-apply labels by changed paths and org membership.

**Why this is valuable**
- Improves triage speed.
- Routes reviews faster to the right owners.

**How to replicate**
1. Maintain path-based label map.
2. Keep labels aligned with code ownership and architecture boundaries.

---

### 6.2 Auto-response moderation workflow

**What OpenClaw does**
- Uses `.github/workflows/auto-response.yml` to auto-comment, close, or lock based on labels/rules.

**Why this is valuable**
- Reduces repetitive maintainer workload.
- Keeps issue tracker focused.

**How to replicate**
1. Define trigger labels and responses.
2. Use GitHub Script for deterministic policy actions.

---

### 6.3 Docs-only change detection to skip heavy jobs

**What OpenClaw does**
- Composite action detects docs-only diffs and skips expensive jobs while still running always-on checks.

**Why this is valuable**
- Saves CI cost and cycle time without sacrificing core hygiene.

**How to replicate**
1. Add a docs-scope detector action.
2. Gate heavy jobs on detector output.
3. Keep lint/format checks always on.

---

## 7) Blueprint Implementation Checklist (Apply to Your Repo)

Use this as a rollout sequence:

1. Add pre-commit framework and install instructions.
2. Add formatter + linter for each language in your monorepo.
3. Add secret scanning with baseline + CI fail.
4. Add CI required checks for build, lint, format, test.
5. Add coverage thresholds.
6. Add dependency automation (Dependabot + frozen lockfile).
7. Add supply-chain hardening (minimum package age + script allowlist).
8. Add docs-only optimizer.
9. Add repository process automation (labeler + auto-response) if maintainer load is high.

---

## 8) Minimal “Starter” Stack (if you want quick wins)

If you only implement a minimal high-impact subset:

- `pre-commit` with:
  - whitespace/yaml/merge-conflict checks
  - formatter
  - linter
  - `detect-secrets`
- CI required checks:
  - `build`
  - `lint`
  - `format`
  - `test`
- Dependabot weekly updates
- frozen lockfile installs
- coverage threshold gate

This combination already eliminates a large fraction of avoidable regressions.

---

## 9) Anti-Patterns to Avoid

- Running different commands locally vs CI (guarantees surprise failures).
- Over-broad secret scan ignores (hides real leaks).
- Non-required CI checks for core quality gates.
- No dependency update automation (security/compatibility debt accumulates silently).
- Formatting only by convention (drifts quickly).

---

## 10) OpenClaw-Inspired Reference Map

Key implementation files in OpenClaw:
- `.pre-commit-config.yaml`
- `git-hooks/pre-commit`
- `package.json`
- `.github/workflows/ci.yml`
- `.github/workflows/install-smoke.yml`
- `.github/workflows/workflow-sanity.yml`
- `.github/workflows/labeler.yml`
- `.github/workflows/auto-response.yml`
- `.github/dependabot.yml`
- `.github/actionlint.yaml`
- `zizmor.yml`
- `.detect-secrets.cfg`
- `.secrets.baseline`
- `.oxlintrc.json`
- `.oxfmtrc.jsonc`
- `.markdownlint-cli2.jsonc`
- `.swiftlint.yml`
- `.swiftformat`
- `scripts/test-parallel.mjs`
- `.github/actions/detect-docs-only/action.yml`

