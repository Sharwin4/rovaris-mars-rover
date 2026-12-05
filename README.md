# Rovaris Mars Rover

**Made by Sharwin K with Claude.**  
VIT-Stellar Web & Tech Junior Core Recruitment · Round 1 · Task 3

## Project Description

Rovaris Mars Rover is a 2D Mars driving and research game. Guide a rover to the base across ten increasingly hazardous routes while managing its battery. Collect Regolith, Ice and Basalt to research upgrades between runs. The game challenges players to plan energy use and prepare their rover for rough terrain, rocks and unpredictable dust storms.

## Demo & Visuals

The game draws its rover, Martian terrain, storms, samples and research lab in the browser. Open index.html to see and play the complete web version; its styling and game code are embedded in that single file. No hosted demo link is included yet.

## Installation

### Play in a browser

Open index.html in a modern browser. The web game needs no installation or browser packages.

If your browser blocks local files and Node.js with npm is installed, start a small local server from the project folder:

    npx serve .

Open the local address printed in PowerShell. Stop the server with Ctrl+C.

### Run the desktop version

Install Node.js 18 or newer, open PowerShell in the project folder, then run:

    npm install
    npm start

To build a portable Windows app:

    npm run dist

The app is written to dist/.

## Usage

### Goal and controls

Reach the base before the battery runs out. Use hills to manage speed, avoid rocks, cross storms carefully, and save boost for when you need it. Drive over glowing soil samples and spend them on rover upgrades in the lab.

| Action | Keyboard | Touch |
|---|---|---|
| Drive | D or Right Arrow | Drive |
| Brake or reverse | A or Left Arrow | Brake |
| Boost (uses extra battery) | W or Up Arrow | Boost |
| Pause or resume | P or Esc | — |
| Restart current level | R | — |
| Toggle sound | M | — |
| Toggle fullscreen | F (F11 in the desktop app) | — |

Campaign progress is saved locally in the browser or desktop app. Level Select starts a practice run and does not replace campaign progress.

### Upgrades

Each upgrade has four levels. New parts appear on the rover as upgrades are installed.

| Upgrade | Effect per level | Main soil | Extra soil |
|---|---|---|---|
| Battery cells | +30% battery capacity | Regolith | Ice |
| Drive motor | +18% drive power | Basalt | Regolith |
| Solar panels | Recharge outside storms; each level adds charge | Ice | Basalt |
| Suspension | Reduce slope, storm and rock penalties | Basalt | Ice |
| Soil scanner | Increase sample pickup range | Ice | Regolith |

For the next upgrade level, the main soil cost is 2 + 2 × current level and the extra soil cost is current level (the first level costs two main-soil samples). Samples gathered during a failed run are kept.

## Features

- Ten levels with longer routes, rougher terrain, higher battery drain and more hazards as you progress.
- Random dust-storm positions and lengths on each attempt.
- Three collectible soil types and five upgrade paths with four levels each.
- Visible rover upgrades, including battery packs, motor coils, solar cells, suspension springs and scanner rings.
- Level Select with a suggested upgrade loadout, plus three-star level ratings.
- Fullscreen, sound controls, touch buttons and generated sound effects.
- Optional Electron desktop app. The browser game uses HTML5 Canvas, CSS and plain JavaScript, with no external game assets.

## Contributing

For a bug report, include your browser or operating system and the steps needed to reproduce the issue. For a feature suggestion, describe how it would improve the game. Keep browser gameplay dependency-free and include a brief description with code changes.

## License

MIT. See [LICENSE](LICENSE).
