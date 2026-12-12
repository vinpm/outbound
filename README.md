# Outbound

**Outbound** is a browser-based 3D map of our corner of the galaxy, built from real catalogues. Start at Earth and fly out: circle the planets and their moons, follow the Voyagers and the three known interstellar visitors, visit habitable-zone planet candidates and stand on their surfaces, and approach seven black holes. Every star sits at its measured distance, and positions in the solar system come from NASA/JPL data.

It is a static site with no build step and no server. Open `index.html` through any web server.

Some of what you see is measured and some is illustration: black hole visuals, exoplanet colours and the interstellar object models are impressions. The Method tab in the app says which is which.

## Licence

The application code in `index.html` is released under the MIT licence (see `LICENSE`).

The data and images are not covered by it. Each keeps its own licence: the star files are CC BY-SA 4.0, and the terms for the planet catalogue, constellation figures, surface maps and the 3D library are listed under "Data and credits" below, with the required texts in `licences/` and `vendor/`.

## Files
- `index.html` the app
- `stars.json`, `planets.json`, `cons.json`, `vel.json` data
- `tex/` surface maps and the Milky Way panorama
- `favicon.svg`, `og.png` site icon and share preview; `brand/` the logo
- `licences/` licence texts that must stay with the site
- `vendor/` three.js r128 and OrbitControls (MIT licence, see THREE-LICENSE.txt)

## Put it on a subdomain such as outbound.wrencos.ai
1. Create a new static project on your host (Cloudflare Pages, GitHub Pages, Netlify or Vercel all work) and upload this folder, or push it to a new repository and connect that.
2. In the project's settings, add the custom domain `outbound.wrencos.ai`.
3. Where the DNS for wrencos.ai is managed, add the CNAME record the host asks for (name `outbound`, target the host's address for the project).
4. Wait for the certificate to issue. The site must be served over HTTPS for "Use my location" to work.

To try it locally: `python3 -m http.server` in this folder, then open http://localhost:8000. Opening index.html straight from disk will not load the data files.

## Before you publish
- `og.png` is the preview image for shared links. Change `og:image` in index.html to its full https address once the site has one.
- `favicon.svg` is the site icon.
- Licence texts that must stay with the site are in `licences/`. Full credits are in the app under Method.

## Data and credits (keep these visible if you publish)
- Stars: HYG database v4.1, David Nash / astronexus, CC BY-SA 4.0.
- Planets: Open Exoplanet Catalogue.
- Constellation figures: d3-celestial by Olaf Frohn, BSD 3-Clause. Its licence text is in `licences/` and must stay with the site.
- Solar system: JPL approximate planetary elements, JPL Small-Body Database and JPL Horizons (Voyager state vectors for 12 Dec 2026).
- Moons: JPL Horizons state vectors for 12 Dec 2026, propagated on fixed ellipses.
- Milky Way panorama: Axel Mellinger (credit required). Planet and moon maps in `tex/` come from the Stellarium project: NASA, JPL, USGS (public domain), James Hastings-Trew, Oleg Pluton and others (CC BY 4.0), Callisto by John van Vliet (CC BY-SA). Earth, Mars, Venus, Phobos, Triton and Iapetus maps are from NASA 3D Resources, which states its assets are free and without copyright.
- Star velocities (`vel.json`): HYG database.
- Black hole positions, distances and masses: rounded catalogue values entered by hand; check them before relying on them.
- Habitable-zone limits: Kopparapu et al. 2014.

## Refreshing the data
Voyager positions are extrapolated from one date and slowly drift; refresh `SOL.voy` in index.html from JPL Horizons once a year or so. `planets.json` is rebuilt from a catalogue download.
