# SYNINC-500

**SYN**thetic **INC**isor dataset — a collection of 500 synthetic maxillary central incisor surfaces.

The shapes are generated with DeepSDF latent interpolation: a DeepSDF model trained on natural incisor scans is used to interpolate between pairs of morphologically similar specimens (t-SNE nearest neighbours), producing new anatomically plausible tooth surfaces.

## Contents

- `meshes/` — the incisor surfaces (`.ply`, 81 currently present)
- `index.html`, `viewer.js`, `style.css` — online 3D viewer (GitHub Pages)

## Visualisation

> Online viewer: hosted with GitHub Pages — see the **Website** link in this repository's About section on the repo page (it points to the live site for whatever account hosts this repo).

The live URL follows the `https://<owner>.github.io/SYNINC-500/` convention; it is deliberately not hardcoded here so forks and upstream pull requests keep a stable README diff.

Static three.js viewer: browse the surfaces, rotate/zoom, adjust opacity and wireframe, display several surfaces side by side.

## Citation

See `CITATION.cff`.

## License

Data: CC BY 4.0 — Code (viewer): MIT.
