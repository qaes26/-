## 2026-06-13 - Enhance native HTML5 text input validation
**Learning:** Native HTML5 form validation with `required` and `pattern` is more accessible and robust than custom JavaScript alerts, especially since it naturally integrates with Enter key submission.
**Action:** Wrap interactive single-input fields in semantic `<form>` tags with an `onsubmit` handler and utilize native HTML5 validation instead of custom JS alerts.
