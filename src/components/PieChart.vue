<template>
  <div class="pie-chart-container">
    <div class="chart-layout">
      <div class="form-section">
        <div class="form-card">
          <div class="sector-list">
            <div v-for="sector in sectors" :key="sector.id" class="sector-item">
              <div class="sector-info">
                <div class="sector-color" :style="{ backgroundColor: sector.color }"></div>
                <span class="sector-name">{{ sector.name }}</span>
                <span class="sector-value">{{ sector.value }}%</span>
              </div>
              <div class="sector-actions">
                <button @click="editSector(sector)" class="action-btn edit-btn">
                  <svg
                    width="16"
                    height="16"
                    viewBox="0 0 24 24"
                    fill="none"
                    stroke="currentColor"
                    stroke-width="2"
                  >
                    <path d="M17 3a2.828 2.828 0 1 1 4 4L7.5 20.5 2 22l1.5-5.5L17 3z" />
                  </svg>
                </button>
                <button @click="deleteSector(sector.id)" class="action-btn delete-btn">
                  <svg
                    width="16"
                    height="16"
                    viewBox="0 0 24 24"
                    fill="none"
                    stroke="currentColor"
                    stroke-width="2"
                  >
                    <polyline points="3,6 5,6 21,6" />
                    <path d="M19,6l-1,14a2,2,0,0,1-2,2H8a2,2,0,0,1-2-2L5,6" />
                    <path d="M10,11v6" />
                    <path d="M14,11v6" />
                    <path d="M7,6V4a2,2,0,0,1,2-2h6a2,2,0,0,1,2,2V6" />
                  </svg>
                </button>
              </div>
            </div>
          </div>

          <button @click="showAddForm = true" class="add-sector-btn">{{ t.addSector }}</button>
        </div>
      </div>

      <div class="chart-section">
        <div class="chart-wrapper">
          <canvas ref="chartCanvas"></canvas>
        </div>
        <div class="legend">
          <div v-for="sector in sectors" :key="sector.id" class="legend-item">
            <div class="legend-color" :style="{ backgroundColor: sector.color }"></div>
            <span class="legend-label">{{ sector.name }}</span>
          </div>
        </div>
      </div>
    </div>
    <Transition name="modal">
      <div v-if="showAddForm || editingId" class="modal-overlay" @click="closeForm">
        <div class="modal-content" @click.stop>
          <h3>{{ editingId ? t.editSector : t.addSector }}</h3>

          <form @submit.prevent="saveSector" class="sector-form">
            <div class="form-group">
              <label>{{ t.name }}</label>
              <input
                v-model="formData.name"
                type="text"
                required
                :placeholder="t.sector"
                class="form-input"
              />
            </div>
            <div class="form-group">
              <label>{{ t.value }}</label>
              <input
                v-model.number="formData.value"
                type="number"
                min="1"
                max="100"
                required
                placeholder="25"
                class="form-input"
              />
            </div>

            <div class="form-group">
              <label>{{ t.color }}</label>
              <div class="color-picker-wrapper">
                <div
                  class="color-preview"
                  :style="{ backgroundColor: formData.color }"
                  @click="showColorPicker = !showColorPicker"
                ></div>
                <input
                  v-model="formData.color"
                  type="text"
                  class="color-input"
                  placeholder="#ff5722"
                />
              </div>
              <div v-if="showColorPicker" class="color-picker-container">
                <div class="simple-color-picker">
                  <div class="color-grid">
                    <div
                      v-for="color in predefinedColors"
                      :key="color"
                      class="color-option"
                      :style="{ backgroundColor: color }"
                      @click="selectColor(color)"
                    ></div>
                  </div>
                </div>
              </div>
            </div>
            <div class="form-actions">
              <button type="button" @click="closeForm" class="btn-cancel">{{ t.cancel }}</button>
              <button type="submit" class="btn-save">
                {{ editingId ? t.save : t.add }}
              </button>
            </div>
          </form>
        </div>
      </div>
    </Transition>
  </div>
</template>

<script setup>
import { ref, onMounted, watch, nextTick, computed } from 'vue'
import { Chart, registerables } from 'chart.js'

Chart.register(...registerables)

const props = defineProps({
  lang: {
    type: String,
    default: 'en',
  },
})

const texts = {
  en: {
    addSector: 'Add Sector',
    editSector: 'Edit Sector',
    name: 'Name',
    value: 'Value (%)',
    color: 'Color',
    cancel: 'Cancel',
    save: 'Save',
    add: 'Add',
    sector: 'Sector',
  },
  ru: {
    addSector: 'Добавить сектор',
    editSector: 'Редактировать сектор',
    name: 'Наименование',
    value: 'Значение (%)',
    color: 'Цвет',
    cancel: 'Отмена',
    save: 'Сохранить',
    add: 'Добавить',
    sector: 'Сектор',
  },
}

