# Maintaining Muhammad Umair Haider’s website

## Content

- Edit the biography, research interests, teaching, service, education, experience, and awards in `_pages/about.md`.
- Add publications to `_bibliography/papers.bib` in display order. Use `keywords = {reviewed}` or `keywords = {preprint}` and set `abbr = {...}` to the venue abbreviation. Register new abbreviations in `_data/venues.yml`. Set `bibtex_show = {true}` for a Bib button and use `arxiv` for the preprint ID. The two lists update automatically.
- Update contact details and profile IDs in `_data/socials.yml`. Edit the profile links and the affiliation above the name in `_layouts/about.liquid`.
- Replace the three-page CV at `assets/pdf/Muhammad_Umair_Haider_CV.pdf`. Keep the filename so all three CV links continue to work.

## Design and navigation

- Edit the navigation bar in `_includes/header.liquid`. Match section links to the heading IDs in `_pages/about.md`.
- Edit colors, typography, spacing, and mobile styles in `_sass/_custom.scss`. The stylesheet loads last through `assets/css/main.scss`. Configure `third_party_libraries.google_fonts` and `max_width` in `_config.yml`. The monogram is in `assets/img/favicon.svg`.
- Edit publication rows in `_layouts/bib.liquid`. Keep the BibTeX panel and the links row under the same parent so the theme can toggle the correct entry.

## Preview and publish

Run either command from the repository root.

- With Docker, run `docker compose up` and open [localhost on port 8080](http://localhost:8080/).
- With Ruby 3.3 and Bundler, run `bundle install && bundle exec jekyll serve` and open [localhost on port 4000](http://localhost:4000/).

Restart the preview after editing `_config.yml`. Check the mobile menu, both color themes, Bib buttons, and CV links before publishing.

Push site changes to `main`. The **Deploy site** GitHub Action builds `_site` and publishes it to `gh-pages`. **Prettier code formatter** runs on push, and **Check for broken links on site** runs after a successful deployment. Citation updates run only when started manually.
