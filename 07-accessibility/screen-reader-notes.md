# Notes: Accessibility

## Key takeaways
- Landmarks (`header`/`nav`/`main`/`aside`/`footer`, or explicit `role`s) let screen reader users
  jump between page regions instead of reading linearly
- `aria-live="polite"` regions announce dynamic content changes without stealing focus
- `role="dialog"` + `aria-modal="true"` + focus trapping is the minimum for an accessible modal
- Always return focus to the triggering element when a modal/dialog closes

## Gotchas
- A skip link should be the very first focusable element in the DOM
- `aria-label` on multiple `<nav>` elements avoids "navigation, navigation" ambiguity
- Don't trap focus outside of a genuinely modal UI — it breaks normal page navigation

## Things to test
- [ ] Navigate `aria-landmarks.html` using only Tab / Shift+Tab
- [ ] Open the modal in `keyboard-nav.html`, confirm Tab cycles only within it, and Escape closes it
- [ ] Try a screen reader's landmark-jump shortcut (VoiceOver: Ctrl+Option+U, NVDA: Insert+F7)
