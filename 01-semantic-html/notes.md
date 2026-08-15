# Notes: Semantic HTML

## Key takeaways
- `<article>` = self-contained, independently distributable content (a blog post, a card, a comment)
- `<section>` = thematic grouping, usually needs a heading
- `<aside>` = tangentially related content (sidebars, pull quotes)
- `<nav>` = major navigation blocks only — not every group of links needs one

## Gotchas
- Don't use `<section>` just as a styling hook — that's what `<div>` is for
- Multiple `<nav>` elements are fine, but label them: `aria-label="Primary"` vs `aria-label="Footer"`
- `<header>`/`<footer>` can exist inside `<article>` too, not just at page level

## Things to test
- [ ] Inspect the Accessibility Tree in Chrome DevTools
- [ ] Try a screen reader (NVDA/VoiceOver) landmark navigation
