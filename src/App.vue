<template>
  <div id="app-container">
    <header>
      <h1>
        {{
          currentPage === 'progress'
            ? 'Демонстрация компонента Circular Progress Bar'
            : 'Круговая диаграмма'
        }}
      </h1>
      <p>
        {{
          currentPage === 'progress'
            ? 'Создано с помощью Vue 3 (Composition API) и SVG'
            : 'Интерактивная диаграмма с Chart.js'
        }}
      </p>
      <nav class="nav-tabs">
        <button
          @click="currentPage = 'progress'"
          :class="{ active: currentPage === 'progress' }"
          class="nav-tab"
        >
          Progress Bar
        </button>
        <button
          @click="currentPage = 'pie'"
          :class="{ active: currentPage === 'pie' }"
          class="nav-tab"
        >
          Pie Chart
        </button>
      </nav>
    </header>

    <main v-if="currentPage === 'progress'">
      <div class="demo-section">
        <h2>Интерактивный прогресс-бар</h2>
        <p>Изменяйте значение, статус и тип, чтобы увидеть все возможности.</p>
        <div class="progress-wrapper">
          <CircularProgressBar
            :progress="interactiveProgress"
            :status="interactiveStatus"
            :type="interactiveType"
            :size="220"
            :stroke-width="10"
          />
        </div>
        <div class="controls">
          <div class="control-group">
            <label for="progress-slider">Прогресс: {{ interactiveProgress }}%</label>
            <input
              type="range"
              id="progress-slider"
              min="0"
              max="100"
              v-model.number="interactiveProgress"
            />
          </div>
          <div class="control-group">
            <label>Тип:</label>
            <div class="status-buttons">
              <button
                @click="interactiveType = 'full'"
                :class="{ active: interactiveType === 'full' }"
              >
                Full Circle
              </button>
              <button
                @click="interactiveType = 'dashboard'"
                :class="{ active: interactiveType === 'dashboard' }"
              >
                Dashboard
              </button>
            </div>
          </div>
          <div class="control-group">
            <label>Статус:</label>
            <div class="status-buttons">
              <button
                @click="interactiveStatus = 'in-progress'"
                :class="{ active: interactiveStatus === 'in-progress' }"
              >
                In Progress
              </button>
              <button
                @click="interactiveStatus = 'success'"
                :class="{ active: interactiveStatus === 'success' }"
              >
                Success
              </button>
              <button
                @click="interactiveStatus = 'warning'"
                :class="{ active: interactiveStatus === 'warning' }"
              >
                Warning
              </button>
              <button
                @click="interactiveStatus = 'error'"
                :class="{ active: interactiveStatus === 'error' }"
              >
                Error
              </button>
            </div>
          </div>
        </div>
      </div>

      <div class="demo-section">
        <h2>Примеры</h2>
        <div class="examples-grid">
          <div class="progress-wrapper">
            <CircularProgressBar
              type="dashboard"
              status="in-progress"
              :progress="10"
              :size="150"
              :stroke-width="10"
              :text-scale="1.174"
            />
          </div>
          <div class="progress-wrapper">
            <CircularProgressBar
              type="dashboard"
              status="in-progress"
              :progress="60"
              :size="150"
              :stroke-width="10"
              :text-scale="1.174"
            />
          </div>
          <div class="progress-wrapper">
            <CircularProgressBar
              type="full"
              status="success"
              :progress="100"
              :size="150"
              :stroke-width="10"
              :text-scale="1.174"
            />
          </div>
          <div class="progress-wrapper">
            <CircularProgressBar
              type="dashboard"
              status="error"
              :progress="85"
              :size="150"
              :stroke-width="10"
              :text-scale="1.174"
            />
          </div>
        </div>
      </div>
    </main>

    <PieChart v-else />
  </div>
</template>

<script setup>
import { ref } from 'vue'
import CircularProgressBar from './components/CircularProgressBar.vue'
import PieChart from './components/PieChart.vue'

const currentPage = ref('pie')
const interactiveProgress = ref(60)
const interactiveStatus = ref('in-progress')
const interactiveType = ref('dashboard')
</script>

<style>
/* Стили для демонстрации остались прежними и должны работать корректно */
body {
  font-family:
    -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
  background-color: #f4f7f9;
  color: #333;
  margin: 0;
  padding: 2rem;
}
#app-container {
  max-width: 900px;
  margin: 0 auto;
  background-color: #fff;
  border-radius: 10px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.08);
  overflow: hidden;
}
header {
  background: linear-gradient(45deg, #42b883, #35495e);
  color: white;
  padding: 1.5rem 2rem;
  text-align: center;
}
header h1 {
  margin: 0;
  font-size: 2rem;
}
header p {
  margin: 0.5rem 0 1rem;
  opacity: 0.9;
}

.nav-tabs {
  display: flex;
  gap: 0.5rem;
  justify-content: center;
  margin-top: 1rem;
}

.nav-tab {
  background: rgba(255, 255, 255, 0.2);
  border: 1px solid rgba(255, 255, 255, 0.3);
  color: white;
  padding: 0.5rem 1rem;
  border-radius: 6px;
  cursor: pointer;
  transition: all 0.2s;
  font-weight: 500;
}

.nav-tab:hover {
  background: rgba(255, 255, 255, 0.3);
}

.nav-tab.active {
  background: rgba(255, 255, 255, 0.9);
  color: #35495e;
  border-color: rgba(255, 255, 255, 0.9);
}

@media (max-width: 480px) {
  .nav-tabs {
    flex-direction: column;
    align-items: center;
  }

  .nav-tab {
    width: 200px;
    text-align: center;
  }
}
main {
  padding: 2rem;
}
.demo-section {
  margin-bottom: 3rem;
  border-bottom: 1px solid #e6e6e6;
  padding-bottom: 2rem;
}
.demo-section:last-child {
  border-bottom: none;
}
.demo-section h2 {
  text-align: center;
  color: #34495e;
  margin-bottom: 0.5rem;
}
.demo-section > p {
  text-align: center;
  color: #555;
  margin-top: 0;
  margin-bottom: 2rem;
}
.progress-wrapper {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 1rem;
  min-height: 220px;
  justify-content: center;
}
.controls {
  max-width: 450px;
  margin: 2rem auto 0;
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}
.control-group {
  display: flex;
  flex-direction: column;
}
.control-group label {
  margin-bottom: 0.5rem;
  font-weight: 500;
}
input[type='range'] {
  width: 100%;
}
.status-buttons {
  display: flex;
  gap: 0.5rem;
  flex-wrap: wrap;
}
.status-buttons button {
  flex-grow: 1;
  padding: 0.5rem 1rem;
  border: 1px solid #ccc;
  background-color: #f0f0f0;
  border-radius: 5px;
  cursor: pointer;
  transition: all 0.2s;
}
.status-buttons button:hover {
  background-color: #e0e0e0;
}
.status-buttons button.active {
  background-color: #42b883;
  color: white;
  border-color: #42b883;
  font-weight: bold;
}
.examples-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
  gap: 2rem;
  justify-items: center;
  align-items: center;
}
</style>
