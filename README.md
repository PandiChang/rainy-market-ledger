# The Rainy Market Closing Ledger — a spot-the-difference game

[![make.fun bounty](https://make.fun/badge/best-spot-the-difference-game-20261216-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400)
[![rank](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/PandiChang/rainy-market-ledger/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)
[![reward](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/PandiChang/rainy-market-ledger/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)

The rain has just stopped over the morning market, and the stalls are
closing. The left picture is each stall as it opened; the right is closing
time. Price tags have been rewritten, crates restacked, a glove has gone
missing. Find every change and tick it off the closing checklist before
the shutter comes down. The stalls are dressed dense — decoy price-tag
rows, stacked goods, hanging lanterns, keeper silhouettes and wet,
leaf-strewn ground — and the real changes are small: a tag rewritten
6.5 to 6.8, one bulb out, one glove gone.

Three stalls, each drawn in code on a canvas — the game itself loads no
image files (the JPEGs in `screenshots/` are renders of it running):

1. **Vegetable stall** — 11 differences: price tags, the weighing scales,
   tomato crates, a striped bag, the sign and the keeper's apron.
2. **Seafood stall** — 13 differences on the ice: fish counts, a crab's
   string, scallops, buckets, a dripping tap and one lost glove.
3. **Flower stall** — 15 differences: rose counts, a sunflower turning,
   labels, string lights with two bulbs out, vases and scissors.

Found differences get a gold ring, a numbered flag and a tick on **both**
pictures, the big counter always says how many are left, and the paper
checklist under the pictures ticks one box per find, stamping each
category DONE when it is complete. Most differences change shape, count
or pattern as well as colour, so they survive a greyscale screen.

## How to play

Open `game/index.html` in a desktop browser. It is fully static and
offline: no network requests, no fonts, no audio files (sound is
synthesised with WebAudio, and can be muted).

- **Mouse:** click a difference in either picture.
- **Keyboard:** arrow keys or WASD move the magnifier, Q switches
  picture, Enter checks, H asks the stallholder, P pauses, M mutes,
  C toggles calm motion (on by default if your system prefers reduced
  motion), R restarts, 1/2/3 change stall. Tab moves through the
  buttons as usual.
- A wrong click costs 5 seconds and leaves a red cross; clicking an
  already-found difference is free.
- The stallholder will shout a hint — an area and a category, never the
  exact spot — at most 3 times per stall.
- Finishing a stall unlocks the next and keeps your best time in
  `localStorage` — the clock already includes each wrong click's
  5 seconds, counted once; replaying can only improve a stall's best.
- Pause, mute and calm-motion switches sit under the pictures.

## Repository layout

- `game/index.html` — the whole game, one static file.
- `screenshots/` — four frames of the game running: the vegetable stall
  with 4 left, the shutter-down complete stamp, the seafood stall mid
  stallholder-shout, and the flower stall with 5 left.
- `main.ts` — Node 22 hand-in program; copies `game/` and
  `screenshots/` to the output directory and writes `dossier.json` via
  `vendor/makefun-game.ts`.
- `vendor/makefun-game.ts` — make.fun's library, copied byte for byte.

Run the hand-in locally:

```sh
mkdir -p out
MAKEFUN_OUTPUT_DIR=out node main.ts
```

MIT licensed; see `LICENSE`.
