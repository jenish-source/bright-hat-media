# Bright Hat Media website

One-page website for Bright Hat Media, a lead generation company for UK roofers.

- `index.html`: the whole page (styles and scripts inline)
- `media/`: compressed short-form reels and their thumbnails
- `favicon.png`: the hard hat logo (used on the 404 page)
- `favicon.ico`, `favicon-48.png`, `favicon-96.png`, `icon-192.png`, `apple-touch-icon.png`: square browser/Google icons (navy square, hard hat logo)

It's a static site with no build step. On Netlify, set the publish directory to the repository root.

The booking buttons open the GoHighLevel "Website Form" in a pop-up. The VSL spot is hidden (`<div class="vsl" hidden>`) until the video is added.
