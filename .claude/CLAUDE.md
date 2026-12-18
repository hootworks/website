# hootworks website

Hugo site, theme in `themes/hootworks`, deployed on Netlify (PR builds get preview URLs).

## Local testing
- Use Hugo 0.146.4 locally to match Netlify (`netlify.toml`); Ubuntu's apt build (0.123.x) renders the About page and
  main menu wrongly and its dev server can serve stale partials (`--disableFastRender` helps).

## Phone layout
- Avoid fixed narrow Bootstrap columns (`col-1`/`col-2`/`col-3`) holding text: below lg they get narrower than the
  content and overlap neighbours. Use `col-auto col-lg-N` (with `col col-lg-N` for the neighbour) - see
  `news-sub-nav.html`, `item-details.html`, `list-item-details.html`, `about/single.html` and the `max-width: 991.98px` block in `main.css`.

## Share links (`themes/hootworks/layouts/partials/sharing.html`)
- Classes use the `hw-relay` prefix on purpose. The old `resp-sharing-button` class is hidden by the generic
  `##.resp-sharing-button` rule in Fanboy's Social (EasyList) and AdGuard Social lists, so iOS content blockers
  removed the icons. Avoid "share"/"sharing"/"social" in class names; check new names against those lists.
- The same lists also block the LinkedIn (`linkedin.com/shareArticle?`) and Hacker News (`news.ycombinator.com/submitlink?`)
  links by href, so those stay hidden for blocker users. That is accepted, not a bug.
- No script hides the "Share" heading: the email link isn't matched by the blocker lists, so at least one link always shows.

## Code blocks
- Highlighting uses CSS classes (`[markup.highlight] noClasses = false`), colours from `themes/hootworks/static/assets/css/syntax.css`
  (`hugo gen chromastyles --style=github`), panel style in `main.css` (`.highlight pre.chroma`). Regenerate syntax.css to change style.
- Templates must not `emojify` content: it turns code such as `0:v:0`/`0:a:0` into emoji (removed 2026-11-08; no content uses emoji shortcodes).

## SEO / indexing
- `head.html` builds title (`<Title> | Hoot Works`), description (front-matter `description` > post summary > per-kind fallback),
  canonical, optional `robots` front-matter meta, Open Graph and BlogPosting JSON-LD (ISO 8601 dates, logo as fallback image).
- Tag pages: `sub-nav.html` sets the filtered page list; `_default/list.html` must not reset it afterwards (harmless on
  0.146.4, but on 0.154 the reset made every tag page list all posts).
  Proper-case tag titles live in `content/tags/<tag>/_index.md`; add one for each new tag.
- Archive years: `content/archives/<year>/_index.md` only for years with posts (an empty year lists every post).
- Internal links use trailing slashes (no-slash URLs 301 on Netlify). `/thanks/` is noindex and out of the sitemap;
  `/linkedin.html` gets `X-Robots-Tag: noindex` from `netlify.toml`.
- Verify against the deploy preview (`deploy-preview-N--hootworks.netlify.app`), not only a local build, and check
  local builds on both Hugo 0.146.4 and a current release so a Netlify Hugo upgrade does not break listings.
