# nolfwin.github.io

Source for Nontawat Charoenphakdee's personal website, built with [Jekyll](https://jekyllrb.com/) and the [al-folio](https://github.com/alshedivat/al-folio) theme (v1.2).

## Where things are

| To change | Edit |
| --- | --- |
| Bio, photo caption, TypeRacer badge | `_pages/about.md` |
| Publications | `_bibliography/papers.bib` |
| Venue badge colours | `_data/venues.yml` |
| News | one file per item in `_news/` |
| CV | replace `assets/pdf/NontawatCH-CV.pdf` (the CV page just links to it) |
| Social links | `_data/socials.yml` |
| Site title, analytics, theme options | `_config.yml` |
| Photo, PDFs (CV, posters, slides) | `assets/img/`, `assets/pdf/` |

## Preview locally

Requires Ruby 3.3 (see `.ruby-version`) and ImageMagick.

```bash
bundle install
bundle exec jekyll serve   # http://localhost:4000
```

## Deploy

`.github/workflows/deploy.yml` builds the site on every push to `main` or `master` and publishes it to the `gh-pages` branch.

Theme documentation is in `docs/` (see `docs/CUSTOMIZE.md`).
