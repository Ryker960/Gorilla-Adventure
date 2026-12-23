# Gorilla Adventure

GitHub Pages starter for a Quest Browser / mobile WebXR gorilla-style game.

## Current structure
- `index.html` — loading screen, sealed arrival chamber, and main world prototype.
- `game.js` — reserved for your own Gorilla Tag movement implementation (not included).
- `assets/` — add your own models, textures, sounds and environment assets.

## Scene flow
The game starts in a small enclosed arrival chamber. A loading overlay progresses while the world is prepared. When ready, the arrival chamber is hidden, the player is placed at the forest spawn, and the loading overlay fades away.

## Movement
Movement is intentionally not implemented. Add your own controller-based Gorilla Tag movement in `game.js`; the placeholder desktop WASD camera is only for preview.

## Publish
In GitHub, open Settings → Pages → Deploy from a branch → main → / (root), then save. Open the Pages URL after deployment.
