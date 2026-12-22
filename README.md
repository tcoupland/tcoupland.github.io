# mantree.github.io

Jekyll blog, built and served by GitHub Pages. No build tooling to maintain.

## Writing a post

1. Copy `_drafts/post-template.md` to `_posts/YYYY-MM-DD-short-slug.md`.
2. Fill in `title` and `description` (the description is the LinkedIn preview text).
3. Commit and push. It's live at `https://mantree.github.io/YYYY/MM/short-slug/` a minute or so later.

You can also do all of this in the GitHub web editor.

## Before sharing on LinkedIn

Paste the post URL into LinkedIn's Post Inspector (linkedin.com/post-inspector) to check the
preview card and refresh LinkedIn's cache if you've changed the title or image.

## Local preview (optional)

    bundle install
    bundle exec jekyll serve --drafts

## Custom domain (optional)

Settings → Pages → Custom domain, then update `url` in `_config.yml`.
