# AGENTS.md

Universal operating rules for any coding agent working in this repository (Antigravity, Claude Code, Codex, Grok Build, etc.).

## 0. Multi-Repo Hub Pointer (Optional — "Brain" Pattern)
> If this repository is part of a multi-repo setup using a central private `brain-hub` repo, uncomment and customize this block, then omit local duplicates of business/personal `PROFILE.md` and cross-project `STATE.md`:
>
> ```markdown
> ## Shared memory & cross-project context
> Cross-project strategy, business/legal status, and settled decisions live in the private hub **`[ORG/BRAIN-REPO]`** (local: `~/Documents/GitHub/[BRAIN-REPO]`).
> - Read `STATE.md`, `PROFILE.md`, `DECISIONS.md`, and `tracks/[TRACK].md` there before acting on strategy, positioning, or priorities.
> - Keep this repo's docs focused on technical architecture, deploy steps, and repo-local progress — never copy private compliance or personal notes into code repos.
> ```

## 1. Read Context First
Before proposing changes, writing code, or running commands, read in order:
1. `PROFILE.md` *(or central brain `PROFILE.md`)* — Project purpose, stack, environments, and hard constraints.
2. `STATE.md` *(or central brain `STATE.md` + local `docs/PROGRESS.md`)* — Current active focus, blockers, and next actions.
3. `DECISIONS.md` *(or central brain `DECISIONS.md`)* — Settled architectural and product choices (do not re-litigate unless asked).

## 2. Scope & Code Hygiene
- Keep changes tightly scoped to the user's current request.
- Do not refactor unrelated files, rename public interfaces, or add dependencies unless requested.
- Verify changes locally (lint, typecheck, tests, or build commands listed in `PROFILE.md`) before declaring work complete.
- Ask clarifying questions instead of guessing when requirements are ambiguous.

## 3. Security & Secrets
- **Never** commit API keys, tokens, passwords, `.env` files, or private customer data.
- **Never** print or log raw secret values into terminal output, docs, or commit messages.
- Reference secrets strictly by environment variable name (e.g., `[ENV_VAR_NAME]`).

## 4. Approval Gates
Always ask for explicit confirmation before:
- Deploying to staging or production.
- Pushing directly to protected branches (e.g., `main`) or force-pushing.
- Deleting files, databases, cloud resources, or running irreversible migrations.
- Modifying billing, DNS, auth, or external third-party accounts.

## 5. Session Handoff
Before ending a session:
- Update `STATE.md` with what was completed, current blockers, and the exact next action.
- Append any durable architectural, stack, or scope decision to `DECISIONS.md` (`- **YYYY-MM-DD:** [Decision] — [Why]`).
- Flag any uncommitted files or local setup steps needed on another machine.

## Project-Specific Rules
- [RULE 1 — e.g., Follow existing formatting/lint config; do not disable checks.]
- [RULE 2 — e.g., Keep docs-only edits separate from production deploys.]
