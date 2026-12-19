# The Desert Games website (design preview)

Static site, no build step. Open `index.html` or deploy the folder as is.

- `index.html`: homepage (hero video on desktop, different hero video on mobile)
- `assets/`: logo, videos, posters, placeholder photos
- `vercel.json`: marks the site `noindex` while it is a preview

## Before the real launch
- Replace the placeholder photos in The Event and About sections: they show other races' sponsor branding.
- Replace the CapCut-generated hero clips with watermark-free exports.
- Fill in the event date, venue, divisions and pricing (currently "To be announced").
- Connect the register form to a real registration platform or inbox. It currently sends nothing.
- Remove the `noindex` tags (meta tag in `index.html` and header in `vercel.json`).
