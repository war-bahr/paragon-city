# Paragon City

Open-world superhero game (PWA). This folder is the production build, ready to serve from the repo root of a GitHub Pages site at:

https://war-bahr.github.io/paragon-city/

The site uses relative paths (`base: './'`), so it works in that project subpath. `.nojekyll` tells GitHub Pages to serve the files as-is.

Serve locally with any static file server, for example:

```
npx serve -s . --listen 4173
```

Then open the address on your phone on the same network, or at http://localhost:4173 on a computer. Installing the app and the offline cache need https (GitHub Pages provides that).
