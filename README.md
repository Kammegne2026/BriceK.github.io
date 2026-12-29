# Brice Kammegne Tcheugam — academic website

Personal academic website of Brice Kammegne Tcheugam, postdoctoral researcher in applied mathematics and scientific computing at CERMICS, École des Ponts.

**Website:** [kammegne2026.github.io/BriceK.github.io](https://kammegne2026.github.io/BriceK.github.io/)

The site uses [Academic Pages](https://github.com/academicpages/academicpages.github.io), a Jekyll theme based on Minimal Mistakes. The original theme attribution and licence are retained.

## Updating the site

| Content | File |
| --- | --- |
| Name, affiliation, email, photo and profile links | `_config.yml` |
| Home page | `_pages/about.md` |
| Research | `_pages/research.md` |
| Publications | `_data/publications.yml` |
| Talks and conferences | `_pages/talks.md` |
| Teaching and supervision | `_pages/teaching.md` |
| Academic CV | `_pages/cv.md` |
| Navigation | `_data/navigation.yml` |
| Additional styling | `_sass/layout/_academic-profile.scss` |

For a new publication, add an entry to the relevant research-area group in `_data/publications.yml` using the existing fields: `year`, `title`, `authors`, `journal`, `details` and `doi`. Place recent publications first. DOI links are generated automatically.

The English CV is a web page designed to be printable. Add an approved English PDF to `files/` if a downloadable CV is desired.

## Preview locally

Install Ruby, Bundler and the template's dependencies, then run:

```bash
bundle install
bundle exec jekyll serve --host 127.0.0.1
```

Open the local address reported by Jekyll. Keep the existing GitHub Pages deployment settings. Review changes in a branch before merging to the publishing branch.

Template documentation: [Academic Pages](https://academicpages.github.io/).
