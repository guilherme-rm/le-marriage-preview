# le-marriage

Static wedding invitation for Ana Elisa and Guilherme. Serve this folder with any
static web server; no build step is required.

- `index.html`: HTML/CSS envelope with a JavaScript opening sequence. Flat transforms
  avoid 3D stacking issues; reduced motion and no-JavaScript use a normal link.
- `convite.html`: separate, fully readable invitation with the original wording,
  responsive HTML typography, CSS borders, and a link to Casar.com. No JavaScript
  is required on this page and no invitation image is used on either page.
- Google Fonts is optional; system serif/cursive fonts provide fallbacks.
- Original image/video files are retained as references, not loaded by the pages.

Preview: https://guilherme-rm.github.io/le-marriage-preview/
Original production site is unchanged. Work branch: `feature/javascript-envelope`.
