## 2024-06-25 - Native HTML5 Validation for Welcome Screen
**Learning:** Native HTML5 validation using semantic <form> and required pattern attributes provides a better user experience for handling inputs compared to custom JavaScript alert() popups. It intrinsically supports "Enter" key submission and accessibility, while avoiding focus-stealing native dialogs.
**Action:** Use native HTML form validation along with an event.preventDefault() handler instead of custom key listeners or alerts for basic field requirement checking.
