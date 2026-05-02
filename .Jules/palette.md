## 2024-05-02 - Enter Key Submission via Semantic Forms
**Learning:** In interactive single-input fields, custom JavaScript validation with `alert()` prevents natural "Enter" key submission and creates poor keyboard UX.
**Action:** Always wrap single inputs in semantic `<form>` tags, use `event.preventDefault()` in handlers, and utilize native HTML5 validation attributes (`required`, `pattern`) to handle edge cases gracefully while preserving native submission methods.

## 2024-05-02 - Accessible Required Indicators
**Learning:** Adding a visual required asterisk `*` to form labels causes screen readers to redundantly announce "asterisk" when navigating to the input.
**Action:** Wrap visual indicators like asterisks in `<span aria-hidden="true">` to preserve semantic cleanups, and rely on the input's native `required` attribute for screen reader feedback.

## 2024-05-02 - Dynamic Content Accessibility
**Learning:** When generating results dynamically (e.g., scoring an exam and rendering it), screen readers won't automatically announce the result update if the user focus isn't moved there or if aria-live isn't present.
**Action:** Add `aria-live="polite"` to dynamically updated notification or result containers so the screen reader automatically announces the updated content when the operation completes.
