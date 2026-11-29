# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

The Hugo source for the Selenide project site (Selenide is a Java UI testing library), in two languages on two domains:

- https://selenide.org (English) — GitHub Pages of this repo, `selenide/selenide.github.io`
- https://ru.selenide.org (Russian) — `gh-pages` branch of `selenide/selenide-ru`

On every push to `master`, the GitHub Actions workflow `.github/workflows/hugo.yml` runs one production build (see "Commands") and deploys `public/en` via `actions/deploy-pages` and `public/ru` via `peaceiris/actions-gh-pages` to `selenide/selenide-ru`. The RU push needs the `RU_SELENIDE_ORG_DEPLOY_TOKEN` secret (a PAT with push access to `selenide/selenide-ru`); the same token is used afterwards to re-assert `ru.selenide.org` as the custom domain of `selenide/selenide-ru` via the GitHub API. The workflow also copies `rss.xml` → `rss` and `sitemap.xml` → `sitemap` to keep the old extension-less URLs.

## Releasing a new Selenide version

- Selenide's `release` script (in the `selenide` repo) copies the Javadoc into `static/javadoc/current/` and commits it. Never move that folder.
- Bump `current_version` and `current_version_url` under `[params]` in `hugo.toml`.
- Add the release post in BOTH languages: `content/en/blog/<date>-selenide-X.Y.Z.md` ("Released Selenide X.Y.Z") and `content/ru/blog/<date>-selenide-X.Y.Z.md` ("Вышла Selenide X.Y.Z"). Post images go in `static/images/<year>/`.

## Commands

Serve the site locally with Hugo (v0.170+, the version CI uses — see `HUGO_VERSION` in `.github/workflows/hugo.yml`; no Sass or other external tools needed):

```sh
./start.sh
# equivalent to:
hugo server --buildDrafts --disableFastRender --port=4003 --openBrowser
```

Build the single-host preview site (both languages under `/en/` and `/ru/`, output goes to `public/`):

```sh
hugo --minify
```

Build the production sites, each language at the root of its own domain (Hugo multihost mode via the `hugo-production.toml` overlay): `public/en/` is https://selenide.org and `public/ru/` is https://ru.selenide.org. The overlay also turns off `relativeURLs`, drops `static/404.html` and makes the language switcher link across the two domains.

```sh
hugo --minify --config hugo.toml,hugo-production.toml
```

There is no test suite and no linter configured for this repo. The only build tool is `hugo` itself — there is no Node, Gulp, Sass or Ruby toolchain.

## Localization architecture

The site is bilingual (English/Russian) via **Hugo's native multilingual support**, configured in `hugo.toml`:

