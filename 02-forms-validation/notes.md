# Notes: Forms & Validation

## Key takeaways
- `novalidate` on `<form>` disables native browser validation UI so you can build your own
- `checkValidity()` returns true/false based on native constraints (`required`, `pattern`, `minlength`, etc.)
- `reportValidity()` triggers the browser's native bubble message for a single field
- `element.validationMessage` gives you the browser's default error text
- `setCustomValidity('message')` lets you inject your own error into the native validation flow;
  call `setCustomValidity('')` to clear it once fixed

## Gotchas
- `pattern` uses an implicit `^...$` anchor — don't add your own
- Multi-step forms: still validate each step before letting the user move forward
- Password confirm fields aren't natively validatable — always needs custom JS

## Things to test
- [ ] Break the pattern regex and see the native tooltip
- [ ] Try `input.setCustomValidity('Custom error')` in devtools console
- [ ] Tab through the multi-step form with keyboard only
