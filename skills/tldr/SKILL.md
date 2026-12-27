---
name: tldr
description: Use when the user says "tldr" or "TLDR", or asks to be caught up on a thread. Verifies current state and recommends CONTINUE or DROP.
---

# TLDR

## Trigger

Run this skill when the user says "tldr" (any capitalization). Saying "tldr" alone asks for a catch-up. It does not authorize cleanup.

## Overview

Bring the user back up to speed on an existing thread with minimal cognitive load.

Review the conversation, related files, branches, PRs, issues, and current codebase. Determine what the work was about, what has happened, whether it is still needed, and what should happen next.

Prioritize the current state over historical details.

## 1. Reconstruct the work

Inspect:

* The conversation and previous decisions.
* Related branches, PRs, and issues.
* Current PR reviews and CI status.
* Recent changes to the default branch.
* Relevant implementation and remaining TODOs.

Verify the live state. Do not rely solely on previous conversation summaries or stale local information.

## 2. Decide what happens next

Choose one outcome.

### CONTINUE

Use when the work remains relevant or the decision to abandon it is uncertain.

* Identify what remains to be done.
* Check whether the current implementation still fits the codebase.
* Update the branch against the latest default branch when appropriate.
* Run focused checks.
* Preserve uncommitted user changes.
* Identify the next concrete action.

Do not rewrite or push changes unless necessary.

### DROP

Use when the work is clearly obsolete, completed elsewhere, or no longer worth pursuing.

When the user authorizes catch-up cleanup, you may:

* Close this thread's open PRs and issues.
* Post required teammate handoff comments.
* Stop processes and resources started by this task.
* Remove temporary branches and resources owned by this task.
* Settle the thread in T3 Code.

Only clean up resources with verified task ownership. Leave user-owned changes and shared resources untouched.

In T3 Code, call `t3_thread_organize` with `settle` after all required cleanup and comments succeed. Make it the final tool call. If an action fails, report the blocker and leave the thread unsettled.

## 3. Provide a TLDR

Keep the summary short and practical. The user should understand the situation in approximately 15 seconds.

Use this format:

**What this is:** One sentence explaining the original goal.

**Status:** What has been completed and the current state of related PRs, issues, and implementation.

**Remaining:** The actual outstanding work, or state that nothing remains.

**Recommendation:** CONTINUE or DROP, with one concrete next action.

Link relevant PRs and issues.

Avoid commit histories, detailed diffs, and unnecessary technical explanations.

## Principles

* Focus on the current state, not the history.
* Verify related work before recommending DROP.
* Prefer CONTINUE when the evidence is uncertain.
* Preserve user-owned work.
* Be direct about incomplete work and blockers.
* Recommend the smallest useful next step.
* Keep the final summary concise.
* Do not settle a thread unless the required cleanup succeeds.