const t = computed(() => texts[props.lang] || texts.en)

const predefinedColors = [
  '#ff6b9d',
  '#ffd93d',
  '#6bcf7f',
  '#4ecdc4',
  '#45b7d1',
  '#f39c12',
  '#e74c3c',
  '#9b59b6',
  '#34495e',
  '#95a5a6',
  '#ff5722',
  '#607d8b',
  '#8bc34a',
  '#ff9800',
  '#795548',
]

const getDefaultSectorName = (index) => {
  return props.lang === 'ru' ? `Сектор-${index}` : `Sector-${index}`
}

const sectors = ref([
  { id: 1, name: getDefaultSectorName(1), value: 25, color: '#4ecdc4' },
  { id: 2, name: getDefaultSectorName(2), value: 25, color: '#ffd93d' },
  { id: 3, name: getDefaultSectorName(3), value: 25, color: '#ff6b9d' },
])

const showAddForm = ref(false)
const showColorPicker = ref(false)
const editingId = ref(null)
const chartCanvas = ref(null)
let chartInstance = null

const formData = ref({
  name: '',
  value: '',
  color: '#ff5722',
})

const addSector = () => {
  const newId = Math.max(...sectors.value.map((s) => s.id), 0) + 1
  sectors.value.push({
    id: newId,
    name: formData.value.name,
    value: formData.value.value,
    color: formData.value.color,
  })
  closeForm()
}

const editSector = (sector) => {
  editingId.value = sector.id
  formData.value = { ...sector }
  showAddForm.value = false
}

const updateSector = () => {
  const index = sectors.value.findIndex((s) => s.id === editingId.value)
  if (index !== -1) {
    sectors.value[index] = {
      id: editingId.value,
      name: formData.value.name,
      value: formData.value.value,
      color: formData.value.color,
    }
  }
  closeForm()
}

const deleteSector = (id) => {
  sectors.value = sectors.value.filter((s) => s.id !== id)
}

const saveSector = () => {
  if (editingId.value) {
    updateSector()
  } else {
    addSector()
  }
}

const closeForm = () => {
  showAddForm.value = false
  editingId.value = null
  showColorPicker.value = false
  formData.value = {
    name: '',
    value: '',
    color: '#ff5722',
  }
}

const selectColor = (color) => {
  formData.value.color = color
  showColorPicker.value = false
}

const createChart = () => {
  if (chartInstance) {
    chartInstance.destroy()
  }

  const ctx = chartCanvas.value.getContext('2d')
  chartInstance = new Chart(ctx, {
    type: 'pie',
    data: {
      labels: sectors.value.map((s) => s.name),
      datasets: [
        {
          data: sectors.value.map((s) => s.value),
          backgroundColor: sectors.value.map((s) => s.color),
          borderWidth: 0,
          hoverBorderWidth: 2,
          hoverBorderColor: '#fff',
        },
      ],
    },
    options: {
      responsive: true,
      maintainAspectRatio: true,
      animation: {
        duration: 1000,
        easing: 'easeInOutQuart',
      },
      plugins: {
        legend: {
          display: false,
        },
        tooltip: {
          callbacks: {
            label: function (context) {
              return `${context.label}: ${context.parsed}%`
            },
          },
        },
      },
    },
  })
}

onMounted(() => {
  nextTick(() => {
    createChart()
  })
})

watch(
  sectors,
  () => {
    nextTick(() => {
      createChart()
    })
  },
  { deep: true },
)

watch(
  () => props.lang,
  () => {
    sectors.value.forEach((sector, index) => {
      if (sector.name.match(/^(Sector|Сектор)-\d+$/)) {
        sector.name = getDefaultSectorName(index + 1)
      }
    })
  },
)
</script>

<style scoped>
.pie-chart-container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 2rem;
  background-color: transparent;
  min-height: calc(100vh - 200px);
}

.chart-layout {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 2rem;
  align-items: start;
}

.form-section {
  display: flex;
  flex-direction: column;
}

.form-card {
  background: white;
  border-radius: 12px;
  padding: 1.5rem;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
}

.sector-list {
  margin-bottom: 1.5rem;
}

.sector-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0.75rem 0;
  border-bottom: 1px solid #f0f0f0;
  transition: background-color 0.2s ease;
}

.sector-item:hover {
  background-color: #f8f9fa;
  border-radius: 6px;
  padding-left: 0.5rem;
  padding-right: 0.5rem;
}

.sector-item:last-child {
  border-bottom: none;
}

.sector-info {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  flex: 1;
}

.sector-color {
  width: 16px;
  height: 16px;
  border-radius: 50%;
  flex-shrink: 0;
}

.sector-name {
  font-weight: 500;
  color: #333;
  flex: 1;
}

.sector-value {
  color: #666;
  font-weight: 500;
}

.sector-actions {
  display: flex;
  gap: 0.5rem;
}

