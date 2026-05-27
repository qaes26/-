## 2024-03-24 - Enhance form accessibility by replacing custom alerts with native validation
**Learning:** Native HTML5 validation (`required`, `pattern`) combined with a semantic `<form>` structure provides immediate, accessible feedback and enables native features like "Enter" key submission, which is significantly better than relying on JavaScript alerts that break screen reader context and lack built-in a11y focus management.
**Action:** Always wrap single-input interactive fields in semantic `<form>` tags and prioritize HTML5 validation attributes over custom JavaScript popups.
