# veikkakukko.github.io

Source for my academic website: **[veikkakukko.github.io](https://veikkakukko.github.io)**.

Built with Jekyll on the [Academic Pages](https://github.com/academicpages/academicpages.github.io)
template and hosted on GitHub Pages.

## Content

| What | Where |
| --- | --- |
| Site settings and sidebar | `_config.yml` |
| Header navigation | `_data/navigation.yml` |
| About (home), Research and CV pages | `_pages/about.md`, `_pages/research.md`, `_pages/cv.md` |
| Projects | `_portfolio/` |
| Profile photo | `images/profile.jpg` |
| Downloadable files (PDFs) | `files/` |

## Running locally

```bash
bundle install
bundle exec jekyll serve -l -H localhost
```

Or with Docker: `docker compose up`. The site is then at http://localhost:4000.
