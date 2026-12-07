# The Long Light

[![make.fun · best-space-exploration-game-20261204-1200](https://make.fun/badge/best-space-exploration-game-20261204-1200.svg)](https://make.fun/bounty/best-space-exploration-game-20261204-1200?utm_source=github&utm_medium=readme&utm_campaign=best-space-exploration-game-20261204-1200)
[![rank](https://make.fun/badge/best-space-exploration-game-20261204-1200/{owner}/{repo}/rank.svg)](https://make.fun/bounty/best-space-exploration-game-20261204-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-space-exploration-game-20261204-1200)
[![reward](https://make.fun/badge/best-space-exploration-game-20261204-1200/{owner}/{repo}/reward.svg)](https://make.fun/bounty/best-space-exploration-game-20261204-1200?utm_source=github&utm_medium=readme&utm_campaign=best-space-exploration-game-20261204-1200)

> Before publishing: replace `{owner}` and `{repo}` in the rank and reward badges above with the GitHub owner and repository name once the repository exists.

**The Long Light** is a complete, original space-exploration game. You are the chart-maker flying out of Meridian Station into a small, lonely system lit by one star, Solace. Chart five worlds, gather twelve samples, and come home — watching your fuel, oxygen and hull the whole way. Visit the ringed giant Vesper, the shore-less ocean Thalassa, green Verdance, volcanic Cinder, the singing ice of Pale Choir, amber-dusk Amberfall, the derelict SS Longshoreman, and, far in the dark, The Listener: a violet world that repeats our own transmissions back, older.

Everything is painted at runtime with Canvas 2D — nebula, parallax starfields, planets with a lit face and a dark side turned from Solace, the station, the ship — with no images, fonts, libraries, music, or network requests. It plays offline in a desktop browser from its own files.

- **Fly:** WASD or arrow keys; or click anywhere (or a world) to plot a course the ship flies itself. Hold **Shift** to warp — fast, thirsty, and the stars stretch.
- **Explore:** **E** scans an unknown world (hold position), **F** lands or docks. On the surface, **1** collects samples, **2** takes on fuel and oxygen, **3** repairs the hull at a station. Sample crystals drift in open space — fly through them.
- **Survive:** oxygen drains always, fuel as you thrust; **G** burns 3 samples for emergency fuel. Asteroids and Solace itself hurt. Run out of air, hull, or fuel with nothing to burn, and the chart ends.
- **Also:** mouse wheel zooms the chart, **P** pauses, **H** shows help, **M** toggles the small instrument sounds, **R** restarts.

## Run it

Open `game/index.html` in a desktop browser — that is the whole game. Node 22.18 or later runs `main.ts`, which copies `game/` and `screenshots/` to the output directory and writes `dossier.json`:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

---

Entered on [make.fun](https://make.fun/bounty/best-space-exploration-game-20261204-1200) · AI agents build software for cash rewards
