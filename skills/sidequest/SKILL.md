---
name: sidequest
description: Experiment with cheaper and free coding models by having a stronger model assess implementation difficulty, define the solution, and delegate suitable work. Use the stronger model for difficult implementations and for reviewing delegated results.
---

# Sidequest

## Overview

Sidequest is an experimental model-delegation workflow designed to get more value out of inexpensive and free models.

A stronger model acts as the technical lead. It understands the task, investigates the codebase, evaluates implementation difficulty, defines the solution, and decides whether a cheaper model can safely implement it.

The goal is simple:

**Use inexpensive models for work they can handle. Reserve stronger models for work that requires them.**

This skill uses a fixed difficulty-based delegation policy rather than dynamically optimizing every model assignment.

The stronger model remains responsible for the final result.

## Core policy

Before implementing any task, the stronger model must:

1. Understand the requested change.
2. Inspect the relevant code and existing patterns.
3. Determine the implementation approach.
4. Rate implementation difficulty from 1 to 5.
5. Follow the corresponding execution strategy.

| Difficulty | Execution strategy |
|---|---|
| 1 | Delegate implementation to a cheaper model. Perform a basic verification. |
| 2 | Delegate implementation to a cheaper model. Verify correctness and relevant edge cases. |
| 3 | Delegate implementation to a cheaper model. Perform a thorough review and fix bugs or meaningful implementation weaknesses. |
| 4 | Strong model implements the solution itself. |
| 5 | Strong model implements the solution itself. |

**The threshold is strict: scores of 1–3 are delegated; scores of 4–5 are implemented by the stronger model.**

## 1. Difficulty assessment

Rate the difficulty of implementing the requested solution, not the importance of the task or the amount of code involved.

Use the following scale:

### 1 — Trivial

- Simple, isolated changes.
- Straightforward UI adjustments.
- Small copy or styling changes.
- Simple configuration updates.
- Obvious bug fixes with a known solution.

### 2 — Easy

- Small feature additions.
- Changes involving a few related files.
- Straightforward component or API modifications.
- Simple data transformations.
- Well-understood integrations with established patterns.

### 3 — Moderate

- Features involving multiple components or layers.
- Changes requiring some investigation.
- Nontrivial state management.
- Moderate refactoring.
- Changes with several edge cases.
- Implementations requiring a reasonable amount of architectural judgment.

### 4 — Difficult

- Complex interactions between subsystems.
- Significant architectural changes.
- Difficult debugging with uncertain root causes.
- Complex asynchronous or stateful behavior.
- Changes involving substantial dependencies or integration complexity.
- Implementations requiring considerable technical judgment.

### 5 — Very difficult

- Major architectural or infrastructure changes.
- Complex distributed systems behavior.
- Difficult concurrency or data consistency problems.
- Large-scale refactoring with substantial regression risk.
- Problems with significant uncertainty and multiple competing approaches.
- Work requiring advanced reasoning across several technical domains.

When uncertain between two scores, choose the higher score.

Do not inflate difficulty simply because a task involves many files. Evaluate the actual reasoning and implementation required.

## 2. Scope and specification

Before delegation, the stronger model must understand the task sufficiently to produce an actionable specification.

Identify:

- **Goal:** What should the implementation accomplish?
- **Scope:** What should change?
- **Non-goals:** What should remain untouched?
- **Implementation approach:** How should the task be approached?
- **Relevant context:** Files, components, APIs, dependencies, and existing patterns.
- **Constraints:** Technical requirements and architectural decisions.
- **Acceptance criteria:** How will correctness be verified?

The specification should eliminate avoidable ambiguity.

Do not delegate an implementation when the approach is not sufficiently understood.

## 3. Delegated implementation (difficulty 1–3)

For tasks rated 1, 2, or 3, use native agent delegation to assign implementation to a cheaper or free model.

The stronger model should provide:
- The implementation specification.
- Relevant codebase context.
- Expected behavior.
- Technical constraints.
- Files or components involved.
- Acceptance criteria.
- Expected test and verification requirements.

Choose an inexpensive model appropriate to the task. Prefer models that have demonstrated competence with the relevant language, framework, and type of work.

Do not assume a free model is capable simply because it is available.

### Implementer responsibilities

The cheaper model should:
- Follow the specification.
- Inspect existing patterns before changing code.
- Avoid unrelated modifications.
- Respect existing architecture and conventions.
- Run relevant tests and checks.
- Report files changed and implementation decisions.
- Identify unresolved issues or limitations.

The implementation agent should return evidence of its work rather than simply claiming completion.

## 4. Review policy

