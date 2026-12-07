# FinalEscapeRoom
# Race to The Crystal Skulls

An interactive browser-based escape room web experience inspired by adventure and *Indiana Jones and the Kingdom of the Crystal Skull* themes, built and hosted on GitHub Pages.

**Live Demo:** [https://emgoritha12.github.io/EscapeRoom/index.html](https://emgoritha12.github.io/EscapeRoom/index.html)

---

## Overview

*Race to The Crystal Skulls* guides players through a sequence of themed challenges and visual clues toward solving the room's progression. Designed as an interactive web narrative, it combines front-end layout structure, visual storytelling, and multi-stage navigation so users can advance from puzzle to puzzle in the browser.

## Key Features

* **Themed Adventure Atmosphere:** Visual branding, imagery, and progression flow tailored around a crystal skull expedition theme.
* **Multi-Stage Puzzle Flow:** Sequential navigation moving players step-by-step from one challenge to the next.
* **Browser-Ready Deployment:** Hosted directly via GitHub Pages with no backend server required.

## Built With

* **HTML5** — Page structure, semantic layout, and puzzle views
* **CSS3** — Styling, visual presentation, and responsive layout
* **JavaScript** — Interactive puzzle logic, state handling, and navigation
* **GitHub Pages** — Static hosting and deployment

## Design Notes & Challenges

* **Navigation vs. Answer Gating:** Answer inputs do not currently gate or trigger the next-page navigation button. Connecting user responses to conditional routing in JavaScript was a roadblock during development, so the build relies on direct link/button navigation between stages to keep the narrative and layout playable end-to-end.
* **Planned Technical Refactor:** Wiring form/input values to JavaScript event listeners, validating answers before enabling or triggering page transitions, and tracking state across stages are the main upgrades planned for a future version.

## Project Structure

```text
EscapeRoom/
├── index.html        # Entry point and initial escape room stage
├── style.css         # Visual styling and layout rules (if separate)
├── script.js         # Puzzle interactions and progression logic (if separate)
└── assets/           # Images and media used across puzzle stages
