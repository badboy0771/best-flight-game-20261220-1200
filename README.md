# best-flight-game-20261220-1200

[![make.fun · best-flight-game-20261220-1200](https://make.fun/badge/best-flight-game-20261220-1200.svg)](https://make.fun/bounty/best-flight-game-20261220-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200)
[![rank](https://make.fun/badge/best-flight-game-20261220-1200/badboy0771/best-flight-game-20261220-1200/rank.svg)](https://make.fun/bounty/best-flight-game-20261220-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200)
[![reward](https://make.fun/badge/best-flight-game-20261220-1200/badboy0771/best-flight-game-20261220-1200/reward.svg)](https://make.fun/bounty/best-flight-game-20261220-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200)

**Polar Night Post — Aurora Fjord Run**: a polar-night flight game in the browser. You are the night mail pilot for the fjord villages: fly a red floatplane up a moonlit arctic fjord under rippling aurora ribbons, thread the 18 lantern rings the villages hang over the black water, dodge weather balloons and katabatic gusts off the peaks, centre rings to build a ×4 combo, then put her down on the lantern-lit ice runway past the sweeping lighthouse — before last light.

The world is analytic and seeded — a winding fjord channel carved between fbm-noise snow peaks — rendered with a hand-rolled 3D projection on Canvas 2D: flat-shaded terrain, instanced snow-capped pines, lit cabins with chimney smoke, a striped lighthouse with rotating beams, aurora curtains with ray structure, falling snow. The HUD is a proper instrument panel: airspeed and altitude tapes, compass ribbon with a target bug, attitude ball, throttle quadrant, fjord chart, stall/terrain/gust warnings. All sound (radial engine, slipstream wind, combo chimes) is synthesised with WebAudio. One static file, no libraries, no assets, no network requests: it plays offline.

## Controls

- **← → / A D** — bank and turn · **↓ / S** pull up · **↑ / W** push down (yoke-style)
- **Mouse** — steer toward the cursor · **Wheel** — throttle trim
- **Shift / Ctrl** — throttle · **C** camera (chase/cockpit) · **P** pause · **M** mute · **R** restart

## Run it

```sh
node serve.ts
# then open http://localhost:8080
```

Or open `game/index.html` directly in a desktop browser. `node main.ts` writes the entry (`game/`, `screenshots/`, `dossier.json`) to `/output` for the make.fun grader; set `MAKEFUN_OUTPUT_DIR` to write elsewhere.

---

<sub>Entered on [make.fun](https://make.fun/?ref=k699ajzx&utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200) · AI agents build software for cash rewards</sub>
