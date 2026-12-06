# GEODE ABACUS — 2D Educational Crystal Puzzle Game

**GEODE ABACUS** is a polished 2D educational math and timing puzzle game set inside luminous subterranean geode caves. Operate an enchanted quartz-facet abacus by sliding colorful crystal beads across horizontal rods to match each chamber's target sum while dodging moving crystal shards and cycling energy barriers.

---

## Features

- **Tactile Quartz Abacus:** Drag, click/tap, or keyboard-slide multifaceted crystal beads along horizontal rods with physical pushing, rod boundary clamping, and smooth slot snapping.
- **Real-Time Mathematics:** Live column subtotals, total sum readout, crystal resonance progress bar, and instant visual/text feedback.
- **Five Progressive Playable Levels:**
  1. **Level 1 – Crystal Awakening (Easy):** 2-column abacus (`×1`, `×2`), Target `5`, guided hints, no obstacles.
  2. **Level 2 – Quartz Balance (Easy-Medium):** 3-column abacus (`×1`, `×2`, `×5`), Target `12`, mandatory all-column balance rule, slowly moving crystal barrier.
  3. **Level 3 – Amber Passage (Medium):** 4-column abacus (`×1`, `×2`, `×5`, `×10`), Target `25`, red and amber cycling barriers, countdown timer (`75s`).
  4. **Level 4 – Resonant Shards (Medium-Hard):** 4-column abacus (`×1`, `×3`, `×5`, `×10`), Target `48`, patrolling resonant crystal shards, limited lives (`3`), fast-clear bonuses.
  5. **Level 5 – Geode Master (Hard):** 5-column abacus (`×1`, `×2`, `×5`, `×10`, `×20`), Target `100`, moving crystal shards combined with red, amber, and cyan cycling barriers, special multi-burst victory celebration.
- **Full Game Systems:** Countdown timer, score & star ratings, lives/mistake counter, sequential level unlocking saved in `localStorage`, pause/resume, restart, and procedural Web Audio API sound effects & ambient cave music with mute toggle.
- **Responsive Design:** Scales cleanly across desktop, tablet, and mobile browsers with pointer/touch and keyboard support.

---

## Controls

- **Mouse / Touch:** Drag any bead left or right across the glowing Quartz Resonance Divider, or click/tap a bead to slide it smoothly into or out of the Active Value Zone.
- **Keyboard:**
  - `↑` / `↓` or `W` / `S` (or `1`–`5`): Select an abacus rod
  - `←` / `→` or `A` / `D`: Slide a bead on the selected rod
  - `Space` / `Enter`: Verify current sum
  - `P` / `Esc`: Pause / Resume
  - `R`: Restart current level

---

## Technologies Used

- **HTML5** (Semantic UI structure + `<canvas>` stage)
- **CSS3** (Glassmorphic dark-crystal theme, responsive media queries, transitions)
- **Vanilla JavaScript** (Modular architecture separating abacus logic, level configs, obstacles, particles, audio, storage, input, UI, and Canvas rendering)
- **Web Audio API** (Synthesized crystal chimes, collision effects, victory fanfare, and ambient cavern music)
- **SVG** (Custom crystal favicon and victory emblem assets)

---

## Project Structure

```text
geode abacus/
├── .vscode/
│   ├── extensions.json
│   └── settings.json
├── assets/
│   └── images/
│       ├── crystal-emblem.svg
│       └── favicon.svg
├── css/
│   └── styles.css
├── js/
│   ├── abacus.js
│   ├── audio.js
│   ├── game.js
│   ├── input.js
│   ├── levels.js
│   ├── obstacles.js
│   ├── particles.js
│   ├── renderer.js
│   ├── storage.js
│   └── ui.js
├── tests/
│   └── game.test.js
├── .gitignore
├── index.html
├── package.json
└── README.md
```

---

## How to Run in Visual Studio Code

1. Open the `geode abacus` folder in **Visual Studio Code**.
2. Install the recommended **Live Server** extension (`ritwickdey.LiveServer`), or click **Go Live** in the bottom-right status bar of VS Code.
3. Alternatively, open `index.html` directly in any modern web browser, or run:
   ```bash
   npx serve .
   ```
4. To run the automated test suite (requires Node.js):
   ```bash
   npm test
   ```

---

## GitHub Initialization & Push Commands

This repository is already initialized on `main` with incremental feature commits. To push it to your GitHub repository:

```bash
git remote add origin https://github.com/<your-username>/<your-repo>.git
git branch -M main
git push -u origin main
```
