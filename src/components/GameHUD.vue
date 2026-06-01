<template>
  <div class="hud">
    <div class="hud-left">
      <div class="hud-label">SCORE</div>
      <div class="hud-value score-val">{{ score }}</div>
      <div class="hud-label small">BEST: {{ highScore }}</div>
    </div>

    <div class="hud-center">
      <div class="hud-label">HEALTH</div>
      <div class="health-bar-wrap">
        <div
          class="health-bar-fill"
          :style="{ width: health + '%' }"
          :class="healthClass"
        />
        <span class="health-text">{{ health }}</span>
      </div>
    </div>

    <div class="hud-right">
      <div class="hud-label">TIME</div>
      <div class="hud-value">{{ formattedTime }}</div>
      <div class="hud-label small diff-badge" :class="difficulty">{{ difficulty.toUpperCase() }}</div>
    </div>
  </div>
</template>

<script setup>
import { computed } from 'vue'

const props = defineProps({
  score:      { type: Number, default: 0 },
  health:     { type: Number, default: 100 },
  elapsed:    { type: Number, default: 0 },
  highScore:  { type: Number, default: 0 },
  difficulty: { type: String, default: 'normal' },
})

const formattedTime = computed(() => {
  const m = Math.floor(props.elapsed / 60).toString().padStart(2, '0')
  const s = (props.elapsed % 60).toString().padStart(2, '0')
  return `${m}:${s}`
})

const healthClass = computed(() => {
  if (props.health > 60) return 'green'
  if (props.health > 30) return 'yellow'
  return 'red'
})
</script>

<style lang="scss">
@use '../assets/hud.scss';
</style>
