# Agent notes

Personal Jekyll site, deployed to <https://mozartfish.github.io> on every push to `main`.
Layouts, includes and base styles come from the `al_folio_core` gem, not this repo.

- Build: `bundle exec jekyll build`. A passing build does not catch broken links or images.
- Keep `assets/css/main.scss`. It holds the site's custom colors; without it the theme silently falls back to its default purple and blue.
- `Gemfile` and the `plugins:` list in `_config.yml` must agree. A plugin in only one of them does nothing.
- Keep `jekyll-3rd-party-libraries`. It fills in the `{{version}}` part of the library links in `_config.yml`.
- Start internal links with `/` (for example `/assets/pdf/file.pdf`). Project `redirect:` values are used exactly as written.
- File names are case-sensitive on GitHub but not on macOS: `photo.JPG` and `photo.jpg` differ.
- A local file in `_layouts/`, `_includes/` or `_sass/` overrides the gem's file with the same name.
