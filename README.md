# Hercules Loading Screen

An animated loading screen for **Hercules** — *Log expenses the way you'd say them.*

A low-poly galleon, modelled on the Hercules app icon, assembles out of white space: first as a wireframe drawn line by line, then filled with colour from the waterline up. The loading bar is driven by the ship's own progress, so the two always finish together — about **1.85 seconds** from 0% to 100%.

![Hercules icon](icon.png)

## Views

Switch between three views with the buttons at the top of the page.

| View | What it is | Best for |
|---|---|---|
| **3D** | Real 3D (Three.js / WebGL) with lighting and shadows. The ship rides the swell on damped springs, cuts a bow wave and wake, and throws spray. Drag to look around. | Modern phones and desktops |
| **2D** | The same ship and sea drawn flat on a plain canvas from the icon's fixed angle — no WebGL. Rocking, waves, foam and spray included. | Older devices, or a flatter illustration look |
| **Static** | One still image. The wireframe draws the outline, then the loading bar fills the ship with colour. No motion. | The lightest option; reduced-motion users |

Two sea styles work in every view:

- **Shard patch** — teal-to-navy shards that splinter into dots at the edges, as in the icon.
- **Open sea** — a wide faceted ocean that fades into the white.

Other controls: **Replay build**, **Skip to finish**, and **Show icon** (puts the original icon in the corner for comparison).

## Timeline

| Time | Bar | Ship |
|---|---|---|
| 0 – 1.0 s | 0% → 72% | Wireframe builds from the keel to the flags |
| 1.0 – 1.85 s | 72% → 100% | Colour fills: the sea first, then the ship bottom to top |
| then | 100% | Holds about 2.6 s, fades, and loops (demo only) |

To change the speed, edit this line near the bottom of `index.html`:

```js
const BUILD=1.1,FILL=0.8,HOLD=2.6,FADE=0.6,FS=BUILD*0.92,CYC=FS+FILL+HOLD+FADE;
```

- `BUILD` — seconds for the wireframe phase
- `FILL` — seconds for the colour fill
- `HOLD` / `FADE` — how long the finished ship stays, and its fade-out, before the demo loops

## Publish on GitHub Pages

1. Create a new repository on GitHub (for example `hercules-loading-screen`).
2. Upload everything in this folder to the repository's root — `index.html`, `icon.png`, `README.md`, `.nojekyll` and the `vendor/` folder. On github.com: **Add file → Upload files**, then drag the folder contents in and commit.
3. Go to **Settings → Pages**. Under **Build and deployment**, set **Source** to *Deploy from a branch*, pick the `main` branch and the `/ (root)` folder, and save.
4. After a minute the page is live at `https://<your-username>.github.io/<repository-name>/`.

Or from a terminal:

```bash
cd hercules-loading-screen
git init
git add .
git commit -m "Hercules loading screen"
git branch -M main
git remote add origin https://github.com/<your-username>/hercules-loading-screen.git
git push -u origin main
```

Then turn on Pages as in step 3.

## Run it locally

The page loads Three.js as a JavaScript module, which browsers block when a file is opened straight from disk (`file://`). Serve the folder instead:

```bash
cd hercules-loading-screen
python3 -m http.server 8000
# then open http://localhost:8000
```

Any static server works (`npx serve`, the VS Code Live Server extension, and so on).

## Project structure

```
hercules-loading-screen/
├── index.html                 # the whole loading screen: markup, styles and code
├── icon.png                   # original app icon, used by "Show icon"
├── vendor/
│   ├── three.module.min.js    # Three.js r169 (bundled so the page works offline)
│   └── THREE-LICENSE.txt      # Three.js MIT licence
├── .nojekyll                  # tells GitHub Pages to serve files as-is
└── README.md
```

## Using it in the real app

The demo runs on a timer and loops. In production:

- Drive the progress from real loading progress instead of the clock, keeping the 72/28 split between wireframe and colour fill.
- Keep at least ~1.5 s so the build can be seen, even when loading is faster.
- At 100%, hand over to the app's first screen instead of looping.
- Fall back to **2D** or **Static** when WebGL is unavailable, and use **Static** when the device asks for reduced motion.

## Credits

- 3D rendering by [Three.js](https://threejs.org/) r169, MIT licence — see `vendor/THREE-LICENSE.txt`.
- Ship, sea and animation are original code written for this project.
