## 2024-05-09 - Native Validation with Semantic Forms
**Learning:** Wrapping single inputs in a semantic `<form>` and utilizing native HTML5 validation (like `required` and `pattern`) is much more accessible and less disruptive than custom JS `alert()` prompts, while also natively enabling "Enter" key submissions.
**Action:** When encountering simple inputs lacking "Enter" key support or using `alert()` for validation, always refactor them to use a semantic `<form>` with an `onsubmit` handler and native validation attributes.
