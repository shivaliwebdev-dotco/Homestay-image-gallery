# Implementation note

I created **Casa Verde**, a warm, editorial-style homestay gallery using a muted sage, cream and deep-green palette. Large serif headings, a small brand lockup, photo captions and subtle hover zoom give the page a relaxed boutique-homestay feel.

The gallery contains nine stock photographs across bedroom/interior, poolside and garden themes. CSS Grid uses `auto-fit` with a minimum card width, while mobile rules create a compact two-column layout. Images fill their cards with `object-fit: cover`, so different source dimensions do not stretch the photos.

Each thumbnail links to a matching lightbox ID. The browser's URL fragment activates `.lightbox:target`; no JavaScript is used. Every overlay includes a close link, previous/next anchor navigation, a caption and a photo counter. Thumbnail dimensions are declared in HTML, lazy loading is enabled, and the first hero image is prioritised.

The requested Escape-key close behaviour cannot be implemented with the CSS `:target` selector alone because CSS cannot listen for keyboard key presses. The close link is keyboard accessible with Tab and Enter, and the dark backdrop can also be clicked to close the overlay.
