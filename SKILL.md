---
name: orchestrate-issues
description: Orchestrate a PRD issue queue with worker and reviewer subagents.
disable-model-invocation: true
---

# Orchestrate Issues

Run an issue queue from a PRD by treating the main agent as the orchestrator and each issue as an isolated worker/reviewer loop. Use this when the user wants subagents to implement multiple independent issues without manually opening a fresh session for each one.

## Core Rule

One issue owns one execution context. Spawn workers with `fork_context=false` unless the user explicitly asks to inherit context. Pass only the PRD files, the single issue, acceptance criteria, repo path, and narrow ownership boundaries.

If subagent tools are not visible, search for multi-agent or subagent tools. If no such tools are available, fall back to the `ask-matt` pattern: one fresh human-started session per issue.

## Inputs

Collect or infer:

- PRD file or files.
- Issue queue, including status and priority.
- Maximum parallel workers. Default to `1` unless issues have disjoint write scopes.
- Review policy: default to reviewer subagent before acceptance.
- Merge policy: default to no commit, push, or merge unless the user explicitly asks.

The inputs are complete when every ready issue has enough context to be implemented without prior chat history.

## Queue Pass

Inspect the queue and pick ready issues. Do not triage `/to-issues` output unless the user says the issues are raw or untrusted.

For each selected issue, define and record before spawning:

- Worker ownership: files, modules, or responsibility.
- Acceptance criteria from the issue and PRD.
- Conflicts or dependencies with other active issues.
- The exact PRD and supporting files to pass to that worker.

The pass is complete when selected issues have non-overlapping ownership or are reduced to a single serial issue.

## Worker Loop

Spawn one worker per selected issue with `fork_context=false`. Tell the worker it is not alone in the codebase, must not revert others' edits, and must implement only its assigned issue.

Use [references/prompts.md](references/prompts.md) when you need exact worker or reviewer prompt templates.

While workers run, do only non-overlapping orchestrator work: prepare the next issue, inspect queue state, or gather PRD paths. Do not duplicate the worker's implementation.

The worker loop is complete when each worker reports changed files, tests run, blockers, and follow-up recommendations.

## Review Loop

Review each worker result with a separate reviewer context using `fork_context=false`. Give the reviewer only:

- PRD file or files.
- The single issue.
- The worker final report.
- The diff.
- Relevant test output.

Ask for findings ordered by severity. The reviewer should check issue fit, overreach, regressions, missing tests, and follow-up needs.

The review loop is complete when every worker result has either no blocking findings or a concrete revision request.

## Revision Loop

If review finds blocking issues, send targeted notes back to the original worker when the fix depends on that worker's context. Spawn a new worker only when the original worker is unavailable or the required fix is independent.

Repeat review only on the revised diff or the affected area. Do not reopen settled parts of the issue unless the revision changes them.

The revision loop is complete when blocking findings are fixed, converted into follow-up issues, or the issue is marked blocked with the reason.

## Final Gate

The orchestrator decides the issue status; do not outsource the final gate. Before marking done, verify:

- The issue acceptance criteria are satisfied.
- The implementation did not intentionally expand scope.
- Tests were run or the absence of tests is explained.
- Follow-up issues are recorded when needed.
- Worker and reviewer agents that are no longer needed are closed.

The run is complete when every selected issue is marked `done`, `blocked`, or `needs-revision`, and the user receives a concise status report.
