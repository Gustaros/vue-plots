<template>
  <div class="circular-progress-bar" :style="{ width: `${size}px`, height: `${size}px` }">
    <svg :viewBox="`0 0 ${size} ${size}`" class="progress-svg">
      <!-- Фоновая окружность -->
      <circle
        :cx="center"
        :cy="center"
        :r="radius"
        :stroke-width="strokeWidth"
        class="progress-background"
      />
      <!-- Окружность прогресса -->
      <circle
        :cx="center"
        :cy="center"
        :r="radius"
        :stroke-width="strokeWidth"
        :stroke-dasharray="circumference"
        :stroke-dashoffset="strokeDashoffset"
        :stroke="progressColor"
        class="progress-foreground"
        transform-origin="center"
      />
    </svg>
    <div class="progress-content">
      <transition name="fade" mode="out-in">
        <!-- Статус: В процессе -->
        <div
          v-if="status === 'in-progress'"
          class="progress-text"
          :style="{ fontSize: `${size / 4.5}px` }"
        >
          {{ Math.round(progress) }}%
        </div>
        <!-- Статус: Успех -->
        <svg
          v-else-if="status === 'success'"
          :width="iconSize"
          :height="iconSize"
          viewBox="0 0 24 24"
          class="progress-icon"
        >
          <path fill="currentColor" d="M9 16.17L4.83 12l-1.42 1.41L9 19 21 7l-1.41-1.41L9 16.17z" />
        </svg>
        <!-- Статус: Предупреждение -->
        <svg
          v-else-if="status === 'warning'"
          :width="iconSize"
          :height="iconSize"
          viewBox="0 0 24 24"
          class="progress-icon"
        >
          <path fill="currentColor" d="M1 21h22L12 2 1 21zm12-3h-2v-2h2v2zm0-4h-2V7h2v7z" />
        </svg>
        <!-- Статус: Ошибка -->
        <svg
          v-else-if="status === 'error'"
          :width="iconSize"
          :height="iconSize"
          viewBox="0 0 24 24"
          class="progress-icon"
        >
          <path
            fill="currentColor"
            d="M19 6.41L17.59 5 12 10.59 6.41 5 5 6.41 10.59 12 5 17.59 6.41 19 12 13.41 17.59 19 19 17.59 13.41 12 19 6.41z"
          />
        </svg>
      </transition>
    </div>
  </div>
</template>

<script setup>
import { computed } from 'vue'

// Определяем входные параметры (props) компонента
const props = defineProps({
  size: {
    type: Number,
    default: 150,
  },
  strokeWidth: {
    type: Number,
    default: 12,
  },
  progress: {
    type: Number,
    required: true,
    validator: (value) => value >= 0 && value <= 100,
  },
  status: {
    type: String,
    default: 'in-progress', // 'in-progress', 'success', 'warning', 'error'
    validator: (value) => ['in-progress', 'success', 'warning', 'error'].includes(value),
  },
  successColor: {
    type: String,
    default: '#28a745',
  },
  warningColor: {
    type: String,
    default: '#ffc107',
  },
  errorColor: {
    type: String,
    default: '#dc3545',
  },
})

// Вычисляемые свойства для отрисовки SVG
const center = computed(() => props.size / 2)
const radius = computed(() => (props.size - props.strokeWidth) / 2)
const circumference = computed(() => 2 * Math.PI * radius.value)
const iconSize = computed(() => props.size / 2.5)

// Главная логика анимации: вычисляем смещение штриха
const strokeDashoffset = computed(() => {
  // Для статусов success/warning/error заполнение может быть неполным,
  // чтобы соответствовать иконке. Например, для ошибки можно показать 75%.
  const progressValue = props.status === 'success' ? 100 : props.progress
  return circumference.value * (1 - progressValue / 100)
})

// Логика вычисления цвета в зависимости от статуса и прогресса
const progressColor = computed(() => {
  switch (props.status) {
    case 'success':
      return props.successColor
    case 'warning':
      return props.warningColor
    case 'error':
      return props.errorColor
    case 'in-progress':
    default: // Плавный переход от красного (0%) к желтому (50%) и зеленому (100%)
    {
      const p = props.progress / 100
      let r, g
      if (p <= 0.5) {
        // от красного (255,0,0) к желтому (255,255,0)
        r = 255
        g = Math.round(255 * (p * 2))
      } else {
        // от желтого (255,255,0) к зеленому (0,255,0)
        r = Math.round(255 * (1 - (p - 0.5) * 2))
        g = 255
      }
      return `rgb(${r}, ${g}, 0)`
    }
  }
})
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
  transform: rotate(-90deg); /* Начинаем прогресс с 12 часов */
}

.progress-background {
  fill: none;
  stroke: #e6e6e6;
}

.progress-foreground {
  fill: none;
  stroke-linecap: round; /* Скругляем концы линии */
  transition:
    stroke-dashoffset 0.5s ease-out,
    stroke 0.5s ease;
}

.progress-content {
  position: relative;
  color: #333;
  font-family:
    -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
  display: flex;
  justify-content: center;
  align-items: center;
}

.progress-icon {
  color: var(--icon-color);
  transition: color 0.5s ease;
}

.progress-text {
  font-weight: 500;
}

/* Стили для иконок, цвет берется от родительского .progress-foreground */
.circular-progress-bar svg .progress-icon {
  color: v-bind(progressColor);
}

/* Анимация появления/исчезновения контента */
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.3s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
</style>
