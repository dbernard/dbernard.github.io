# AGENTS.md

Personal blog and astrophotography site for dylanbernard.com, built with Jekyll and hosted on GitHub Pages.

## Build & Run

- Serve locally: `bundle exec jekyll serve` (restart after editing `_config.yml`; it is not hot-reloaded).
- Build only: `bundle exec jekyll build`
- Deployed by GitHub Pages on push to `main`, using the `github-pages` gem: **Jekyll 3.x**, theme `minima` 2.5.
  - Only GitHub Pages–whitelisted plugins work. Do not add plugins or Jekyll 4 features.
  - In `_config.yml`, `exclude:` replaces Jekyll's default exclude list (Jekyll 3 behavior). Keep the defaults listed when editing it.

## Repository Layout

| Path | Purpose |
|---|---|
| `_posts/` | Blog posts (`YYYY-MM-DD-slug.md`). |
| `_astrophotography/` | Astrophotography collection; output at `/astrophotography/:title/`, default layout `astrophotography`. |
| `_layouts/`, `_includes/` | Overrides/additions on top of the `minima` theme. |
| `_data/astro_gear.yml` | Gear lists, referenced by an entry's `gear:` key and rendered by `_includes/astro_gear.html`. |
| `assets/main.scss` | Site styles (imports `minima`, then overrides). |
| `assets/images/` | Post and astrophotography images. |
| `assets/fonts/` | Self-hosted Source Serif 4 (`.woff2`) and its OFL license. |
| `*.md` at root | Site pages (`index.md`, `about.md`, `astrophotography.md`, `other-writing.md`). The header and footer nav list the pages in `header_pages` (`_config.yml`); add new nav pages there. |
| `bin/new-post` | Scaffolds a new post. |
| `_site/` | Build output. Never edit; gitignored. |

## Content Conventions

- Create posts with `bin/new-post "Post Title" [category ...]`, which writes front matter for `_posts/`.
- Post front matter: `layout: post`, `title`, `date`, `categories` (YAML list).
- Astrophotography front matter: `title`, `date`, `image`, `categories`, `gear` (a key in `_data/astro_gear.yml`). Optional: `caption`, `image_width`/`image_height` (pixels, avoids layout shift), `thumb` (small image, about 256px, for the older/newer links).
- Licensing: `_posts/` content is CC BY 4.0; `assets/fonts/` is SIL OFL 1.1; everything else is MIT (see `LICENSE.md`).

## Agent Context Files

`AGENTS.md`, `CLAUDE.md`, and `DESIGN.md` are repository-only files and are excluded from the Jekyll build in `_config.yml`.

- Keep them free of front matter.
- If you add another agent-context file at the repo root, add it to `exclude:` too, or put it in an underscore-prefixed directory (for example `_agent-docs/`), which Jekyll ignores automatically.
- `CLAUDE.md` only imports this file. Put shared instructions here.

## Visual Identity & Design

`DESIGN.md` is the authoritative source for the website's visual identity, color palette, semantic design tokens, and aesthetic principles.

Before making changes that affect the website's appearance, read and adhere to `DESIGN.md`. Exercise independent design judgment within its established constraints. Do not introduce competing visual conventions or modify the canonical palette without explicit approval.
