# Bubby Ball

A bubble shooter made for iPhone. It is a single static web page with no build step.

## Play
Open the GitHub Pages URL in Safari, then tap **Share → Add to Home Screen**.
After that it opens full-screen like a normal app and works offline.

## How to play
- Drag to aim, let go to shoot. Tap the small "NEXT" orb to swap.
- Match 3 or more of the same color to pop them. Orbs left hanging fall off for bonus points.
- Every few shots without a match, a new row drops in. Don't let the orbs reach the dashed line.
- Clear the board to win a power-up (two on every 3rd level):
  - 💣 **Bomb**: blows up every orb near where it lands
  - 🌈 **Rainbow**: matches any color
  - 🔥 **Fireball**: burns straight through everything in its path
  - ❄️ **Freeze**: no new rows for 10 shots

Power-ups, best score and level progress are saved on the phone.

## Files
- `index.html`: the whole game (HTML, CSS, JS)
- `manifest.webmanifest`, `icons/`: home-screen app setup
- `sw.js`: offline caching
