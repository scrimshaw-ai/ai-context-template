# 06 — Tier 1 Workflow Patterns (Low-Hanging Fruit Blueprints)

These five patterns solve the most common weekly administrative headaches across local service businesses, trades, clinics, agencies, and retail/hospitality operators — each deliverable in **1–2 short working sessions**.

---

## Pattern 1: Inbox Triage & Brand-Matched Drafts
- **Pain:** Owner/office manager spends 1–2 hrs/day sorting mixed emails and rewriting routine replies.
- **Simple Architecture:**
  1. Native Gmail/Outlook rules filter out automated promos/receipts first.
  2. Business-grounded AI Project/Skill (`COMPANY-PROFILE.md` + `FAQ-AND-POLICIES.md`) classifies messages into 4–5 buckets (`Urgent`, `New Lead`, `Billing`, `Routine FAQ`, `FYI`) and drafts concise replies under 120 words.
  3. High-frequency answers are saved as native Gmail Templates / Outlook Quick Parts.
- **Safety Gate:** **Draft-only.** Never auto-send; flag missing calendar slots, prices, or policy exceptions with `[CONFIRM]`.

## Pattern 2: Meeting Transcript → Actions, Recap, SOP & FAQ
- **Pain:** Verbal commitments vanish after calls; repeatable processes stay trapped in the owner's head.
- **Simple Architecture (Two-Pass):**
  1. Capture a clean plain-text transcript via Meet, Zoom, Teams, Otter, or Granola (with participant consent).
  2. Run a structured 4-part extraction prompt to produce: (a) Action Table with **one single owner** + due date (`Not stated` if missing), (b) <150-word recap email draft, (c) numbered SOP draft if a process was explained, and (d) Q&A pairs for the company FAQ.
- **Safety Gate:** Human verifies owners (AI frequently confuses who *mentioned* a task with who *owns* it) before sending recaps or creating tasks.

## Pattern 3: Messy CSV Cleanup → Weekly Owner Report
- **Pain:** 2–5 hours every Monday fixing dates, typos, duplicates, and category mismatches across POS/CRM exports.
- **Simple Architecture:**
  1. Choose **Excel Power Query** (consistent Excel schema) OR **local Python (`pandas` + `openpyxl`)** (multi-file merges, fuzzy normalization, high privacy).
  2. Standardize dates (`YYYY-MM-DD`), trim whitespace, drop exact dupes, exclude cancelled/void orders, map categories consistently.
  3. Output a clean workbook (`Summary`, `Cleaned_Data`, `Exceptions`) + a 1-page plain-English `weekly_summary.md` + 3 reconciliation totals.
- **Safety Gate:** Never silently drop weird rows — route every unmapped item, blank date, or negative amount to `Exceptions` for human review.

## Pattern 4: PDF Vendor Invoices → Verified Accounting CSV
- **Pain:** Manually re-typing vendor names, invoice numbers, dates, and totals from PDF attachments into Excel or QuickBooks.
- **Simple Architecture:**
  1. Check whether PDFs are selectable text (eligible for local Python `pypdf` OR business-tier AI) or scanned images (vision-capable business-tier AI / OCR).
  2. Extract into a fixed accounting CSV schema with normalized vendor names and dates.
  3. Automatically check: `subtotal + tax == total`, missing PO numbers, and duplicate `vendor + invoice_number` pairs.
- **Safety Gate:** Flag every math mismatch, blurry scan, missing PO, or duplicate with `needs_review=YES` in a Human Exception Summary before importing to QuickBooks/Xero.

## Pattern 5: Customer FAQ Hub & Estimate Follow-Up Kit
- **Pain:** Warm leads go cold because estimates take days to write and follow-ups fall through the cracks.
- **Simple Architecture:**
  1. Distill 15–30 real prospect questions + official policies into one `FAQ-AND-POLICIES.md` file (marking unconfirmed rules `[OWNER TO CONFIRM]`).
  2. Save an Estimate Recap & 3-Touch Follow-Up Skill (Day 2, Day 6, Day 14) that converts rough site-visit/call notes into a clear scope recap + polite follow-ups in under 3 minutes.
- **Safety Gate:** Strict red-line rule — never invent prices, discounts, warranties, or start dates not written in the raw notes; human reviews and sends every quote.
