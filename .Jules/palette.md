## 2023-10-25 - Form Validation Accessibility
**Learning:** Native HTML5 form validation with 'required' and 'pattern' attributes, combined with wrapping inputs in semantic <form> tags, provides significantly better accessibility (screen reader support, native Enter key submission) compared to custom JS alert() prompts.
**Action:** When evaluating single-input forms that use alert() for validation, refactor them to use native HTML5 validation and <form onsubmit="..."> patterns.
