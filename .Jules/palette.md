## 2024-05-24 - Replace JS Alert Validation with Semantic HTML5 Forms
**Learning:** Custom JS `alert()` validation for single inputs breaks UX flow and accessibility. Native HTML5 form validation (using `<form>`, `required`, and `pattern`) is more accessible and naturally supports "Enter" key submissions.
**Action:** When creating single-input screens (like welcome/login gates), always wrap them in semantic `<form>` tags with an `onsubmit` handler (using `event.preventDefault()`) and utilize native validation attributes instead of manual JS checks.
