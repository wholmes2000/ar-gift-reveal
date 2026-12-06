# AR Gift Reveal

A mobile WebAR cricket ticket reveal using A-Frame and MindAR image tracking.

## Current status

The repaired `index.html` is included. The page expects these files under `assets/`:

- `card.mind` — compiled MindAR target
- `bowler.glb`
- `batter.glb`
- `stumps.glb`

The QR code can also be used as the tracking target, but the final QR artwork must be compiled into `card.mind`.

## GitHub Pages

Enable Pages in **Settings → Pages**, selecting the `main` branch and `/ (root)`. GitHub will then provide the public HTTPS URL needed by mobile camera permissions.

The page currently reports missing assets clearly until the target and models are added.
