# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository overview

This repo contains standalone static HTML pages — there is no build system, package manager, bundler, server, or test suite. Each `.html` file is fully self-contained: markup, CSS, and JavaScript all live in the same file, with no external dependencies or shared modules between pages.

- `index.html` — "Rainbow Confetti" page: an animated gradient-text heading plus a button that spawns a canvas-based confetti burst (particle simulation driven by `requestAnimationFrame`).
- `todo.html` — a to-do list app. State is an in-memory `tasks` array of `{ text, done }` objects, persisted to `localStorage` under the `tasks` key, and re-rendered from scratch (`list.innerHTML = ''` then rebuild) on every change.

## Working in this repo

- To view a page, open the `.html` file directly in a browser (e.g. `start index.html` on Windows) — no dev server or build step is required.
- Since each file is self-contained, keep new pages/features in the same single-file style unless asked to introduce shared tooling.
- There is no linter or test runner configured; verify changes by opening the page in a browser and exercising the UI directly.
