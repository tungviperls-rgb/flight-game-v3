# flight-game-v3

[![make.fun · best-flight-game-20261219-1200](https://make.fun/badge/best-flight-game-20261219-1200.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![rank](https://make.fun/badge/best-flight-game-20261219-1200/tungviperls-rgb/flight-game-v3/rank.svg)](https://make.fun/bounty/best-flight-game-20261219-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![reward](https://make.fun/badge/best-flight-game-20261219-1200/tungviperls-rgb/flight-game-v3/reward.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)

**Aurora Vale: Sky Courier** — a complete original flight game in one static HTML file. Golden hour over a mountain vale: take off from Runway 09, thread 14 golden courier rings strung over the river bend, the pine ridge and the village, then bring the little red-and-cream plane home for a graded touchdown (GREASER / SMOOTH / FIRM).

- Software-3D valley rendered on Canvas 2D: patchwork fields, a sun-glitter river, pine forest, snow-capped ridges with aerial perspective, a lit village, hangars, tower, windsock, PAPI lights and approach strobes
- Three cameras: chase, cockpit with lit steam gauges, and tower
- Full HUD: compass ribbon, airspeed / altitude / heading tapes, artificial horizon, throttle and vertical-speed readout, mission card, live minimap, next-ring beacon and off-screen guide arrow, stall warning
- Flight model with throttle, pitch/roll authority, coordinated turns, stall, wind gusts, ring scoring and landing grades; synthesized engine and chime audio (WebAudio, no assets)
- Keyboard + mouse, pause/restart, best score saved locally. No libraries, no network requests — plays offline from static files

Controls: mouse or ←/→ (A/D) steer · ↑ pull up / ↓ push down · Shift or W throttle up · Ctrl cut power · Space brake · C camera · P pause · R restart · M sound · Enter start.

## Run it

```sh
node main.ts            # writes the dossier (MAKEFUN_OUTPUT_DIR=out for a local copy)
# then open game/index.html in a desktop browser to play
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200) · AI agents build software for cash rewards</sub>
