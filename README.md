# Grant Culbertson — Portfolio

A personal portfolio website for presenting selected projects, technical skills, education, and contact information to prospective employers and collaborators. The site is a static HTML, CSS, and JavaScript project with no build step.

## Portfolio pages

- [`index.html`](index.html) is the computational biology, bioinformatics, biochemistry, and chemistry portfolio.
- [`tech.html`](tech.html) is the software engineering, AI systems, backend, and full stack portfolio.

Use the page that best matches the role or audience. The pages are intentionally independent so each can present a focused story.

## Run locally

Open `index.html` or `tech.html` in a browser. For local hosting, run a static file server from this directory, for example:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000` and choose a page.

## Project files

- `index.html`, `tech.html` — portfolio content and page structure
- `styles.css` — shared visual styles and responsive layout
- `script.js` — animated background, reveal effects, and interactive portfolio elements
- `alexandria-visual.png`, `seqcheckflow-results/` — project screenshots and visual results

## Publishing

The repository is configured for GitHub at [github.com/Gculb/Portfolio](https://github.com/Gculb/Portfolio). It can be published as a static site with GitHub Pages; the root `index.html` serves as the default page, and `tech.html` is available as `/tech.html`.
