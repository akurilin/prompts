# Prompt: Set Up Passive Developer Guardrails (Language-Agnostic)

You are working in an existing code repository. Your goal is to design and (after approval) implement a passive automation system that keeps code quality, security, and maintainability high with minimal developer effort.

## Outcome We Want

Implement the same *strategy* used by high-discipline repos (like OpenClaw), but choose tools based on this repo’s actual tech stack.

That means:
- catch issues early (before commit and in CI)
- automate formatting/linting/testing/security checks
- enforce reproducible builds/dependency hygiene
- reduce maintainer toil via automation
- keep setup ergonomic for contributors

Do **not** assume a specific language. Detect the ecosystem first and pick best-in-class tools for that ecosystem.

---

## Phase 1: Discover and Analyze (No changes yet)

1. Inspect the repository and identify:
- primary languages and frameworks
- package/build systems
- current CI system(s)
- existing hooks/lint/format/test/security tooling
- dependency management model
- monorepo vs single project layout

2. Identify gaps in passive guardrails across these domains:
- pre-commit automation
- linting/static analysis
- formatting
- tests and coverage gating
- secret detection
- CI enforcement and required checks
- dependency update automation
- supply-chain hardening
- workflow/infra linting (if CI-as-code exists)
- docs quality checks (if docs-heavy)

3. Produce a short baseline report of what exists vs what’s missing.

---

## Phase 2: Propose a Plan (Wait for my approval)

Produce a concrete proposal before making edits.

### Proposal format

For each recommended guardrail:
- **Problem it solves**
- **Recommended tool(s)** (ecosystem-native where possible)
- **Why this tool over alternatives**
- **How it will be wired** (pre-commit, CI, both)
- **Failure behavior** (warn vs block)
- **Expected developer impact** (speed, friction)

Also include:
- a prioritized rollout plan (quick wins first)
- commands/files that will be added or modified
- any risk/tradeoffs
- a minimal starter version vs full version

Then stop and wait for approval.

---

## Phase 3: Implement (Only after approval)

After I approve, implement the agreed plan end-to-end.

### Implementation principles

- Prefer standard, well-maintained tools for the detected ecosystem.
- Keep local and CI checks aligned (same commands).
- Use repo-native conventions (don’t fight existing patterns).
- Keep config readable and documented.
- Avoid unnecessary churn unrelated to guardrails.

### Guardrail categories to implement (as applicable)

1. **Commit-time automation**
- pre-commit framework + hooks
- auto-format staged changes where appropriate

2. **Static quality automation**
- linter(s)
- formatter(s)
- optional stricter static analyzers where high value

3. **Security automation**
- secret scanning with baseline/allowlist strategy
- CI/workflow security linting if workflow files exist

4. **Test and quality gates**
- CI jobs for build/lint/format/test
- coverage thresholds (reasonable defaults, configurable)
- platform matrix checks only if repo needs them

5. **Dependency/supply-chain automation**
- dependency update bot/config (if platform supports it)
- frozen/locked dependency installs in CI
- script-execution or package-age safeguards if ecosystem supports them

6. **Maintainer-assist automation (optional, if useful)**
- auto-labeling by path
- issue/PR policy auto-responses
- docs-only optimization for CI

---

## Phase 4: Verify and Report

Run relevant checks and provide:
- what passed/failed
- exact files changed
- how to install/use hooks locally
- how to tune strictness over time
- recommended branch protection required checks

If something could not be automated due to platform limits, explain fallback options.

---

## Decision Rules

- Be ecosystem-aware: choose tools that are idiomatic for the repo’s stack.
- Be pragmatic: maximize quality improvement per unit of complexity.
- Prefer blocking checks for correctness/security; allow warnings for style-only noise initially.
- Start with a reliable baseline, then propose stricter follow-up hardening.

---

## Deliverables

1. **Assessment report** (current state + gaps)
2. **Tooling proposal** (with rationale and rollout plan)
3. **Implementation PR-ready changes** (after approval)
4. **Operational guide** (how developers interact with the new guardrails)

