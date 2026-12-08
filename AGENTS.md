# AGENTS.md

Personal blog and astrophotography site for dylanbernard.com, built with Jekyll and hosted on GitHub Pages.

## Build & Run

- Serve locally: `bundle exec jekyll serve` (restart after editing `_config.yml`; it is not hot-reloaded).
- Build only: `bundle exec jekyll build`
- Deployed by GitHub Pages on push to `main`, using the `github-pages` gem: **Jekyll 3.x**, with no theme (`theme: null`).
  - Only GitHub Pages–whitelisted plugins work. Do not add plugins or Jekyll 4 features.
  - Keep `theme: null` in `_config.yml`: if the key is removed, the `github-pages` gem falls back to `jekyll-theme-primer`.
  - Plugins the site uses must be listed in `plugins:` (`jekyll-feed`, `jekyll-seo-tag`); no theme pulls them in.
  - In `_config.yml`, `exclude:` replaces Jekyll's default exclude list (Jekyll 3 behavior). Keep the defaults listed when editing it.

## Repository Layout

| Path | Purpose |
|---|---|
| `_posts/` | Blog posts (`YYYY-MM-DD-slug.md`). |
| `_astrophotography/` | Astrophotography collection; output at `/astrophotography/:title/`, default layout `astrophotography`. |
| `_layouts/`, `_includes/` | All of the site's templates (there is no theme to fall back on). |
| `_data/astro_gear.yml` | Gear lists, referenced by an entry's `gear:` key and rendered by `_includes/astro_gear.html`. |
| `assets/main.scss` | The site's only stylesheet: a small base (element defaults), then the site and night themes. |
| `assets/images/` | Post and astrophotography images. |
| `assets/fonts/` | Self-hosted Source Serif 4 (`.woff2`) and its OFL license. |
| `*.md` at root | Site pages (`index.md`, `about.md`, `astrophotography.md`, `other-writing.md`). The header and footer nav list the pages in `header_pages` (`_config.yml`); add new nav pages there. |
| `bin/new-post` | Scaffolds a new post. |
| `_site/` | Build output. Never edit; gitignored. |

## Content Conventions

- Create posts with `bin/new-post "Post Title" [category ...]`, which writes front matter for `_posts/`.
- Post front matter: `layout: post`, `title`, `date`, `categories` (YAML list).
- Astrophotography front matter: `title`, `date`, `image`, `categories`, `gear` (a key in `_data/astro_gear.yml`). Optional: `caption`, `image_width`/`image_height` (pixels, avoids layout shift), `thumb` (small image, about 256px, for the older/newer links).
- Licensing: `_posts/` content is CC BY 4.0; `assets/fonts/` is SIL OFL 1.1; `assets/images/dylan.jpg` is © Sophie Serrano Photography, all rights reserved, used with permission; everything else is MIT (see `LICENSE.md`).

## Photos & Image Metadata

Every photo published here is public, embedded metadata included. Before committing any photo, new or changed, in `assets/images/` or anywhere else:

- Inspect its metadata (`exiftool -a -G1 -s <file>`; install with `brew install exiftool`).
- Propose which personal metadata to remove and wait for approval. Do not strip anything without it. Personal metadata includes GPS/location, names of people (headlines, captions, keywords, face regions), camera and lens serial numbers, original filenames, and edit history.
- Say what you would keep and why: a photographer's credit and copyright notice, and technical data a post relies on (for example exposure details for astrophotography).
- Once approved, strip with exiftool, copying back only the kept tags, for example `exiftool -overwrite_original -all= -tagsFromFile @ -ICC_Profile -XMP-dc:Creator -XMP-dc:Rights -EXIF:Copyright <file>`. This leaves the image data untouched. Back up the original outside the repo first, and verify the result.
- A photo someone else holds copyright to (credited in its metadata or otherwise) is not MIT. Confirm publication rights, then add an exception to `LICENSE.md` and to the Licensing line above.

## Agent Context Files

`AGENTS.md`, `CLAUDE.md`, and `DESIGN.md` are repository-only files and are excluded from the Jekyll build in `_config.yml`.

- Keep them free of front matter.
- If you add another agent-context file at the repo root, add it to `exclude:` too, or put it in an underscore-prefixed directory (for example `_agent-docs/`), which Jekyll ignores automatically.
- `CLAUDE.md` only imports this file. Put shared instructions here.

## Visual Identity & Design

`DESIGN.md` is the authoritative source for the website's visual identity, color palette, semantic design tokens, and aesthetic principles.

Before making changes that affect the website's appearance, read and adhere to `DESIGN.md`. Exercise independent design judgment within its established constraints. Do not introduce competing visual conventions or modify the canonical palette without explicit approval.

### Reviewing design changes

For theme and design work, use this loop:

1. Build the site and render the affected pages in headless Chrome at desktop and phone widths, then look at the screenshots.
2. Fix what's wrong and render again.
3. Run a local review loop on the uncommitted diff (in Claude Code, the `local-review` skill with the autonomous hand-off). Resolve what it leaves open, then render again, because review fixes can break layout.
4. Report the results. Commit only when asked, and ask before pushing to `main` unless the request already says to push.

Headless Chrome's `--window-size` can't go below about 500px wide, so phone-width screenshots clip on the right. Don't mistake that for overflow.
