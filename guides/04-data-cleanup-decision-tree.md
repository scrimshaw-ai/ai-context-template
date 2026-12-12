# 04 — Data Cleanup & Weekly Reporting Decision Tree

Every small business has messy spreadsheets: POS exports with three different date formats, duplicate rows, stray spaces, `$` signs formatted as text, or mismatched vendor names across two systems. Picking the right cleanup method saves hours and prevents fragile setups.

---

## Quick Comparison Matrix

| Criterion | AI Chat (Code Interpreter / Copilot) | Excel Power Query | Lightweight Python (`pandas` + `openpyxl`) | Google Apps Script |
| :--- | :--- | :--- | :--- | :--- |
| **Setup Effort** | Zero | Low–Medium | Medium | Medium |
| **Weekly Repeatability** | Poor–Moderate (manual upload every time) | **Excellent** (1-click Refresh) | **Excellent** (1 command / double-click / scheduled) | **Excellent** (menu button or time trigger inside Sheets) |
| **Messy / Changing Layouts** | Handles chaos brilliantly | Rigid (breaks if columns rename/move) | Handles anything (fuzzy matching, multi-file merges, validation) | Good for moderate cleanup; clunky on large/complex files |
| **Data Privacy** | Lower on consumer tiers; requires business tier or redaction | **100% Local** (never leaves Excel) | **100% Local** (never leaves the computer) | Stays inside Google Workspace |
| **Client Maintainability** | High (plain English) | High (visual Applied Steps sidebar) | Medium (needs clean `README.md` + exception tab) | Low–Medium (JavaScript code editor) |

---

## Step-by-Step Decision Tree

1. **Is this a ONE-OFF cleanup (not weekly/monthly) with non-sensitive or redacted data?**
   - **Use AI Chat** (ChatGPT Data Analysis / Claude / Gemini). Drop in the CSV, state the exact cleaning rules, download the clean CSV, and spot-check totals.
2. **Is this a RECURRING weekly/monthly report where the team lives in Excel and export columns stay consistent?**
   - **Use Excel Power Query.** Point it at a dedicated `Drop_Raw_CSVs_Here` folder, record the cleaning steps visually (trim, date type, filter cancelled rows, remove duplicates), and teach the operator to click **Data → Refresh All**.
3. **Is this a RECURRING report inside Google Sheets only (zero Excel)?**
   - **Use Google Sheets formulas / pivot tables first**; add a short **Google Apps Script** only if formatting/merging steps genuinely need a 1-click button.
4. **Does the report merge multiple messy exports, normalize inconsistent text/vendor names, process PDFs, enforce strict exception checks, or handle sensitive financials/PII?**
   - **Use a Lightweight Local Python Script** (`pathlib.Path`, `pandas`, `openpyxl`).
   - Always output **three things**:
     1. `Summary` tab (exact KPIs the owner actually reads)
     2. `Cleaned_Data` tab (full auditable rows)
     3. `Exceptions` tab (any unmapped category, missing date, duplicate, or math mismatch — **never silently drop bad rows!**)
   - Pair it with a 1-page Markdown brief (`weekly_summary.md`) and a simple reconciliation check (row count + gross total vs. source export).

---

## Pro Tip: Use AI to Build the Deterministic Tool
Even when you pick **Power Query** or **Python**, use AI chat with **fake/sample headers** to draft the M-code or Python script in minutes — then run the deterministic script locally on real data. You get AI speed at build time with 100% deterministic math and 100% local privacy at run time.
