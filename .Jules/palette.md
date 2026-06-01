
## 2026-06-01 - Native Form Validation for Single Inputs
**Learning:** Custom JavaScript alerts and key listeners for form validation hinder accessibility and prevent native behaviors like 'Enter' key submission. Native HTML5 validation provides better screen reader feedback and built-in interactive features.
**Action:** For interactive single-input fields, wrap them in a semantic `<form>` tag, use an `onsubmit` handler with `event.preventDefault()`, and rely on native attributes (`required`, `pattern`) to manage validation state and improve accessibility.
