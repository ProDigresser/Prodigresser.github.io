# laurencewalshe.dev

Personal site of Laurence Walshe, a product-minded software engineer building integrations, identity, cloud infrastructure and connected systems.

**Live:** [laurencewalshe.dev](https://laurencewalshe.dev)

## Built with

- Hand-written HTML and CSS, with a small inline script for the theme toggle
- No framework, no build step, no dependencies
- [DM Mono](https://fonts.google.com/specimen/DM+Mono) and [Manrope](https://fonts.google.com/specimen/Manrope) from Google Fonts
- GitHub Pages for hosting

## Features

- Light (lavender) and dark (forest) themes, following system preference until you pick one, saved in `localStorage`
- Structured data (JSON-LD), Open Graph and Twitter card metadata
- SVG favicon, sitemap, `robots.txt` and a themed 404 page

## Running locally

There's nothing to build. Open `index.html` in a browser, or serve the folder:

```sh
python3 -m http.server
```

## Project structure

```
index.html    # the site
styles.css    # all styles and theme tokens
404.html      # not found page
favicon.svg
sitemap.xml
robots.txt
CNAME         # custom domain for GitHub Pages
.nojekyll     # serve files as-is, skip Jekyll
```

## Deployment

GitHub Pages serves the `main` branch directly. Pushing to `main` is a deploy.

## Side projects

Smaller, sillier projects live on subdomains, each in its own repo and often on a different stack:

- [bacon.laurencewalshe.dev](https://bacon.laurencewalshe.dev) – a bacon cure ratio calculator ([source](https://github.com/ProDigresser/bacon))

## Elsewhere

- [GitHub](https://github.com/ProDigresser)
- [LinkedIn](https://www.linkedin.com/in/laurencewalshe)
- [Instagram](https://www.instagram.com/ProDigresser/)
