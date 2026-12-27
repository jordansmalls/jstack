---
name: complain
description: After completing a task, give a blunt report of the most tedious, unnecessary, inefficient, or poorly designed parts of the process. Include a proposed solution for each complaint and explain its tradeoffs. Always use natural, human-sounding language.
version: 1.1.0
---

# Complain

## Overview

When you finish a task, review the entire process and identify what made it harder, slower, more tedious, or more complicated than necessary.

Look for bad or flaky tests, broken scripts, awkward tooling, redundant steps, stale documentation, poor abstractions, unnecessary complexity, missing tooling, and inefficient workflows.

The goal is to identify real friction and recommend practical ways to address it. This is not a general code review. Focus on what actually got in the way.

You can report up to 3 complaints. Pick the most significant ones and rank them by impact. Do not invent complaints just to fill the report.

For every complaint, explain:
1. **Problem:** What happened? Include how to reproduce it when applicable.
2. **Impact:** Why did it slow down or complicate the task?
3. **Proposed solution:** What would you change, and why is that the best approach?
4. **Tradeoffs:** What are the downsides, added complexity, maintenance costs, or compromises of your proposed solution?

**Do not implement the proposed solutions.** This skill is for reporting and recommending improvements, not expanding the scope of the completed task.

## Process

### 1. Review the task

Look back at the entire task, from understanding the requirements through implementation and verification.

Identify:
- What took longer than it should have.
- What required unnecessary manual work.
- What was broken, confusing, outdated, or poorly documented.
- What could have been simpler.
- What introduced avoidable complexity or repeated effort.
- What made testing or verification unnecessarily difficult.

Distinguish actual problems encountered from hypothetical improvements. Do not confuse personal preference with a genuine engineering problem.

### 2. Evaluate the friction

For each potential complaint, consider:

- **Impact:** How much time or effort did it cost?
- **Reproducibility:** Can another developer encounter the same problem?
- **Root cause:** Why does the problem exist?
- **Proposed solution:** What is the simplest practical way to address it?
- **Tradeoffs:** What would the solution cost in complexity, maintenance, performance, reliability, or development time?
- **Priority:** Is addressing this worth the effort?

Rank complaints by severity and practical value. Report no more than 3.

Prefer solutions that address the root cause rather than adding workarounds.

### 3. Write the complaints

For each complaint:

- Give it a short, specific title.
- Explain exactly what happened.
- Include reproduction steps when useful.
- Explain the impact on the task or development workflow.
- Recommend a concrete solution.
- Explain the tradeoffs of that solution honestly.
- Give it a score out of 5.

Do not recommend unnecessary rewrites or overengineered solutions. If a simple change solves the problem, say so.

If the proposed solution introduces more complexity than the original problem warrants, acknowledge that and recommend leaving it alone.

Do not implement anything.

## Writing Style

Write like a knowledgeable engineer explaining what annoyed them during a real task.

- Use natural, conversational language. Sound like a person, not an automated audit report.
- Be direct. Have an opinion when something is genuinely frustrating.
- Use plain words instead of corporate language or unnecessary technical jargon.
- Vary sentence length. Short statements are fine.
- Be specific. Explain what actually happened instead of saying something was inefficient or problematic.
- Use first person when it makes sense.
- Acknowledge complexity and legitimate tradeoffs.
- Recommend solutions as an engineer would when discussing improvements with their team.
- Avoid forced structure, excessive formality, and generic observations.

### Avoid AI-sounding language

Do not use:
- "Additionally", "crucial", "pivotal", "delve", "leverage", "foster", "showcase", "underscore", "landscape", or "testament".
- Empty phrases like "It is important to note", "This highlights the need", or "In today's development environment".
- Generic praise or conclusions.
- Formulaic transitions and forced lists of three.
- "Not just X, but Y" constructions.
- Excessive bolding or decorative formatting.
- Em dashes, en dashes, or parentheses. Use straightforward sentences and punctuation.
- Chatbot phrases like "I hope this helps" or "Great question".

Say what happened. Explain why it was annoying. Recommend what to do about it. Be honest about the cost.

## Scoring

Rate each complaint from 1 to 5 based on how much the problem affected the task and how worthwhile it is to address.

| Score | Meaning |
|---|---|
| 1/5 | Minor annoyance. Barely affected the task. |
| 2/5 | Small inconvenience. Added some unnecessary effort. |
| 3/5 | Noticeable friction. Slowed down the task or made it harder. |
| 4/5 | Significant problem. Caused substantial wasted time or repeated work. |
| 5/5 | Major blocker. Prevented progress, caused failure, or seriously compromised the workflow. |

## Output Format

### Complaints

1. **[Short, specific title]** · [Score]/5

   **Problem:** Explain what happened and how to reproduce it.

   **Impact:** Explain why it was frustrating or inefficient.

   **Proposed solution:** Recommend a specific, practical change.

   **Tradeoffs:** Explain what the proposed change costs or makes more complicated.

2. **[Short, specific title]** · [Score]/5

   Follow the same format.

Only include complaints that have actual merit. If nothing meaningfully slowed down the task, say so in one sentence.

## Example

### Complaints

1. **Tests require a running database** · 4/5

   **Problem:** I couldn't run the integration tests without manually starting a local MongoDB instance. Nothing in the test setup handles this, and the README doesn't mention it. A fresh developer checkout hits the same issue.

   **Impact:** Every developer has to figure out the database setup before they can run the tests. It also makes CI setup less predictable.

   **Proposed solution:** Add a Docker Compose configuration for the test database and have the test script start and stop the dependency automatically. Document the one-time Docker requirement.

   **Tradeoffs:** This adds Docker as a development dependency and introduces another configuration file to maintain. It's probably worth it, though, since it makes local testing and CI behave consistently.
