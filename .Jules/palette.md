
## 2024-11-20 - HTML5 Validation and Native Forms replacing Custom JS
**Learning:** For interactive single-input fields (like the welcome screen name input), relying on custom JS `alert()` prompts and manually checking for empty strings provides poor accessibility and UX. Wrapping inputs in native HTML `<form>` tags automatically enables keyboard accessibility (e.g., submitting via the 'Enter' key).
**Action:** Always prefer native HTML5 validation attributes (`required`, `pattern=".*\S+.*"`) combined with standard `<form>` submission handlers (`event.preventDefault()`) instead of custom JavaScript validation alerts. This ensures standard browser behaviors, including accessible tooltips and keyboard submissions, work out-of-the-box.
