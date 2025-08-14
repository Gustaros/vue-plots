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
      <!-- Рендерим DASHBOARD (пробел снизу) -->
      <g v-else>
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
    <div class="progress-content">
      <transition name="fade" mode="out-in">
        <div
          v-if="status === 'in-progress'"
          class="progress-text"
          :style="{ fontSize: textFontSize }"
        >
          {{ Math.round(progress) }}%
        </div>
        <!-- Иконки статусов -->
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
  successColor: { type: String, default: '#28a745' },
  warningColor: { type: String, default: '#ffc107' },
  errorColor: { type: String, default: '#dc3545' },
  textScale: { type: Number, default: 0.8 }, // scale for progress text (1 = default, <1 smaller)
})

const center = computed(() => props.size / 2)
const radius = computed(() => (props.size - props.strokeWidth) / 2)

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
      // Градиент от красного к зеленому для ВСЕХ типов
      const p = progressValue.value / 100
      const r = p <= 0.5 ? 255 : Math.round(255 * (1 - (p - 0.5) * 2))
      const g = p <= 0.5 ? Math.round(255 * (p * 2)) : 255
      return `rgb(${r}, ${g}, 0)`
    }
  }
})

const wrapperStyle = computed(() => ({ width: `${props.size}px`, height: `${props.size}px` }))
const svgViewBox = computed(() => `0 0 ${props.size} ${props.size}`)
const iconSize = computed(() => props.size / 3)
const textFontSize = computed(() => `${(props.size / 5.5) * props.textScale}px`) // Использует масштаб текста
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
