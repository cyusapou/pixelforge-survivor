<template>
  <div class="app" :class="{ 'game-active': !isGameOver && gameStarted }">
    <div class="scanlines" />
    <div class="noise" />

    <!-- Start screen -->
    <div v-if="!gameStarted" class="start-screen">
      <div class="start-inner">
        <div class="logo-text">PIXEL<span>SURVIVOR</span></div>
        <p class="tagline">How long can you last?</p>
        <div class="controls-hint">
          <span>← → to move</span>
          <span>Dodge the hazards</span>
          <span>Survive as long as possible</span>
        </div>
        <button class="btn-start" @click="startGame">START GAME</button>
        <div class="difficulty-row">
          <span class="diff-label">DIFFICULTY</span>
          <button
            v-for="d in difficulties"
            :key="d.key"
            class="btn-diff"
            :class="{ active: selectedDifficulty === d.key }"
            @click="selectedDifficulty = d.key"
          >{{ d.label }}</button>
        </div>
      </div>
    </div>

    <!-- Game -->
    <template v-else>
      <GameHUD
        :score="score"
        :health="health"
        :elapsed="elapsed"
        :highScore="highScore"
        :difficulty="selectedDifficulty"
      />
      <GameBoard
        :hazards="hazards"
        :playerX="playerX"
        :playerY="playerY"
        :isGameOver="isGameOver"
        :flashHit="flashHit"
        @move="handleMove"
      />
      <GameOver
        v-if="isGameOver"
        :score="score"
        :highScore="highScore"
        :elapsed="elapsed"
        @restart="restartGame"
        @menu="goToMenu"
      />
    </template>
  </div>
</template>

<script setup>
import { ref, reactive, computed, watch, onMounted, onUnmounted } from 'vue'
import GameHUD from './components/GameHUD.vue'
import GameBoard from './components/GameBoard.vue'
import GameOver from './components/GameOver.vue'

// ─── Constants ───────────────────────────────────────────────────────────────
const BOARD_W = 600
const BOARD_H = 500
const PLAYER_SIZE = 32
const HAZARD_SIZE = 20
const PLAYER_SPEED = 18

const DIFF_CONFIG = {
  easy:   { spawnInterval: 1400, speedBase: 2.0, healthStart: 100 },
  normal: { spawnInterval: 900,  speedBase: 3.2, healthStart: 100 },
  hard:   { spawnInterval: 550,  speedBase: 5.0, healthStart: 75  },
}

const difficulties = [
  { key: 'easy',   label: 'EASY' },
  { key: 'normal', label: 'NORMAL' },
  { key: 'hard',   label: 'HARD' },
]

// ─── State ────────────────────────────────────────────────────────────────────
const gameStarted       = ref(false)
const isGameOver        = ref(false)
const selectedDifficulty = ref('normal')
const score             = ref(0)
const health            = ref(100)
const elapsed           = ref(0)
const highScore         = ref(0)
const flashHit          = ref(false)

const playerX = ref(BOARD_W / 2 - PLAYER_SIZE / 2)
const playerY = ref(BOARD_H - PLAYER_SIZE - 16)
const hazards = ref([])

// Keys held
const keys = reactive({ left: false, right: false, up: false, down: false })

// Timers
let scoreTimer   = null
let spawnTimer   = null
let moveTimer    = null
let elapsedTimer = null
let flashTimeout = null

// ─── Computed ─────────────────────────────────────────────────────────────────
const config = computed(() => DIFF_CONFIG[selectedDifficulty.value])

// ─── Game control ─────────────────────────────────────────────────────────────
function startGame() {
  health.value   = config.value.healthStart
  score.value    = 0
  elapsed.value  = 0
  isGameOver.value = false
  hazards.value  = []
  playerX.value  = BOARD_W / 2 - PLAYER_SIZE / 2
  playerY.value  = BOARD_H - PLAYER_SIZE - 16
  gameStarted.value = true
  startLoop()
}

function restartGame() {
  clearAllTimers()
  startGame()
}

function goToMenu() {
  clearAllTimers()
  gameStarted.value = false
  isGameOver.value  = false
}

function startLoop() {
  // Score + hazard move + collision: 60fps-ish
  moveTimer = setInterval(gameTick, 16)

  // Score increment every second
  scoreTimer = setInterval(() => {
    if (!isGameOver.value) score.value++
  }, 1000)

  // Elapsed timer
  elapsedTimer = setInterval(() => {
    if (!isGameOver.value) elapsed.value++
  }, 1000)

  // Spawn hazards
  scheduleSpawn()
}

function clearAllTimers() {
  clearInterval(moveTimer)
  clearInterval(scoreTimer)
  clearInterval(spawnTimer)
  clearInterval(elapsedTimer)
  clearTimeout(flashTimeout)
}

