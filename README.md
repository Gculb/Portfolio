# Grant Culbertson — Software Engineering Portfolio

I build software across the stack and integrate AI and LLMs into practical workflows. My experience spans healthcare training, scientific computing, and specialized applications shaped around complex data and domain needs. I focus on translating those needs into useful, well-engineered software. I bring the curiosity of a researcher to engineering and enjoy staying current with research across computer science, biochemistry, and biology.

This repository contains my static portfolio website, built with HTML, CSS, and JavaScript. It has no build step.

## Portfolio pages

- [`index.html`](index.html) is the primary portfolio for software engineering, AI systems, backend, and full stack roles.
- [`science.html`](science.html) is a supplementary project collection showing software, AI, and computational methods applied to biology, chemistry, and scientific data. It is a domain-focused extension of the main software portfolio.
- [`tech.html`](tech.html) redirects to the primary homepage for compatibility with previously shared links.

## Run locally

Open `index.html` in a browser. To serve the site locally, run this command from the repository directory:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`. The supplementary scientific software project collection is at `http://localhost:8000/science.html`.

## Project files

- `index.html` — main software engineering and AI portfolio
- `science.html` — supplementary examples of software applied to scientific work
- `styles.css` — shared visual styles and responsive layout
- `script.js` — animated background, reveal effects, and interactive elements
- `alexandria-visual.png`, `seqcheckflow-results/` — project screenshots and visual results

## Publishing

This repository is configured for [GitHub](https://github.com/Gculb/Portfolio) and can be published as a static site with GitHub Pages. The root `index.html` is the main software-focused page. `science.html` provides a supplementary gallery of scientific software projects.
