---
name: pr-plan
description: Fetch all PR comments and reviews for the current branch, triage them with the user, and produce an implementation plan. Use when you want to plan how to respond to a pull request review.
allowed-tools: [Read, Bash, Glob, Grep, AskUserQuestion, EnterPlanMode, ExitPlanMode, Task]
---

# PR Plan

Review all feedback on the current branch's pull request, triage each comment with the user, explore the codebase, and produce a structured implementation plan.

## Phase 0 — Enter Plan Mode

Call `EnterPlanMode` immediately. All subsequent work happens in plan mode.

## Phase 1 — Validate Context

Run the following checks in order. On failure, print a clear message and stop (do NOT call `ExitPlanMode` for these hard-stop errors):

1. Check this is a git repository:
   ```bash
   git rev-parse --is-inside-work-tree
   ```
   If it fails → print "Not inside a git repository. Please run /pr-plan from within a git repo." and stop.

2. Get the current branch:
   ```bash
   git branch --show-current
   ```
   If output is empty (detached HEAD) → print "You are in a detached HEAD state. Please checkout a branch first." and stop.

3. Fetch PR metadata:
   ```bash
   gh pr view --json number,title,url,state,author,body
   ```
   If this fails (no PR found) → print "No open pull request found for branch '<branch>'. Create a PR first or push the branch to GitHub." and stop.

4. Check PR state: if `state` is `MERGED` or `CLOSED` → print "PR #<number> is <state> and can no longer receive changes. Checkout an open PR branch to use /pr-plan." and stop.

Store: `PR_NUMBER`, `PR_TITLE`, `PR_URL`, `PR_BRANCH`, `PR_AUTHOR`.

## Phase 2 — Fetch All Feedback

Fetch feedback from three channels. Failures in any single channel are non-fatal — note the failure and continue.

**Top-level PR comments:**
```bash
gh pr view --json comments
```

**Reviews (with review body and state):**
```bash
gh pr view --json reviews
```

**Inline code review comments:**

First resolve owner/repo:
```bash
gh repo view --json owner,name -q '"\(.owner.login)/\(.name)"'
```

Then fetch inline comments:
```bash
gh api repos/{owner}/{repo}/pulls/{PR_NUMBER}/comments
```

If `gh` is not authenticated, surface the error as-is and suggest running `gh auth login`.

## Phase 3 — Check for Feedback

Count total items across all three channels. If count is zero:
- Print "PR #<number> has no review comments or feedback yet. Nothing to plan."
- Call `ExitPlanMode`
- Stop.

Print: `Fetched <n> comments (<r> reviews, <t> top-level, <i> inline). Starting triage…`

## Phase 4 — Codebase Exploration

For all comments collectively, launch up to 3 parallel Explore subagents via the Task tool. Use 1 agent when all comments touch a single file; use up to 3 when they span multiple areas or files.

**Step 1 — Launch Explore subagents (up to 3 in parallel)**

Each agent has a specific focus:
- **File context agent**: For each inline comment, read the referenced file around the referenced line, the surrounding functions/classes, and any related test files.
- **PR diff agent**: Fetch the PR diff (`gh pr diff <PR_NUMBER> | head -500`) and summarize all changed hunks.
- **Pattern/convention agent**: Grep for conventions, similar implementations, or related tests that are relevant to the comment topics.

Launch all applicable agents in a single parallel call. Collect all results before proceeding.

**Step 2 — Launch 1 Plan agent**

Feed all Explore results to a single Plan agent (subagent_type: Plan). For each comment, ask the Plan agent to:
- Summarize what code is affected
- Synthesize a concrete one-line suggested action (imperative verb, e.g. "Extract timeout into a named constant `REQUEST_TIMEOUT_MS`")

Collect the Plan agent's per-comment suggestions before proceeding to triage.

## Phase 5 — Triage

Group all comments into consecutive batches of up to 10. For each batch, issue **one** `AskUserQuestion` call containing up to 4 question entries — one per comment in the batch.

Each question entry in the call:
- **header**: short label, max 12 chars — e.g. `Comment 1`, `Comment 2` (use the global comment index, not the batch index)
- **question**: the full comment rendered inline, including:
  - `[<n> of <total>] <Type> by <author>`
  - File and line number (if inline)
  - Diff hunk (if available, last 4 lines)
  - Full comment body
- **options** (exactly 2):
  - `Include` — description: "<suggested action produced by the Plan agent in Phase 4 for this comment>"
  - `Skip` — ignore this comment
- `multiSelect: false` — single choice per comment
- The built-in "Other" free-text input handles custom instructions like "yes, but use approach X"

Collect all answers for the batch before moving to the next batch. Continue until all comments are triaged.

Record each response as one of:
- **INCLUDE** — `Include` selected
- **SKIP** — `Skip` selected
- **INCLUDE_WITH_NOTE** — "Other" free-text used (include with the user's note)

After all comments are triaged, print a summary:

```
### Triage Summary
- Include:  <n> items
- Skip:     <n> items
```

If zero items are included:
- Print "No comments selected for the plan. Nothing to implement."
- Call `ExitPlanMode`
- Stop.

## Phase 6 — Write the Plan → ExitPlanMode

For each included comment, the context and approach were already gathered in Phase 4 — use that material directly when writing the Approach and Files affected fields below.

Produce a structured plan document in this format:

```
# PR Review Implementation Plan
## PR: <title> (#<number>)
## Branch: <branch>

### Summary
<1–3 sentences describing the overall scope of changes>

### Items to Address

#### 1. <short title>
- **Source:** <author> — <Review / Top-level comment / Inline: file:line>
- **Feedback:** "<verbatim quote>"
- **Approach:** <specific changes to make, naming files and functions>
- **Files affected:** <list>
- **Tests:** <what to add or update>
- **User notes:** <any instructions the user gave during triage, or omit>

[repeat for each included item]

### Suggested Order of Changes
[Ordered list that minimises merge conflicts and respects logical dependencies]

### Open Questions
[Any ambiguities or decisions still needed — omit section if none]
```

Once the plan text is complete, call `ExitPlanMode`.

## Edge Cases

| Situation | Behaviour |
|-----------|-----------|
| Not a git repo | Print message, stop (no ExitPlanMode) |
| Detached HEAD | Print message, stop (no ExitPlanMode) |
| No PR for branch | Print message, stop (no ExitPlanMode) |
| PR is MERGED or CLOSED | Print message, stop (no ExitPlanMode) |
| PR has no feedback | Print message, call ExitPlanMode, stop |
| All comments skipped | Print message, call ExitPlanMode, stop |
| `gh` not authenticated | Surface `gh` error, suggest `gh auth login` |
| Inline comments API fails | Note failure, continue with other channels |
