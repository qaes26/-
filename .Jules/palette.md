## 2024-05-24 - Improve Form Input UX with Native Validation
**Learning:** For single-input forms (like asking for a user's name), custom JavaScript validation with `alert()` popups creates friction and blocks the standard "Enter" key submission flow, frustrating keyboard users.
**Action:** Wrap single inputs in semantic `<form>` tags, add native HTML5 validation (`required`, `pattern`), and prevent default submission on `onsubmit`. This provides accessible, inline feedback and seamlessly supports "Enter" to submit.
