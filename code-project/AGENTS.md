# AGENTS.md

Universal operating rules for any coding agent working in this repository (Antigravity, Claude Code, Codex, Grok Build, etc.).

## 0. Choose one mode
For a standalone repo, remove the example below and delete the Hub wording in Sections 1 and 5. For a shared hub, put the customized pointer first, delete the Standalone wording in Sections 1 and 5, and omit local copies of shared profile, priorities, and decisions.

```markdown
## Shared memory & cross-project context
For work affecting strategy, priorities, positioning, business rules, or cross-project scope, start with the private hub **`[ORG/BRAIN-REPO]`** (`README.md` in the adjacent clone; if unavailable, ask for the relevant excerpt).
- Self-contained technical fixes stay in this repo.
- Keep this repo's docs focused on technical architecture, deploy steps, and repo-local progress — never copy private compliance or personal notes into code repos.
```

## 1. Read context first
Standalone: read local `PROFILE.md`, `STATE.md`, and relevant `DECISIONS.md` entries. Hub: for self-contained technical work, start with local technical docs and Git history; follow the hub pointer above when cross-project or business context matters. Do not require a second status log.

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
- Only when priorities change, replace stale actions in `STATE.md` (local in standalone mode; hub in hub mode) with a next step and source link.
- Record durable choices once: shared choices in `DECISIONS.md`, implementation details in local technical docs (never copy technical logs into the hub).
- Flag any uncommitted files or local setup steps needed on another machine.

## Project-Specific Rules
- [RULE 1 — e.g., Follow existing formatting/lint config; do not disable checks.]
- [RULE 2 — e.g., Keep docs-only edits separate from production deploys.]
