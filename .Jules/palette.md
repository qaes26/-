## 2024-04-10 - Native HTML5 Validation Over JS Alerts
**Learning:** Native HTML5 form validation (required, pattern) provides a significantly better user experience and screen reader accessibility compared to custom JavaScript `alert()` dialogs. It integrates with the browser's UI natively and avoids blocking the main thread. Wrapping inputs in `<form>` tags naturally enables Enter-key submission.
**Action:** Default to using `<form>`, `required`, and `pattern` attributes for simple input validation before reaching for custom JavaScript alerts or event listeners.
