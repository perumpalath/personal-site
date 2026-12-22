# perumpalath.com

Personal website and resume for Avi Perumpalath, live at [perumpalath.com](https://perumpalath.com).

## What's here

- `index.html` — the entire site, a single self-contained HTML file with embedded CSS. No framework, no build step.
- `headshot.jpg` — full-size profile photo used in the OG card.
- `headshot-264.jpg` — small copy used in the sidebar. Regenerate with `sips -Z 264 -s formatOptions 82 headshot.jpg --out headshot-264.jpg`.
- `og-image.png` — Open Graph preview image shown when the site is shared on LinkedIn, iMessage, Slack, etc.
- `og-card.html` — source template used to generate `og-image.png` via headless browser screenshot.
- `CNAME` — points the GitHub Pages deployment to the custom domain.

## Running locally

Open `index.html` directly in a browser. No server required.

## Printing

`index.html` has print styles, so printing the page or saving it as a PDF gives a one-column resume.

## Regenerating the OG image

If you update `og-card.html`, regenerate the preview image with:

```bash
/Applications/Brave\ Browser.app/Contents/MacOS/Brave\ Browser \
  --headless=new \
  --screenshot="og-image.png" \
  --window-size=1200,630 \
  --hide-scrollbars \
  --force-device-scale-factor=1 \
  "file://$(pwd)/og-card.html"
```
