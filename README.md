# Multiple Power Tools Co. Nig. Ltd. — showroom website

A responsive, front-end-only catalogue and interactive showroom built with HTML, CSS, vanilla JavaScript and Three.js.

## Run locally
Open `index.html` in a modern browser. For best results, serve this folder with a static server (for example `python -m http.server 8000`) and visit `http://127.0.0.1:8000`.

## Included
- Full responsive visual design and mobile navigation.
- Bundled cinematic showroom hero artwork at `assets/showroom-hero.png`.
- Interactive Three.js showroom scene with rotation, zoom, five zones and walk-mode movement (WASD / arrow keys).
- Product catalogue with brand filters, search, detail modal and stylised rotatable product model.
- Persistent enquiry list (localStorage) and WhatsApp handoff.
- Business contact details and DaveEase Technologies credit.

## Important limitations
This is a static website; it has no database, admin panel, inventory sync, checkout or user accounts. Catalogue entries represent product families/categories, not verified live inventory or every SKU. Brand/category images are external reference photographs and require internet access; they are not asserted to be exact photos of the named models. The 3D equipment models are stylised interactive representations, not manufacturer CAD assets. Confirm product models, prices, availability, brand relationships and image usage rights before commercial publication.

## Hosting
Suitable for a static host such as Render Static Sites, GitHub Pages or Netlify. Publish the project root (`.`); no build command is required.
