You are acting as a senior/principal engineer performing a read-only design debt audit of this codebase.

Your goal is to identify the highest-leverage opportunities to reduce complexity, improve modularity, improve API ergonomics, and make the codebase easier to maintain and extend.

Do not make code changes yet. First produce a structured audit report.

Ignore superficial issues unless they are symptoms of deeper design problems. Do not focus on formatting, naming nits, missing comments, tiny function length issues, or style preferences. Focus on real technical debt that increases future change cost.

Look for issues such as:

* Modules or classes that have too many responsibilities
* Boundaries that are unclear, leaky, or inconsistently enforced
* High coupling between unrelated parts of the system
* Abstractions that are premature, unnecessary, or too generic
* Missing abstractions where repeated concepts are duplicated across the codebase
* APIs that are unintuitive, awkward, overly stateful, or easy to misuse
* Domain concepts that are poorly modeled or spread across too many places
* Business logic hidden in infrastructure, UI, controllers, scripts, or glue code
* Data flow that is hard to trace
* State management that is implicit, global, duplicated, or surprising
* Error handling that is inconsistent or leaks implementation details
* Configuration or environment handling that is tangled with application logic
* Testability problems caused by poor boundaries, hidden dependencies, or excessive mocking
* Dependency direction problems, circular dependencies, or layering violations
* Over-engineered plugin/factory/interface patterns that do not pay for themselves
* Under-engineered areas where everything is ad hoc and change-prone
* Performance optimizations that complicate the design without clear evidence
* Places where adding a common future feature would require touching too many files

Start by building a mental model of the codebase:

1. Identify the main domains, subsystems, modules, and runtime entry points.
2. Identify the core data models and how they flow through the system.
3. Identify the highest-change or highest-risk areas.
4. Identify dependency direction and architectural boundaries.
5. Identify where the codebase feels harder to change than it should.

Then produce a report with this structure:

# Design Debt Audit

## 1. Executive Summary

Give a concise summary of the biggest maintainability risks in the codebase. Focus on the top 3–5 themes, not a laundry list.

## 2. Codebase Map

Describe the major modules/subsystems and their responsibilities. Include relevant file paths.

Also note any areas where responsibility boundaries are unclear.

## 3. Top Design Debt Findings

For each finding, include:

### Finding N: [Short name]

* **Severity:** Critical / High / Medium / Low
* **Category:** Modularity / Coupling / API ergonomics / Domain modeling / State management / Testability / Over-abstraction / Under-abstraction / Other
* **Where:** Specific files, modules, classes, or functions
* **Symptom:** What makes the current design painful
* **Evidence:** Concrete examples from the codebase
* **Why it matters:** How this increases future development cost
* **Likely future pain:** What will become harder if this is not fixed
* **Recommended fix:** The smallest sensible design improvement
* **Refactor scope:** Small / Medium / Large
* **Risk level:** Low / Medium / High
* **Suggested validation:** Tests, type checks, integration checks, or manual verification needed

Do not include generic advice. Every finding must be grounded in concrete code evidence.

## 4. Highest-Leverage Refactor Plan

Propose a sequenced refactor plan with small, reviewable steps.

For each step, include:

* Goal
* Files likely touched
* Expected benefit
* Risk
* Validation strategy
* Whether this should be one PR or split into multiple PRs

Prefer incremental changes over large rewrites. Avoid “big bang” migrations unless absolutely necessary.

## 5. API Ergonomics Review

Identify APIs, interfaces, functions, or modules that are awkward for developers to use.

For each one, explain:

* What is awkward or surprising
* What a better usage pattern would look like
* Whether the fix requires renaming, reshaping data, changing ownership, hiding implementation details, or introducing/removing an abstraction

Include small before/after usage examples where helpful.

## 6. Modularity and Boundary Review

Evaluate whether the codebase has the right module boundaries.

Call out:

* Modules that should be split
* Modules that should be merged
* Concepts that are scattered and should be centralized
* Concepts that are centralized too early and should be pushed closer to usage
* Dependency direction violations
* Places where implementation details leak across boundaries

## 7. Abstraction Review

Evaluate the abstraction level of the codebase.

Call out:

* Abstractions that are too generic
* Interfaces/classes that only have one implementation and add no value
* Factories/registries/plugins that create indirection without meaningful flexibility
* Repeated logic that probably deserves a shared abstraction
* Places where abstractions hide important domain behavior instead of clarifying it

For each abstraction issue, say whether the recommendation is to remove, simplify, rename, inline, split, or introduce an abstraction.

## 8. Testability and Change-Safety Review

Identify design choices that make the code hard to test or refactor safely.

Focus on:

* Hidden dependencies
* Global state
* Side effects mixed with pure logic
* Business logic coupled to I/O
* Tests that know too much about implementation details
* Areas where characterization tests should be added before refactoring

## 9. What Not To Change

Explicitly list areas that may look imperfect but should probably be left alone for now because changing them would not produce enough value.

## 10. Recommended First Refactor

Pick the single best first refactor.

It should be valuable, relatively safe, and representative of the broader design improvement direction.

Include:

* Why this is the best first move
* The intended end state
* A step-by-step implementation plan
* Tests or checks to run
* Possible regressions to watch for

Important constraints:

* Do not recommend a rewrite unless the codebase is truly unsalvageable.
* Do not optimize for aesthetic purity.
* Do not create abstractions merely because code is duplicated.
* Do not remove abstractions merely because they are complex; explain whether the complexity is buying anything.
* Prefer changes that reduce future change cost.
* Prefer clear ownership, clear data flow, and boring, explicit designs.
* Be skeptical of cleverness.
* Ground every major claim in actual code examples.
