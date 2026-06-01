<template>
  <div class="board-wrapper" :class="{ 'flash-red': flashHit }">
    <svg
      class="game-board"
      :viewBox="`0 0 600 500`"
      xmlns="http://www.w3.org/2000/svg"
      @click="onBoardClick"
      ref="boardRef"
    >
      <!-- Background grid -->
      <defs>
        <pattern id="grid" width="40" height="40" patternUnits="userSpaceOnUse">
          <path d="M 40 0 L 0 0 0 40" fill="none" stroke="rgba(0,245,212,0.06)" stroke-width="1"/>
        </pattern>
        <!-- Glow filter for player -->
        <filter id="glow">
          <feGaussianBlur stdDeviation="3" result="coloredBlur"/>
          <feMerge>
            <feMergeNode in="coloredBlur"/>
            <feMergeNode in="SourceGraphic"/>
          </feMerge>
        </filter>
        <!-- Hazard glow -->
        <filter id="hazard-glow">
          <feGaussianBlur stdDeviation="2" result="coloredBlur"/>
          <feMerge>
            <feMergeNode in="coloredBlur"/>
            <feMergeNode in="SourceGraphic"/>
          </feMerge>
        </filter>
      </defs>

      <rect width="600" height="500" fill="url(#grid)" />

      <!-- Ground line -->
      <line x1="0" y1="490" x2="600" y2="490" stroke="rgba(0,245,212,0.3)" stroke-width="2"/>

      <!-- Hazards -->
      <g v-for="h in hazards" :key="h.id" :transform="`translate(${h.x}, ${h.y})`" filter="url(#hazard-glow)">
        <!-- Diamond -->
        <polygon
          v-if="h.shape === 'diamond'"
          :points="`${HSIZE/2},0 ${HSIZE},${HSIZE/2} ${HSIZE/2},${HSIZE} 0,${HSIZE/2}`"
          :fill="h.color"
          opacity="0.9"
        />
        <!-- Circle -->
        <circle
          v-else-if="h.shape === 'circle'"
          :cx="HSIZE/2" :cy="HSIZE/2" :r="HSIZE/2"
          :fill="h.color"
          opacity="0.9"
        />
        <!-- Square -->
        <rect
          v-else-if="h.shape === 'square'"
          :width="HSIZE" :height="HSIZE"
          :fill="h.color"
          opacity="0.9"
          rx="2"
        />
        <!-- Spike/triangle -->
        <polygon
          v-else-if="h.shape === 'spike'"
          :points="`${HSIZE/2},0 ${HSIZE},${HSIZE} 0,${HSIZE}`"
          :fill="h.color"
          opacity="0.9"
        />
        <!-- Damage indicator -->
        <text
          :x="HSIZE/2" :y="-3"
          text-anchor="middle"
          font-size="8"
          :fill="h.color"
          opacity="0.7"
          font-family="'Share Tech Mono', monospace"
        >-{{ h.damage }}</text>
      </g>

      <!-- PLAYER: SVG character (bonus requirement) -->
      <g :transform="`translate(${playerX}, ${playerY})`" filter="url(#glow)">
        <!-- Shadow -->
        <ellipse cx="16" cy="33" rx="12" ry="3" fill="rgba(0,245,212,0.2)" />
        <!-- Body -->
        <rect x="7" y="14" width="18" height="16" rx="3" fill="#00f5d4" />
        <!-- Suit lines -->
        <line x1="16" y1="14" x2="16" y2="30" stroke="rgba(0,0,0,0.3)" stroke-width="1"/>
        <line x1="7" y1="20" x2="25" y2="20" stroke="rgba(0,0,0,0.2)" stroke-width="1"/>
        <!-- Arms -->
        <rect x="2"  y="15" width="6"  height="10" rx="3" fill="#00c2a8" />
        <rect x="24" y="15" width="6"  height="10" rx="3" fill="#00c2a8" />
        <!-- Legs -->
        <rect x="8"  y="28" width="7" height="8" rx="2" fill="#00c2a8" />
        <rect x="17" y="28" width="7" height="8" rx="2" fill="#00c2a8" />
        <!-- Head -->
        <rect x="8"  y="2"  width="16" height="14" rx="5" fill="#00f5d4" />
        <!-- Visor -->
        <rect x="10" y="5"  width="12" height="7"  rx="3" fill="rgba(0,20,40,0.85)" />
        <!-- Visor glow dots (eyes) -->
        <circle cx="13" cy="8" r="1.5" fill="#00f5d4" />
        <circle cx="19" cy="8" r="1.5" fill="#00f5d4" />
        <!-- Antenna -->
        <line x1="16" y1="2" x2="16" y2="-4" stroke="#00f5d4" stroke-width="1.5"/>
        <circle cx="16" cy="-5" r="2" fill="#ff3a3a" />
      </g>

      <!-- Mobile tap zones (visible on touch) -->
      <g class="tap-zones" opacity="0.15">
        <rect x="0" y="0" width="300" height="500" fill="#ffffff" rx="0" @click.stop="$emit('move', 'left')" />
        <rect x="300" y="0" width="300" height="500" fill="#ffffff" rx="0" @click.stop="$emit('move', 'right')" />
        <text x="120" y="460" fill="white" font-size="20" font-family="monospace">← TAP</text>
        <text x="390" y="460" fill="white" font-size="20" font-family="monospace">TAP →</text>
      </g>
    </svg>
  </div>
</template>

<script setup>
const HSIZE = 20

defineProps({
  hazards:    { type: Array,   default: () => [] },
  playerX:    { type: Number,  default: 284 },
  playerY:    { type: Number,  default: 452 },
  isGameOver: { type: Boolean, default: false },
  flashHit:   { type: Boolean, default: false },
})

defineEmits(['move'])
</script>

<style lang="scss">
@use '../assets/board.scss';
</style>
