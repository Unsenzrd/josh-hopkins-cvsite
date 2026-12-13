# Josh Hopkins · .NET engineer & engineering manager

[**joshhopkins.co.uk**](https://joshhopkins.co.uk/) · [**joshhopkins.dev**](https://joshhopkins.dev/)

I sat down one Saturday to rethink my CV site and lost most of the day building a little house by a lake. I’d quite happily live there.

The old site gave you a decent idea of where I’d worked. I wanted this one to give you some sense of what it’s like to work with me, what I enjoy making and where my mind wanders when I’ve got five minutes to myself.

So I started again.

## Finding the feel

I’m a photographer, and I love those quiet moments when you’re out somewhere beautiful with a camera. I wanted a little of that feeling when you first land on the page.

I started with the light, the type and the space around them. I liked the texture of fine art paper, the warmth of a vermilion brushstroke and the idea of the landscape fading into the page. The little seal on the lake reads 凪 (*nagi*), a lull in the wind.

I worked through the design with AI, trying ideas in the browser and keeping the bits that felt like me. Sometimes that meant stripping something back. Sometimes it meant spending a surprising amount of time working out how a rabbit ought to hop.

## Stillwater

The first version of the landscape had a house that moved when the wind blew. We’ve since persuaded it to stay put.

Stillwater is now a little 3D world built with Three.js and WebGL 2. My favourite part is changing the seasons. Pick a spot by the water and watch the spring blossom give way to autumn colour, then see what the same view feels like with snow on the roof and the lights on inside.

There’s a bit of photography in the way I’ve framed each view. There’s also a lot of engineering in the things I hope you barely notice, like the way the reeds have room to sway between the rocks, the koi fade as they swim deeper and the scene adjusts to the device it’s running on.

Choose **Explore scene** and open **Explore options**. Try **Bank** for a visit from the wildlife, **Cabin** after dark or **Koi pond** if you fancy tapping the water and seeing who comes over.

## Beyond the lake

Some of the software I’m proudest of sits quietly in the background. One of the projects here tells the story of how a power cut could leave people spending hours recovering orders. There’s a small interactive demo so you can take the system offline, queue a few orders and bring it back up again.

You’ll also find my experience as an engineer and a manager, an NFL tracker I built for the love of the Packers, and a note about the little pockets of time we find between the ordinary demands of the day.

I’d like this to grow with me. More things I’ve made, more writing and, when I get back out with the camera, a few favourite photographs.

---

<details>
<summary><strong>Running and maintaining the site</strong></summary>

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

</details>
