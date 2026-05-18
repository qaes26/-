## 2024-05-18 - Improve Welcome Screen Validation
**Learning:** Wrapping single-input screens in `<form>` tags avoids blocking `alert()` popups for validation and naturally enables 'Enter' to submit, making the UI more keyboard accessible and intuitive.
**Action:** When presented with custom JavaScript-based form validation (especially with blocking dialogs like alerts), replace it with semantic HTML `<form>` tags and native validation attributes (`required`, `pattern`) combined with `onsubmit="event.preventDefault()"`.
