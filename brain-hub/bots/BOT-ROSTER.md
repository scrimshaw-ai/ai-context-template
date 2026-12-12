# bots/BOT-ROSTER.md

Single designated write file per bot. Any bot may read `STATE.md`, `PROFILE.md`, and `DECISIONS.md`. Write only to the listed target to prevent conflicts and drift.

| Bot / Assistant | Scope | Designated output | Notes |
| :--- | :--- | :--- | :--- |
| **Chief / Coordinator Bot** | Cross-track priority queue and coordination | `bots/chief-of-staff.md` | Reads all tracks; writes priorities/coordination only. |
| **[Track A] Bot** | [Track A scope: offers, roadmap, leads, next actions] | `tracks/[track-a].md` | Keeps Track A separate from other tracks. |
| **[Track B] Bot** | [Track B scope: product/feature roadmap] | `tracks/[track-b].md` | Product status only. |
| **Coding Agents** | Repo-local implementation and technical docs | Satellite repo `docs/PROGRESS.md` + hub `STATE.md` / `DECISIONS.md` on closeout | Follow each satellite repo's `AGENTS.md`. |
