# Project Overview

Journey to Ascension is an active looping incremental game.

It is inspired by Prismatic Adventure and, to a lesser extent, Increlution. It is aimed at players who enjoy loopers and active incrementals, especially players who like those games but find them too grind-heavy.

The game has no idling. The longest waits are roughly half a minute, and completing the full game usually takes about 10 to 25 hours.

This repository is a fork of the original project. The original game had a full narrative arc and a completed balance pass, but this fork is active and may receive quality-of-life improvements, balance changes, and new features.

## What The Game Does

The player progresses through a sequence of zones by spending energy on tasks. Tasks train skills, grant items, unlock perks, reveal hidden tasks, and move the player through the story. When the run ends, learned power carries forward through loop and prestige systems, letting the player push deeper into the game.

The core experience is active decision-making:

- choose which tasks to complete in each loop;
- use items and artifacts at the right time;
- unlock perks and skills that reshape future runs;
- perform energy resets and prestige actions to accelerate progression;
- optimize routes without turning the game into an idle timer.

## Architecture Summary

This project is a static TypeScript web game. There is no framework, backend, or bundler. The TypeScript compiler emits JavaScript into `build/`, and `index.html` loads `build/game.js` directly as an ES module.

At runtime:

1. `game.ts` creates `GAMESTATE` and `RENDERING`.
2. `DOMContentLoaded` starts simulation and rendering.
3. A timer repeatedly calls `updateGamestate()` and `updateRendering()`.
4. The simulation queues render events when important things happen.
5. The rendering layer updates the DOM and handles player input.

The main division of responsibility is:

- `simulation.ts` owns rules, state mutation, progression, save/load, resets, prestige, and automation.
- `rendering.ts` owns DOM structure, visual updates, controls, overlays, hotkeys, and user-facing display.
- Data modules such as `zones.ts`, `items.ts`, `perks.ts`, `skills.ts`, and `prestige_upgrades.ts` define the game's content and progression structure.

## Data And Progression

`zones.ts` is the backbone of the narrative and task progression. Each zone contains task definitions with ids, names, task types, costs, skill requirements, rewards, unlocks, and visibility rules.

Related systems:

- Skills determine task speed and improve through task XP.
- Items and artifacts are gained or spent through tasks and player actions.
- Perks are unlockable modifiers, often gained from tasks.
- Prestige upgrades add long-term progression layers.
- Energy resets are part of the loop structure.

Because progression is tightly connected, changes to formulas, cost multipliers, XP multipliers, zone order, reward timing, or prestige effects should be made deliberately and documented clearly.

## Local Development

Install dependencies:

```bash
npm install
```

Build TypeScript:

```bash
npx tsc
```

Lint:

```bash
npx eslint .
```

Run a local static server from the repository root, for example:

```bash
http-server
```

Then open the local URL, commonly `http://localhost:8080/`.

## Agent Notes

For future agents: this is not a greenfield app. Treat it as an active fork of a complete browser game with a compact custom architecture. Before editing, identify whether the change affects simulation rules, content data, rendering, styling, or project metadata, and keep the edit scoped to that area.

When changing gameplay, write down what was changed and how it was manually verified. When changing setup, architecture, major systems, development workflow, or project direction, update `AGENTS.md` and/or this file in the same change. When changing only docs, no build is usually required.
