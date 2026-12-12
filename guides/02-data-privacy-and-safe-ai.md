# 02 — Data Privacy & Safe AI Hygiene

Small businesses rarely need enterprise compliance lawyers to use AI safely — they need **four clear, non-negotiable habits** that prevent accidental data leaks and costly mistakes.

---

## 1. Know Your Account Tier (Training Opt-Out)
- **Business / Team / Workspace Tiers** (ChatGPT Team/Business, Claude Team/Enterprise, Google Workspace with Gemini, Microsoft 365 Copilot): Business prompts and uploaded files are excluded from training public models by default under commercial terms.
- **Consumer / Solo Tiers** (Free or personal Plus/Pro): Training may be enabled by default unless explicitly turned off in **Settings → Data Controls / Privacy**.
- **Rule:** Check and disable model training on day one of any engagement. For teams handling recurring customer records or invoices, recommend moving to a business-tier account — or keeping data processing 100% local.

## 2. The Red-Line List (Never Paste Into Public/Consumer Chat)
Even with training disabled, keep high-risk data out of casual chat threads:
- Passwords, API keys, OAuth tokens, and MFA codes
- Social Security numbers (SSNs), driver's license numbers, dates of birth
- Credit card numbers, bank routing/account numbers, wire details
- Unredacted medical records (HIPAA), privileged legal disputes, or confidential employee HR/disciplinary files

## 3. Local-First Rule for Financials & Customer PII
When a workflow involves payroll, raw customer lists, or detailed financial exports:
- Prefer **100% local execution** using **Excel Power Query** or a **local Python script** (`pandas`, `openpyxl`, `pypdf`) running on the business's own computer.
- Zero customer records leave the machine, zero API costs accrue, and math is 100% deterministic (no LLM arithmetic errors).
- If AI is used to *help write or debug* the script, feed it **only column headers and 3–5 fake/anonymized sample rows**, never the real production customer file.

## 4. The 90/10 Human-in-the-Loop Rule
- Let AI do the heavy 90%: reading, sorting, extracting, summarizing, and drafting.
- Keep a human in charge of the final 10%:
  - **Email & follow-ups:** Save as **Drafts** — never auto-send cold or sensitive replies.
  - **Invoices & accounting:** Output a **staging CSV + Exceptions Report** — verify flagged rows before importing to QuickBooks/Xero.
  - **Website & DNS:** Review every claim, price, and redirect locally before publishing.
  - **Missing data:** Instruct every prompt explicitly: *"If a fact, date, or price is not in the provided files, write `[CONFIRM]` or `Not stated` — never guess."*
