# 03 — AI Chat Platforms Compared (SMB Edition)

Most small businesses already pay for at least one AI platform — or get it bundled with Google Workspace or Microsoft 365. Rather than forcing a platform switch, start inside what they already own and keep all context/SOPs in **plain Markdown files** (`business-vault/`) so switching later takes five minutes.

---

## Side-by-Side Comparison

| Dimension | ChatGPT (Projects / Business) | Claude (Projects / Skills) | Gemini (Skills & Google Workspace) | Grok (Workspaces / Projects) |
| :--- | :--- | :--- | :--- | :--- |
| **Core Strength** | Broadest all-rounder: Projects, Code Interpreter/Data Analysis, broad app connectors, image generation | Best-in-class writing tone, long document/PDF reasoning, SOPs, coding & careful instruction adherence | Native inside Gmail, Docs, Sheets, Drive, Meet; zero context switching; strong web-grounded research | Fast real-time web/social context, concise drafts, straightforward Project/file workflows |
| **Persistent Context Feature** | **Projects** (custom instructions + uploaded reference files) & Plugins *(replacing retired standard Custom GPTs)* | **Projects** (Project Knowledge + custom instructions) & portable `SKILL.md` Skills | **Gemini Skills** *(replacing personal Gems)* + live Google Drive file access | Workspaces / Projects with attached context files |
| **Best SMB Fit** | Mixed-tool teams wanting one versatile co-pilot for data, writing, and light integrations | Writing-heavy, document-heavy, or detail-sensitive teams (proposals, SOPs, reviews, emails) | Google Workspace teams living in Gmail, Drive, Sheets, and Meet every day | Solo operators or teams already using X/Grok who want fast, direct drafts & research |
| **Watch-Outs** | Legacy Custom GPT retirement requires backing up instructions/actions; consumer tiers need training opt-out | Stricter message/usage caps on lower tiers during heavy file sessions | Personal Gems removal requires moving to Skills + converting messy PDFs/XLSX to clean `.md`/`.csv` | Smaller third-party SMB connector ecosystem than OpenAI/Google |

---

## Practical Selection Rule for Small Businesses

1. **Already on Google Workspace?** Start with **Gemini in Workspace + Gemini Skills** (backed by a `business-vault/` folder in Google Drive) so staff don't have to learn a brand-new tab.
2. **Already paying for ChatGPT or Claude?** Keep it! Set up 1–3 focused **Projects** (e.g., *Inbox & Customer Replies*, *Weekly Ops & Meetings*, *Estimates & Proposals*) with `COMPANY-PROFILE.md` and `FAQ-AND-POLICIES.md` attached.
3. **Never trap instructions inside a single vendor UI.** Always store the master copy of `COMPANY-PROFILE.md`, `FAQ-AND-POLICIES.md`, and every SOP/Skill as plain `.md` files in Google Drive, OneDrive, or a local folder — then upload copies to the AI platform. Platform features retire (like Custom GPTs and personal Gems); plain Markdown lasts forever.
