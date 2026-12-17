# estebancasanelles.com

Personal academic website of Teresa Esteban Casanelles, built with Jekyll and hosted on GitHub Pages. The theme is derived from [AcademicPages](https://github.com/academicpages/academicpages.github.io) / [Minimal Mistakes](https://mmistakes.github.io/minimal-mistakes/) (MIT licence, see `LICENSE`).

## Updating content

| What | Where |
| --- | --- |
| Home page text | `_pages/about.md` |
| Publications, working papers | `_pages/publications.md` |
| Teaching | `_pages/teaching.md` |
| CV | replace `files/CV_EstebanCasanelles.pdf` |
| Sidebar (photo, email, links) | `author:` section of `_config.yml`; photo in `images/` |
| Menu | `_data/navigation.yml` |

Paper links go in a `<p class="paper-links">` block (see `_pages/publications.md`). Avoid a bare `[a](…) | [b](…)` line, which markdown renders as a bordered table.

Upload PDFs to `files/`; link to them with `{{ "/files/name.pdf" | relative_url }}`.

## Running locally

```bash
bundle install
bundle exec jekyll serve
```

Then open http://localhost:4000. Pushing to the default branch publishes the site.
