<template>
  <div id="app-container">
    <header>
      <h1>Демонстрация компонента Circular Progress Bar</h1>
      <p>Создано с помощью Vue 3 (Composition API) и SVG</p>
    </header>

    <main>
      <div class="demo-section">
        <h2>Интерактивный прогресс-бар</h2>
        <p>Изменяйте значение и статус, чтобы увидеть плавные переходы.</p>
        <div class="progress-wrapper">
          <CircularProgressBar
            :progress="interactiveProgress"
            :status="interactiveStatus"
            :size="200"
            :stroke-width="15"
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

      <div class="demo-section examples-grid">
        <h2>Примеры состояний</h2>
        <div class="progress-wrapper">
          <CircularProgressBar :progress="25" status="in-progress" :size="120" />
          <p>In Progress (25%)</p>
        </div>
        <div class="progress-wrapper">
          <CircularProgressBar :progress="75" status="in-progress" :size="120" />
          <p>In Progress (75%)</p>
        </div>
        <div class="progress-wrapper">
          <CircularProgressBar :progress="100" status="success" :size="120" />
          <p>Success</p>
        </div>
        <div class="progress-wrapper">
          <CircularProgressBar :progress="60" status="warning" :size="120" />
          <p>Warning</p>
        </div>
        <div class="progress-wrapper">
          <CircularProgressBar :progress="45" status="error" :size="120" />
          <p>Error</p>
        </div>
      </div>
    </main>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import CircularProgressBar from './components/CircularProgressBar.vue'

const interactiveProgress = ref(65)
const interactiveStatus = ref('in-progress')
</script>

<style>
/* Общие стили для демонстрационной страницы */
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
  background-color: #42b883;
  color: white;
  padding: 1.5rem 2rem;
  text-align: center;
}

header h1 {
  margin: 0;
  font-size: 2rem;
}

header p {
  margin: 0.5rem 0 0;
  opacity: 0.9;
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
}
.progress-wrapper p {
  margin: 0;
  font-weight: 500;
  color: #34495e;
}

.controls {
  max-width: 400px;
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
  transition:
    background-color 0.2s,
    color 0.2s,
    border-color 0.2s;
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
  grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
  gap: 2rem;
  justify-items: center;
}
</style>
