# 01 — Tier Model & The Simplicity Rule

The biggest mistake small businesses make with AI is jumping straight to complex multi-agent systems or expensive SaaS tools when a clean 1-page context file, built-in feature, or 50-line script would solve 90% of the pain with zero maintenance.

---

## The Three Solution Tiers

### Tier 1: Low-Hanging Fruit (Start Here — 1 Session, 60–120 min)
*Uses tools the business already pays for (ChatGPT, Claude, Gemini, Grok, Google Workspace, Microsoft 365, Excel) plus optional single-file local Python scripts.*

- **Typical problems solved:**
  - Generic/inconsistent AI output → **Business Context Vault + Shared Project/Skill**
  - Inbox overload → **Triage buckets + FAQ-grounded draft replies**
  - Verbal commitments dying in meetings → **Transcript → Action Table, Recap, SOP, FAQ**
  - Monday spreadsheet/CSV cleanup → **Excel Power Query or local Python weekly report**
  - Manual typing of PDF vendor invoices → **Structured extraction → CSV + exception checks**
  - Slow estimates & dropped follow-ups → **FAQ doc + Estimate Recap & 3-Touch Follow-Up Skill**
- **Why start here:** Fastest payback (days to weeks), zero new monthly software lock-in, easy for non-technical staff to understand and maintain.

### Tier 2: Connected Plumbing & Scheduled Automation (2–3 Sessions)
*Bridges separate apps automatically using Zapier, Make, Google Apps Script, or scheduled scripts.*

- **Typical problems solved:**
  - Website form / missed call → instant lead logging + draft notification ("speed-to-lead")
  - Closed/paid job in CRM/invoicing → automated polite Google review request
  - New PDF dropped in Google Drive folder → auto-extracted row in tracking Sheet + human alert
  - Scheduled Monday morning Python script → clean weekly owner brief emailed automatically
- **Rule of thumb:** Only move to Tier 2 **after** the underlying Tier 1 workflow has been tested manually for 1–2 weeks and proven accurate. Automating a messy process only creates faster messes.

### Tier 3: Advanced / Custom Infrastructure (Defer or Scope Separately)
- Self-hosted `n8n` clusters for high-volume/strict-sovereignty pipelines
- Conversational Voice AI phone receptionists
- Custom multi-agent orchestrations, vector databases / RAG apps, or bespoke web software
- **Rule of thumb:** High ongoing maintenance burden. Do not propose Tier 3 for a small business unless Tier 1 and Tier 2 are already running cleanly and the ROI clearly justifies ongoing technical support.

---

## The Simplicity Checklist (Before Building Anything)

Ask these 4 questions in order — stop at the first "Yes":
1. **Can we fix this with a better habit, template, or native rule?** (e.g., Gmail filters/Templates, Excel Power Query)
2. **Can we solve 90% of this inside the AI Project/Skill they already pay for?** (e.g., `business-vault/` + strict output prompt)
3. **Is the data repetitive, structured, or sensitive enough to justify a single local script?** (e.g., Python `pandas` + `openpyxl` for messy CSVs/PDFs)
4. **Does the trigger genuinely require cross-app plumbing?** (e.g., Zapier/Make/Apps Script for Tier 2)

If a client cannot explain how their workflow runs in 3 plain-English sentences after handoff, it is probably over-engineered.
