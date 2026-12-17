# Trailer Lean-To Planner

A one-page site that draws a towable construction trailer with an optional metal-roof lean-to and estimates the materials and cost. Everything is in `index.html`, so it needs no build step, framework or server code.

## Put it on GitHub Pages

1. Create a new repository on GitHub (for example `trailer-leanto`).
2. Upload `index.html` (and this README) to the root of the repo.
3. Go to **Settings → Pages**, set **Source** to *Deploy from a branch*, choose `main` and `/ (root)`, and save.
4. After a minute the site is live at `https://<your-username>.github.io/trailer-leanto/`.

## What it does

- **Views:** rear (parallel), 45°, side and top. Tap the chips to turn each one on or off. On a phone the drawing stays pinned at the top and you swipe between views. The 45° view has a **Rotate** button that switches between the rear and front corners. Each view can be downloaded as an SVG.
- **Trailer:** length (default 32 ft), width (10 ft), box height, floor height, 6 ft A-frame tongue, axles, tire size, red rear double swing doors and windows.
- **Lean-to:** runs the full trailer length by default. The roof meets the trailer roof with transition flashing. Front 4x4 posts are spaced evenly, and a second row of 4x4s with a beam carries the trailer side. You can set the beam size (2x6 to 2x12, single, doubled or tripled), the rafters (2x4 @ 3 ft o.c. by default) and 2x4 purlins.
- **Pitch:** worked out from the pad width and the front post height. A wider pad gives a flatter roof.
- **Metal roofing:** counts 3 ft wide panels in 8, 10 or 12 ft lengths. *Auto* picks the combination with the least waste, lapping panels when the run is longer than 12 ft. It also counts flashing and screws.
- **Concrete pad:** sized from the lean-to (length × pad width). It estimates 60 lb or 80 lb bags for 4, 5, 6 or 8 in forms, plus form boards and stakes.
- **Equipment fit check:** you can park a Kubota B2320 (with or without the LA304 loader, BH65 backhoe and ROPS folded), a John Deere lawn tractor, a push mower, a garden dump trailer and a DR brush mower on the pad. The site lays them out and shows the headroom for each one, plus any machine that won't fit.
- **Assembly guide:** a second button opens an exploded isometric view of the lean-to with numbered layers, the assembly steps worked out from your design, and close-up drawings of each key connection: post base, post cap and beam, rafter tie, purlins and screws, flashing at the trailer roof, and the sonotube pier.
- **Blueprint and checklist:** a button opens a large isometric blueprint with a materials checklist and a cost summary.
- **Cost:** a full materials table with editable unit prices and sales tax.

Settings are saved in the browser and in the page URL, so **Copy link** shares the exact design.

> Quantities and the span warnings are rough rules of thumb for planning. They are not an engineered design, so check your local code for snow and wind loads, footings and setbacks.
