## 2026-06-20 - Native Form Validation for Improved UX
**Learning:** Relying on custom JS alerts for single-input prompts breaks native Enter-to-submit behavior and creates a poor UX for screen readers. Using a semantic `<form>` with `required` and `pattern` provides better out-of-the-box accessibility and interaction.
**Action:** Always wrap interactive single-input fields in a semantic `<form>` and use native HTML5 validation (required, pattern) instead of custom JS alerts.
