## 2024-05-24 - Inline Validation Feedback
**Learning:** Replacing native browser alerts with inline ARIA-described validation improves accessibility and provides a more seamless, less intrusive user experience. Users can understand and correct errors contextually without context-switching to a system dialog.
**Action:** Default to inline validation (error text + styling changes) accompanied by `aria-describedby` instead of relying on native `alert()` for form validation.
