# Maintaining Muhammad Umair Haider’s website

## Single-Source Workflow (Recommended)

Edit `../profile.md` (outside this repository) and run `../sync` from the parent folder (`/Users/muhammadumairhaider/Work/Personal Website/`):

- `../sync` — validates `profile.md`, regenerates `_pages/about.md`, `_bibliography/papers.bib`, `_data/socials.yml`, `_data/venues.yml`, `../cv/cv.typ`, compiles `../cv/Muhammad_Umair_Haider_CV.pdf`, and copies it to `assets/pdf/Muhammad_Umair_Haider_CV.pdf`.
- `../sync --check` — validates and reports drift without writing any files.
- `../sync --push "Commit message"` — runs a full sync, commits the 5 generated files, and pushes to `origin main`.

CV-only fields (`phone`, `Technical Skills`, `Mentorship`, and `References`) are never written to the website HTML.

## Design and navigation

- Edit the navigation bar in `_includes/header.liquid`. Match section links to the section IDs in `_pages/about.md`.
- Edit the Warm Ivory & Oxblood palette, dark theme, and layout in `_sass/_custom.scss`. Newsreader sets headings and publication titles, Inter sets body text, and JetBrains Mono sets labels, dates, and BibTeX. Configure the fonts and page width in `_config.yml` under `third_party_libraries.google_fonts.url.fonts` and `max_width`. The monogram is in `assets/img/favicon.svg`.
- Edit publication rows in `_layouts/bib.liquid`. Keep the BibTeX panel and the links row under the same parent so the theme can toggle the correct entry.

## Preview and publish

Run either command from the repository root.

- With Docker, run `docker compose up` and open [localhost on port 8080](http://localhost:8080/).
- With Ruby 3.3 and Bundler, run `bundle install && bundle exec jekyll serve` and open [localhost on port 4000](http://localhost:4000/).

Restart the preview after editing `_config.yml`. Check the mobile menu, both color themes, BibTeX buttons, and CV links before publishing.

Push site changes to `main`. The **Deploy site** GitHub Action builds `_site` and publishes it to `gh-pages`. **Prettier code formatter** runs on push, and **Check for broken links on site** runs after a successful deployment. Citation updates run only when started manually.
