---
name: pr-autopilot
description: >
  Use when a Pull Request has been opened or updated and needs autonomous end-to-end
  monitoring across CI checks, PR-Agent review findings, on-demand CodeRabbit review,
  Lead reviewer assignment, and Jira Code Review transition.
---

# PR Autopilot — Autonomous PR Review & Fix Loop

## Overview
Drives a Pull Request from creation to Lead-review readiness with zero wasted LLM polling tokens. All polling is offloaded to the deterministic `gh`-CLI watcher `pr-autopilot.ps1`, keeping the agent focused strictly on diagnosing failures and fixing code.

**Watcher Script:**
- Control room: `C:\Development\yq-web-studio\.agents\scripts\pr-autopilot.ps1`
- Repo-local (if synced via `YQ-Web-Studio/.github`): `.agents/scripts/pr-autopilot.ps1`

---

## Autonomous State Machine

Execute these steps in strict order after opening or pushing to a PR. Whenever you push new commits in any fix loop, **always restart at Step 2** for the new `HEAD` SHA.

```
[Step 1: Open PR via automated-pr-creator]
                  │
                  ▼
      [Step 2: wait-ci] ──(CI_FAILED)──► Inspect logs / rerun flake or fix + push ──┐
                  │                                                                  │
             (CI_GREEN)                                                              │
                  │                                                                  │
                  ▼                                                                  │
   [Step 3: wait-pr-agent] ──(CHANGES_REQUESTED)──► Fix all findings + push ─────────┤
                  │                                                                  │
          (PR_AGENT_GREEN)                                                           │
                  │                                                                  │
                  ▼                                                                  │
[Step 4: trigger-coderabbit + wait-coderabbit]                                       │
   ├──(CODERABBIT_CHANGES_REQUESTED)──► Fix findings + push ─────────────────────────┘
   ├──(CODERABBIT_RATE_LIMITED)───────► Skip gracefully ──┐
   └──(CODERABBIT_GREEN)──────────────────────────────────┤
                                                          ▼
                       [Step 5: Request Lead Review + Transition Jira to Code Review]
```

---

### Step 1: Push Branch & Open PR
**REQUIRED SUB-SKILL:** Use `automated-pr-creator` to run tests, capture visual evidence, verify Gate 3 confirmation, push the branch, and open the PR.

Record `<owner/repo>` and `<pr-number>` from the created PR URL.

---

### Step 2: Watch CI (`wait-ci`)
Run the deterministic CI watcher:
```powershell
pwsh -NoProfile -File C:\Development\yq-web-studio\.agents\scripts\pr-autopilot.ps1 -Repo <owner/repo> -PrNumber <pr-number> -Action wait-ci
```

Parse the JSON `status` field:
- **`CI_GREEN`**: All non-skipped CI checks (including `actionlint + zizmor`) passed on `headSha`. Proceed to **Step 3**.
- **`CI_FAILED`**:
  1. Inspect `failedChecks` URLs from the JSON output and view failed logs:
     ```bash
     gh run view <run-id> --repo <owner/repo> --log-failed
     ```
  2. **Transient flake** (runner timeout, npm registry hiccup, network blip): rerun only failed jobs and re-run **Step 2**:
     ```bash
     gh run rerun <run-id> --repo <owner/repo> --failed
     ```
  3. **Code/test/lint failure**: fix the root cause, run local verification tests, commit, `git push`, and restart at **Step 2**.
- **`TIMEOUT`**: Inspect `gh pr checks <pr-number> --repo <owner/repo>` and report the stalled check.

---

### Step 3: Watch PR-Agent (`wait-pr-agent`)
Run the PR-Agent watcher:
```powershell
pwsh -NoProfile -File C:\Development\yq-web-studio\.agents\scripts\pr-autopilot.ps1 -Repo <owner/repo> -PrNumber <pr-number> -Action wait-pr-agent
```

Parse the JSON `status` field:
- **`PR_AGENT_GREEN`**: `PR-Agent Review` completed on `headSha` with zero active findings and no `CHANGES_REQUESTED`. Proceed to **Step 4**.
- **`PR_AGENT_CHANGES_REQUESTED`**:
  1. Read every entry in `findings` (plus inline PR comments if additional context is needed).
  2. Fix all valid findings, verify locally with tests/lint (and refresh `.github/pr-evidence/` screenshots if UI changed), commit, and `git push`.
  3. **Return to Step 2** (`wait-ci` -> `wait-pr-agent`) so the new `headSha` is re-verified end-to-end.
- **`TIMEOUT`**: Check the `PR-Agent` workflow run via `gh run list --repo <owner/repo> --workflow "PR-Agent"`. If the workflow never triggered, post `/review` only after confirming no run is active.

