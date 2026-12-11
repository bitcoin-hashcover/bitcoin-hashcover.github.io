# hashcover.org

https://hashcover.org

Single-page site, served by GitHub Pages from `master`. Everything (markup, styles,
script) lives in `index.html`; there is no build step.

## Editing

- Body copy: the `<p>` blocks at the top of `<body>`.
- Signatories: one `<li>` per entry in `#signatoriesList` (delete the whole
  `div.sigs` block if the page does not need it).
- Colours: the custom properties at the top of the `<style>` block, once for
  light and once for dark.
- Theme: a small script in `<head>` picks light or dark from the reader's local
  clock (light from 07:00 to 19:00, rechecked every minute; change `DAY_START`
  and `DAY_END` to move the boundaries). With JavaScript off, the system
  colour-scheme preference is used instead. Append `?theme=light` or
  `?theme=dark` to the URL to force one while previewing.
- `<!-- orn:* -->` comments mark where optional ornaments slot in.

## Preview

    python3 -m http.server 8000
