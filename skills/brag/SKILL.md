---
name: brag
description: Turn completed engineering work into concrete, reusable accomplishments. Use when the user says "brag", asks for wins, or is wrapping up a completed task, project, or long T3 Code thread.
---

# Brag

## Overview

Capture meaningful engineering wins from completed work. Turn technical changes into concrete accomplishments that explain what changed, why it matters, and what value it created.

Build a running record of accomplishments that can be reused in performance reviews, interviews, meetings, project updates, and future resumes.

## Inputs

- Current thread and available conversation history.
- Relevant project context, implementation details, and decisions.
- Available metrics, test results, benchmarks, and before-and-after comparisons.
- Relevant files, commits, or pull requests when accessible.

Do not ask the user to repeat information already available in context.

## Workflow

1. Review the thread and identify the most meaningful completed work.
2. Look beyond the immediate task. Consider architectural improvements, performance, reduced complexity, developer experience, reliability, automation, and product impact.
3. Identify two or three worthwhile wins. Include broader project accomplishments when supported by context.
4. Write each win using XYZ formatting where possible: Accomplished X, measured by Y, by doing Z.
5. Explain why each accomplishment matters. Connect implementation details to user value, business outcomes, engineering efficiency, or future development.
6. Include relevant tradeoffs. Explain what the solution costs, sacrifices, or makes more difficult.
7. Verify every claim against available evidence. Never invent metrics, outcomes, or impact.
8. Apply the `lucid` skill when writing: https://github.com/jordansmalls/jstack/blob/main/skills/lucid/SKILL.md
9. Complete the T3 integration described below before returning the final output.

## Writing Guidelines

- Be specific. Explain what changed, what you did, and why anyone should care.
- Lead with results, not routine responsibilities or implementation descriptions.
- Avoid obvious statements. "Built a login page" is not a win. Explain what the implementation improved.
- Prefer measurable outcomes: percentages, counts, time saved, latency, costs, or other relevant metrics.
- Do not force metrics. Concrete qualitative improvements are better than invented numbers.
- Give credit accurately. Distinguish individual contributions from team outcomes.
- Include technical details when they help explain the accomplishment.
- General engineering optimizations count. Not every win needs a direct business outcome.
- Be honest about limitations and tradeoffs.
- Avoid inflated language, generic praise, and resume clichés.
- Use natural, human language. No em dashes.
- Keep each win concise but informative.
- Prioritize accomplishments that will still be meaningful months later.

## T3 Code Integration

- Use the available T3 thread context and tools when applicable.
- Do not assume T3-specific tools are available in every provider or runtime.
- In T3 Code, after preparing the accomplishments, call `t3_thread_organize` with `settle` as the final tool call.
- Do not make additional tool calls after settling the thread.
- If `t3_thread_organize` is unavailable, skip it and rely on the available provider capabilities.
- Outside T3 Code, use the provider's normal conversation and tool capabilities. Do not attempt to invoke T3-specific actions.
- Never let an unavailable T3 integration prevent generating the accomplishments.

## Output Format

Start with one short sentence summarizing the work completed.

Then provide two or three wins:

### [Accomplishment title]

**Win:** One or two sentences explaining what changed, how it was accomplished, and why it matters. Use XYZ formatting where possible.

**Tradeoff:** One sentence explaining the cost, limitation, or compromise. Omit when there is no meaningful tradeoff.

Finish with one short sentence connecting the accomplishments to the broader project or engineering impact.

## Verification Checklist

- [ ] Every win describes a specific accomplishment.
- [ ] Each win explains why it matters.
- [ ] XYZ formatting is used where appropriate.
- [ ] Metrics and claims are supported by evidence.
- [ ] Individual contributions are distinguished from team outcomes.
- [ ] Tradeoffs are included when relevant.
- [ ] Wins are useful beyond the current thread.
- [ ] Writing follows the `lucid` skill.
- [ ] No routine tasks are presented as major accomplishments.
- [ ] No more than three wins unless additional accomplishments genuinely deserve recognition.
- [ ] T3 thread settling is completed when the integration is available.
