<template>
  <div class="circular-progress-bar" :style="wrapperStyle">
    <svg :viewBox="svgViewBox" class="progress-svg">
      <!-- Рендерим ПОЛНЫЙ КРУГ -->
      <g v-if="type === 'full'">
        <circle
          :cx="center"
          :cy="center"
          :r="radius"
          :stroke-width="strokeWidth"
          class="progress-background"
        />
        <circle
          :cx="center"
          :cy="center"
          :r="radius"
          :stroke-width="strokeWidth"
          :stroke-dasharray="fullCircleCircumference"
          :stroke-dashoffset="fullCircleDashoffset"
          :stroke="progressColor"
          class="progress-foreground"
          transform-origin="center"
          transform="rotate(-90)"
        />
      </g>
      <!-- Рендерим DASHBOARD (дуга ~270°) -->
      <g v-else>
        <!-- ИСПРАВЛЕНИЕ: добавлен stroke-linecap="round" -->
        <path
          :d="dashboardPathDescription"
          :stroke-width="strokeWidth"
          class="progress-background"
          stroke-linecap="round"
        />
        <path
          :d="dashboardPathDescription"
          :stroke-width="strokeWidth"
          :stroke-dasharray="dashboardCircumference"
          :stroke-dashoffset="dashboardDashoffset"
          :stroke="progressColor"
          class="progress-foreground"
          stroke-linecap="round"
        />
      </g>
    </svg>
    <div class="progress-content" :style="contentStyle">
      <transition name="fade" mode="out-in">
        <div
          v-if="status === 'in-progress'"
          class="progress-text"
          :style="{ fontSize: textFontSize }"
        >
          {{ Math.round(progress) }}%
        </div>
        <!-- ... иконки статусов ... -->
        <svg
          v-else-if="status === 'success'"
          :width="iconSize"
          :height="iconSize"
          viewBox="0 0 24 24"
          class="progress-icon"
        >
          <path d="M9 16.17L4.83 12l-1.42 1.41L9 19 21 7l-1.41-1.41L9 16.17z" fill="currentColor" />
        </svg>
        <svg
          v-else-if="status === 'warning'"
          :width="iconSize"
          :height="iconSize"
          viewBox="0 0 24 24"
          class="progress-icon"
        >
          <path d="M1 21h22L12 2 1 21zm12-3h-2v-2h2v2zm0-4h-2V7h2v7z" fill="currentColor" />
        </svg>
        <svg
          v-else-if="status === 'error'"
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

// --- Props остались без изменений ---
const props = defineProps({
  size: { type: Number, default: 150 },
  strokeWidth: { type: Number, default: 12 },
  progress: { type: Number, required: true, validator: (v) => v >= 0 && v <= 100 },
  status: {
    type: String,
    default: 'in-progress',
    validator: (v) => ['in-progress', 'success', 'warning', 'error'].includes(v),
  },
  type: { type: String, default: 'full', validator: (v) => ['full', 'dashboard'].includes(v) },
  successColor: { type: String, default: '#28a745' },
  warningColor: { type: String, default: '#ffc107' },
  errorColor: { type: String, default: '#dc3545' },
  dashboardColor: { type: String, default: '#007bff' },
})

// --- Вся логика в <script> осталась без изменений ---
const center = computed(() => props.size / 2)
const radius = computed(() => (props.size - props.strokeWidth) / 2)

const fullCircleCircumference = computed(() => 2 * Math.PI * radius.value)
const fullCircleDashoffset = computed(
  () => fullCircleCircumference.value * (1 - props.progress / 100),
)

const dashboardAngle = 270
const dashboardStartAngle = (360 - dashboardAngle) / 2
const dashboardEndAngle = dashboardStartAngle + dashboardAngle

const polarToCartesian = (angle) => {
  const angleInRadians = ((angle - 90) * Math.PI) / 180.0
  const x = center.value + radius.value * Math.cos(angleInRadians)
  const y = center.value + radius.value * Math.sin(angleInRadians)
  return { x, y }
}

const startCoords = polarToCartesian(dashboardEndAngle)
const endCoords = polarToCartesian(dashboardStartAngle)
const largeArcFlag = dashboardAngle <= 180 ? '0' : '1'

const dashboardPathDescription = computed(
  () =>
    `M ${startCoords.x} ${startCoords.y} A ${radius.value} ${radius.value} 0 ${largeArcFlag} 0 ${endCoords.x} ${endCoords.y}`,
)

const dashboardCircumference = computed(
  () => fullCircleCircumference.value * (dashboardAngle / 360),
)
const dashboardDashoffset = computed(
  () => dashboardCircumference.value * (1 - props.progress / 100),
)

const progressValue = computed(() => (props.status === 'success' ? 100 : props.progress))

const progressColor = computed(() => {
  switch (props.status) {
    case 'success':
      return props.successColor
    case 'warning':
      return props.warningColor
    case 'error':
      return props.errorColor
    case 'in-progress':
    default: {
      if (props.type === 'dashboard') {
        return props.dashboardColor
      }
      const p = progressValue.value / 100
      const r = p <= 0.5 ? 255 : Math.round(255 * (1 - (p - 0.5) * 2))
      const g = p <= 0.5 ? Math.round(255 * (p * 2)) : 255
      return `rgb(${r}, ${g}, 0)`
    }
  }
})

const wrapperStyle = computed(() => ({
  width: `${props.size}px`,
  height: `${props.size}px`,
}))
const svgViewBox = computed(() => `0 0 ${props.size} ${props.size}`)
const contentStyle = computed(() => ({
  transform: props.type === 'dashboard' ? `translateY(${props.size * 0.15}px)` : 'translateY(0)',
}))
const iconSize = computed(() => props.size / (props.type === 'dashboard' ? 3.5 : 2.5))
const textFontSize = computed(() => `${props.size / (props.type === 'dashboard' ? 4.5 : 4)}px`)
</script>

<style scoped>
/* CSS остался без изменений, но дублирую на всякий случай */
.circular-progress-bar {
  position: relative;
  display: flex;
  justify-content: center;
  align-items: center;
  transition: all 0.4s ease-out;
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
  /* stroke-linecap теперь задан в шаблоне, но можно оставить и здесь как fallback */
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
  color: #333;
  font-family:
    -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
  display: flex;
  justify-content: center;
  align-items: center;
  transition: transform 0.4s ease-out;
}
.progress-icon {
  color: v-bind(progressColor);
  transition: color 0.5s ease;
}
.progress-text {
  font-weight: 500;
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
