# Portfolio

This repository contains a small, static four-page portfolio demonstrating a transition from a junior DevOps engineer to a volunteer-focused contributor.

Pages included:

- `index.html` — welcoming Home page with quick intro and resume download
- `work.html` — highlights of jobs and technical labs
- `about.html` — toolset and volunteer goals
- `contact.html` — social links and contact information

Deployment:

This repo includes a GitHub Actions workflow at `.github/workflows/deploy.yml` that deploys the site to the `gh-pages` branch using `peaceiris/actions-gh-pages`. After pushing to `main` (or `master`) the site will be published to GitHub Pages.

To publish locally or to replace the placeholder resume, put your real resume file at `assets/resume.pdf`.

Replace the placeholder social links in `contact.html` with your actual handles before sharing.

