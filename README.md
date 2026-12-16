# AI Context Template

A vendor-neutral starter kit for keeping AI assistants grounded, consistent, and portable across sessions, repositories, and platforms.

Works with **Antigravity, Claude Code, Codex, Grok Build** (code repos) and **ChatGPT, Claude, Gemini, Grok** (business workflows).

---

## Choose Your Template

| Template | Use it when... | Best for | Where to store it |
| :--- | :--- | :--- | :--- |
| **[`brain-hub/`](brain-hub/)** | You manage **multiple repos, tracks, or AI bots** and want one single source of truth | Multi-repo founders, operators running multiple bots/assistants | Private Git repo (e.g., `<org>-brain`) outside cloud sync |
| **[`code-project/`](code-project/)** | You are building or maintaining a software repo, script, or data pipeline with coding agents | Developers, technical founders, data teams | Local Git folder **outside** cloud sync (e.g., `~/Developer` on Mac or your projects folder on PC) |
| **[`business-vault/`](business-vault/)** | You want a portable, plain-English "context vault" for daily operations, writing, and SOPs | Small-business owners, solo operators, non-technical teams | Copy directly into **Google Drive, OneDrive**, or a plain local folder |
| **[`guides/`](guides/)** | You want plain-English reference guides, tool comparisons, and decision trees for choosing simple AI & automation workflows | Small-business operators, solo consultants, non-technical teams | Read directly on GitHub or share individual `.md` guides with staff |

> **Storage rule:** Keep local Git repositories **outside** iCloud Drive, OneDrive, or Dropbox synced folders — cloud sync corrupts `.git` internals and causes lock conflicts. Use GitHub for code sync, and copy `business-vault/` directly into Google Drive or OneDrive for non-technical workflows.

---

## Single-Repo vs. Multi-Repo ("Brain" Hub-and-Spoke)

When you only have **one** project, keep `AGENTS.md`, `PROFILE.md`, `STATE.md`, and `DECISIONS.md` directly inside that repo (`code-project/`).

As soon as you have **two or more repos** (or multiple AI bots reading your work), duplicating status and decisions across repos causes drift. Switch to the **hub-and-spoke ("brain") pattern**:

1. **One private `brain-hub` repo** owns all shared profile/privacy rules (`PROFILE.md`), cross-project status (`STATE.md`), settled decisions (`DECISIONS.md`), optional dated bot reports (`tracks/`), and bot write boundaries (`bots/`).
2. **Each satellite code repo** keeps technical documentation and a pointer to the private hub README. Do not initialize a second profile, status log or decision log for the same facts.
3. **Never copy private business, legal, or personal context into public code repos.** Update it once in the brain repo so every bot and coding agent reads the same ground truth.

---

## How to Enable as a GitHub Template Repository

1. Push this repository to GitHub (private or public).
2. Open the repository on GitHub → **Settings** → **General**.
3. Check **Template repository**.
4. For each new project, click **Use this template → Create a new repository**, keep whichever subfolder fits (`brain-hub/`, `code-project/`, or `business-vault/`), and delete the others.

---

## Optional 5-Bullet Session Closeout Prompt

Use this when a handoff would help. A chat summary is not a second permanent log. If nothing changed, no file edit is needed.

```text
Before we wrap up, give me a concise 5-bullet session closeout:
1. Completed — what was finished or verified in this session.
2. New decisions / pivots — any settled choices and why we made them.
3. Current blockers / open questions — anything waiting on input or external setup.
4. Next action — the single concrete step to start the next session.
5. What to save — name the one source for each change and flag unsynced work. Skip unchanged files. In hub mode, use the hub README workspace map; link to details rather than duplicating them in STATE.md.
```

---

## Repository Structure

```text
ai-context-template/
├── README.md
├── .gitignore
├── brain-hub/
│   ├── AGENTS.md
│   ├── CLAUDE.md
│   ├── README.md
│   ├── PROFILE.md
│   ├── STATE.md
│   ├── DECISIONS.md
│   ├── tracks/
│   │   └── TRACK-TEMPLATE.md
│   └── bots/
│       └── BOT-ROSTER.md
├── code-project/
│   ├── AGENTS.md
│   ├── CLAUDE.md
│   ├── PROFILE.md
│   ├── STATE.md
│   └── DECISIONS.md
└── business-vault/
    ├── README.md
    ├── COMPANY-PROFILE.md
    ├── STATE.md
    ├── DECISIONS.md
    └── SOP-TEMPLATE.md
└── guides/
    ├── README.md
    ├── 01-tier-model-and-simplicity-rule.md
    ├── 02-data-privacy-and-safe-ai.md
    ├── 03-chat-platforms-compared.md
    ├── 04-data-cleanup-decision-tree.md
    ├── 05-automation-plumbing-compared.md
    └── 06-tier-1-workflow-patterns.md
```
