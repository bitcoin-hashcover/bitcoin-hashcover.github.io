# hashcover.org

https://hashcover.org

A single-page site. The page is generated; nothing in `_site/` is committed.

| File | What it holds |
|---|---|
| `content.md` | All page text: tagline, body, sections, signers. |
| `template.html` | Head metadata, theme script, styles, logo, footer. |
| `static/` | Files copied to the site root as-is (`CNAME`, icons, `og.png`). |
| `build.py` | Turns the three above into `_site/`. Python 3 standard library only. |

## Local use

    make build            # write _site/
    make serve            # build, serve on :8000, rebuild when a source changes
    make serve PORT=9000
    make clean

`make serve` binds all interfaces. Append `?theme=light` or `?theme=dark` to
the URL to force a theme.

## Editing content

`content.md` is a small markdown subset (the full list is at the top of
`build.py`):

- The block between the `---` lines sets `subtitle` (also used for link
  previews) and `updated` (the date in the footer).
- `## Heading` starts a section; `### Heading` a subsection. Add `{#some-id}`
  after a `##` heading to fix its anchor, otherwise one is derived from the text.
- Lists use `-` or `1.`; indent four spaces to nest.
- `[text](url)`, `` `code` ``, `**strong**`, `*emphasis*`.
- `::: sigs` ... `:::` wraps the signer list.

## Deploying

`.github/workflows/pages.yml` runs `python3 build.py` on every push to
`master` and publishes `_site/` to GitHub Pages. In the repository's
Settings -> Pages, Source must be set to "GitHub Actions".

## Metadata assets

- `static/og.png`: 1200x630 link-preview card referenced by the Open Graph and
  Twitter tags. It has the tagline baked in; regenerate it if the name, tagline
  or logo changes.
- `static/favicon.ico`, `favicon-32.png`, `apple-touch-icon.png`: bitmap
  fallbacks for the inline SVG favicon in `template.html`.
