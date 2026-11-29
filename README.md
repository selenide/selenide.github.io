selenide-web
============

Selenide website: [selenide.org](https://selenide.org) (English) and [ru.selenide.org](https://ru.selenide.org) (Russian)

Built with [Hugo](https://gohugo.io/) static site generator, hosted on GitHub Pages.
Every push to `master` builds both sites and deploys them (see `.github/workflows/hugo.yml`).


### For developers:

```bash
# Install Hugo (macOS)
brew install hugo

# Start local dev server (both languages)
./start.sh
```

Open [http://localhost:4003/en/](http://localhost:4003/en/) or [http://localhost:4003/ru/](http://localhost:4003/ru/) in browser.

Production build, each language at the root of its own domain (output: `public/en`, `public/ru`):

```bash
hugo --minify --config hugo.toml,hugo-production.toml
```

More details about the site structure are in [CLAUDE.md](CLAUDE.md).


### Release process
1. In the `selenide` repo, run the release script, e.g. `./release 7.19.3`. Among other things,
   it generates the Javadoc and commits it to `static/javadoc/current/` of this repo.
2. In this repo, bump `current_version` and `current_version_url` in `hugo.toml`.
3. Add the release post in both languages: `content/en/blog/<date>-selenide-X.Y.Z.md`
   and `content/ru/blog/<date>-selenide-X.Y.Z.md`.
4. Push to `master`.
