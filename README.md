# Josh Hopkins · .NET engineer & engineering manager

[**joshhopkins.co.uk**](https://joshhopkins.co.uk/) · [**joshhopkins.dev**](https://joshhopkins.dev/)

My personal site brings together my engineering experience, projects, occasional writing and a little of life beyond the keyboard. The selected work includes an interactive demo of how queued orders recover after an outage, an NFL tracker and the lake you see when you arrive.

## Stillwater

I wanted to build somewhere I’d like to live. Stillwater is a small 3D world built with Three.js and WebGL 2. My favourite way to explore it is to pick a camera angle and watch how the same landscape changes through the seasons.

- Choose **Explore scene** and open **Explore options** to move between Vista, Waterline, Cabin, Bank and Koi pond.
- Try **Bank** for wildlife, or tap the water in **Koi pond** to draw the fish closer.
- Switch between day and night to change the lighting and page theme together. The site starts with the system preference and remembers a manual choice.

The scene adapts rendering quality to device performance. Visitors can pause motion, and the scene starts paused when reduced motion is requested.

## Run locally

From the repository root, serve the published directory with Python 3.

```sh
python3 -m http.server 8000 --bind 127.0.0.1 --directory site
```

Open [localhost:8000](http://127.0.0.1:8000/). The site uses root-relative asset paths, so serve `site/` as the web root. There’s no dependency install or build step.

## Make changes

| Where | What to edit |
| --- | --- |
| [site/index.html](site/index.html) | Page copy, layout, inline CSS, SVG illustrations, expandable sections, queue demo and scene loader |
| `site/assets/stillwater.<hash>.js` | Bundled Three.js followed by the scene code. Find `const T=THREE` to jump past the library. |
| [netlify.toml](netlify.toml) | Publish directory and asset caching |

For copy changes, search the HTML for the section heading. For scene work, useful starting points are `seasonChange()` and `wind()` for the landscape, `story()` for visitors, `carp()`, `garden()` and `swim()` for the pond, and `adapt()` for rendering quality.

### Updating cached assets

Netlify serves `/assets/*` with a one-year immutable cache. Give each changed asset a new filename so returning visitors get the update.

1. Find the active scene filename in `site/index.html`. Older versions may still be present in the assets directory.
2. Copy the active file, edit the copy and name it `stillwater.<hash>.js` using the first 10 hexadecimal characters of its SHA-256 digest. On macOS, run `shasum -a 256 path/to/file.js`.
3. Update both the preload link and `scene.src` in `site/index.html` to use the new filename. Commit the HTML and asset together.

## Preview and publish

Check the homepage at desktop and phone widths. Try the navigation, expandable text, theme switch and pause control. Open the scene, switch seasons, visit the bank and tap the pond. Check the browser console for errors.

Pushing to `main` triggers a Netlify production deploy from `site/`. After deployment, open both domains and confirm they load the expected scene file.
