# How Mario Kart Decides Which Item You Get

![The item box is empty](screenshot.png)

An interactive explorable explanation of Mario Kart's item system. Ever wonder why you get a Coin in 1st place and a Bullet Bill in 12th? The item box is empty — the moment you touch it, the game rolls a weighted die, and the weights depend on how your race is going.

**▶ Play it:** https://alitan999.github.io/mario-kart-item-explorable/

## What you can play with

- **The odds lab** — set your position (1st–12th) and the gap behind the leader, and watch every item's probability bend in real time
- **Hit the box** — a roulette roll, plus a ×100 mode to compare outcomes against the table
- **Race-state toggles** — holding a Coin, a blue shell already flying, lightning rationed
- **"Feels like cheating" scenarios** — bunched-up 12th, stranded 2nd, runaway leader, mid-pack brawl
- **Race simulation** — 12 racers, no catch-up vs Mario Kart style vs full chaos
- **History** — from SNES position tables to Mario Kart 8's distance-based system, plus a quiz and FAQ

## Built with

Plain HTML, CSS and JavaScript in a single `index.html`. All artwork is original SVG/canvas drawn in code — no game assets, no AI-generated images. Percentages are a teaching model of the real system, since Nintendo never published the exact table.

Made for the [Hack Club Explorables Challenge](https://explorables.hackclub.com/).

## Run it

Open `index.html` in any browser, or serve the folder with any static server:

```bash
python3 -m http.server
```

Then visit http://localhost:8000

## License

MIT
