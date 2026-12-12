# [ORG / PROJECT] Brain Hub

Central private project-management and shared-context hub for all repositories, tracks, and AI assistants/bots.

**Owner:** [OWNER NAME]  
**Purpose:** Single source of truth for profile/privacy boundaries, cross-project priorities, business/legal status, and settled decisions. Application code and technical deploy docs stay in their own satellite repositories.

## Repo map
- `STATE.md` — Active focus, blockers/gates, top 3 next actions, and recent completions across all tracks
- `PROFILE.md` — Shared bio/org info, schedule, compliance, and privacy boundaries
- `DECISIONS.md` — Append-only dated log of settled choices (newest at top)
- `tracks/` — One concise status file per active workstream/product
- `bots/` — Bot roster, scopes, and single designated write targets

## Governance rules (every bot and coding agent must obey)

1. **Single source of truth (hub-and-spoke):** This hub owns business status, legal/compliance context, personal/org boundaries, and cross-track priorities. Satellite code repos own technical architecture, deploy mechanics, and repo-local engineering logs only — never duplicate business status across code repos.
2. **Read broadly, write narrowly:** Any bot may read `STATE.md`, `PROFILE.md`, and `DECISIONS.md`. Each bot may ONLY write to its single designated file listed in `bots/BOT-ROSTER.md` to prevent merge conflicts and context drift.
3. **File size cap (~150 lines max per file):** Keep every file concise and scannable. Archive settled items as one-line dated bullets in `DECISIONS.md` and prune stale notes.
4. **Human-gated external actions:** No bot may send external emails, submit applications/forms, publish publicly, or contact prospects without explicit human approval.
5. **Repo pointer rule:** Paste the canonical pointer block below at the top of every satellite code repo's `AGENTS.md`.

## Canonical `AGENTS.md` pointer block (paste at top of every satellite code repo)
```markdown
## Shared memory & cross-project context
Cross-project strategy, business/legal status, and settled decisions live in the private hub **`[ORG/BRAIN-REPO]`** (local: `~/Documents/GitHub/[BRAIN-REPO]`).
- Read `STATE.md`, `PROFILE.md`, `DECISIONS.md`, and the relevant `tracks/*.md` file there before acting on strategy, positioning, or priorities.
- Keep this repo's docs focused on technical architecture, deploy steps, and repo-local progress — never copy private compliance or personal notes into code repos.
```
