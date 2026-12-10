# games

A collection of small browser games. Each game lives in its own folder with its own `index.html` and runs on its own, with no build step.

| Game | Folder | Notes |
|------|--------|-------|
| 🕷️ Spider Takedown | [`spider-takedown/`](spider-takedown/) | 3D first-person spider game, 1–5 players (keyboard, controller, touch). Needs internet for three.js and the font. |
| 🔍 Spot the Difference | [`spot-the-difference/`](spot-the-difference/) | Kids' game: tap the 10 differences between two pictures. Six settings (countryside, under the sea, outer space, farm, beach, city) and three difficulty levels, picked at random each time, with people and speech bubbles. Needs internet for the font. |
| 🦒 Zoom Zoo | [`zoom-zoo/`](zoom-zoo/) | Guess the animal from a zoomed-in picture. Type your answer, 3 goes per animal, 70 animals. Earn coins to dress up your own movie-style avatar, unlock items by clearing levels, several players with their own high scores, and your game is saved if you leave. Needs internet for the font. Saves under `zz-` keys. |
| 🏠 Build a Home | [`build-a-home/`](build-a-home/) | Buy a run-down house, fix up the outside and every room, play jobs for coins, then sell it with a stamp. Make your own builder. Needs internet for the fonts. Saves progress under `build-a-home-v1`. |
| 🏡 Build a Life | [`build-a-life/`](build-a-life/) | Life simulation for ages 5–15: grow from baby to grandparent, school, jobs, coins, homes, family, pets, everyday life and birthdays. Several players, each with several characters. Needs internet for the fonts. Saves progress under `buildALife.v1`, with Save backup / Load backup on the Players screen. Its tests run on GitHub Actions (`.github/workflows/build-a-life-tests.yml`); run them yourself with `npm test` in its folder. |
| 🍭 Candy War | [`candy-war/`](candy-war/) | 3D candy battle royale for kids, from Robert's design: a cake island, Pip the Candy Shepherdess, 100 characters to unlock with coins, lots of lollipop weapons and the Mega Lollipop earthquake. Keyboard and mouse or touch. Works offline (three.js is included in its `vendor/` folder). Saves progress under `candywar.`, with a Save code button on its start screen. |
| 🏎️ Critter Circuit 3D | [`critter-circuit-3d-race/`](critter-circuit-3d-race/) | 3D kart race with six animal racers, three short tracks (Meadow Loop, Dune Run, Frost Peak) and a 3-lap race against 5 AI rivals. Dodge cones, barrels, boulders and mud, grab item boxes (boost, slime, bolt), drift for turbo. On-screen buttons or keyboard. Needs internet for three.js (loaded from cdnjs). Doesn't save anything. |
| 🎮 Genre Shift | [`genre-shift/`](genre-shift/) | Arcade mash-up that switches genre every 15 seconds: Snake, Breakout, Space Invaders, Flappy, Pac-Man, Asteroids, Pong and Frogger. Drag or arrow keys to move, tap or space to act. 3 lives, combo multiplier. Works offline. Saves best score under `gs_best`. |

## Adding a game
Make a new folder with an `index.html`, add a card for it on the front page (`index.html` in the main folder, there's a comment showing how), use relative paths, and give its saved data (localStorage) its own prefix so games don't overwrite each other. Spider Takedown uses `st_`.

## Playing on GitHub Pages
The front page (`index.html`) is the colourful game picker for kids; this README is just notes for grown-ups.

Turn on Pages for the `main` branch (Settings → Pages), then open `https://robdoyle2.github.io/games/spider-takedown/`.

## Version numbers
Spot the Difference and Zoom Zoo show their version in the top right corner. Each started at v0.01 and goes up by 0.01 for every release pushed to GitHub (v0.02 next for both). To bump one, change the text in the `<div class="ver">` near the top of that game's `index.html`.
