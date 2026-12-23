![make.fun](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)
![rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/poxiao304-ops/skid-storm-kart/rank.svg)
![reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/poxiao304-ops/skid-storm-kart/reward.svg)

# SKID STORM

An offline, single-file arcade kart racer built for the [make.fun — Make the best kart racer game](https://make.fun/bounty/best-kart-racer-game-20261222-1600) bounty.

## Play

Open **`game/index.html`** directly in any modern browser. No build step, no server, no network and no external assets required — all graphics are procedurally drawn on Canvas and all sound effects are synthesized with WebAudio.

Optional local server: `node serve.ts` (Node 22, standard library only), then visit `http://localhost:8080`.

To produce the make.fun submission directory: `MAKEFUN_OUTPUT_DIR=out node main.ts` — this copies `game/` and `screenshots/` into `out/` and generates `out/dossier.json` using the official vendored kit.

## One-line description

Drift around a colorful 12-corner circuit, charge nitro, fire mushrooms and drop bananas, and outrun four rivals across 3 laps to take the checkered flag.

## Controls

| Action | Keyboard | Touch |
| --- | --- | --- |
| Accelerate | `↑` / `W` | `▲` |
| Brake / reverse | `↓` / `S` | `BRK` |
| Steer & drift | `←` `→` / `A` `D` | `◀` `▶` |
| Nitro boost | `Space` | `NITRO` |
| Use item | `E` / `Shift` / `J` | `ITEM` |
| Mute sound | `M` | `♪` button |
| Start / restart | `Enter` | On-screen button |

Touch controls appear automatically on touch devices and can be toggled with the `▤` button in the HUD.

## Gameplay

- **3-lap race** against **4 AI opponents** with distinct colors, racing lines, cornering speeds, item use and mild rubber-banding.
- **Drifting**: hard steering at speed kicks the kart sideways, leaves rubber skid marks and charges the nitro meter.
- **Nitro**: hold `Space` for a cyan-flame burst, speed lines and extra top speed.
- **Items** from glowing `?` boxes: **Boost Mushroom** (instant speed burst), **Banana Peel** (spin out whoever hits it), **Nitro Canister** (+48 nitro).
- **Boost pads** on the asphalt and **sand runoff / tire barriers** around the circuit.
- **Live HUD**: position, lap, race time, best lap, speedometer, nitro gauge, item slot and minimap; 3-2-1-GO countdown, final-lap callout, complete standings and one-click restart.

## Repository structure

```
game/index.html          # Complete single-file playable game
main.ts                  # Official make.fun entry: copies game/ & screenshots/ to /output, writes dossier.json
vendor/makefun-game.ts   # Official make.fun kit library (verbatim)
serve.ts                 # Official local static server for game/ (Node 22, standard library only)
LICENSE                  # MIT
README.md                # This file
screenshots/             # 3 JPEG screenshots (01_start.jpg is the cover)
```

## License

MIT — see [LICENSE](LICENSE).
