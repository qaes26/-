## 2024-05-24 - Replace alert() with Native HTML5 Form Validation
**Learning:** Custom JS `alert()` prompts for single-input form validation break keyboard accessibility and feel dated. Native HTML5 form validation handles "Enter" key submissions naturally, provides localized feedback, and blocks submission automatically.
**Action:** When creating simple inputs like a name prompt, wrap them in a semantic `<form>` with an `onsubmit` handler calling `event.preventDefault()` and rely on native attributes like `required` and `pattern` instead of JS `alert()`.
