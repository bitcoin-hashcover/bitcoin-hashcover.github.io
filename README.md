# hashcover.org

https://hashcover.org

Single-page site, served by GitHub Pages from `master`. Everything (markup, styles,
script) lives in `index.html`; there is no build step.

## Editing

- Body copy: the `<p>` blocks at the top of `<body>`.
- Signatories: one `<li>` per entry in `#signatoriesList` (delete the whole
  `div.sigs` block if the page does not need it).
- Colours: the two custom properties at the top of the `<style>` block. The page
  inverts automatically for dark-mode readers.
- `<!-- orn:* -->` comments mark where optional ornaments slot in.

## Preview

    python3 -m http.server 8000
