<script setup>
import { ref } from 'vue'
import TodoDeleteButton from './TodoDeleteButton.vue'
import TodoEditButton from './TodoEditButton.vue'

const props = defineProps({
  todo: Object
})

const emit = defineEmits(['delete', 'update', 'toggle'])

const isEditing = ref(false)
const editText = ref('')

const startEdit = () => {
  isEditing.value = true
  editText.value = props.todo.text
}

const saveEdit = () => {
  if (editText.value.trim()) {
    emit('update', { id: props.todo.id, text: editText.value.trim() })
  }
  isEditing.value = false
}

const cancelEdit = () => {
  isEditing.value = false
  editText.value = ''
}

const handleToggle = () => {
  emit('toggle', props.todo.id)
}

const handleDelete = () => {
  emit('delete', props.todo.id)
}
</script>

<template>
  <div class="todo-item" :class="{ completed: todo.completed }">
    <div class="todo-content">
      <input
        type="checkbox"
        :checked="todo.completed"
        @change="handleToggle"
        class="todo-checkbox"
      />
      
      <div v-if="!isEditing" class="todo-text" @dblclick="startEdit">
        {{ todo.text }}
      </div>
      
      <input
        v-else
        v-model="editText"
        @keyup.enter="saveEdit"
        @keyup.escape="cancelEdit"
        @blur="saveEdit"
        class="todo-edit-input"
        ref="editInput"
      />
    </div>
    
    <div class="todo-actions">
      <TodoEditButton
        :is-editing="isEditing"
        @start-edit="startEdit"
        @save-edit="saveEdit"
        @cancel-edit="cancelEdit"
      />
      <TodoDeleteButton @delete="handleDelete" />
    </div>
  </div>
</template>

<style scoped>
.todo-item {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 1rem;
  border: 1px solid #e0e0e0;
  border-radius: 8px;
  margin-bottom: 0.5rem;
  background: white;
  transition: all 0.3s ease;
}

.todo-item:hover {
  border-color: #42b883;
  box-shadow: 0 2px 8px rgba(66, 184, 131, 0.1);
}

.todo-item.completed {
  opacity: 0.6;
  background: #f8f9fa;
}

.todo-content {
  display: flex;
  align-items: center;
  flex: 1;
  gap: 0.75rem;
}

.todo-checkbox {
  width: 1.2rem;
  height: 1.2rem;
  cursor: pointer;
}

.todo-text {
  flex: 1;
  cursor: pointer;
  padding: 0.25rem;
  border-radius: 4px;
  transition: background-color 0.2s ease;
}

.todo-text:hover {
  background: #f0f0f0;
}

.completed .todo-text {
  text-decoration: line-through;
  color: #999;
}

.todo-edit-input {
  flex: 1;
  padding: 0.5rem;
  border: 2px solid #42b883;
  border-radius: 4px;
  font-size: 1rem;
  outline: none;
}

.todo-actions {
  display: flex;
  gap: 0.5rem;
}
</style>