# akuig.com — production deploy bundle

Two files. That's it.

## Files

| File | Purpose |
|---|---|
| `index.html`       | The marketing site. Fully self-contained — all CSS, fonts, logos, and images are inlined. |
| `pitch-video.html` | The 3-minute product overview, loaded in-page when a visitor clicks the play button on the homepage. |

## Deploy

Upload both files to the **same directory** on your host (e.g. `akuig.github.io/website/`). The site references the video by relative path (`pitch-video.html`), so they must sit next to each other.

No build step, no server config. Works on any static host: GitHub Pages, S3, Netlify, Cloudflare Pages, or a plain Apache/nginx directory.

## External links

The site points to these existing demo URLs:
- `https://akuig.github.io/website/telepath-login.html`
- `https://akuig.github.io/website/telepath_ai_demo.html`
- `https://akuig.github.io/website/network_topology_updated.html`

If you host under a different path, search for `akuig.github.io/website/` in `index.html` and swap to match.

## What's inside `index.html`

Nav · hero with animated 5-layer stack · click-to-play video · Why MCP · Progressive adoption (4 tiers) · Architecture (5-layer reveal) · MCP server catalogue · Security pillars · Standards strip · CTA · Footer.

All fonts embedded. All images as data URIs. No external CDN dependencies, no fetches. Opens offline.
