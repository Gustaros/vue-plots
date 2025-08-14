<template>
  <div class="circular-progress-bar" :style="wrapperStyle">
    <svg :viewBox="svgViewBox" class="progress-svg">
      <!-- Рендерим ПОЛНЫЙ КРУГ -->
      <g v-if="type === 'full'">
        <circle
          :cx="center"
          :cy="center"
          :r="radius"
          :stroke-width="actualStrokeWidth"
          class="progress-background"
        />
        <circle
          :cx="center"
          :cy="center"
          :r="radius"
          :stroke-width="actualStrokeWidth"
          :stroke-dasharray="fullCircleCircumference"
          :stroke-dashoffset="fullCircleDashoffset"
          :stroke="progressColor"
          class="progress-foreground"
          transform-origin="center"
          transform="rotate(-90)"
        />
      </g>
      <!-- Рендерим DASHBOARD (пробел снизу) -->
      <g v-else>
        <path
          :d="dashboardPathDescription"
          :stroke-width="actualStrokeWidth"
          class="progress-background"
          stroke-linecap="round"
        />
        <path
          :d="dashboardPathDescription"
          :stroke-width="actualStrokeWidth"
          :stroke-dasharray="dashboardCircumference"
          :stroke-dashoffset="dashboardDashoffset"
          :stroke="progressColor"
          class="progress-foreground"
          stroke-linecap="round"
        />
      </g>
    </svg>
    <div class="progress-content">
      <transition name="fade" mode="out-in">
        <div
          v-if="effectiveStatus === 'in-progress'"
          class="progress-text"
          :style="{ fontSize: textFontSize }"
        >
          {{ Math.round(progress) }}%
        </div>
        <!-- Иконки статусов -->
        <svg
          v-else-if="effectiveStatus === 'success'"
          :width="iconSize"
          :height="iconSize"
          viewBox="0 0 24 24"
          class="progress-icon"
        >
          <path d="M9 16.17L4.83 12l-1.42 1.41L9 19 21 7l-1.41-1.41L9 16.17z" fill="currentColor" />
        </svg>
        <svg
          v-else-if="effectiveStatus === 'warning'"
          :width="iconSize"
          :height="iconSize"
          viewBox="0 0 24 24"
          class="progress-icon"
        >
          <path d="M1 21h22L12 2 1 21zm12-3h-2v-2h2v2zm0-4h-2V7h2v7z" fill="currentColor" />
        </svg>
        <svg
          v-else-if="effectiveStatus === 'error'"
          :width="iconSize"
          :height="iconSize"
          viewBox="0 0 24 24"
          class="progress-icon"
        >
          <path
            d="M19 6.41L17.59 5 12 10.59 6.41 5 5 6.41 10.59 12 5 17.59 6.41 19 12 13.41 17.59 19 19 17.59 13.41 12 19 6.41z"
            fill="currentColor"
          />
        </svg>
      </transition>
    </div>
  </div>
</template>

<script setup>
import { computed } from 'vue'

const props = defineProps({
  size: { type: Number, default: 150 },
  strokeWidth: { type: Number, default: 10 }, // Сделал тоньше по умолчанию
  progress: { type: Number, required: true, validator: (v) => v >= 0 && v <= 100 },
  status: {
    type: String,
    default: 'in-progress',
    validator: (v) => ['in-progress', 'success', 'warning', 'error'].includes(v),
  },
  type: { type: String, default: 'full', validator: (v) => ['full', 'dashboard'].includes(v) },
  successColor: { type: String, default: '#1e7a2e' },
  warningColor: { type: String, default: '#ffc107' },
  errorColor: { type: String, default: '#dc3545' },
  midColor: { type: String, default: '#007bff' }, // intermediate color (blue)
  textScale: { type: Number, default: 0.8 }, // scale for progress text (1 = default, <1 smaller)
})

const center = computed(() => props.size / 2)
// keep visual proportions relative to a base size (main example uses 220)
const BASE_SIZE = 220
const actualStrokeWidth = computed(() => (props.strokeWidth * props.size) / BASE_SIZE)
const radius = computed(() => (props.size - actualStrokeWidth.value) / 2)

// --- Логика для FULL CIRCLE ---
const fullCircleCircumference = computed(() => 2 * Math.PI * radius.value)
const fullCircleDashoffset = computed(
  () => fullCircleCircumference.value * (1 - props.progress / 100),
)

