# Dawncatch Cove

![make.fun bounty](https://make.fun/badge/best-fishing-game-20261213-1200.svg)
![rank](https://make.fun/badge/best-fishing-game-20261213-1200/azmulta0129/dawncatch-cove/rank.svg)
![reward](https://make.fun/badge/best-fishing-game-20261213-1200/azmulta0129/dawncatch-cove/reward.svg)

An original fishing game entered in make.fun's
["Make the best fishing game"](https://make.fun/bounty/best-fishing-game-20261213-1200)
bounty on [make.fun](https://make.fun).

You have one 90-second morning at the pier. Charge a cast to reach shallow,
mid, or deep water — the deeper you cast, the rarer the fish. Tap the moment
the red `!` pops over the bobber to hook, then work the tension needle: hold
to reel, release to let tension fall, and keep it in the green zone while the
fish struggles. Land eight original species from Pebble Minnow to the crowned
Old King Carp, build a combo, log every catch and what the day was worth, and
spend your coins mid-game on tackle upgrades (Shiny Lure, Strong Line, Lucky
Charm).

## Controls

- Hold `Space` or press-and-hold the mouse to charge the cast, release to cast.
- `←`/`→` or the mouse moves the aim marker.
- Tap `Space`/click the instant the `!` appears to hook.
- Hold/release to reel while managing line tension.
- `M` mute, `R` restart the day, `Enter` start.

## Play / build

The game is a single self-contained file at `game/index.html` (inline CSS/JS,
canvas-drawn art, WebAudio-generated sound, no network requests). Open it in a
desktop browser, or serve it locally:

```sh
node serve.ts        # http://localhost:8080
```

To build the entry dossier the way the grader does:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` (Node 22, standard library only) copies `game/` and `screenshots/`
to the output directory and writes `dossier.json` using the vendored
`vendor/makefun-game.ts` library, copied unchanged from the competition kit.

## License

MIT — see [LICENSE](LICENSE).
