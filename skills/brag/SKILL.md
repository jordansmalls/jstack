---
name: brag
description: Turn completed engineering work into resume-ready accomplishments. Use when the user says "brag", asks for wins, or is wrapping up a completed task, project, or long T3 Code thread.
---

# Brag

## Overview

Turn meaningful engineering work into concrete, resume-ready accomplishments. Maintain a running record of wins that can be reused in resumes, interviews, performance reviews, and project updates.

Prioritize accomplishments that demonstrate measurable impact, technical judgment, ownership, and engineering value.

## Inputs

- Current thread and available conversation history.
- Relevant project context, implementation details, and decisions.
- Available metrics, test results, benchmarks, and before-and-after comparisons.
- Relevant files, commits, or pull requests when accessible.

Do not ask the user to repeat information already available in context.

## Workflow

1. Review the thread and identify the most meaningful completed work.
2. Look beyond the immediate task for architectural improvements, performance gains, reduced complexity, reliability, automation, developer experience, and product impact.
3. Identify two or three worthwhile accomplishments.
4. Write each accomplishment as a resume-ready bullet using XYZ formatting where possible: Accomplished X, measured by Y, by doing Z. Don't use code snippets, commit numbers, or text unfit for a resume. It should be composed of plain language.
5. Explain briefly why each accomplishment is valuable, including its engineering or business impact.
6. Identify meaningful tradeoffs, limitations, or compromises.
7. Verify every claim against available evidence. Never invent metrics, outcomes, or impact.
8. Apply the `lucid` skill when writing: https://github.com/jordansmalls/jstack/blob/main/skills/lucid/SKILL.md
9. Complete the T3 integration described below before returning the final output.

## Writing Guidelines

- The resume bullet is the primary deliverable. Make it independently understandable and ready to copy into a resume.
- Lead with outcomes, not responsibilities or implementation descriptions.
- Use strong, precise action verbs.
- Prefer measurable outcomes: percentages, counts, time saved, latency, costs, or other relevant metrics.
- Never fabricate or estimate metrics without explicitly identifying them as estimates.
- Include technical details when they strengthen the accomplishment.
- Distinguish individual contributions from team outcomes.
- General engineering optimizations count, even without direct business impact.
- Avoid inflated language, generic praise, and resume clichés.
- Use natural, concise language. No em dashes.
- Do not force routine tasks into accomplishments.
- Keep explanations short. The resume bullet should communicate the achievement without relying on them.

## T3 Code Integration

- Use the available T3 thread context and tools when applicable.
- Do not assume T3-specific tools are available in every provider or runtime.
- In T3 Code, after preparing the accomplishments, call `t3_thread_organize` with `settle` as the final tool call.
- Do not make additional tool calls after settling the thread.
- If `t3_thread_organize` is unavailable, skip it and rely on the available provider capabilities.
- Outside T3 Code, use the provider's normal conversation and tool capabilities. Do not attempt to invoke T3-specific actions.
- Never let an unavailable T3 integration prevent generating the accomplishments.

## Output Format

Start with one short sentence summarizing the completed work.

Provide two or three accomplishments using this exact structure:

### [Short accomplishment title]

**Resume bullet**
- [One polished, copy-ready resume bullet describing the achievement, impact, and technical approach. Use XYZ formatting where possible.]

**Why it's a win:** One or two sentences explaining why this accomplishment matters, what engineering or business value it creates, and why it is worth highlighting.

**Tradeoffs:** One or two short sentences explaining meaningful costs, limitations, or compromises. Omit if there are none worth mentioning.

Finish with one short sentence connecting the accomplishments to the broader project or engineering impact.

## Verification Checklist

- [ ] Every accomplishment has a polished, copy-ready resume bullet.
- [ ] Bullets lead with outcomes and use strong action verbs.
- [ ] Each bullet is independently understandable.
- [ ] XYZ formatting is used where appropriate.
- [ ] Metrics and claims are supported by evidence.
- [ ] Individual contributions are distinguished from team outcomes.
- [ ] Why-it-matters explanations are concise and substantive.
- [ ] Meaningful tradeoffs are acknowledged.
- [ ] Accomplishments are useful beyond the current thread.
- [ ] Writing follows the `lucid` skill.
- [ ] No routine tasks are presented as major accomplishments.
- [ ] No more than three accomplishments unless additional wins genuinely deserve recognition.
- [ ] T3 thread settling is completed when the integration is available.