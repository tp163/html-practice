# Notes: Tables & Data

## Key takeaways
- `<caption>` gives a table an accessible name — always prefer it over a heading above the table
- `scope="col"` / `scope="row"` tells screen readers which header applies to which cells
- `<colgroup>`/`<col>` let you style entire columns without touching every `<td>`
- `aria-sort` on `<th>` communicates current sort state to assistive tech (`ascending`/`descending`/`none`)

## Gotchas
- The `data-label` + `::before` pattern is a common responsive-table technique when you can't use horizontal scroll
- Sortable tables need keyboard support too — `tabindex="0"` + Enter/Space handlers, not just `onclick`

## Things to test
- [ ] Resize the responsive table below 600px width
- [ ] Sort the employee table by clicking headers, then by keyboard (Tab + Enter)
