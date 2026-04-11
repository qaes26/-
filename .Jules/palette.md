## 2026-04-11 - Semantic Forms Over Custom JS Validation
**Learning:** In simple interactive components, wrapping single-input fields in a semantic `<form>` with native HTML5 validation (like `required` and `pattern`) natively enables keyboard submissions ('Enter' key) and provides a smoother, screen-reader-friendly tooltip compared to jarring custom JS `alert()` popups.
**Action:** Default to semantic HTML forms and native validation for data entry before resorting to custom JS key listeners or popups.
