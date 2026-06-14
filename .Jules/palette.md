## 2025-06-14 - Semantic Form Wrapper for Interactive Inputs
**Learning:** For interactive single-input fields, custom JavaScript `alert()` validations are less accessible and disrupt the user flow. Replacing them with native HTML5 form wrapping natively enables 'Enter' key submissions and provides better, standard screen reader validation feedback.
**Action:** When creating forms with single text inputs, wrap them in a semantic `<form>` with an `onsubmit` handler calling `event.preventDefault()`, and rely on HTML5 `required` attributes and `pattern` validation over custom javascript alerts.