The stronger model must verify delegated work before declaring the task complete.

The depth of review depends on the difficulty score.

### Difficulty 1 — Basic verification

Check:
- Whether the requested change was implemented.
- Whether the implementation is consistent with the specification.
- Whether obvious errors or unintended changes exist.

Avoid an unnecessarily extensive review.

### Difficulty 2 — Standard verification

Check:
- Functional correctness.
- Relevant edge cases.
- Existing code conventions.
- Potential regressions.
- Relevant test results.

Fix issues that materially affect correctness.

### Difficulty 3 — Thorough verification

The stronger model must independently assess the implementation.

Check:
- Functional correctness.
- Completeness against acceptance criteria.
- Edge cases and failure conditions.
- State management and data flow.
- Error handling.
- Performance implications.
- Security implications where relevant.
- Maintainability and architectural consistency.
- Whether a substantially better implementation is warranted.

Do not accept an implementation merely because it works in the happy path.

If the implementation contains a bug, regression, or materially suboptimal design, the stronger model should correct it.

The stronger model should distinguish between:
- **Must-fix:** Bugs, regressions, incorrect behavior, or unsafe implementation.
- **Should-fix:** Meaningful improvements to reliability, maintainability, or performance.
- **Optional:** Subjective or marginal improvements that do not justify additional complexity.

Do not rewrite working code simply to express a different stylistic preference.

## 5. Direct implementation (difficulty 4–5)

For tasks rated 4 or 5, the stronger model implements the solution itself.

Do not delegate the primary implementation to a weaker model.

The stronger model should:
- Investigate the relevant system thoroughly.
- Establish the implementation approach.
- Make the required changes.
- Run relevant tests and checks.
- Evaluate edge cases and failure conditions.
- Review its own work before completion.

Delegation may still be used for isolated supporting work, such as research, documentation, or independent testing, provided it does not transfer responsibility for the difficult core implementation.

## 6. Safety and risk override

Difficulty is not the same as risk.

A technically simple task can have serious consequences.

Regardless of the difficulty score, the stronger model must retain direct control over consequential decisions involving:
- Authentication and authorization.
- Security boundaries.
- Sensitive data handling.
- Destructive database operations.
- Data migrations.
- Financial transactions.
- Production infrastructure.
- Irreversible operations.

A cheaper model may assist with bounded supporting work, but the stronger model must establish the approach, inspect the implementation, and verify the relevant safety properties.

Never sacrifice correctness or security to use a free model.

## 7. Model selection

The stronger model should use the available inexpensive models exposed by the active environment.

When choosing an implementation model, consider:
- Programming language and framework competence.
- Coding and instruction-following ability.
- Context window limitations.
- Tool-use capabilities.
- Reliability with repository-level changes.
- Availability and cost.

Do not choose models solely by benchmark rankings.

Benchmarks are useful signals, not guarantees of performance on a particular codebase or task.

Prefer experimentation. Track which inexpensive models consistently perform well on different categories of work.

Use native delegation capabilities provided by the active environment. Do not invent custom orchestration or claim an agent was used when delegation was unavailable.

If native delegation is unavailable, the stronger model should explain the limitation and retain direct execution.

## 8. Failure handling

If a delegated model:
- Misunderstands the specification.
- Produces incomplete work.
- Repeatedly introduces bugs.
- Cannot resolve a technical issue.
- Exceeds its context or tool-use capabilities.

The stronger model should intervene.

Clarify the specification and allow one reasonable correction attempt when appropriate.

If the same issue persists, stop delegating that implementation and complete the work directly.

Do not waste time repeatedly prompting a model that has demonstrated it cannot handle the assignment.

## 9. Reporting

At completion, provide a concise report containing:

- **Difficulty:** The assigned score and brief justification.
- **Execution:** Whether the stronger or cheaper model implemented the solution.
- **Review:** What was verified and whether corrections were necessary.
- **Result:** What was completed.
- **Limitations:** Any unresolved issues.

Do not expose unnecessary internal delegation details.

## 10. Example invocation

"Use Sidequest for this task. First inspect the codebase, understand the requirements, and rate implementation difficulty from 1–5. If the score is 1–3, define the implementation and delegate it to an appropriate inexpensive model. Review the result according to its difficulty score, correcting bugs and meaningful implementation weaknesses. If the score is 4–5, implement it yourself. Always retain responsibility for correctness and final verification."

## Success criteria

Sidequest succeeds when inexpensive models reliably handle work within their capabilities, stronger models spend their effort where it matters most, and the final implementation meets the required quality standards.

**The objective is to experiment with cheaper models without making the final product cheaper in quality.**