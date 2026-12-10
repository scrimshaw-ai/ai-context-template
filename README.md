# AI Context Template

A vendor-neutral starter kit for keeping AI assistants grounded, consistent, and portable across sessions and platforms.

Works with **Antigravity, Claude Code, Codex, Grok Build** (code repos) and **ChatGPT, Claude, Gemini, Grok** (business workflows).

---

## Choose Your Template

| Template | Use it when... | Best for | Where to store it |
| :--- | :--- | :--- | :--- |
| **[`code-project/`](code-project/)** | You are building or maintaining software, scripts, or data pipelines with coding agents | Developers, technical founders, data teams | Local Git folder **outside** cloud sync (e.g., `~/dev/` or `~/Documents/GitHub/`) |
| **[`business-vault/`](business-vault/)** | You want a portable, plain-English "context vault" for daily operations, writing, and SOPs | Small-business owners, solo operators, non-technical teams | Copy directly into **Google Drive, OneDrive**, or a plain local folder |

> **Storage rule:** Keep local Git repositories **outside** iCloud Drive, OneDrive, or Dropbox synced folders — cloud sync corrupts `.git` internals and causes lock conflicts. Use GitHub for code sync, and copy `business-vault/` directly into Google Drive or OneDrive for non-technical workflows.

---

## How to Enable as a GitHub Template Repository

1. Push this repository to GitHub (private or public).
2. Open the repository on GitHub → **Settings** → **General**.
3. Check **Template repository**.
4. For each new project, click **Use this template → Create a new repository**, keep whichever subfolder fits (`code-project/` or `business-vault/`), and delete the other.

---

## Standard 5-Bullet Session Closeout Prompt

Paste this at the end of any work session before switching tools, devices, or chat threads:

```text
Before we wrap up, give me a concise 5-bullet session closeout:
1. Completed — what was finished or verified in this session.
2. New decisions / pivots — any settled choices and why we made them.
3. Current blockers / open questions — anything waiting on input or external setup.
4. Next action — the single concrete step to start the next session.
5. Target file & ready-to-paste update — exact updated snippet for STATE.md (and a dated bullet for DECISIONS.md, if applicable).
```

---

## Repository Structure

```text
ai-context-template/
├── README.md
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
```
