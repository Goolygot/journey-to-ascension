# AGENTS.md

Guidance for AI agents working in this repository.

## Start Here

Read `PROJECT_OVERVIEW.md` before making gameplay, balance, narrative, or UI changes. This repository is a fork intended for quality-of-life changes and new features, so do not assume the project is feature-frozen.

Keep both `AGENTS.md` and `PROJECT_OVERVIEW.md` up to date. When a change affects the project structure, setup, architecture, gameplay direction, or agent workflow, update the relevant documentation in the same change.

## Project Shape

This is a small TypeScript browser game with no framework and no bundler. TypeScript source files live at the repository root and compile into `build/`. `index.html` loads `./build/game.js` as an ES module.

Important files:

- `game.ts`: game startup, main loop, tick-rate setup, save reset hooks.
- `simulation.ts`: core game state, progression, save/load, task execution, prestige, automation, and balancing logic.
- `rendering.ts`: DOM creation, UI updates, overlays, controls, hotkeys, and display formatting.
- `zones.ts`: zone and task definitions, including task costs, rewards, unlocks, and narrative progression.
- `items.ts`, `perks.ts`, `skills.ts`, `prestige_upgrades.ts`: progression data and formulas.
- `events.ts`: render event types and event context objects.
- `*_constants.ts`: shared constants for simulation and rendering text.
- `style.css`: all visual styling.
- `index.html`: static page shell, metadata, and required DOM anchors.

Generated or dependency directories:

- `build/`: TypeScript compiler output. Do not hand-edit generated JS.
- `node_modules/`: dependencies. Do not edit.

## Commands

There are currently no npm scripts in `package.json`.

Use these direct commands:

```bash
npx tsc
npx eslint .
```

To run locally, serve the repo root with any static file server, then open the served `index.html`. The existing README uses:

```bash
http-server
```

and then opens `http://localhost:8080/`.

After TypeScript changes, run `npx tsc`. For behavior or UI changes, also run the game in a browser and smoke-test the affected flow.

## Coding Notes

- Preserve the no-framework, browser-native TypeScript style unless the project owner explicitly asks for a larger restructuring.
- Imports in TypeScript source use `.js` extensions because the compiled output is native ES modules.
- Keep gameplay math changes deliberate and explain the intended effect. This fork may change balance, but progression changes should still be easy to review.
- Prefer small, local fixes over broad refactors. The repo is compact and many systems are tightly connected through `GAMESTATE`.
- Do not change save data or `SAVE_VERSION` unless the change actually requires migration/version handling.
- Do not hand-edit files in `build/`; compile from TypeScript instead.
- Be careful with narrative/task names and progression ordering in `zones.ts`; they shape the game arc and player route.
- Preserve existing user-facing text unless the task is specifically about copy, clarity, or typo fixes.
- `package-lock.json` may be modified by dependency installs. Avoid changing dependencies unless needed.

## Testing Guidance

There is no automated test suite at the moment. Practical verification usually means:

- Run `npx tsc` for type checking and build output.
- Run `npx eslint .` for linting.
- Open the game locally and exercise the affected interaction.
- For save/load changes, test with both a fresh save and an existing save when possible.
- For balance/progression changes, test the relevant zone, item, perk, prestige, or automation path directly.

## Project Posture

This fork is active. Quality-of-life improvements, balance changes, and new features are in scope when requested. Preserve clarity and stability, document meaningful behavior changes, and keep agent-facing docs current as the project evolves.
