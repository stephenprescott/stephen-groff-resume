# Stephen Groff · Résumé

Stephen Groff's résumé as a single web page, with a downloadable PDF. Plain HTML and CSS, no build step.

- **Page:** `index.html` (light theme, sticky sidebar on desktop, stacks on phones, one-column print layout)
- **PDF:** `stephen-groff-resume.pdf`, printed from the page
- **Live (once GitHub Pages is on):** https://stephenprescott.github.io/stephen-groff-resume/

## Status
Design approved 2026-11-23 ("Quiet Navy"). A link to the landing page will be added once that page exists.

## Updating
1. Edit `index.html`. Facts must match Stephen's base résumé; never add claims.
2. Rebuild the PDF from the page (Chrome, Letter, no headers):
   `chrome --headless=new --no-pdf-header-footer --print-to-pdf=stephen-groff-resume.pdf http://localhost:8111/`
   It should stay at 3 pages or fewer.
3. Commit and push; GitHub Pages republishes.
