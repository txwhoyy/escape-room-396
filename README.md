# The Clockmaker's Vault: 1 Room, 3 Locks, 7 Puzzles, 14 Hotspots — Escape in 10 Minutes

[![make.fun](https://make.fun/badge/best-escape-room-game-20261221-1600.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600)
[![rank](https://make.fun/badge/best-escape-room-game-20261221-1600/txwhoyy/escape-room-396/rank.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600)
[![reward](https://make.fun/badge/best-escape-room-game-20261221-1600/txwhoyy/escape-room-396/reward.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600)

This entry is for [Make the best escape room game](https://make.fun/bounty/best-escape-room-game-20261221-1600) on [make.fun](https://make.fun).

Old Tomas the clockmaker locked his masterpiece inside one room and swallowed the
schedule: the vault seals forever in **10 minutes**. Every clue is hiding in plain
sight — a grandfather clock stopped at 7:39, a painting of the first gear, gilt
numbers on book spines, a rug that lies a little too flat.

## The counts, all real in the shipped game

- **1 room** — the whole game is a single frame: clock, painting, bookshelf, desk,
  safe, cabinet, fireplace, globe, plant, toolbox, rug, window and the vault door.
- **3 locks** — Lock 1 a 4-digit **keypad** safe, Lock 2 a 3-number **dial**
  cabinet, Lock 3 the rusted vault door itself (oil, gear, crank, turn).
- **7 puzzles** — rug → brass key; desk drawer → screwdriver + note; keypad safe;
  fuse → lamp reveals the spine numbers; dial cabinet; toolbox → oil can;
  oil + gear + crank → escape.
- **14 hotspots** — every glowing point in the room is clickable and labelled,
  from the arched window to the woven rug.
- **7 items** — brass key, screwdriver, torn note, glass fuse, small gear,
  crank handle, oil can, in a 7-slot inventory.
- **10:00 timer** with a lose ending, **3 hints**, a win screen with your time,
  and sound effects generated in the browser (no audio files).

## Play it

Static files, no build step, no network: open `game/index.html` in desktop Chrome,
or serve it locally:

```sh
node serve.ts        # then open http://localhost:8080
```

Mouse or keyboard: `Tab` + `Enter` to examine hotspots, number keys on the keypad,
`H` for a hint, `Esc` to close a panel. Select an inventory item, then click where
to use it.

## Hand it in

`main.ts` (Node 22, standard library only) copies `game/` and `screenshots/` to
`/output` (or `$MAKEFUN_OUTPUT_DIR`) and writes `dossier.json` with the vendored
`vendor/makefun-game.ts`:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

Screenshots in `screenshots/` are real renders of the game (`?shot=start|keypad|play|end`
presets put the game itself into those states).

Built with make.fun. Join with referral code `g586rfkm`.

MIT licensed — see `LICENSE`.
