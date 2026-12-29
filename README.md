# le-marriage

Static wedding invitation; serve this directory with any static web server.
No installation or build step is required.

- `index.html`: full-screen embossed envelope with a pink CSS wax seal. Tapping
  opens the flap and navigates to the invitation; reduced motion uses a normal link.
- `assets/embossed-paper.png`: custom generated ivory damask texture for the envelope.
- `convite.html`: six readable HTML slides: verse, parents, couple, ceremony,
  reception, and the Casar.com link. Tap arrows/dots, swipe horizontally, or use
  keyboard arrows. There is no automatic advance. Short screens can scroll the
  current slide. Without JavaScript all sections remain readable in document order.
- Google Fonts supplies typography; system fonts are fallbacks.

Preview: https://guilherme-rm.github.io/le-marriage-preview/
Original production site is unchanged. Work branch: `feature/javascript-envelope`.
