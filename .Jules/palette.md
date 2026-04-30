## 2024-05-24 - Semantic Form Submissions
**Learning:** This app previously used custom JS `alert()` for simple text input validation instead of leveraging semantic `<form>` tags and HTML5 validation attributes.
**Action:** Always wrap interactive single-input fields in semantic `<form>` tags with an `onsubmit` handler and utilize native HTML5 validation (e.g., `required` attribute). This provides better accessibility and native "Enter" key submissions.
