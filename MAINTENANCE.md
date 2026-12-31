# Maintaining Muhammad Umair Haider’s website

## Single-source workflow

Edit `../profile.yaml` in the parent workspace. Keep publications and preprints in display order. The sync script derives venue abbreviations, section counts and CV numbering from the profile.

Run these commands from the website repository root with [uv](https://docs.astral.sh/uv/) installed.

- `../sync` validates the profile, regenerates `_pages/about.md`, `_bibliography/papers.bib`, `_data/socials.yml`, `_data/venues.yml` and `../cv/cv.typ`, then compiles the CV in `../cv/` and copies it to `assets/pdf/`.
- `../sync --check` compares the five generated text files with the profile without writing files. It exits with status 1 if any have drifted.
- `../sync --no-pdf` updates only the text files.
- `../sync --push "Commit message"` runs a full sync, commits changes to the four generated website text files and the CV PDF if needed, then pushes `main` to `origin`.

The phone number, technical skills, mentorship and references stay out of the website HTML. They appear in the publicly downloadable CV when supplied.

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
