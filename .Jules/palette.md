
## 2024-11-20 - Improve Form Accessibility and Enter-Key Support
**Learning:** For interactive single-input fields, native HTML5 validation (like `required`) combined with a semantic `<form>` block and `onsubmit` handler provides significantly better accessibility and Enter-key submission support than relying on custom JS `alert()` prompts and manually listening to key events.
**Action:** Use semantic `<form>` tags with HTML5 validation (`required`, `pattern`) and `event.preventDefault()` in JS handlers for simple data entry instead of manual custom validations and alerts.
