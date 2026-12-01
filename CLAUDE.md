# Résumé page

Stephen Groff's résumé as one public web page plus a PDF, for recruiters and hiring managers.

## Rules
- Plain HTML/CSS in `index.html`, no build step, no external requests (no web fonts, CDNs or trackers).
- Must work on a phone and print to a clean PDF of 3 pages or fewer.
- Content only from Stephen's base résumé and approved project wording. Never invent or overstate. Every bullet opens with one bold lead-in; nothing else bold in bullets.
- Never on this page: Steppenwolf, Jobscan, anything about why Stephen left Tactile.
- Public repo: never commit secrets, private job-search material or anything from `Job Search\tactile-records`.

## Commands
- Run: `python -m http.server 8111 --directory .` then open http://localhost:8111/
- PDF: `chrome --headless=new --no-pdf-header-footer --print-to-pdf=stephen-groff-resume.pdf http://localhost:8111/`

## Conventions
- Commits: short imperative subject. Keep LF line endings.
- Ask before deleting files or changing the repo's settings.

## Known gaps
- No link to the landing page yet; Stephen will add it once that page is built.

## Humanize before anything leaves
Before any text from this project is sent, posted, published or handed over as a finished deliverable, run it through the `humanizer` skill. Text that has not been humanized does not get sent or published. Leave code, data and quotes unchanged; this project's other writing rules still apply after humanizing.
