# New Year E-Postcard

A single-file, responsive New Year digital postcard designed for mobile/WhatsApp link previews and desktop browsers, configured for GitHub Pages under [`tuttuph/newyear`](https://github.com/tuttuph/newyear).

**Live URL (after deployment):** `https://tuttuph.github.io/newyear/`

## Files

- `index.html` — Self-contained postcard page (HTML, CSS, inline SVG heart, Open Graph/Twitter meta tags, and URL query-param personalization)
- `assets/postcard.jpg` — Bundled 1200×675 progressive JPEG landscape photo (also used as `og:image`)
- `.github/workflows/pages.yml` — GitHub Actions workflow to deploy static files to GitHub Pages on push to `main`

## Personalization via URL Query Parameters

You can customize any card without editing or redeploying:

| Parameter | Default | Example |
| --- | --- | --- |
| `to` | *(hidden)* | `?to=Maya` |
| `from` | `-Tuttu` *(bottom-right signature)* | `?from=Alex` |
| `year` | `2027` | `?year=2028` |
| `badge` | `happy new year {year}` | `?badge=skål%202027` |
| `opening` | default opening stanza | `?opening=first%20line\|second%20line` |
| `pivot` | `f❤️ck that.` | `?pivot=nah%20—%20better%20yet:` |
| `closing` | default closing stanza | `?closing=good%20friends\|big%20trips` |
| `footer` | `— cheers to the year ahead` | `?footer=—%20see%20you%20in%20oslo` |
| `img` | `./assets/postcard.jpg` | `?img=https://example.com/photo.jpg` (falls back to bundled photo if unavailable) |

### Examples

```text
https://tuttuph.github.io/newyear/
https://tuttuph.github.io/newyear/?to=Alex&from=Tuttu&year=2027
https://tuttuph.github.io/newyear/?to=Sam&from=Tuttu&footer=—%20love%20from%20oslo
```

Use `|` between lines when customizing `opening` or `closing`.

> **Note:** Open Graph previews (`og:title`, `og:description`, `og:image`) are static HTML meta tags, so WhatsApp and social apps always display the default postcard preview.

## Local Preview

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000/` in your browser.

## Deploying to GitHub Pages (`tuttuph/newyear`)

### Option A: GitHub Actions (recommended with the included workflow)

1. Push this repo to `https://github.com/tuttuph/newyear`.
2. In **Settings → Pages → Build and deployment**, set **Source** to **GitHub Actions**.
3. Every push to `main` deploys automatically via `.github/workflows/pages.yml`.

### Option B: Deploy from a branch

1. In **Settings → Pages → Build and deployment**, set **Source** to **Deploy from a branch**, branch **`main`**, folder **`/ (root)`**.
2. Click **Save**.

## License

Personal project — customize freely.
