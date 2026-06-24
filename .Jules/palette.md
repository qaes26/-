## 2024-06-24 - Semantic Form Wrapping for Keyboard Accessibility
**Learning:** Wrapping interactive single-input fields in a semantic `<form>` element natively enables submission via the "Enter" key and allows standard HTML5 form validation. Using a custom JavaScript key listener or alert prompt for single inputs provides poorer keyboard accessibility.
**Action:** Always wrap single data input experiences inside semantic `<form>` tags with proper `onsubmit` handlers (using `event.preventDefault()`) rather than relying on global `<div>` structures and manual JS listeners.
