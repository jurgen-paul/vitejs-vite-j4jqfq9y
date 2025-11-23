<script setup>
defineProps({
  isEditing: Boolean
})

defineEmits(['start-edit', 'save-edit', 'cancel-edit'])
</script>

<template>
  <button
    v-if="!isEditing"
    @click="$emit('start-edit')"
    class="edit-btn"
    title="Edit todo"
  >
    <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
      <path d="M11 4H4a2 2 0 0 0-2 2v14a2 2 0 0 0 2 2h14a2 2 0 0 0 2-2v-7"/>
      <path d="M18.5 2.5a2.121 2.121 0 0 1 3 3L12 15l-4 1 1-4 9.5-9.5z"/>
    </svg>
  </button>
  
  <div v-else class="edit-actions">
    <button @click="$emit('save-edit')" class="save-btn" title="Save changes">
      <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
        <polyline points="20,6 9,17 4,12"/>
      </svg>
    </button>
    <button @click="$emit('cancel-edit')" class="cancel-btn" title="Cancel editing">
      <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
        <line x1="18" y1="6" x2="6" y2="18"/>
        <line x1="6" y1="6" x2="18" y2="18"/>
      </svg>
    </button>
  </div>
</template>

<style scoped>
.edit-btn {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 2rem;
  height: 2rem;
  border: none;
  border-radius: 6px;
  background: #4dabf7;
  color: white;
  cursor: pointer;
  transition: all 0.2s ease;
}

.edit-btn:hover {
  background: #339af0;
  transform: scale(1.05);
}

.edit-actions {
  display: flex;
  gap: 0.25rem;
}

.save-btn,
.cancel-btn {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 1.75rem;
  height: 1.75rem;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  transition: all 0.2s ease;
}

.save-btn {
  background: #51cf66;
  color: white;
}

.save-btn:hover {
  background: #40c057;
}

.cancel-btn {
  background: #ff8787;
  color: white;
}

.cancel-btn:hover {
  background: #ff6b6b;
}
</style>