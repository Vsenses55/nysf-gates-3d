# NYSF Gates · 3D

An interactive storybook 3D model of the New York State Fair front gates (Three.js r160).

## What's in here
- `index.html` — the whole viewer (styles, UI and Three.js code; Three.js and fonts load from CDNs).
- `models/` — Draco-compressed models exported from `NYSF_Gates_Blockout.blend`:
  - `nysf_gates.glb` — gate, ground, trees, flags, logo (~306 KB)
  - `ferris_wheel.glb`, `circus_tent.glb`, `food_kiosk.glb` — separate small models
  - `path.json` — path centreline used to paint the dirt path into the grass
- `.nojekyll` — tells GitHub Pages to serve the files as-is.

Total download for the models is about 460 KB.

## Publish with GitHub Desktop
1. **File → Add Local Repository…**, choose this `site` folder. When it says it isn't a repository yet, click **create a repository** (name it e.g. `nysf-gates-3d`), then **Create Repository**.
2. Click **Publish repository** (uncheck "Keep this code private" if you want a free public GitHub Pages site).
3. On github.com, open the repo → **Settings → Pages** → Source: **Deploy from a branch** → Branch: **main**, folder **/ (root)** → **Save**.
4. After a minute the site is live at `https://<your-username>.github.io/nysf-gates-3d/`.

To update later: replace the files in this folder, then in GitHub Desktop write a summary, **Commit to main**, and **Push origin**.

## Preview locally
The page loads its models with `fetch`, so open it through a local server rather than double-clicking the file:
```
cd site
python3 -m http.server 8000
```
then visit http://localhost:8000.

## Notes
- Night mode is built but hidden: in `index.html` set `NIGHT_ENABLED = true` and remove `hidden` from the `#btn-night` button.
- To re-export after Blender changes, ask Claude to re-run the export + Draco compression.
