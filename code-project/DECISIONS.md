# Decisions Log

Append-only record of durable architectural, tooling, and scope decisions.
Do not rewrite history — if a decision changes later, append a new dated entry superseding the old one.

**Format:** `- **YYYY-MM-DD:** [Decision] — [Why]`

---

- **[YYYY-MM-DD]:** [Example: Use SQLite with local file backups instead of a managed database] — [Keeps hosting at $0 and avoids external network latency while user count is under 1,000.]
