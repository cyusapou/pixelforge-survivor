<template>
  <div class="game-over-overlay">
    <div class="game-over-box">
      <div class="go-title">GAME OVER</div>

      <div class="go-stats">
        <div class="stat-row">
          <span class="stat-label">FINAL SCORE</span>
          <span class="stat-val primary">{{ score }}</span>
        </div>
        <div class="stat-row">
          <span class="stat-label">TIME SURVIVED</span>
          <span class="stat-val">{{ formattedTime }}</span>
        </div>
        <div class="stat-row" v-if="score >= highScore && score > 0">
          <span class="stat-label new-record">★ NEW HIGH SCORE</span>
          <span class="stat-val gold">{{ highScore }}</span>
        </div>
        <div class="stat-row" v-else>
          <span class="stat-label">BEST SCORE</span>
          <span class="stat-val">{{ highScore }}</span>
        </div>
      </div>

      <div class="go-actions">
        <button class="btn-restart" @click="$emit('restart')">▶ PLAY AGAIN</button>
        <button class="btn-menu"    @click="$emit('menu')">⌂ MAIN MENU</button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { computed } from 'vue'

const props = defineProps({
  score:     { type: Number, default: 0 },
  highScore: { type: Number, default: 0 },
  elapsed:   { type: Number, default: 0 },
})

defineEmits(['restart', 'menu'])

const formattedTime = computed(() => {
  const m = Math.floor(props.elapsed / 60).toString().padStart(2, '0')
  const s = (props.elapsed % 60).toString().padStart(2, '0')
  return `${m}:${s}`
})
</script>

<style lang="scss">
@use '../assets/gameover.scss';
</style>
