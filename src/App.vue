<template>
  <div class="app">
    <nav class="nav">
      <div class="nav-brand">Vue Plots</div>
      <div class="nav-center">
        <button
          @click="currentPage = 'progress'"
          :class="{ active: currentPage === 'progress' }"
          class="nav-link"
        >
          {{ currentLang === 'en' ? 'Progress' : 'Прогресс' }}
        </button>
        <button
          @click="currentPage = 'pie'"
          :class="{ active: currentPage === 'pie' }"
          class="nav-link"
        >
          {{ currentLang === 'en' ? 'Charts' : 'Диаграммы' }}
        </button>
      </div>
      <div class="nav-actions">
        <button @click="toggleLanguage" class="lang-toggle">
          {{ currentLang === 'en' ? 'Русский' : 'English' }}
        </button>
      </div>
    </nav>

    <main class="main">
      <div v-if="currentPage === 'progress'" class="content">
        <div class="section">
          <div class="demo-area">
            <CircularProgressBar
              :progress="interactiveProgress"
              :status="interactiveStatus"
              :type="interactiveType"
              :size="220"
              :stroke-width="10"
            />
          </div>
          <div class="controls">
            <div class="control">
              <span class="control-label">{{ interactiveProgress }}%</span>
              <input
                type="range"
                min="0"
                max="100"
                v-model.number="interactiveProgress"
                class="slider"
              />
            </div>
            <div class="control-group">
              <div class="toggle-group">
                <button
                  @click="interactiveType = 'full'"
                  :class="{ active: interactiveType === 'full' }"
                  class="toggle"
                >
                  {{ t.full }}
                </button>
                <button
                  @click="interactiveType = 'dashboard'"
                  :class="{ active: interactiveType === 'dashboard' }"
                  class="toggle"
                >
                  {{ t.dash }}
                </button>
              </div>
              <div class="toggle-group">
                <button
                  @click="interactiveStatus = 'in-progress'"
                  :class="{ active: interactiveStatus === 'in-progress' }"
                  class="toggle status"
                >
                  •
                </button>
                <button
                  @click="interactiveStatus = 'success'"
                  :class="{ active: interactiveStatus === 'success' }"
                  class="toggle status success"
                >
                  ✓
                </button>
                <button
                  @click="interactiveStatus = 'warning'"
                  :class="{ active: interactiveStatus === 'warning' }"
                  class="toggle status warning"
                >
                  !
                </button>
                <button
                  @click="interactiveStatus = 'error'"
                  :class="{ active: interactiveStatus === 'error' }"
                  class="toggle status error"
                >
                  ×
                </button>
              </div>
            </div>
          </div>
        </div>

        <div class="examples">
          <CircularProgressBar
            type="dashboard"
            status="in-progress"
            :progress="10"
            :size="120"
            :stroke-width="8"
          />
          <CircularProgressBar
            type="dashboard"
            status="in-progress"
            :progress="60"
            :size="120"
            :stroke-width="8"
          />
          <CircularProgressBar
            type="full"
            status="success"
            :progress="100"
            :size="120"
            :stroke-width="8"
          />
          <CircularProgressBar
            type="dashboard"
            status="error"
            :progress="85"
            :size="120"
            :stroke-width="8"
          />
        </div>
      </div>

      <PieChart v-else :lang="currentLang" />
    </main>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import CircularProgressBar from './components/CircularProgressBar.vue'
import PieChart from './components/PieChart.vue'

const currentPage = ref('progress')
const currentLang = ref('en')
const interactiveProgress = ref(60)
const interactiveStatus = ref('in-progress')
const interactiveType = ref('dashboard')

const texts = {
  en: {
    full: 'Full',
    dash: 'Dash',
  },
  ru: {
    full: 'Полный',
    dash: 'Панель',
  },
}

const t = computed(() => texts[currentLang.value] || texts.en)

const toggleLanguage = () => {
  currentLang.value = currentLang.value === 'en' ? 'ru' : 'en'
}
</script>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', system-ui, sans-serif;
  background: #fafafa;
  color: #1a1a1a;
  font-size: 14px;
  line-height: 1.4;
}

