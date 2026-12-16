# [ORG / PROJECT] Brain Hub

Central private project-management and shared-context hub for all repositories, tracks, and AI assistants/bots.

**Owner:** [OWNER NAME]  
**Purpose:** Single source of truth for profile/privacy boundaries, cross-project priorities, business/legal status, and settled decisions. Application code and technical deploy docs stay in their own satellite repositories.

## Resume work without the old chats

Check Git status and compare with the remote in this hub and any repo you need. Preserve local edits and resolve divergence before relying on a stale copy. Read `PROFILE.md` for boundaries, `STATE.md` for priorities, and the relevant entries in `DECISIONS.md` for why. If the hub is unavailable, ask for access or a current excerpt rather than guessing. Keep local clones side by side in your development folder (for example, `~/Developer` on Mac or your projects folder on PC).

Use this README to map workspaces to existing sources, not to summarize their status. For example:

| Workspace | Open | Authoritative source |
| --- | --- | --- |
| Business operations | Private hub | [Launch checklist] for task completion; [restricted records folder] for signed originals |
| Website | [Site repo] alongside the hub | Site `AGENTS.md` for engineering rules, Git for changes, deployment docs for release steps |

**Closeout:** Update each changed fact in its owning source only. In `STATE.md`, replace stale priorities with the next action and a pointer, not a copy of the checklist. Record a durable decision once in `DECISIONS.md`. Skip unchanged files. Sync approved changes before switching machines; flag anything still local. Bot write limits still apply.

## Repo map
- `AGENTS.md` / `CLAUDE.md` — Thin pointer shims to `README.md` (no duplicated rules; verify tool discovery—some agents read `AGENTS.md` natively, Claude Code imports it via `@AGENTS.md`, and Gemini CLI can point to it via `.gemini/settings.json`).
- `STATE.md` — Priorities and next actions; point to the checklist or tracker that owns completion.
- `PROFILE.md` — Shared bio/org info, schedule, compliance, and privacy boundaries
- `DECISIONS.md` — Append-only dated log of settled choices (newest at top)
- `tracks/` — Optional dated bot reports. Treat inactive reports as history, not a second task list.
- `bots/` — Bot roster, scopes, and single designated write targets

## Governance rules (every bot and coding agent must obey)

1. **Single source of truth (hub-and-spoke):** This hub owns business status, legal/compliance context, personal/org boundaries, and cross-track priorities. Satellite code repos own technical architecture, deploy mechanics, and repo-local engineering logs only — never duplicate business status across code repos.
2. **Write boundaries:** Autonomous bots may only update their designated report in `bots/BOT-ROSTER.md`. Reports propose changes; a human or authorized interactive assistant reconciles them in the owning source. Never treat a paused report as live status.
3. **Keep it short:** Replace stale priorities. Use Git history for old snapshots, not a rolling log. Record only durable decisions and their rationale in `DECISIONS.md`.
4. **Human-gated external actions:** No bot may send external emails, submit applications/forms, publish publicly, or contact prospects without explicit human approval.
5. **Repo pointer rule:** Paste the canonical pointer block below at the top of every satellite code repo's `AGENTS.md`.

## Canonical `AGENTS.md` pointer block (paste at top of every satellite code repo)
```markdown
## Shared memory & cross-project context
For work affecting strategy, priorities, positioning, business rules, or cross-project scope, start with the private hub **`[ORG/BRAIN-REPO]`** (`README.md` in the adjacent clone; if unavailable, ask for the relevant excerpt).
- Self-contained technical fixes stay in this repo.
- Keep this repo's docs focused on technical architecture, deploy steps, and repo-local progress — never copy private compliance or personal notes into code repos.
```
