# escape-room-clockmaker

[![make.fun · best-escape-room-game-20261221-1600](https://make.fun/badge/best-escape-room-game-20261221-1600.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600)
[![make.fun rank](https://make.fun/badge/best-escape-room-game-20261221-1600/ttksdhz/escape-room-clockmaker/rank.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600)
[![make.fun reward](https://make.fun/badge/best-escape-room-game-20261221-1600/ttksdhz/escape-room-clockmaker/reward.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600)

**The Clockmaker's Study** — a one-room escape-room game. You wake on the floor of
clockmaker E. Vance's study; the door has three locks (brass, silver, gold) and
every clock in the room stopped at 4:17. Search the room, chain the puzzles,
and walk out into the morning.

## How to play

- **Click** objects in the room to examine them; useful finds go into the
  inventory bar at the bottom. Click an inventory item to inspect it (the note
  can be re-read any time).
- Keys turn their matching locks automatically when you click the drawer / door.
- **Hint** button (5 per game) or `H` — hints always point at your next step.
- `R` restarts, `Esc` closes panels. The keypad also accepts keyboard digits.
- Timer, click counter and lock progress are tracked; the win screen rates
  your escape.

### The puzzle chain (spoiler-light)

1. Something is buried in the fern's soil → unlocks the desk drawer
   (screwdriver + the clockmaker's note).
2. The stopped clock, the painting and the ledgers all agree on one moment →
   the floor safe's four-digit code → silver key + glass fuse.
3. Screwdriver opens the wall fuse panel; the fuse revives the desk lamp —
   which is not an ordinary lamp. What it reveals opens the dial cabinet →
   golden key.
4. Three keys, three locks, one door.

## Tech

Single self-contained `game/index.html`: hand-drawn inline SVG room (bookshelf,
stopped wall clock with swinging pendulum, painting, desk, safe, dial cabinet,
three-lock door), inline CSS/JS, WebAudio sound effects synthesized in code.
No libraries, no network requests, works offline in a desktop browser.
Deterministic screenshot staging via `?shot=start|play|end`.

Run the make.fun bundle check with:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## License

MIT — see [LICENSE](LICENSE).
