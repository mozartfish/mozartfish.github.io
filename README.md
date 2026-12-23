# mozartfish.github.io

Source for my personal website, <https://mozartfish.github.io>.

## Run locally

```bash
bundle install
bundle exec jekyll serve   # http://localhost:4000
```

Resized images need ImageMagick (`brew install imagemagick`).

## Where things are

- `_pages/`: about, publications, projects, music, CV and news pages
- `_projects/`: one file per project card
- `_news/`: announcements on the home page
- `_bibliography/papers.bib`: publications
- `_data/socials.yml`: social links
- `assets/css/main.scss`: site colors
- `assets/img/`, `assets/pdf/`: images and PDFs

Pushing to `main` deploys the site through GitHub Actions.

Built with [al-folio](https://github.com/alshedivat/al-folio) (MIT license).
