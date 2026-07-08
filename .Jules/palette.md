## 2024-05-24 - Wrap inputs in forms for better a11y
**Learning:** Single input fields without a `<form>` wrapper cannot be submitted using the "Enter" key natively, and lose out on native HTML5 validation features.
**Action:** When creating forms with single inputs, wrap them in a `<form>` tag, use an `onsubmit` handler with `event.preventDefault()`, and rely on HTML5 validation attributes (`required`, `pattern`) to handle validation and submission naturally, improving keyboard accessibility.
