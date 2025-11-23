<script setup>
import TodoItem from './TodoItem.vue'

defineProps({
  todos: Array
})

defineEmits(['delete', 'update', 'toggle'])
</script>

<template>
  <div class="todo-list">
    <TodoItem
      v-for="todo in todos"
      :key="todo.id"
      :todo="todo"
      @delete="$emit('delete', $event)"
      @update="$emit('update', $event.id, $event.text)"
      @toggle="$emit('toggle', $event)"
    />
    <div v-if="todos.length === 0" class="empty-state">
      <p>No todos yet. Add one above!</p>
    </div>
  </div>
</template>

<style scoped>
.todo-list {
  min-height: 200px;
}

.empty-state {
  text-align: center;
  padding: 3rem;
  color: #999;
}

.empty-state p {
  font-size: 1.1rem;
  margin: 0;
}
</style>