- `defaultContentLanguage = "en"` and `defaultContentLanguageInSubdir = true` — both languages are served under a prefix (`/en/...`, `/ru/...`); there is no bare-root homepage. Hugo automatically emits a redirect at `/` to `/en/` (an alias of the default-language home page), rendered by the custom `layouts/alias.html`, which instead picks `/ru/` if the visitor last viewed a Russian page (`static/js/selenide.js` stores the current page's `<html lang>` in `localStorage`). Never redirect based on parsing `location.pathname` — the site may be served under a subpath.
- Content lives in one directory per language, `content/en/` and `content/ru/` (`contentDir` per language in `hugo.toml`). A page and its translation share the same relative path: `content/en/quick-start.md` / `content/ru/quick-start.md`. The home page for each language is `content/en/_index.md` / `content/ru/_index.md`.
- Because content pages are `.md` files containing raw HTML blocks, `markup.goldmark.renderer.unsafe = true` is set in `hugo.toml` so that HTML passes through unescaped. Fenced code blocks (` ```java `) are highlighted natively via Hugo's Chroma highlighter — no shortcode needed.
- Site-wide values (current Selenide version, social usernames) live under `[params]` in `hugo.toml` and are read in content via the built-in `{{< param "current_version" >}}` shortcode, or in templates via `.Site.Params.*`.
- Internal links between pages use the `{{< ref "quick-start" >}}` shortcode (by base filename, without language suffix) rather than hardcoded paths — Hugo resolves it to the current page's own language and fails the build if the target doesn't exist, so links can't silently point to the wrong language.
- URLs and subpaths: locally (and in any single-host preview, possibly under a subpath) both languages live on one host, so `relativeURLs = true` is set in `hugo.toml`; the production overlay turns it off because each domain is served from its root. Write asset paths in templates and content as root-relative strings (`src="/img/foo.svg"`); Hugo rewrites them to page-relative paths. In templates, use `.Permalink` (absolute) — never `.RelPermalink` or a menu entry's `.URL`, which already include the subpath and would end up with it doubled.
- The nav menu is driven by per-page front matter (`menu: { main: { weight: N } }`), scoped automatically per language by Hugo; pages that shouldn't appear in the nav simply omit the `menu` field.
- The language switcher (in `layouts/partials/header.html`) uses Hugo's `.AllTranslations` / `.Language.Lang`, not string manipulation of the URL.
- UI strings used by templates (header, footer, home page, blog labels…) live in `i18n/en.toml` / `i18n/ru.toml` and are read with `{{ T "key" }}`. Add every new key to both files.
- EN and RU content must still be kept in sync manually page-by-page — Hugo's multilingual support removes the plumbing, not the translation work.

## Layout/include structure

- `layouts/_default/baseof.html` is the base template: includes `partials/favicons.html` and `partials/head.html` (which also loads `/js/selenide.js`), then renders `partials/header.html`, `{{ block "main" . }}` (inside `<main><div class="container">`) and `partials/footer.html`, followed by vendor JS (jQuery, particles.js, scrollreveal, slick) and `/js/script.js`.
- `layouts/_default/single.html` and `layouts/index.html` are the plain container-wrapped templates (used directly, or as the home page template). `layouts/_default/article.html` adds an article/post-title wrapper — selected via front matter `layout: article`. (It must not be named `page.html`: since Hugo 0.146 that name is picked for every regular page by default).
- Docs live in the `content/{en,ru}/documentation/` section and render through `layouts/documentation/{list,single}.html` → `partials/docs.html` (compact hero, sidebar, help box). The sidebar is built from the section's pages: front matter `group: guide` or `group: ai` picks the sidebar group and `weight` the order; the section index is always first. `content/{en,ru}/faq.md` sits outside the section but uses the same layout via `type: documentation`. Docs pages keep the old selenide.org URLs through `url:` front matter (e.g. `url: documentation/clouds.html`); Hugo adds the `/en/` or `/ru/` prefix in the local/preview subdir setup, but not in the production build. The section index sets `outputs: [html]`, because its RSS feed would otherwise overwrite `documentation.html`.
- Old selenide.org URLs are preserved everywhere: top-level pages set `url: <name>.html` (`quick-start.html`, `users.html`, `faq.html`…); blog posts live in `content/{en,ru}/blog/<date>-<slug>.md` and get `/:year/:month/:day/:slug/` from `[permalinks]`; the blog index is `blog.html` (alias `archive.html`), the feed is `rss.xml` (blog posts only, `layouts/home.rss.xml`). Retired pages redirect via `aliases` (`thanks.html`, `contacts.html` → users) or `layout: redirect` + `target:` (`javadoc.html`). Old post images live under `static/images/` at their old paths — don't move them.
- Layouts: `layouts/blog/{list,single}.html` (blog), `layouts/_default/users.html` (logo grid from `data/users/{en,ru}.json`, filtered by `data/user_tags.json`), `layouts/_default/prose.html` (simple hero + text, e.g. quotes). Prose styling for docs, posts and prose pages is the `.docs-content` class.
- Tabs (`.tabs` > `.js_tabs_link` / `.js_tabs_content`) are scoped per `.tabs` group in `static/js/script.js`, so a page can have several tab sets, but tab IDs must be unique on the page.
- `layouts/404.html` is the per-language 404 template; `static/404.html` is a hand-written root-level fallback for the single-host preview (GitHub Pages needs a 404 at the site root, and there Hugo's 404s only generate under `/en/404.html` / `/ru/404.html`). The production build excludes `static/404.html`, so each domain serves its own localized 404.
- `layouts/partials/` holds all the smaller reusable snippets (head, header, footer, favicons, social links, google analytics, the inline logo SVG). `layouts/shortcodes/social.html` wraps `partials/social.html` for the couple of places social links are embedded inline in content; `selenide-version` and `selenium-changelog` are kept only for old blog posts (new content uses `{{< param "..." >}}`).
- Google Analytics (`partials/google-analytics.html`) is rendered only in the production environment and only when `params.google_analytics` is non-empty (currently empty).
- Icons come from the SVG sprite `static/img/sprite.svg` (one `<symbol id="...">` per icon, referenced as `<use xlink:href="/img/sprite.svg#github">`). It is a hand-maintained file — to add an icon, paste a new `<symbol>` into it; sizing classes `.icon` / `.icon-<id>` are in `main.css`.
- Styles are a single plain CSS file, `assets/css/main.css`, minified and fingerprinted through Hugo Pipes (`resources.Get "css/main.css" | resources.Minify | resources.Fingerprint` in `partials/head.html`). There is deliberately no Sass/preprocessor: the file was compiled once from the old Sass sources (see git history of `assets/scss/`) and is now edited directly. Use native CSS features (custom properties, nesting) rather than reintroducing Sass.
- Static assets live under `static/` and are copied to the site root as-is: `img/`, `logo/`, `js/`, favicons, etc.

## Front matter conventions

- `title`: required on every content page.
- `menu.main.weight`: controls nav ordering; omit entirely for pages that shouldn't appear in the main nav (e.g. the home page).
- `layout: article`: only set on pages that need the article/post-title wrapper instead of the plain container (`layouts/_default/article.html` vs `layouts/_default/single.html`).
- No `permalink` or `lang` front matter is needed — Hugo derives both from the file's location and the multilingual config.
