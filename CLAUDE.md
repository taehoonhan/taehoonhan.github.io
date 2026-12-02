# CLAUDE.md

This repo is **Taehoon (Leo) Han's personal academic website**, served at https://taehoonhan.github.io.
It was created from the al-folio template (v1.x), but it is **not** the al-folio repository itself.

`AGENTS.md`, `docs/ARCHITECTURE.md` and `docs/BOUNDARIES.md` were written for the people who maintain
the template. Read them for background on how the theme works, but where they conflict with this file,
this file wins. In particular, ignore everything they say about a `/al-folio` baseurl.

## Hard rules

- `baseurl` in `_config.yml` must stay **empty**. This is a user site served from the domain root.
  Setting it to `/al-folio` breaks every link and stylesheet on the live site.
  For local builds use `bundle exec jekyll build` or `bundle exec jekyll serve` as is (the config is already correct).
- `url` in `_config.yml` stays `https://taehoonhan.github.io` unless Leo moves to a custom domain.
- Never invent content about Leo: no made-up dates, awards, papers, numbers or affiliations.
  If something is missing, leave a clearly marked TODO and ask.
- Plugins are listed in two places, the `Gemfile` and `plugins:` in `_config.yml`. They must agree.
  A plugin in only one of them silently does nothing.
- Prefer editing content and config over overriding theme files. Layouts, includes and styles live in gems.
  Only create `_layouts/`, `_includes/` or `_sass/` overrides if Leo asks for a design change that config cannot do,
  and say so before doing it.

## Site goal

A clean, minimal academic site. Four pages in the navigation bar:

| Page         | Source file              | Notes                                                 |
| ------------ | ------------------------ | ----------------------------------------------------- |
| about (home) | `_pages/about.md`        | Short bio, photo, research interests, selected papers |
| publications | `_pages/publications.md` | Generated from `_bibliography/papers.bib`             |
| projects     | `_pages/projects.md`     | One file per project in `_projects/`                  |
| CV           | `_pages/cv.md`           | Generated from `_data/cv.yml` (rendercv format)       |

Other pages (blog, repositories, people, submenus, teaching, bookshelf) stay out of the nav (`nav: false`)
unless Leo asks for them back. The news section on the homepage is optional.

## Where content lives

- Bio and homepage settings: `_pages/about.md` (front matter controls photo, selected papers, socials, news)
- List of accomplishments: `_data/cv.yml` (education, research, experience, teaching, awards)
- Papers: `_bibliography/papers.bib`. Useful extra fields: `selected={true}` (show on homepage),
  `pdf={file.pdf}` (file in `assets/pdf/`), `abbr={...}` (venue badge), `preview={img.png}` (thumbnail in `assets/img/publication_preview/`)
- Projects: `_projects/*.md`, ordered by `importance` (1 first)
- Social links: `_data/socials.yml`
- Site name, description, keywords: top of `_config.yml`

## Files (images, PDFs)

- Images go in `assets/img/`, PDFs in `assets/pdf/`. Jekyll copies `assets/` into the built site as is,
  so `assets/pdf/cv.pdf` is served at `https://taehoonhan.github.io/assets/pdf/cv.pdf`.
- Reference them with root-relative paths through Liquid, for example `{{ '/assets/pdf/cv.pdf' | relative_url }}`,
  or with `{% include figure.liquid path="assets/img/name.jpg" class="img-fluid rounded" %}` for images.
- Keep files web-sized: photos under about 1 MB (roughly 1600 px on the long side), PDFs as small as practical.
  The whole published site must stay under 1 GB. Never commit raw microscopy data or large datasets.
- Use lowercase file names without spaces (`spectral-unmixing-overview.png`).

## Deploy

Pushing to `main` triggers the **Deploy site** GitHub Actions workflow (`.github/workflows/deploy.yml`).
It builds the site and pushes the result to the `gh-pages` branch, which GitHub Pages serves.
Other workflows that came with the template (Lighthouse Badger, Prettier, CodeQL, visual regression, etc.)
are template-maintenance tools. Their failures do not block the site. Only Deploy site matters.

To check a deploy: `gh run list --workflow "Deploy site" --limit 3`, and for a failure `gh run view <id> --log-failed`.

## Writing style for site content

Text on the site should read like Leo wrote it: plain, natural sentences, concise, with a clear logical order.
Avoid stacking semicolons, colons and dashes, and avoid ornate or promotional phrasing.
Use "Taehoon (Leo) Han" as the display name and "Taehoon Han" in author lists.

## Privacy rules (the repo and its full history are public)

- Never commit personal contact details beyond city, university email, and public profile links.
  No phone number, street address, date of birth, or personal email.
- Never commit research data, raw or processed microscopy images, or figures that have not
  already been shown publicly (posters, talks, papers). If unsure, ask Leo before adding any figure.
- Strip metadata from photos before committing (EXIF data can include GPS location and device info).
- Before every commit, list the new and changed files and flag anything that looks private.
- Personal notes and drafts go in `_private/`, which is gitignored. Never move files out of it without asking.
