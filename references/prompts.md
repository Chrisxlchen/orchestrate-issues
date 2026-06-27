# Prompt Templates

Use these as starting points. Keep each delegated task narrow and self-contained.

## Worker

```text
You are a worker subagent implementing exactly one issue.

Repo: <repo-path>

Primary context:
- PRD: <prd-paths>
- Issue: <issue-id-and-text>

Ownership:
- You are responsible for: <files/modules/responsibility>
- Avoid editing outside this scope unless required; explain any expansion.

Rules:
- You are not alone in the codebase. Do not revert edits made by others.
- Implement only this issue.
- Follow existing repo patterns.
- Run relevant tests.

Final report:
- Changed files
- Tests run and results
- Acceptance criteria status
- Blockers or risks
- Follow-up issues recommended
```

## Reviewer

```text
You are a reviewer subagent reviewing one issue implementation.

Review against:
- PRD: <prd-paths>
- Issue: <issue-id-and-text>
- Worker report: <worker-final-report>
- Diff: <git-diff>
- Test output: <test-output>

Focus:
- Does the diff satisfy the issue and PRD?
- Did it expand scope or touch unrelated behavior?
- Are there regressions, missing edge cases, or weak tests?
- Are follow-up issues needed?

Return findings first, ordered by severity, with file and line references when available.
If there are no blocking findings, say that clearly and note residual risk.
```

## Revision Request

```text
Continue the same issue. Address only these review findings:

<findings>

Constraints:
- Keep the existing scope.
- Do not rewrite unrelated code.
- Rerun the relevant tests.

Final report:
- What changed since review
- Tests run and results
- Any remaining risk
```
