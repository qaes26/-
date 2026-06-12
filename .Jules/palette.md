## 2026-06-12 - Native Form Validation for Enter-key Submissions
**Learning:** Relying on JavaScript alerts for empty inputs creates a poor UX and blocks native form submissions. Wrapping single inputs in semantic forms with HTML5 validation (required, pattern) eliminates intrusive alerts and natively enables 'Enter' key submissions.
**Action:** Always wrap interactive single inputs in a semantic <form> with an onsubmit handler and native HTML5 validation, rather than using JS alerts and click listeners.
