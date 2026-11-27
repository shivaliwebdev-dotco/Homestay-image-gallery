# Casa Verde — Homestay Photo Gallery

A responsive 9-photo homestay gallery built with semantic HTML and CSS only. It uses CSS Grid for the thumbnail layout and the `:target` pseudo-class for the lightbox. There is **no JavaScript**.

## Run locally
1. Download and unzip the project.
2. Open `index.html` in a modern browser.
3. Select any photo to open its lightbox.
4. Use the left/right arrows to browse, or choose **× Close** / click the dark backdrop to return to the gallery.

The photographs are served from Unsplash's image CDN. An internet connection is needed to load them.

## How the `:target` lightbox works
Each thumbnail is an ordinary anchor, for example:

```html
<a href="#room-one">...</a>
```

The matching lightbox has the same ID:

```html
<section class="lightbox" id="room-one">...</section>
```

When the link is activated, the browser adds `#room-one` to the URL. CSS then matches `.lightbox:target` and changes its opacity, visibility and pointer events so the overlay becomes visible. The close link points back to `#gallery`. Previous and next links point to the IDs of the neighbouring lightboxes, so navigation also works without scripts.

## Responsive layout and image performance
- `repeat(auto-fit, minmax(...))` lets CSS Grid create as many columns as fit.
- Gallery images use fixed aspect-ratio containers and `object-fit: cover` to avoid distortion.
- Thumbnail images include `width`, `height` and `loading="lazy"` to reserve layout space and defer off-screen downloads.
- The hero image is eager-loaded with `fetchpriority="high"` because it appears above the fold.
- Lightbox images use `object-fit: contain` and viewport-based maximum dimensions.

## Keyboard and accessibility
- Thumbnails are links, so they can be reached with Tab and opened with Enter.
- Close, previous and next controls are real links with accessible labels.
- Focus-visible outlines help keyboard users identify the active control.
- Reduced-motion preferences are respected.

**CSS-only limitation:** `:target` does not provide a way to listen for the Escape key. The close link and backdrop are the JavaScript-free close controls; use Tab to reach the close link and press Enter. This is documented rather than pretending Escape handling is available without JavaScript.

## Image credits
Photos are loaded from Unsplash image CDN URLs. They are used as illustrative stock photography; replace them with the homestay's own photographs before publishing a real property website.
