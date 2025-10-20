<script setup lang="ts">
import { computed } from 'vue';
import Container from "../components/Container.vue";
import TodoItem from "../components/TodoItem.vue";

import type { ITodo } from "../types/todos";

const emit = defineEmits<{ 
    (e: "delete", id: number): void 
    (e: "toggleStatus", id: number): void 
}>();

const props = defineProps<{
  todos: ITodo[];
}>();

const handleDelete = (id: number) => {
  emit("delete", id); 
};

const handleToggle = (id: number) => {
    emit("toggleStatus", id)
}

const activeTodos = computed(() => props.todos.filter(el => !el.completed))
const completedTodos = computed(() => props.todos.filter(el => el.completed))
</script>
<script lang="ts">
export default {};
</script>

<template>
  <section>
    <Container>
      <h2>Active Todos</h2>
      <ul class="gallery-list">
        <TodoItem 
        :todo="todo"
        v-for="todo in activeTodos"
        :key="todo.id"
        @delete="handleDelete"
        @toggleStatus="handleToggle"
        />
      </ul>

      <h2>Completed Todos</h2>
      <ul class="gallery-list">
        <TodoItem 
        :todo="todo"
        v-for="todo in completedTodos"
        :key="todo.id"
        @delete="handleDelete"
        @toggleStatus="handleToggle"
        />
      </ul>
    </Container>
  </section>
</template>

<style scoped>
.gallery-list {
  display: flex;
  flex-direction: column;
  gap: 16px;
}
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
