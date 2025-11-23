<script setup>
import { computed } from 'vue'

const props = defineProps({
  completedCount: Number,
  totalCount: Number
})

const remainingCount = computed(() => props.totalCount - props.completedCount)
const completionPercentage = computed(() => {
  if (props.totalCount === 0) return 0
  return Math.round((props.completedCount / props.totalCount) * 100)
})
</script>

<template>
  <div class="statistics">
    <div class="stats-row">
      <span class="stat-item">
        <strong>{{ remainingCount }}</strong> remaining
      </span>
      <span class="stat-item">
        <strong>{{ completedCount }}</strong> completed
      </span>
      <span class="stat-item">
        <strong>{{ totalCount }}</strong> total
      </span>
    </div>
    
    <div v-if="totalCount > 0" class="progress-container">
      <div class="progress-bar">
        <div 
          class="progress-fill" 
          :style="{ width: completionPercentage + '%' }"
        ></div>
      </div>
      <span class="progress-text">{{ completionPercentage }}% complete</span>
    </div>
  </div>
</template>

<style scoped>
.statistics {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.stats-row {
  display: flex;
  gap: 1.5rem;
}

.stat-item {
  font-size: 0.9rem;
  color: #666;
}

.stat-item strong {
  color: #2c3e50;
  font-weight: 600;
}

.progress-container {
  display: flex;
  align-items: center;
  gap: 0.75rem;
}

.progress-bar {
  flex: 1;
  height: 6px;
  background: #e0e0e0;
  border-radius: 3px;
  overflow: hidden;
}

.progress-fill {
  height: 100%;
  background: linear-gradient(90deg, #42b883, #369870);
  border-radius: 3px;
  transition: width 0.3s ease;
}

.progress-text {
  font-size: 0.8rem;
  color: #666;
  font-weight: 500;
  min-width: 80px;
  text-align: right;
}
</style>