# TicTac Solutions Group — website

The official website of **TicTac Solutions Group**, a multi-venture innovation company from Goma, DR Congo, delivering **digital automation, logistics, impact tech and AI & data** solutions across Africa.

One static page, no build step: open `index.html` in a browser and it works.

## What's in the site

- **Bilingual, English and French.** The EN/FR switch sits in the top menu. Visitors get French automatically if their browser is in French, and the site remembers their choice. A link can force a language with `?lang=fr` or `?lang=en`.
- **Light and dark modes.** The sun/moon button switches modes. It follows the visitor's device setting until they choose, then remembers the choice. The page opens in the right mode, with no flash of the wrong colours.
- **The group and its ventures:** TicTacFlow Solutions, TicTac Logistics, TicTac Impact and TicTac Labs, each with its own coloured version of the group mark.
- **Selected work:** a filterable, searchable list of systems the group has built, with "Visit site" links to the ones running live.
- **Active menu item** that follows the section on screen while scrolling.
- **Contact form** that opens the visitor's email app with the message filled in.

## Folder layout

```
index.html          the whole site (HTML, CSS and JavaScript in one file)
404.html            branded "page not found" page, in EN/FR and both modes
assets/logo/        logos used on the page (light and dark versions)
assets/icons/       browser-tab icons, phone home-screen icons, web manifest
assets/og-image.png preview image shown when the link is shared (1200 × 630)
brand/              the full logo kit: SVG masters and key PNGs, for print and documents
```

## Common edits

**Show or hide a project.** In `index.html`, find the project list (`const P=[`). Projects without a live link are commented out with `//` at the start of their line. Remove the `//` to show one again. The counts and sector filters update on their own.

**Add a live link to a project.** Add `u:'https://…',` right after the project's name, for example `{n:'Boutique',u:'https://example.com/',s:…}`. The card then shows a "Live" marker and a "Visit site" button.

**Change text.** English text is written directly in the HTML. The French version of every piece of text is in the `FR` object in the script near the bottom of `index.html`, under the same key as the element's `data-i18n` attribute. Change both.

**Contact email.** `hello@tictacsolutions.com` is a placeholder. Search for it in `index.html` and replace every occurrence with the real address.

## Hosting on Vercel

The repository is connected to the Vercel project **v0-tictacsolutions-website** (tictacsolutions.vercel.app). Every push to `main` deploys the live site, and every pull request gets its own preview link.

`vercel.json` tells Vercel this is a plain static site: no framework, no install, no build, files served as they are from the repository root. Keep it: without it, Vercel falls back to the project's old Next.js preset and the deploy fails with "No Next.js version detected".

To use your own domain (for example `tictacsolutions.com`), add it in the Vercel project under Settings → Domains.

## Brand

- **Colours:** navy `#0B2A5B`, orange `#FF6A13`, sand `#F4EFE8`, ink `#070B14`. Venture colours: Flow orange, Logistics blue `#2F7BF5`, Impact teal `#12B08C`, Labs violet `#9D6CF5`.
- **Type:** Unbounded SemiBold for the name and headings, Manrope for everything else. Both are free Google Fonts.
- **Logo:** two interlocking T's, "Tic" and "Tac": the navy T is the group, the orange T (or a venture's colour) the company. The letters in the logo files are converted to shapes, so no font needs to be installed.
- Keep clear space around the logo at least as wide as one bar of the mark. The horizontal logo should be at least 120 px (25 mm) wide.
