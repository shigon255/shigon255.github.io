# Editing Rules for shigon255.github.io

Personal maintenance and style conventions for Yi-Ruei Liu's academic website.

## 1. Site Structure (Single-Page First)

- **No extra top-level tabs**: Keep `show_about_in_navbar: false` in `_config.yml` and `nav: false` in `_pages/publications.md` and `_pages/cv.md`.
- **Single-page navigation**: The navbar on `/` uses in-page anchor links (`#about`, `#timeline`, `#news`, `#publications`) defined in `_includes/header.liquid`.
- **Frontmatter required**: Every file in `_pages/` (except `about_einstein.md`) and `_news/` must begin and end its YAML frontmatter with `---`.
- **Footer**: Keep `footer_fixed: false` so the footer stays at the bottom of the page instead of overlapping content.
- **Fast builds**: Keep `external_sources: []` in `_config.yml` (do not re-enable `al-folio` template Medium/Google RSS feeds).

## 2. Homepage (`_pages/about.md` & `_layouts/about.liquid`)

- **Hero contact pills**:
  - Keep all contact/social links on a **single row**.
  - Display `Email` as the label (do not expand the full email address inside the pill; keep the address in `mailto:` and `title`).
  - Keep the `CV` pill in the same neutral style as the other pills (no filled/accent background).
- **Dual Timeline (`timeline.education` & `timeline.experience`)**:
  - Maintain two separate tracks: **Education** (left) and **Experience** (right).
  - Institution logos live in `assets/img/logos/` as vector SVGs (`nycu.svg`, `uiuc.svg`, `sinica.svg`) and render inside white rounded badges for light/dark mode contrast.
  - Use consistent lab naming: `Lab Name, Institution` (e.g., `AIIU Lab, Academia Sinica`, `Comp Photo Lab, NYCU`).
  - Quote any YAML value containing `: ` (e.g., `"Research Assistant · Advisor: Prof. ..."`).
- **Writing & Typography**:
  - Keep bio paragraphs and paper descriptions concise to avoid awkward short trailing lines (orphan words). `text-wrap: pretty` and `text-wrap: balance` are enabled in `_sass/_components.scss` and `_sass/_publications.scss`.

## 3. Publications (`_bibliography/papers.bib`, `_data/venues.yml`, `_data/coauthors.yml`)

- **Conference badges**: All accepted conferences (`CVPR`, `ECCV`, `WACV`, etc.) use the **same** accent background color (`#0f4c81`) in `_data/venues.yml`.
- **Under-review / arXiv papers**:
  - Set `abbr = {Under Review}` and `journal = {Under Review}`.
  - Do **not** write `arXiv preprint` or display the arXiv ID in the venue line.
  - Do **not** append a year to `Under Review` (handled automatically in `_layouts/bib.liquid`).
  - Keep `Under Review` badge color neutral (`#64748b`).
- **Required fields per entry**:
  - `selected = {true}` (displays on the homepage)
  - `bibtex_show = {true}` (enables one-click BibTeX block)
  - `preview` (image in `assets/img/publication_preview/`) and optional `video_preview` (compressed MP4 in `assets/video/`)
  - `project_page`, `arxiv_link`, `pdf`, `code`, and optional `video`
  - Concise `description` (1–2 sentences)
- **Coauthor links**: Always use `https://` in `_data/coauthors.yml`.
- **Custom BibTeX keys**: Any non-standard BibTeX field (like `video_preview`) must be listed under `filtered_bibtex_keywords` in `_config.yml` so it does not leak into displayed BibTeX.

## 4. News (`_news/*.md`)

- Use `layout: post`, `inline: true`, `related_posts: false`, and an accurate `date` (`YYYY-MM-DD HH:MM:SS-0400`).
- Keep entries to one crisp sentence.

## 5. CV & Assets

- **CV PDF**: Copy the latest Overleaf export from `/home/shigon/overleaf/CV/CV.pdf` to `assets/pdf/CV.pdf`.
- **CV YAML**: Keep `_data/cv.yml` synced with `CV.pdf` (no template placeholder entries; use `Under Review` for preprint dates).
- **Favicon**: Use the optimized `assets/img/favicon.png` (128×128, ~13 KB) rather than full-resolution source images.

## 6. Local Preview, Formatting & Deployment

- **Local preview (Docker)**:
  If port `8080` is occupied (e.g., by `searxng`), bind to `8082`:

  ```bash
  docker run --rm --name al-folio-preview -p 8082:8080 -p 35729:35729 \
    -v "$PWD:/srv/jekyll" -e JEKYLL_ENV=development amirpourmand/al-folio:v0.16.3
  ```

  - If WSL file-watching misses an edit, force a rebuild:
    ```bash
    docker exec al-folio-preview bundle exec jekyll build
    ```
  - Stop when done:
    ```bash
    docker rm -f al-folio-preview
    ```

- **Prettier (mandatory before commit)**:
  ```bash
  node node_modules/prettier/bin/prettier.cjs --write <modified-files>
  ```
- **Deploy**: Push to `main`. GitHub Actions (`.github/workflows/deploy.yml`) builds with `JEKYLL_ENV=production`, runs PurgeCSS, and deploys to `https://shigon255.github.io/`.
