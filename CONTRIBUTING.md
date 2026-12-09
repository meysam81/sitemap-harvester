# Contributing

Thanks for looking. sitemap-harvester is a small project with one maintainer, so a little
coordination saves both of us time.

- **Bugs:** open an issue with the site (or a sitemap snippet), what you expected and what you
  got. A fix is welcome as a pull request.
- **Features:** open an issue first. Not every idea fits, and it is better to find out before you
  write the code.
- **Security:** never in a public issue. See [SECURITY.md](SECURITY.md).

## Set it up

The repository has a Nix flake with [poetry](https://python-poetry.org) and Python 3.14. Without
Nix, install poetry yourself; `poetry install` reads `poetry.lock`.

```sh
nix develop            # optional: poetry and Python 3.14
poetry install
poetry run sitemap-harvester --url https://example.com --output example.csv
```

The code is two modules in `sitemap_harvester/`: `cli.py` (flags and the CSV writer) and
`sitemap_harvester.py` (the `SitemapCrawler` class that finds sitemaps, reads them and extracts
each page's metadata). There is no test suite yet; a test for what you change is welcome.

## Pull requests

- Keep a pull request to one change.
- Commit messages follow [Conventional Commits](https://www.conventionalcommits.org). Releases and
  the changelog are generated from them by release-please.
- The pre-commit hooks include ruff, commitlint and actionlint. Install them with
  `pre-commit install --hook-type pre-commit --hook-type commit-msg`.
