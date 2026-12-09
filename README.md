<h1 align="center">sitemap-harvester</h1>

<p align="center">
  <strong>Turns a site's sitemap into one CSV: every page's URL with its title, description, canonical link and Open Graph tags, for an SEO audit or a content inventory.</strong>
</p>

<p align="center">
  <a href="https://github.com/meysam81/sitemap-harvester/actions/workflows/ci.yml"><img alt="CI" src="https://img.shields.io/github/actions/workflow/status/meysam81/sitemap-harvester/ci.yml?branch=main&label=CI&logo=githubactions&logoColor=white&style=flat-square"></a>
  <a href="https://github.com/meysam81/sitemap-harvester/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/meysam81/sitemap-harvester?label=release&logo=github&style=flat-square"></a>
  <a href="https://github.com/meysam81/sitemap-harvester/blob/main/LICENSE"><img alt="License" src="https://img.shields.io/github/license/meysam81/sitemap-harvester?style=flat-square"></a>
  <a href="https://developer.mend.io/github/meysam81/sitemap-harvester"><img alt="Renovate" src="https://img.shields.io/badge/renovate-enabled-1f8b4c?logo=renovatebot&logoColor=white&style=flat-square"></a>
  <br>
  <a href="https://pypi.org/project/sitemap-harvester/"><img alt="PyPI version" src="https://img.shields.io/pypi/v/sitemap-harvester?logo=pypi&logoColor=white&style=flat-square"></a>
  <a href="https://pypi.org/project/sitemap-harvester/"><img alt="Supported Python versions" src="https://img.shields.io/pypi/pyversions/sitemap-harvester?logo=python&logoColor=white&style=flat-square"></a>
</p>

To audit the titles and descriptions of a whole site you need the list of its pages first, then a
visit to each one. sitemap-harvester does both: it finds the site's sitemap, follows sitemap
indexes, fetches every page it lists and writes what it found to a CSV you can open in a
spreadsheet. This is a shortened excerpt of a real run against `meysam.io` (53 pages, about 20
seconds, 22 columns; long cells and the other columns are cut):

```csv
url,title,description,canonical,og_title,image,...
https://meysam.io/,Meysam Azad - Indie Hacker Building...,Technical engineer with 8 years of DevOps/SRE...,https://meysam.io/,Meysam Azad - Indie Hacker...,https://meysam.io/og-image.png,...
https://meysam.io/blog/,Blog - Building in Public | Meysam,"Technical insights, customer discovery learnings,...",https://meysam.io/blog/,Blog - Building in Public |...,https://meysam.io/og-image.png,...
https://meysam.io/blog/ai-assisted-coding-killed-programming-joy/,AI-Assisted Coding Killed My Joy of...,AI coding assistants feel like video game cheat...,https://meysam.io/blog/ai-assisted-coding-killed-programming-joy/,AI-Assisted Coding Killed My...,https://meysam.io/og-image.png,...
```

## Quick start

```sh
pip install sitemap-harvester
sitemap-harvester --url example.com --output pages.csv
```

Put your own site in place of `example.com`: it has to publish a sitemap. Progress goes to stderr
while it runs, and `pages.csv` is written at the end.

## Options

| Flag        | Default                     | What it does                                         |
| ----------- | --------------------------- | ---------------------------------------------------- |
| `--url`     | required                    | The site to harvest. A missing scheme means `https`. |
| `--output`  | `sitemap_links-<epoch>.csv` | The CSV file to write.                               |
| `--timeout` | `10`                        | Seconds to wait for each request.                    |

## How it works

1. **Find the sitemaps.** It sends a `HEAD` request to `/sitemap.xml`, `/sitemap_index.xml`,
   `/sitemap-index.xml`, `/sitemap1.xml`, `/sitemaps.xml` and `/sitemap/`, and keeps every one
   that answers 200. It also reads the `Sitemap:` lines of `/robots.txt`.
2. **Collect the URLs.** A sitemap index is followed into the sitemaps it lists, each one read
   once. The URLs are de-duplicated and keep their sitemap order.
3. **Visit each page.** One page at a time, with a `GET` that identifies itself as
   `Mozilla/5.0 (compatible; SitemapCrawler/1.0)`.
4. **Write the CSV.** `url`, `title`, `description`, `keywords`, `author`, `canonical`, `og_title`
   and `image` come first, in that order, when at least one page has them. Every other
   `<meta name>` or `<meta property>` tag, such as `og:locale`, `og:site_name`, `robots` or
   `twitter:card`, gets a column of its own, sorted by name.

`description` comes from the first of `description`, `og:description` and `twitter:description`
on the page, `og_title` from `og:title` or `twitter:title`, and `image` from `og:image` or
`twitter:image`. A page without a value leaves the cell empty.

## Limits

- **Sequential.** It makes one request at a time, so a large site takes a while. `--timeout`
  applies to each request.
- **`robots.txt` is only read for sitemaps.** `Disallow` rules are not applied: every URL in the
  sitemap is fetched. Run it on sites you are allowed to crawl.
- **No gzipped sitemaps.** A `sitemap.xml.gz` is reported as an XML parse error and skipped.
- **Plain HTML only.** Pages are fetched as served, without running JavaScript.
- **Failures do not stop the run.** A page that fails gets a row with its URL and an `error`
  column. A sitemap that fails is reported on stderr. If no sitemap is found or no page is
  listed, it writes no file and exits with status 1.

## Contributing and security

Bug reports and fixes are welcome: [CONTRIBUTING.md](https://github.com/meysam81/sitemap-harvester/blob/main/CONTRIBUTING.md) covers the setup. Please
report vulnerabilities privately, as [SECURITY.md](https://github.com/meysam81/sitemap-harvester/blob/main/SECURITY.md) describes.

## License

[Apache 2.0](https://github.com/meysam81/sitemap-harvester/blob/main/LICENSE).

---

If sitemap-harvester saved you a crawl, a [star](https://github.com/meysam81/sitemap-harvester)
helps other people find it.
