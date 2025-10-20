<script setup lang="ts">
import type { ITodo } from '../types/todos';

const emit = defineEmits<{
    (e: 'delete', id: number): void
    (e: 'toggleStatus', id: number): void
}>()

const props = defineProps<{
    todo: ITodo
}>()

const handleToggle = () => {
    emit('toggleStatus', props.todo.id)
}

const handleDelete = () => {
    emit('delete', props.todo.id)
}
</script>
<template>
  <li>
    <div class="todo-item">
      <div>
        <input @change="handleToggle" type="checkbox" :checked="todo.completed" />
      </div>
      <div>
        <h2>{{ todo.title }}</h2>
      </div>
      <div>
        <p>{{ todo.description }}</p>
      </div>
      <button @click="handleDelete" class="btn-close" type="button">X</button>
    </div>
  </li>
</template>

<script lang="ts">
export default {};
</script>

<style scoped>
.todo-item {
  border: 2px solid blue;
  background: white;
  border-radius: 8px;
  padding: 8px;
  display: flex;
  align-items: center;
  gap: 15px;
  color: black;
}
.btn-close {
  background: gray;
  margin-left: auto;
  padding: 8px;
  transition: all 0.3s ease;
}
.btn-close:hover,
.btn-close:focus {
  color: red;
}
</style>
