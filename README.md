# PixelSurvivor 🎮

**Student:** [Your Name] | **Student ID:** [Your ID]

**Live URL:** https://[your-app].netlify.app  
**GitHub:** https://github.com/cyusapou/pixelforge-survivor

---

## About the Game

A browser-based survival game built for the PixelForge Studio client brief. The player controls a small astronaut and must dodge falling geometric hazards — diamonds, circles, squares, and spikes — that spawn faster as the score increases. Survive as long as possible.

## Interaction Model

**Keyboard (Arrow Keys / WASD) + Touch tap zones**

I chose keyboard arrow-key movement because it gives the most precise directional control with instant response and zero cognitive overhead for players of any age — the controls are universally understood. For touch/mobile users, the game board is split into two invisible tap zones: tap left half to move left, right half to move right.

I researched two existing games for reference:
1. **Dodge the Creeps** (Godot demo) — pure 4-directional dodge with escalating spawn rate, which inspired my hazard variety system (4 types, varying damage).
2. **Survive the Asteroids** (browser idle) — score-per-second loop with no direct input, which I adapted into my score-per-second timer so survival time is directly rewarded.

A coding camp audience benefits from this model because anyone from age 8 upward immediately understands "move away from the falling things." There is no tutorial needed.

---

## Vue Concepts Used

| Feature | Vue API |
|---|---|
| Reactive HUD (score, health, timer) | `ref()`, `reactive()` |
| Game loop management | `setInterval`, `onUnmounted` |
| Difficulty scaling | `watch(score)` triggers `clearInterval` + respawn |
| Random hazard generation | `Math.random()` |
| Game-over overlay | `v-if="isGameOver"` |
| Restart resets all state | `emit('restart')` → App.vue state reset |
| SASS styling | `<style lang="scss">`, `$variables`, `@mixin`, nesting |

## Component Architecture

```
App.vue              ← game state, loop, input handling
├── GameHUD.vue      ← score, health bar, timer (props-driven)
├── GameBoard.vue    ← SVG render area, player SVG character, hazards
└── GameOver.vue     ← overlay on health = 0, emits restart/menu
```

## Bonus Feature

**SVG Character** — the player character is drawn entirely with SVG primitives (rect, circle, polygon, line) inline in the Vue template. No external sprite assets needed.

**High-score tracker** — stored in Vue `ref()` state, persists across restarts within the same session.

**Difficulty toggle** — Easy / Normal / Hard on the start screen adjusts spawn interval, hazard speed, and starting health.

---

## Challenge & Solution

**Challenge:** Difficulty scaling using `watch()` required stopping and restarting `setInterval` at runtime. Simply recalculating a variable wasn't enough — the old interval kept running at the old rate alongside the new one, doubling spawn speed unexpectedly.

**Solution:** I wrapped `setInterval` into a `scheduleSpawn()` function that always calls `clearInterval(spawnTimer)` first. The `watch(score)` callback fires every 10 points, clears the old timer, and calls `scheduleSpawn()` which recalculates `currentSpawnInterval()` based on current score. This ensures exactly one spawn timer runs at any time.

---

## Setup & Run

```bash
npm install
npm run dev       # dev server on localhost:5173
npm run build     # outputs to dist/
```

## Deploy (Netlify)

- Build command: `npm run build`
- Publish directory: `dist`
