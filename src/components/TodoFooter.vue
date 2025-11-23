<script setup>
import TodoClearButton from './TodoClearButton.vue'
import TodoStatistics from './TodoStatistics.vue'

defineProps({
  completedCount: Number,
  totalCount: Number
})

defineEmits(['clear-completed'])
</script>

<template>
  <footer class="todo-footer">
    <TodoStatistics
      :completed-count="completedCount"
      :total-count="totalCount"
    />
    
    <TodoClearButton
      :has-completed="completedCount > 0"
      @clear-completed="$emit('clear-completed')"
    />
  </footer>
</template>

<style scoped>
.todo-footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1rem;
  border-top: 1px solid #e0e0e0;
  background: #f8f9fa;
  border-radius: 8px;
}
</style>