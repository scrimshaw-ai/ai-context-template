# 05 — Automation Plumbing Compared (Tier 1 → Tier 2 Bridge)

Once a manual workflow works cleanly (Tier 1), small businesses often ask: *"Can this trigger automatically whenever a form comes in or a file lands in Drive?"* Use this comparison to choose the right plumbing — and avoid locking a small business into runaway SaaS bills or unmaintainable servers.

---

## Comparison Matrix

| Platform | Pricing Model | Learning Curve | App Ecosystem | Best SMB Use Case | Main Watch-Out |
| :--- | :--- | :---: | :---: | :--- | :--- |
| **Native Rules** *(Gmail filters, Outlook rules, CRM native triggers)* | **Included ($0)** | Very Low | Native suite only | Auto-labeling emails, forwarding invoices to a folder, basic reminders | Limited cross-app logic |
| **Zapier** | **Per Task** (every action step counts) | Lowest | Largest (~9,000+ apps) | Quick linear "If This → Then That" automations on modest volume (e.g., Form → Sheet → Slack) | Costs jump sharply on high-volume multi-step Zaps (5 steps × 2,000 leads = 10,000 tasks) |
| **Make (Integromat)** | **Per Operation** (credit-based, generally far cheaper than Zapier) | Moderate (visual canvas) | Large (~3,500+ apps) | Multi-step workflows with branching routers, filtering, PDF/data payloads, or moderate volume | Visual error-handling & array loops take a little practice to debug |
| **Google Apps Script** | **$0** (Google Workspace quotas) | Medium–High (JS code) | Google Workspace + REST APIs | Internal Gmail / Sheets / Docs / Drive automations on a `$0` software budget | Zero visual UI; harder for non-technical owners to tweak without help |
| **Local Python Script** | **$0** | Medium (Python) | Unlimited (files, PDFs, CSVs, APIs) | Batch CSV cleanup, PDF invoice parsing, weekly Excel/Markdown reporting, 100% local privacy | Requires Python environment setup (`.venv`) and OS-agnostic paths (`pathlib`) |
| **n8n** *(Cloud or Self-Hosted)* | **Per Execution** (whole workflow) or Free self-hosted | Steep (dev-oriented) | ~2,000+ + custom HTTP/AI nodes | High-volume automation, strict data sovereignty, or advanced Tier 3 AI pipelines | Self-hosting requires Docker/server upkeep — usually overkill for Tier 1 SMBs |

---

## Practical Selection Rules

1. **Always check native first:** If Gmail filters + Templates or a CRM's built-in review trigger solves 80% of the job for `$0`, don't introduce middleware.
2. **Simple 2–3 step web-app bridge (< 1,000 runs/mo)?** Pick **Zapier** for speed and owner readability.
3. **Branching logic, PDF/email parsing, or higher volume on a modest budget?** Pick **Make**.
4. **Google-Workspace-only business that wants `$0/mo` recurring fees?** Consider **Google Apps Script** (kept short, well-commented, and documented).
5. **Heavy file/CSV/PDF crunching or sensitive local financials?** Pick a **local Python script** — zero cloud subscription, zero PII leaving the building.
6. **Build fallback routes & draft-only gates everywhere:** Any automated flow touching customer email or accounting must save a **Draft** or drop questionable items into an **Exceptions** folder/sheet for human review.
