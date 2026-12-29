# le-marriage

Static wedding invitation; serve this directory with any static web server.
No build is required.

- `index.html`: embossed envelope with pink wax seal. The original landscape PNG
  slides upward from the envelope, then moves into the centered viewer. The same
  image element is retained through the transition. Reduced motion skips movement.
- `convite.html`: direct, no-JavaScript fallback displaying the original landscape
  PNG, a Casar.com link, and a link back to the envelope.
- `assets/invitation.png`: original supplied invitation, with proportions preserved.
- `assets/embossed-paper.png`: generated envelope texture.

The final view fits the screen, allows native pinch zoom, and includes replay.
Preview: https://guilherme-rm.github.io/le-marriage-preview/
Production site is unchanged; working branch is `feature/javascript-envelope`.