.app {
  min-height: 100vh;
}

.nav {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 20px 40px;
  background: white;
  border-bottom: 1px solid #e5e5e5;
}

.nav-brand {
  font-weight: 600;
  font-size: 18px;
  color: #1a1a1a;
}

.nav-center {
  display: flex;
  gap: 4px;
}

.nav-actions {
  display: flex;
  gap: 8px;
}

.nav-link {
  background: none;
  border: none;
  padding: 8px 16px;
  border-radius: 6px;
  cursor: pointer;
  font-size: 14px;
  font-weight: 500;
  color: #666;
  transition: all 0.15s ease;
}

.nav-link:hover {
  background: #f5f5f5;
  color: #1a1a1a;
}

.nav-link.active {
  background: #1a1a1a;
  color: white;
}

.lang-toggle {
  background: none;
  border: 1px solid #e5e5e5;
  padding: 6px 12px;
  border-radius: 6px;
  cursor: pointer;
  font-size: 12px;
  font-weight: 500;
  color: #666;
  transition: all 0.15s ease;
}

.lang-toggle:hover {
  border-color: #1a1a1a;
  color: #1a1a1a;
}

.main {
  padding: 60px 40px;
  max-width: 1200px;
  margin: 0 auto;
}

.content {
  display: flex;
  flex-direction: column;
  gap: 80px;
}

.section {
  display: grid;
  grid-template-columns: 1fr 300px;
  gap: 60px;
  align-items: center;
}

.demo-area {
  display: flex;
  justify-content: center;
}

.controls {
  display: flex;
  flex-direction: column;
  gap: 32px;
}

.control {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.control-label {
  font-weight: 600;
  font-size: 24px;
  color: #1a1a1a;
}

.slider {
  width: 100%;
  height: 2px;
  background: #e5e5e5;
  border-radius: 1px;
  outline: none;
  cursor: pointer;
  appearance: none;
  -webkit-appearance: none;
}

.slider::-webkit-slider-thumb {
  -webkit-appearance: none;
  width: 16px;
  height: 16px;
  background: #1a1a1a;
  border-radius: 50%;
  cursor: pointer;
}

.slider::-moz-range-thumb {
  width: 16px;
  height: 16px;
  background: #1a1a1a;
  border-radius: 50%;
  cursor: pointer;
  border: none;
}

.control-group {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.toggle-group {
  display: flex;
  gap: 4px;
}

.toggle {
  background: #f5f5f5;
  border: none;
  padding: 8px 12px;
  border-radius: 4px;
  cursor: pointer;
  font-size: 12px;
  font-weight: 500;
  color: #666;
  transition: all 0.15s ease;
  min-width: 40px;
}

.toggle:hover {
  background: #e5e5e5;
}

.toggle.active {
  background: #1a1a1a;
  color: white;
}

.toggle.status {
  font-size: 14px;
  padding: 8px;
}

.toggle.status.success {
  color: #16a34a;
}

.toggle.status.warning {
  color: #eab308;
}

.toggle.status.error {
  color: #dc2626;
}

.toggle.status.active.success {
  background: #16a34a;
  color: white;
}

.toggle.status.active.warning {
  background: #eab308;
  color: white;
}

.toggle.status.active.error {
  background: #dc2626;
  color: white;
}

.examples {
  display: flex;
  justify-content: center;
  gap: 40px;
  flex-wrap: wrap;
}

@media (max-width: 768px) {
  .nav {
    padding: 16px 20px;
  }

  .main {
    padding: 40px 20px;
  }

  .section {
    grid-template-columns: 1fr;
    gap: 40px;
    text-align: center;
  }

  .content {
    gap: 60px;
  }

  .examples {
    gap: 20px;
  }

  .nav-brand {
    font-size: 16px;
  }

  .nav-link {
    padding: 6px 12px;
    font-size: 13px;
  }
}

@media (max-width: 480px) {
  .examples {
    flex-direction: column;
    align-items: center;
  }

  .control-label {
    font-size: 20px;
  }
}
</style>
