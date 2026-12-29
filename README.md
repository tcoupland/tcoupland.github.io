# Meandering Musings

Jekyll blog at https://tcoupland.github.io, built and served by GitHub Pages.

## Writing loop

    _tools/post new "Post title"          # creates _drafts/post-title.md
    # ...write it in your editor...
    _tools/post card _drafts/post-title.md   # optional: preview its card (_drafts/post-title.png)
    _tools/post publish _drafts/post-title.md
    git add -A && git commit -m "New post" && git push

`publish` dates the file, moves it into `_posts/`, makes `assets/post-title.png`
and sets `image:` in the front matter. Live a minute or two after the push.

- Drafts are git-ignored: the repo is public, so they stay on this machine until published.
- Fill in `description:` in the front matter; chat apps show it under the link.
- Changed the title after publishing? `_tools/post card _posts/<file>.md` remakes the card.
- Renamed the site? `_tools/post default-card` remakes `assets/og-default.png`.
- `--date 2027-01-05` on `publish` backdates or forward-dates a post.

The tool needs [uv](https://docs.astral.sh/uv/) (`brew install uv`), which fetches Pillow
on first run. Fonts are bundled in `_tools/fonts` (Inter, OFL licence). Folders starting
with `_` are never published by Jekyll.

## Before sharing on LinkedIn

Paste the post URL into https://www.linkedin.com/post-inspector to check the card and
refresh LinkedIn's cache.

## Local preview (optional)

    bundle install
    bundle exec jekyll serve --drafts --livereload

then open http://localhost:4000. If `bundle install` fails on the old system Ruby,
`brew install ruby` first.
