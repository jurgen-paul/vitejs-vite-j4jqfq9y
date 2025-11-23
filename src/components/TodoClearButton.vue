<script setup>
defineProps({
  hasCompleted: Boolean
})

defineEmits(['clear-completed'])
</script>

<template>
  <button
    v-if="hasCompleted"
    @click="$emit('clear-completed')"
    class="clear-btn"
  >
    Clear Completed
  </button>
</template>

<style scoped>
.clear-btn {
  padding: 0.5rem 1rem;
  border: 2px solid #ff6b6b;
  border-radius: 6px;
  background: transparent;
  color: #ff6b6b;
  font-size: 0.9rem;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.2s ease;
}

.clear-btn:hover {
  background: #ff6b6b;
  color: white;
  transform: translateY(-1px);
}

.clear-btn:active {
  transform: translateY(0);
}
</style>