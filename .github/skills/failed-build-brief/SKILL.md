---
name: failed-build-brief
description: "Use whenever an agent investigates or delegates a CI failure."
---

# Failed Build Brief

Use this workflow to investigate a failed CI run. Investigations are read-only except for the isolated local testing exception below.

## Brief template

| Field | Details |
|---|---|
| Goal | Identify the likely cause of the CI failure. |
| Context | Failed run ID, PR commit SHA, failed step log, PR diff, and `.github/workflows/ci.yml`. |
| Boundaries | Read only, except for the isolated local testing exception below; do not edit code, rerun CI, publish comments, or merge. |
| Output | Likely cause, cited evidence, uncertainty, and next useful check. |
| Success check | Evidence matches the run ID and commit; label anything not verified. |

## Procedure

1. Confirm the failed run ID, the commit SHA tested by that run, and the PR head SHA. If they differ, identify the relationship or mark it **Not verified**.
2. Read the failed step's log, the PR diff for the relevant commit, and `.github/workflows/ci.yml`.
3. Trace the failure to the narrowest likely cause. Keep observations separate from hypotheses.
4. Check that each cited log or diff item belongs to the confirmed run and commit. Mark any unavailable or unconfirmed detail as **Not verified**.
5. Return the report below. Delegated investigators should cover only their assigned evidence and mark missing context as **Not verified**; the delegating agent combines their findings and checks that the evidence refers to the same run and commits.

## Isolated local testing exception

The `test-investigator` may create an isolated worktree at the specified PR commit, install dependencies, and run the requested local checks there. These operations must not change the original checkout or edit source code. Do not rerun CI, publish comments, or merge. Other investigators remain read-only.

## GOAT-specific checks

- An `Order` field error usually means a field was renamed in `src/orders` but a consumer such as `src/billing` or the storefront types in `web/src` was not updated.
- A compiler suggestion such as “Did you mean” is a hint to investigate, not a fix. Verify the intended field against the change and its consumers before describing a cause.

## Report format

### Likely cause

State the most likely cause and distinguish it from confirmed facts.

### Cited evidence

Cite the failed run ID, tested commit SHA, relevant failed-step log lines, PR diff, and workflow configuration as applicable.

### Uncertainty

List unresolved questions and label anything not verified.

### Next useful check

Suggest the next read-only check that would most efficiently confirm or rule out the likely cause.
