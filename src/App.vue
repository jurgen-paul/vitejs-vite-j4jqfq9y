<script setup>
import { ref, computed } from 'vue'
import TodoList from './components/TodoList.vue'
import TodoFooter from './components/TodoFooter.vue'

const todos = ref([
  { id: 1, text: 'Learn Vue 3', completed: false },
  { id: 2, text: 'Build a todo app', completed: false },
  { id: 3, text: 'Master the Composition API', completed: true }
])

const newTodo = ref('')
let nextId = 4

const addTodo = () => {
  if (newTodo.value.trim()) {
    todos.value.push({
      id: nextId++,
      text: newTodo.value.trim(),
      completed: false
    })
    newTodo.value = ''
  }
}

const deleteTodo = (id) => {
  const index = todos.value.findIndex(todo => todo.id === id)
  if (index > -1) {
    todos.value.splice(index, 1)
  }
}

const updateTodo = (id, newText) => {
  const todo = todos.value.find(todo => todo.id === id)
  if (todo) {
    todo.text = newText
  }
}

const toggleTodo = (id) => {
  const todo = todos.value.find(todo => todo.id === id)
  if (todo) {
    todo.completed = !todo.completed
  }
}

const clearCompleted = () => {
  todos.value = todos.value.filter(todo => !todo.completed)
}

const completedCount = computed(() => todos.value.filter(todo => todo.completed).length)
const totalCount = computed(() => todos.value.length)
</script>

<template>
  <div class="app">
    <header class="header">
      <h1>Todo App</h1>
      <div class="input-container">
        <input
          v-model="newTodo"
          @keyup.enter="addTodo"
          placeholder="What needs to be done?"
          class="new-todo"
        />
        <button @click="addTodo" class="add-btn">Add</button>
      </div>
    </header>

    <main class="main">
      <TodoList
        :todos="todos"
        @delete="deleteTodo"
        @update="updateTodo"
        @toggle="toggleTodo"
      />
    </main>

    <TodoFooter
      :completed-count="completedCount"
      :total-count="totalCount"
      @clear-completed="clearCompleted"
    />
  </div>
</template>

<style scoped>
.app {
  max-width: 600px;
  margin: 0 auto;
  padding: 2rem;
  background: white;
  border-radius: 12px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.1);
}

.header {
  margin-bottom: 2rem;
}

.header h1 {
  text-align: center;
  color: #2c3e50;
  margin-bottom: 1.5rem;
  font-size: 2.5rem;
  font-weight: 300;
}

.input-container {
  display: flex;
  gap: 0.5rem;
}

.new-todo {
  flex: 1;
  padding: 1rem;
  border: 2px solid #e0e0e0;
  border-radius: 8px;
  font-size: 1rem;
  transition: border-color 0.3s ease;
}

.new-todo:focus {
  outline: none;
  border-color: #42b883;
}

.add-btn {
  padding: 1rem 1.5rem;
  background: #42b883;
  color: white;
  border: none;
  border-radius: 8px;
  font-size: 1rem;
  cursor: pointer;
  transition: background-color 0.3s ease;
}

.add-btn:hover {
  background: #369870;
}

.main {
  margin-bottom: 2rem;
}
</style>