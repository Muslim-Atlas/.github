# YQ Web Studio — Developer Quickstart

Welcome to **YQ Web Studio**! Go from a brand-new laptop to shipping Jira tickets end-to-end (code -> tests -> web/mobile screenshots -> PR -> `Code Review`) using **`/onboard`**.

## 1. Zero-to-Hero Setup (Recommended)

Already cloned any repo and opened an AI agent (Antigravity, Claude Code, Codex, or Copilot CLI)? Just type:

> **`/onboard`** *(or `"Run onboard"`)*

Or run the idempotent bootstrap script directly:

- **Windows (PowerShell):**
  ```powershell
  pwsh -NoProfile -File "C:\Development\yq-web-studio\.agents\scripts\bootstrap.ps1"
  ```
  *(Preview first without making changes using `-DryRun`.)*
- **macOS / Linux (Bash):**
  ```bash
  bash .agents/scripts/bootstrap.sh
  ```
  *(Preview first without making changes using `--dry-run`.)*

### What `bootstrap` + `/onboard` Set Up
- **Core & Git:** `git` + global `user.name`/`user.email`, Node 22 LTS, `gh` CLI + `gh auth login --web`.
- **Web Screenshots:** Playwright + Chromium (`npx playwright install chromium`) for web PR visual evidence.
- **Mobile Stack:** JDK 17, Android Studio, `ANDROID_HOME` / `adb` / `emulator`, AVD check (`Pixel_7`), and `eas-cli` + `eas login`.
- **Cloud & AI MCPs:** `wrangler` + `wrangler login` (plus optional `vercel` / `@github/copilot`), and checks for **Atlassian**, **Stitch**, and **Cloudflare** MCPs.
- **Repos, Env & Skills:** Clones accessible studio repos, initializes `.env.local` from templates safely (never overwriting existing files), syncs `onboard`, `automated-pr-creator`, and `pr-autopilot` skills, and prints a **Doctor Readiness Table**.

## 2. Start the Engineering Learning Path

Once your Doctor Readiness Table is green, head straight to **Lesson 1**:
- **Confluence ENG Learning Path:** https://yqwebstudio.atlassian.net/wiki/spaces/ENG/pages/1507438

---

## Org-Wide Reusable PR Review Stack (`pr-review.yml`)

All **YQ-Web-Studio** and **Muslim-Atlas** repositories share `.github/workflows/pr-review.yml` (`actionlint` + `zizmor`, adversarial `PR-Agent` review with `gemini/gemini-flash-latest`, pure-rebase guard, and on-demand `@coderabbitai review`):

```yaml
name: PR-Agent

on:
  pull_request:
    types: [opened, reopened, synchronize, ready_for_review]
  issue_comment:
    types: [created]

permissions:
  contents: read
  issues: write
  pull-requests: write

concurrency:
  group: ${{ github.workflow }}-pr-${{ github.event.pull_request.number || github.event.issue.number || github.ref }}
  cancel-in-progress: true

jobs:
  review:
    uses: YQ-Web-Studio/.github/.github/workflows/pr-review.yml@main
    secrets: inherit
```

Requires `GEMINI_API_KEY` (or `PR_AGENT_GEMINI_API_KEY`) at the org or repository level.
