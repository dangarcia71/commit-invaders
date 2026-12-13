<p align="center">
  <img src="assets/cover.png" alt="Commit Invaders — 64K Edition promotional artwork" width="100%">
</p>

# Commit Invaders — 64K Edition

**You've spent all year making commits. Now destroy them!**

![Version](https://img.shields.io/badge/version-1.0.0-238636) ![Edition](https://img.shields.io/badge/edition-64K-f2cc60) ![Dependencies](https://img.shields.io/badge/dependencies-0-238636)

[Português (Portugal)](README.pt-PT.md)

*Looks like work. Plays like an arcade.*

Commit Invaders is an independent retro horizontal space shooter inspired by the GitHub contribution graph. Instead of making contributions, your mission is to destroy them. Pilot your ship on the right, fire towards the left and clear increasingly challenging, randomly generated maps.

**One file. 64K. Zero dependencies. Pure arcade.**

## Play

Open `index.html` in a modern browser. No installation, build step, account, API key or internet connection is required to run the game locally. Press Space or click the game to start. If the keyboard does not respond, click the game area first.

## Controls

| Control | Action |
| --- | --- |
| Up / Down or W / S | Move the ship |
| Space | Start / fire |
| A | Toggle auto-fire |
| P | Pause / resume |
| M | Toggle sound |
| Mouse / touch | Hold and move vertically to steer and fire |

When entering a high score, use Up/Down (or W/S) to select a character, Space/Enter/Right to confirm, and Left/Backspace to go back. On touch screens, tap the upper or lower area to cycle characters and the middle area to confirm.

## Gameplay

- Procedural 53 × 7 contribution maps; no real GitHub account data is retrieved.
- Brighter blocks require more hits. Clear all destructible blocks to advance.
- Start with three lives. Collect power-ups and avoid hazards.
- Clear a level before any surviving block wraps around the map to earn a **Perfect Bonus** of 500 × level; the regular clear bonus is 250 × level.
- Colour palettes rotate every five levels, while map density and speed increase within defined limits.
- Automatic attract/demo mode, synthesised chiptune effects and a local top-three high-score table with three-character initials.

### Level progression

| Level | New mechanic |
| ---: | --- |
| 1 | Contribution blocks |
| 2 | Three-layer shield |
| 3 | Extra life |
| 4 | Indestructible planets |
| 5 | Mines: five hits, area blast |
| 6 | Aliens in clear lanes |
| 7 | Triple shot |
| 8 | Slow motion |
| 9 | Screen bomb |
| 10 | Alien fire |

The challenge continues beyond level 10.

## The 64K challenge

Inspired by the constraints of early home computers and arcade games, the entire playable game fits within **65,536 bytes (64 KiB)**, including its embedded favicon and Press Start 2P font. The limit applies to the standalone HTML game, not to promotional artwork or repository documentation.

The distribution edition omits source comments; the development edition retains them for readability. Both are intended to meet the same size ceiling. No framework or third-party runtime library is required.

## Under the hood

| Component | Technology |
| --- | --- |
| Rendering | HTML5 Canvas 2D and pixel sprites |
| Game logic | Vanilla JavaScript; fixed 60 Hz simulation step |
| Animation | requestAnimationFrame |
| Audio | Web Audio API; generated sound effects |
| Storage | localStorage; local high scores |
| Assets | Embedded ICO and WOFF2 font |

High scores are local to the browser and can be lost when browser data is cleared. Persistence for locally opened files depends on browser behaviour. There is no global leaderboard, telemetry or server-side score validation.

### Debugging

The game intentionally exposes `window.__g` for local debugging and scripted tests. This is not a stable public API. The game state and local scores are not designed to be tamper-proof.

## Repository layout

```text
commit-invaders/
├── index.html                 # Standalone distribution edition
├── src/
│   └── commit-invaders.html   # Commented development edition
├── assets/
│   └── cover.png             # Promotional artwork
├── licenses/
│   └── OFL-PressStart2P.txt   # Font licence
├── README.md
├── README.pt-PT.md
├── CHANGELOG.md
└── LICENSE
```

## Born from nostalgia. Built with modern code.

Commit Invaders is a tribute to the golden age of arcade gaming: simple rules, immediate feedback, escalating difficulty and the irresistible urge to play just one more round. It brings that spirit into the everyday world of software development.

## Credits and licensing

Created by **Daniel Garcia / DG LABS** in 2026.

[Website](https://danielgarcia.pt) · [DG LABS](https://labs.danielgarcia.pt) · [GitHub](https://github.com/dangarcia71)

Copyright © 2026 Daniel Garcia. See `LICENSE` for the project's licence terms once published. Press Start 2P is separately licensed under the SIL Open Font License 1.1; its copyright notice and licence accompany the distribution in `licenses/OFL-PressStart2P.txt`.

An independent project, not affiliated with or endorsed by GitHub.
