=======
selenide-web
===========

Selenide website: [selenide.org](https://selenide.org) (English) and [ru.selenide.org](https://ru.selenide.org) (Russian)

Built with [Hugo](https://gohugo.io/) static site generator, hosted on GitHub Pages.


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


### Release process
Just run script:
selenide> ./release 6.1.0

This script will:
1. add tag "v${version}"
2. build & run unit-tests
3. publish selenide-*jar to oss.sonatype.org
4. generate javadoc for site