// --- Логика для DASHBOARD (дуга ~270°, пробел снизу) ---
const polarToCartesian = (angle) => {
  // correct conversion: use (angle - 90) so 0° is at 12 o'clock (top) and angles increase clockwise
  const angleInRadians = ((angle - 90) * Math.PI) / 180.0
  const x = center.value + radius.value * Math.cos(angleInRadians)
  const y = center.value + radius.value * Math.sin(angleInRadians)
  return { x, y }
}

const startAngle = -135 // Начало дуги (левый нижний угол)
const endAngle = 135 // Конец дуги (правый нижний угол)

// make start/end coordinates reactive so they update when size/strokeWidth change
const startCoords = computed(() => polarToCartesian(startAngle))
const endCoords = computed(() => polarToCartesian(endAngle))
// ensure largeArcFlag uses absolute angular difference
const largeArcFlag = computed(() => (Math.abs(endAngle - startAngle) <= 180 ? '0' : '1'))

const dashboardPathDescription = computed(
  () =>
    `M ${startCoords.value.x} ${startCoords.value.y} A ${radius.value} ${radius.value} 0 ${largeArcFlag.value} 1 ${endCoords.value.x} ${endCoords.value.y}`,
)

const dashboardCircumference = computed(
  () => fullCircleCircumference.value * (Math.abs(endAngle - startAngle) / 360),
)
const dashboardDashoffset = computed(
  () => dashboardCircumference.value * (1 - props.progress / 100),
)

// --- Общие вычисляемые свойства ---
// effectiveStatus: автоматически становится 'success', когда прогресс достиг 100%
const effectiveStatus = computed(() => {
  if (props.status === 'success') return 'success'
  if (props.progress === 100) return 'success'
  return props.status
})

const progressValue = computed(() => (effectiveStatus.value === 'success' ? 100 : props.progress))

// helper: convert hex to rgb
const hexToRgb = (hex) => {
  let h = hex.replace('#', '')
  if (h.length === 3)
    h = h
      .split('')
      .map((c) => c + c)
      .join('')
  const int = parseInt(h, 16)
  return { r: (int >> 16) & 255, g: (int >> 8) & 255, b: int & 255 }
}
const lerp = (a, b, t) => Math.round(a + (b - a) * t)

const progressColor = computed(() => {
  // use effectiveStatus for explicit statuses
  if (effectiveStatus.value === 'success') return props.successColor
  if (effectiveStatus.value === 'warning') return props.warningColor
  if (effectiveStatus.value === 'error') return props.errorColor

  // in-progress: two-stage interpolation
  const p = Math.min(Math.max(progressValue.value / 100, 0), 1)
  const mid = hexToRgb(props.midColor)
  const target = hexToRgb(props.successColor)

  if (p <= 0.5) {
    const t = p * 2
    const r = lerp(255, mid.r, t)
    const g = lerp(0, mid.g, t)
    const b = lerp(0, mid.b, t)
    return `rgb(${r}, ${g}, ${b})`
  }

  const t = (p - 0.5) * 2
  const r = lerp(mid.r, target.r, t)
  const g = lerp(mid.g, target.g, t)
  const b = lerp(mid.b, target.b, t)
  return `rgb(${r}, ${g}, ${b})`
})

const wrapperStyle = computed(() => ({ width: `${props.size}px`, height: `${props.size}px` }))
const svgViewBox = computed(() => `0 0 ${props.size} ${props.size}`)
// size-proportional measurements: base on radius so smaller components scale visually
const iconSize = computed(() => Math.round(radius.value * 0.6))
const textFontSize = computed(() => `${Math.round(radius.value * 0.35 * props.textScale)}px`)
</script>

<style scoped>
.circular-progress-bar {
  position: relative;
  display: flex;
  justify-content: center;
  align-items: center;
}
.progress-svg {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
}
.progress-background,
.progress-foreground {
  fill: none;
  stroke-linecap: round;
}
.progress-background {
  stroke: #e6e6e6;
}
.progress-foreground {
  transition:
    stroke-dashoffset 0.5s ease-out,
    stroke 0.5s ease;
}
.progress-content {
  position: relative;
  z-index: 1;
  display: flex;
  justify-content: center;
  align-items: center;
}
.progress-text {
  font-family:
    -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
  font-weight: 600;
  color: #888888; /* Постоянный серый цвет текста */
}
.progress-icon {
  color: v-bind(progressColor);
  transition: color 0.5s ease;
}
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.3s ease;
}
.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
</style>
