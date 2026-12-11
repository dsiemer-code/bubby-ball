# Bubby Ball

A bubble shooter made for iPhone. It is a single static web page with no build step.

## Play
Open the GitHub Pages URL in Safari, then tap **Share → Add to Home Screen**.
After that it opens full-screen like a normal app and works offline.

## How to play
- Drag to aim, let go to shoot. Tap the **SWAP** orb (left of the shooter) to switch orbs.
- Match 3 or more of the same color to pop them. Orbs left hanging fall off for bonus points.
- Each level gives you a limited number of balls (shown under the shooter). Clear every orb before you run out. Leftover balls are worth 100 points each.
- Don't let the orbs reach the dashed line.
- Losing a level just lets you retry it. Progress is saved.

## 500 levels
Difficulty ramps up gradually (more colors, more rows, tighter ball counts). Boards grow from 5 rows to 10 by level 30, then keep growing (one row every 20 levels, up to 22; boss levels up to 26). Tall boards scroll: you see the bottom part and the board slides down as you clear it, with a progress bar on the right edge. New twists unlock along the way:

| Level | Twist |
|---|---|
| 3 | 🎁 Gift orbs: pop or drop them for a free power-up |
| 5 | 💗 Shaped boards (heart, V, waves, columns…) |
| 8 | 🪨 Stones: can't be matched, must be dropped or blasted |
| 12 | 🧊 Ice orbs: pop a neighbor to crack the ice |
| 17 | ⚡ Lightning orbs: zap a whole row |
| 23 | 🦎 Chameleon orbs: change color every shot |
| 30 | ⏩ Rush levels: new rows drop in every few shots |
| 38 | ❓ Mystery orbs: color hidden until a neighbor pops |
| 55 | 🍃 Windy levels: shots drift sideways |

After that, levels mix several twists. Every 25th level is a 🎉 party level (lots of gifts), every 50th is a 👑 boss level, and level 500 is the finale.

## Buddies
Pick a cat buddy to play as. Each has a power that's best on certain levels, and the game tells you who's best for each level.

| Buddy | Power | Best for | Unlocks |
|---|---|---|---|
| April | Shots melt ice and reveal mystery orbs they land next to | 🧊 ❓ | start |
| Sky | Gift orbs give 2 power-ups | 🎁 🎉 | start |
| Serie | Shots smash stones they touch | 🪨 | start |
| Zippy | 5 extra balls every level, rows drop slower | ⏩ | level 15 |
| Sparky | Lightning zaps 3 rows | ⚡ | level 20 |
| Breezy | Ignores wind, chameleons hold still | 🍃 🦎 | level 45 |

## Power-ups
Win them by clearing levels (more on every 5th level and boss levels) and from 🎁 gift orbs:
- 💣 **Bomb**: blows up every orb near where it lands
- 🌈 **Rainbow**: matches any color
- 🔥 **Fireball**: burns straight through everything in its path
- 🫧 **+5 Balls**: five more balls for the current level (also offered when you run out)

## Files
- `index.html`: the whole game (HTML, CSS, JS)
- `manifest.webmanifest`, `icons/`: home-screen app setup
- `sw.js`: offline caching
