---
icon: octicons/rocket-16
---

# Deployment

mjswan produces a fully static site: the output of `builder.build()` can be served from any static host without a backend. This page covers the common hosting options and the configuration that changes between them.

!!! tip "Or skip hosting entirely"
    [`mjswan publish`](publishing.md) uploads a build's data files to mjswan Cloud and hands
    back a shareable URL.

## Hosting at a root or subdirectory

The same build works at `https://example.com/` and `https://user.github.io/myrepo/`. The browser resolves asset links against the page's directory. Configure the host to redirect `/myrepo` to `/myrepo/` if it serves an index for directory URLs.

## GitHub Pages

### Manual deploy

```bash
python build.py          # writes dist/
cp -r dist/. docs/       # copy into the Pages source directory
git add docs/
git commit -m "Deploy"
git push
```

Configure Pages in your repo settings to serve from the `docs/` folder on the `main` branch, or from any branch/folder you prefer.

### GitHub Actions (automated)

```yaml
# .github/workflows/deploy.yml
name: Deploy

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: astral-sh/setup-uv@v5

      - name: Install dependencies
        run: uv sync

      - name: Build
        run: uv run python build.py
        env:
          MJSWAN_NO_LAUNCH: "1"

      - name: Deploy to GitHub Pages
        uses: peaceiris/actions-gh-pages@v4
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./dist
```

!!! note
    Set the Pages source to the `gh-pages` branch, which the workflow creates.

## Netlify

Drop the `dist/` directory into [Netlify Drop](https://app.netlify.com/drop) for an instant preview URL, or connect your Git repository for automatic deployments.

For CI builds, set the build command and publish directory:

| Setting | Value |
|---|---|
| Build command | `python build.py` |
| Publish directory | `dist` |

## Cloudflare Pages

Same shape as Netlify, and the same `_headers` file works: mjswan writes one when
`mt=True`. Point the project at your repo with build command `python build.py` and build
output directory `dist`. The
[GentleHumanoid](https://mjswan-gentlehumanoid.pages.dev/){:target="_blank"} and
[MuscleMimic](https://mjswan-musclemimic.pages.dev/){:target="_blank"} demos are deployed
this way.

!!! warning "25 MiB per file"
    Cloudflare Pages refuses any single file above 25 MiB, and nothing the engine itself
    ships comes near it: the largest is ONNX Runtime's WebAssembly at 13.3 MiB. What trips
    it is your own content: a `scene.mjz` carrying a big mesh, an `.onnx` checkpoint or a
    `.spz` splat, and `find dist -size +25M` lists them. A splat can stay out of the build
    with `url=`; a scene or a policy cannot, so make it smaller. Deleting the file in the
    build command trades a failed upload for a page that cannot load it.

## Cross-Origin Isolation headers for multi-threading

MuJoCo WASM is compiled in single-threaded mode by default. To use the multi-threaded build, pass `mt=True` when constructing the `Builder`:

```python
builder = mjswan.Builder(mt=True)
```

Multi-threading relies on `SharedArrayBuffer`, which requires two HTTP response headers:

```
Cross-Origin-Opener-Policy: same-origin
Cross-Origin-Embedder-Policy: require-corp
```

`app.launch()` always sets these on the local dev server. For production hosts, mjswan emits the right artifacts at build time **only when `mt=True`**. Without that flag, the steps below are unnecessary.

**Netlify / Cloudflare Pages / Vercel**: when `mt=True`, mjswan writes a `_headers` file inside `dist/`:

```
/*
  Cross-Origin-Opener-Policy: same-origin
  Cross-Origin-Embedder-Policy: require-corp
```

**GitHub Pages** does not support custom response headers. When `mt=True`, mjswan ships a `coi-serviceworker.js` that injects the headers client-side. This is handled automatically by the built application and requires no extra configuration.

**Self-hosted / nginx**: add to your server block:

```nginx
add_header Cross-Origin-Opener-Policy "same-origin";
add_header Cross-Origin-Embedder-Policy "require-corp";
```

**Caddy:**

```caddy
header {
    Cross-Origin-Opener-Policy "same-origin"
    Cross-Origin-Embedder-Policy "require-corp"
}
```


## Deployment size and the 1 GB GitHub Pages limit

GitHub Pages enforces a 1 GB repository size limit. If your deployment is large (many scenes, large meshes), use `spec=` instead of `model=` in `add_scene()`: the `.mjz` format applies DEFLATE compression and is typically 3–10× smaller than the binary `.mjb`.

```python
# Larger output
project.add_scene(model=mujoco.MjModel.from_xml_path("scene.xml"), name="My Scene")

# Smaller output: prefer this for large deployments
project.add_scene(spec=mujoco.MjSpec.from_file("scene.xml"), name="My Scene")
```

`mjswan info dist` prints a per-scene, per-policy size breakdown, which is the fastest way
to find what is actually large:

```bash
mjswan info dist
```

The traced MDP graphs are negligible by comparison: a whole observation group is typically
a few kilobytes. Meshes, textures, `.onnx` checkpoints and `.spz` splats are what add up.
For splats specifically, `url=` instead of `source=` keeps the file out of the build
entirely ([Core Concepts → Splat](../getting-started/core-concepts.md#splat)).