---

### Step 4: On-Demand CodeRabbit Gate (`trigger-coderabbit` + `wait-coderabbit`)
**Quota Rule:** Only enter Step 4 once **both** CI and PR-Agent are green on the current `headSha`.

1. Trigger CodeRabbit (idempotent — skips if `headSha` already has a completed review or is in progress):
   ```powershell
   pwsh -NoProfile -File C:\Development\yq-web-studio\.agents\scripts\pr-autopilot.ps1 -Repo <owner/repo> -PrNumber <pr-number> -Action trigger-coderabbit
   ```
2. Wait for CodeRabbit to finish:
   ```powershell
   pwsh -NoProfile -File C:\Development\yq-web-studio\.agents\scripts\pr-autopilot.ps1 -Repo <owner/repo> -PrNumber <pr-number> -Action wait-coderabbit
   ```
3. Handle the JSON `status` field:
   - **`CODERABBIT_RATE_LIMITED`**: CodeRabbit quota/rate limit reached. Log the notice and **skip gracefully to Step 5** (do not block the PR on external quota).
   - **`CODERABBIT_CHANGES_REQUESTED`**: Fix all actionable `findings`, verify locally, commit, `git push`, and **return to Step 2** (CI -> PR-Agent -> CodeRabbit on the new `headSha`).
   - **`CODERABBIT_GREEN`**: Proceed to **Step 5**.
   - **`TIMEOUT`**: Inspect PR comments (`gh pr view <pr-number> --repo <owner/repo> --comments`) for silent quota/service errors before deciding whether to retry or escalate.

---

### Step 5: Request Lead Review & Transition Jira
Once automated gates are complete:

1. **Assign Lead Reviewer (`YusufQuresh1`):**
   ```bash
   gh pr edit <pr-number> --repo <owner/repo> --add-reviewer YusufQuresh1
   ```
   - GitHub rejects `--add-reviewer` when the PR author is `YusufQuresh1` (cannot request review from self). On that error, post a Lead-ready comment instead:
     ```bash
     gh pr comment <pr-number> --repo <owner/repo> --body "@YusufQuresh1 Automated gates (CI, PR-Agent, CodeRabbit) are complete on HEAD \`<headSha>\`. Ready for Lead review."
     ```

2. **Transition Linked Jira Ticket to `Code Review`:**
   - Extract the Jira issue key matching `[A-Z]+-\d+` from the branch name, PR title, or PR body.
   - Use Atlassian MCP (`getJiraIssue` + `transitionJiraIssue`) to locate the `Code Review` transition ID for that issue and transition it to `Code Review`.

---

## Script Quick Reference

| Flag / Action | Purpose | Output `status` Values |
| :--- | :--- | :--- |
| `-Action status` | Single-shot snapshot of HEAD, CI, PR-Agent, CodeRabbit | Combined JSON (`ci`, `prAgent`, `codeRabbit`) |
| `-Action wait-ci` | Poll non-skipped CI checks (excluding PR-Agent & CodeRabbit) | `CI_GREEN`, `CI_FAILED`, `TIMEOUT` |
| `-Action wait-pr-agent` | Poll PR-Agent check + `pr-agent-review-state:v1` bound to HEAD | `PR_AGENT_GREEN`, `PR_AGENT_CHANGES_REQUESTED`, `TIMEOUT` |
| `-Action trigger-coderabbit` | Post `@coderabbitai review` only if HEAD has no completed review | `TRIGGERED`, `ALREADY_REVIEWED`, `ALREADY_IN_PROGRESS` |
| `-Action wait-coderabbit` | Poll CodeRabbit reviews, inline comments, and rate-limit replies | `CODERABBIT_GREEN`, `CODERABBIT_CHANGES_REQUESTED`, `CODERABBIT_RATE_LIMITED`, `TIMEOUT` |

Default parameters: `-LeadUser "YusufQuresh1"`, `-PollSeconds 20`, `-MaxWaitMinutes 15`.

---

## Common Mistakes

- **Polling in an LLM loop with `sleep` + `gh pr view`:** Always run `pr-autopilot.ps1` so polling consumes zero LLM tokens.
- **Triggering CodeRabbit before CI + PR-Agent pass:** Wastes hourly/plan CodeRabbit quota on commits that will be immediately overwritten.
- **Proceeding after pushing a fix without returning to Step 2:** Stale checks on the prior SHA do not cover the new commit; always re-verify from `wait-ci`.
- **Treating `CODERABBIT_RATE_LIMITED` as a hard failure:** Skip gracefully to Step 5 and note it in your final summary.
