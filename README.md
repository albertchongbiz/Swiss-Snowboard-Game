# Swiss Alps Freeride v4.2 — High-Detail GitHub Asset Edition

A mobile-first 3D freeride snowboarding WebGL game powered by **Three.js (r187)** and engineered specifically for **GitHub Pages** and **Netlify** hosting with external PBR 2D assets.

## Features
- **360° Matterhorn Golden-Hour Sky Dome + Physical PMREM Environment Reflections** (real sky reflections on ski goggles and brushed steel).
- **Browser-Synthesized PBR Normal & Roughness Maps** from your uploaded textures (wind-packed snow, fractured alpine granite, weathered larch timber, stitched puffer jacket fabric).
- **2.5D Photoreal Spruce & Fir Forest** (`InstancedMesh` crossed alpha-tested planes with automatic white-background cleanup if needed).
- **Sculpted Articulated 3D Snowboarder** with custom carbon/amber/cyan freeride board graphic and fluttering wind scarf.
- **High-Detail Swiss Alps Props & Obstacles:** Big Air Snow/Timber Kickers, Ripstop Chevron Safety Barriers/Roadblocks, Fractured Granite Boulders, Brushed-Steel Grind Rails, Traditional Swiss Chalets (glowing warm windows extracted automatically!), and a moving overhead Gondola.
- **Android Multi-Touch & Scout Orbit Mode:** Inspect every prop (`RIDER`, `RAMP`, `BARRIER`, `BOULDER`, `CHALET`, `VISTA`) with natural left-to-right drag orbit and live FPS counter.
- **Zero-Crash Procedural Fallbacks:** Even before images are uploaded, the app runs cleanly and tracks which assets are loaded inside **Menu → HD Asset Loader Status**.

## Asset Upload Map (Exact Filenames)
Save the generated images from Gemini into these exact folders in your GitHub repository:

| # | Save To Path | Description |
|---|--------------|-------------|
| 1 | `assets/sky/swiss_alps_sky.jpg` | 2:1 Swiss Alps golden-hour panorama |
| 2 | `assets/textures/snow_albedo.jpg` | Seamless wind-packed snow texture |
| 3 | `assets/textures/rock_albedo.jpg` | Seamless fractured granite rock texture |
| 4 | `assets/textures/wood_albedo.jpg` | Seamless weathered alpine timber planks |
| 5 | `assets/props/pine_tree_1.png` | Tall snow-laden Norway spruce cutout |
| 6 | `assets/props/pine_tree_2.png` | Broad snow-covered Alpine fir cutout |
| 7 | `assets/textures/board_graphic.jpg` | Snowboard top-sheet graphic |
| 8 | `assets/textures/barrier_banner.jpg` | Orange/white chevron hazard banner |
| 9 | `assets/textures/jacket_fabric.jpg` | Quilted burnt-amber puffer fabric |
| 10 | `assets/textures/chalet_facade.jpg` | Swiss chalet wall & glowing windows |

> **Tip:** If your phone saves a `.png` file as `.jpg` or changes the name (e.g. `IMG_1234.jpg`), rename it to match the exact path and extension listed above before committing to GitHub.

## Deploy on GitHub Pages or Netlify (Android Friendly)
1. Extract this ZIP archive.
2. Create a new public repo on GitHub (enable **Desktop site** in Chrome if needed).
3. Tap **Add file → Upload files**, upload the project files and your 10 images into the matching `assets/...` subfolders, then **Commit changes**.
4. **GitHub Pages:** Go to **Settings → Pages → Source: Deploy from a branch (`main`, `/ (root)`)**.
5. **Netlify:** Connect the repo in Netlify (no build command needed; `netlify.toml` is already configured with `publish = "."`).

## Local Preview Note
Because ES modules and `TextureLoader` require HTTP/HTTPS (not `file://`), test via GitHub Pages, Netlify, or a local server like `npx serve .` / Python `python3 -m http.server 8000`.

## Legal / Launch Reminder
Before sharing publicly or monetizing, review and finalize `TERMS.md` and the in-app **Terms & Conditions** disclaimer modal.
