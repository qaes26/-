## 2024-05-21 - Replacing JS Alerts with Native Form Validation
**Learning:** Using `alert()` for form validation is disruptive to screen readers and creates a poor UX. Custom JS event listeners for 'Enter' key submissions are brittle and less semantic than native HTML5 forms.
**Action:** Always wrap interactive inputs in a `<form>` and use native HTML5 validation attributes (`required`, `pattern`) combined with `event.preventDefault()` to provide accessible, built-in browser feedback and keyboard-friendly submissions.
