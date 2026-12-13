<div align="center">

# Drop Egg Game

**Catch the falling eggs with the basket. A small jQuery game.**

<a href="https://karam-samer.github.io/SemiCode-Game/"><img src="https://img.shields.io/badge/Live%20demo-fb923c?style=for-the-badge&labelColor=1d1d21" alt="Live demo" /></a> <a href="https://github.com/Karam-Samer/SemiCode-Game"><img src="https://img.shields.io/badge/Source%20code-3a3a40?style=for-the-badge&labelColor=1d1d21" alt="Source code" /></a>

<img src="https://img.shields.io/github/last-commit/Karam-Samer/SemiCode-Game?style=flat-square&labelColor=1d1d21&color=fb923c" alt="Last commit" /> <img src="https://img.shields.io/github/languages/top/Karam-Samer/SemiCode-Game?style=flat-square&labelColor=1d1d21&color=fb923c" alt="Top language" /> <img src="https://img.shields.io/github/repo-size/Karam-Samer/SemiCode-Game?style=flat-square&labelColor=1d1d21&color=fb923c" alt="Repo size" />

</div>

## Table of contents

- [About](#about)
- [Screenshot](#screenshot)
- [Features](#features)
- [Tech stack](#tech-stack)
- [How it works](#how-it-works)
- [Getting started](#getting-started)
- [Project structure](#project-structure)
- [Known limitations](#known-limitations)
- [Author](#author)

## About

A browser game built with jQuery and SCSS. Chickens drop eggs, and you move the basket with the mouse (or touch) to catch them. You have five lives, and your best score is saved in the browser.

## Screenshot

<p align="center"><img src="docs/screenshot.webp" alt="Drop Egg Game screenshot" width="860" /></p>

## Features

- **Controls.** Move the basket with the mouse, or with touch on mobile.
- **Scoring.** Score goes up for each caught egg; five lives; broken egg animation when you miss.
- **Highest score.** Saved in `localStorage` and restored on the next visit.
- **Start / restart.** Click the "Start Game" popup to begin or to play again.

## Tech stack

<img src="https://img.shields.io/badge/HTML5-1d1d21?style=flat-square&logo=html5&logoColor=fb923c" alt="HTML5" /> <img src="https://img.shields.io/badge/SCSS-1d1d21?style=flat-square&logo=sass&logoColor=fb923c" alt="SCSS" /> <img src="https://img.shields.io/badge/JavaScript-1d1d21?style=flat-square&logo=javascript&logoColor=fb923c" alt="JavaScript" /> <img src="https://img.shields.io/badge/jQuery-1d1d21?style=flat-square&logo=jquery&logoColor=fb923c" alt="jQuery" /> <img src="https://img.shields.io/badge/Bootstrap-1d1d21?style=flat-square&logo=bootstrap&logoColor=fb923c" alt="Bootstrap" /> <img src="https://img.shields.io/badge/Font_Awesome-1d1d21?style=flat-square&logo=fontawesome&logoColor=fb923c" alt="Font Awesome" />

## How it works

```mermaid
flowchart LR
  A[Mouse / touch] --> B[Move basket]
  C[Egg falls] --> D{Collision<br/>with basket?}
  D -->|yes| E[Score +1]
  D -->|no| F[Life -1, broken egg]
  E --> G[(localStorage<br/>highest score)]
  F -->|lives = 0| H[Game over popup]
```

## Getting started

**Prerequisites:** A modern browser.

```bash
git clone https://github.com/Karam-Samer/SemiCode-Game.git
cd SemiCode-Game
npx serve .      # or just open index.html
```

## Project structure

<details>
<summary>Show folders</summary>

```
CSS/scss/   abstracts (mixins) + style.scss
JS/         index.js (setup, controls), function.js (game loop, collision, score)
images/     chicken, broken egg, background
```

</details>

## Known limitations

- The game is tuned for a desktop viewport.

## Author

**Karam Samer**, full-stack developer (Angular, Laravel) in Cairo, Egypt.

[Portfolio](https://karamsamer.me) · [LinkedIn](https://www.linkedin.com/in/karam-samer-alatwan) · [GitHub](https://github.com/Karam-Samer)

<p align="right"><a href="#">Back to top</a></p>
