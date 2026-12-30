# iSnort

A playful, touch-driven visual prank simulation made as a lightweight installable PWA.

## Interaction
- Tap **Começar** (or tap the screen) to reveal three granular white strokes in sequence.
- Drag a finger across the screen to erase the particles.
- Tap **Reiniciar** to play again.

A physical plastic card is not detected by an iPhone touchscreen; the reveal is therefore a timed visual sequence. The wipe gesture is real touch input.

## Run locally
Serve this folder over HTTP (for example, `npx serve .`) and open the local URL on your phone.

## Publish with GitHub Pages
In the repository, open **Settings → Pages**, choose **GitHub Actions** as the build and deployment source. The workflow in `.github/workflows/pages.yml` publishes the site.
