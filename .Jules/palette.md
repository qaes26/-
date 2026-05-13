## 2024-11-20 - Improve form validation with inline feedback and Enter key submission
**Learning:** Wrapping a single input field in a `<form>` enables native Enter-key submission and HTML5 validation bubbles, removing the need for a custom JS alert.
**Action:** Always prefer native HTML5 validation attributes (`required`, `pattern`) combined with a `<form>` submission event over custom JavaScript alerts for form inputs. Add an `aria-hidden="true"` required indicator `*` to the label for visual feedback.