// ─── Difficulty scaling via watch ─────────────────────────────────────────────
watch(score, (s) => {
  if (s > 0 && s % 10 === 0 && !isGameOver.value) {
    // Reschedule spawn faster every 10 pts
    clearInterval(spawnTimer)
    scheduleSpawn()
  }
})

function currentSpawnInterval() {
  const reduction = Math.floor(score.value / 10) * 80
  return Math.max(250, config.value.spawnInterval - reduction)
}

function scheduleSpawn() {
  spawnTimer = setInterval(spawnHazard, currentSpawnInterval())
}

// ─── Game tick: move player + hazards + collision ────────────────────────────
function gameTick() {
  if (isGameOver.value) return

  // Move player
  const speed = PLAYER_SPEED
  if (keys.left)  playerX.value = Math.max(0, playerX.value - speed)
  if (keys.right) playerX.value = Math.min(BOARD_W - PLAYER_SIZE, playerX.value + speed)
  if (keys.up)    playerY.value = Math.max(0, playerY.value - speed)
  if (keys.down)  playerY.value = Math.min(BOARD_H - PLAYER_SIZE, playerY.value + speed)

  // Move hazards down
  const currentSpeed = config.value.speedBase + Math.floor(score.value / 10) * 0.5
  hazards.value = hazards.value
    .map(h => ({ ...h, y: h.y + currentSpeed + h.speedBonus }))
    .filter(h => h.y < BOARD_H + 40)

  // Collision detection
  for (const h of hazards.value) {
    if (
      playerX.value < h.x + HAZARD_SIZE &&
      playerX.value + PLAYER_SIZE > h.x &&
      playerY.value < h.y + HAZARD_SIZE &&
      playerY.value + PLAYER_SIZE > h.y &&
      !h.hit
    ) {
      h.hit = true
      takeDamage(h.damage)
    }
  }
}

function takeDamage(dmg) {
  health.value = Math.max(0, health.value - dmg)
  flashHit.value = true
  clearTimeout(flashTimeout)
  flashTimeout = setTimeout(() => { flashHit.value = false }, 200)

  if (health.value <= 0) {
    endGame()
  }
}

function endGame() {
  isGameOver.value = true
  clearAllTimers()
  if (score.value > highScore.value) highScore.value = score.value
}

// ─── Hazard spawn ─────────────────────────────────────────────────────────────
const HAZARD_TYPES = [
  { color: '#ff3a3a', shape: 'diamond', damage: 20, label: '◆' },
  { color: '#ff9f1c', shape: 'circle',  damage: 15, label: '●' },
  { color: '#c77dff', shape: 'square',  damage: 10, label: '■' },
  { color: '#00f5d4', shape: 'spike',   damage: 25, label: '▲' },
]

function spawnHazard() {
  if (isGameOver.value) return
  const type = HAZARD_TYPES[Math.floor(Math.random() * HAZARD_TYPES.length)]
  // Sometimes spawn 2 at once at high score
  const count = score.value > 30 && Math.random() < 0.35 ? 2 : 1
  for (let i = 0; i < count; i++) {
    hazards.value.push({
      id: Date.now() + Math.random(),
      x: Math.random() * (BOARD_W - HAZARD_SIZE),
      y: -HAZARD_SIZE - (i * 40),
      speedBonus: Math.random() * 1.5,
      hit: false,
      ...type,
    })
  }
}

// ─── Input handling ───────────────────────────────────────────────────────────
function onKeyDown(e) {
  if (e.key === 'ArrowLeft'  || e.key === 'a') keys.left  = true
  if (e.key === 'ArrowRight' || e.key === 'd') keys.right = true
  if (e.key === 'ArrowUp'    || e.key === 'w') keys.up    = true
  if (e.key === 'ArrowDown'  || e.key === 's') keys.down  = true
}
function onKeyUp(e) {
  if (e.key === 'ArrowLeft'  || e.key === 'a') keys.left  = false
  if (e.key === 'ArrowRight' || e.key === 'd') keys.right = false
  if (e.key === 'ArrowUp'    || e.key === 'w') keys.up    = false
  if (e.key === 'ArrowDown'  || e.key === 's') keys.down  = false
}

// Mobile / touch move from GameBoard
function handleMove(dir) {
  if (dir === 'left')  playerX.value = Math.max(0, playerX.value - PLAYER_SPEED * 2)
  if (dir === 'right') playerX.value = Math.min(BOARD_W - PLAYER_SIZE, playerX.value + PLAYER_SPEED * 2)
}

onMounted(() => {
  window.addEventListener('keydown', onKeyDown)
  window.addEventListener('keyup', onKeyUp)
})
onUnmounted(() => {
  window.removeEventListener('keydown', onKeyDown)
  window.removeEventListener('keyup', onKeyUp)
  clearAllTimers()
})
</script>

<style lang="scss">
@use './assets/main.scss';
</style>
