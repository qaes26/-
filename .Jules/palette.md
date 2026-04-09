## 2026-04-09 - Semantic Forms for Single Inputs
**Learning:** Interactive single-input fields lacking a `<form>` wrapper require users to manually click submit buttons, hindering keyboard accessibility. Custom JS `alert()` validations create jarring UX interruptions.
**Action:** Always wrap interactive single-input fields in semantic `<form>` tags with an `onsubmit` handler (`event.preventDefault()`). Utilize native HTML5 validation (`required`, `pattern`, `title`) to natively enable 'Enter' key submissions and provide accessible, localized tooltip feedback instead of custom alert dialogs.
