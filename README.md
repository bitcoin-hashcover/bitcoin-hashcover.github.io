# hashcover.org

https://hashcover.org

Single-page site, served by GitHub Pages from `master`. Everything (markup, styles,
script) lives in `index.html`; there is no build step.

## Editing

- Body copy: the `<p>` blocks at the top of `<body>`.
- Sections: wrap each in `<section id="...">` with an `<h2>` heading; the
  heading gets a small dither square in the left margin automatically.
  Use `<h3>` inside a section for a subsection (same type as a section heading, in grey, no mark).
- Last updated: the date in `footer.colophon` at the bottom of the page.
- Signers: one `<li>` per developer in `ul.signatories` (two columns, one on
  narrow screens).
- Colours: the custom properties at the top of the `<style>` block, once for
  light and once for dark.
- Theme: a small script in `<head>` picks light or dark from the reader's local
  clock (light from 07:00 to 19:00, rechecked every minute; change `DAY_START`
  and `DAY_END` to move the boundaries). With JavaScript off, the system
  colour-scheme preference is used instead. The small half-filled square at the top right
  switches theme by hand for the rest of the visit. Append `?theme=light` or
  `?theme=dark` to the URL to force one while previewing.
- Ornament: `div.mark` is the small dither mark that opens the page, and
  `div.mark.end` the mirrored one that closes it.
- Logo: `svg.logo` in `header.masthead` is the tree mark left of the title (a
  root over `#` for hash-based and `~` for curve-based signatures). It is inline
  SVG and takes the theme's foreground colour. Its size is the `width` and
  `height` on the element; the gap to the title is `gap` on `header.masthead`.
- Favicon: the `<link rel="icon">` in `<head>` is a simplified cut of the logo as
  an inline SVG data URI; it switches black or white with the system theme.

## Preview

    python3 -m http.server 8000
