## 2024-06-04 - Native HTML5 Validation Intercepts Form Submissions
**Learning:** When testing forms protected by native HTML5 validation (like the `required` attribute) using automated tools like Playwright, the browser will block the form submission entirely if validation fails. The native validation UI "bubbles" intercept the action.
**Action:** Verify the validation logic by confirming that the form submission is blocked and the UI state (or URL) does not transition to the next step, rather than expecting a custom JavaScript alert.