.action-btn {
  background: none;
  border: none;
  padding: 0.25rem;
  cursor: pointer;
  border-radius: 4px;
  transition: background-color 0.2s;
}

.action-btn:hover {
  background-color: #f0f0f0;
}

.edit-btn {
  color: #007bff;
}

.delete-btn {
  color: #dc3545;
}

.add-sector-btn {
  width: 100%;
  background: #007bff;
  color: white;
  border: none;
  border-radius: 8px;
  padding: 0.75rem;
  font-weight: 500;
  cursor: pointer;
  transition: background-color 0.2s;
}

.add-sector-btn:hover:not(:disabled) {
  background: #0056b3;
}

.add-sector-btn:disabled {
  background: #6c757d;
  cursor: not-allowed;
  opacity: 0.6;
}

.chart-section {
  display: flex;
  flex-direction: column;
  align-items: center;
}

.chart-wrapper {
  background: white;
  border-radius: 12px;
  padding: 2rem;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
  width: 100%;
  max-width: 400px;
  aspect-ratio: 1;
}

.chart-wrapper canvas {
  max-width: 100%;
  max-height: 100%;
}

.legend {
  margin-top: 1.5rem;
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;
  justify-content: center;
}

.legend-item {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.legend-color {
  width: 12px;
  height: 12px;
  border-radius: 50%;
}

.legend-label {
  font-size: 0.9rem;
  color: #666;
}

/* Модальное окно */
.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
}

.modal-content {
  background: white;
  border-radius: 12px;
  padding: 2rem;
  width: 90%;
  max-width: 400px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
}

.modal-content h3 {
  margin: 0 0 1.5rem;
  color: #333;
}

.modal-enter-active,
.modal-leave-active {
  transition: opacity 0.3s ease;
}

.modal-enter-active .modal-content,
.modal-leave-active .modal-content {
  transition: transform 0.3s ease;
}

.modal-enter-from,
.modal-leave-to {
  opacity: 0;
}

.modal-enter-from .modal-content,
.modal-leave-to .modal-content {
  transform: scale(0.9) translateY(-20px);
}

.sector-form {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.form-group label {
  font-weight: 500;
  color: #333;
}

.form-input {
  padding: 0.75rem;
  border: 1px solid #ddd;
  border-radius: 6px;
  font-size: 1rem;
}

.form-input:focus {
  outline: none;
  border-color: #007bff;
  box-shadow: 0 0 0 2px rgba(0, 123, 255, 0.25);
}

.color-picker-wrapper {
  display: flex;
  gap: 0.5rem;
  align-items: center;
}

.color-preview {
  width: 40px;
  height: 40px;
  border-radius: 6px;
  border: 1px solid #ddd;
  cursor: pointer;
  flex-shrink: 0;
}

.color-input {
  flex: 1;
  padding: 0.75rem;
  border: 1px solid #ddd;
  border-radius: 6px;
}

.color-picker-container {
  position: relative;
  z-index: 10;
}

.simple-color-picker {
  background: white;
  border: 1px solid #ddd;
  border-radius: 6px;
  padding: 0.75rem;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
  margin-top: 0.5rem;
}

.color-grid {
  display: grid;
  grid-template-columns: repeat(5, 1fr);
  gap: 0.5rem;
}

.color-option {
  width: 30px;
  height: 30px;
  border-radius: 4px;
  cursor: pointer;
  border: 2px solid transparent;
  transition: transform 0.1s;
}

.color-option:hover {
  transform: scale(1.1);
  border-color: #333;
}

.form-actions {
  display: flex;
  gap: 0.75rem;
  margin-top: 1rem;
}

.btn-cancel,
.btn-save {
  flex: 1;
  padding: 0.75rem;
  border: none;
  border-radius: 6px;
  font-weight: 500;
  cursor: pointer;
  transition: background-color 0.2s;
}

.btn-cancel {
  background: #6c757d;
  color: white;
}

.btn-cancel:hover {
  background: #545b62;
}

.btn-save {
  background: #28a745;
  color: white;
}

.btn-save:hover {
  background: #1e7e34;
}

@media (max-width: 768px) {
  .chart-layout {
    grid-template-columns: 1fr;
  }

  .pie-chart-container {
    padding: 1rem;
  }

  .modal-content {
    padding: 1.5rem;
  }

  .chart-wrapper {
    max-width: 300px;
  }

  .color-grid {
    grid-template-columns: repeat(4, 1fr);
  }
}

@media (max-width: 480px) {
  .form-actions {
    flex-direction: column;
  }

  .sector-actions {
    flex-direction: column;
  }

  .legend {
    flex-direction: column;
    align-items: center;
  }

  .color-grid {
    grid-template-columns: repeat(3, 1fr);
  }

  .modal-content {
    width: 95%;
    padding: 1rem;
  }
}
</style>
