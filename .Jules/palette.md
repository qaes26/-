## 2024-03-24 - Semantic Form Validation

**Learning:** Replacing native `alert()` validation with semantic HTML5 form validation (`<form onsubmit="...">`, `required`, `pattern`) allows for Enter-key submission natively and avoids blocking the main thread, resulting in a significantly smoother and more accessible initial user interaction.
**Action:** Always wrap single-input interactions in a semantic form and rely on native HTML5 constraints before resorting to custom JavaScript alert modals.