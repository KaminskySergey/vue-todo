<script setup lang="ts">
import { ref } from "vue";
import GalleryComponent from "../components/GalleryComponent.vue";
import CreateComponent from "../components/CreateComponent.vue";
import { ITodo } from "../types/todos";

const data: ITodo[] = [
  {
    id: 1,
    title: "Buy groceries",
    description: "Bread, milk, eggs, cheese",
    completed: false,
  },
  {
    id: 2,
    title: "Do homework",
    description: "German and math assignments",
    completed: true,
  },
  {
    id: 3,
    title: "Work on project",
    description: "Finish the task list component in Vue",
    completed: false,
  },
  {
    id: 4,
    title: "Call parents",
    description: "Check how they are doing",
    completed: true,
  },
];

let todos = ref<ITodo[]>(data);

const handleDelete = (id: number) => {
  const data = todos.value.filter((el) => el.id !== id);
  todos.value = data;
};

const handleToggle = (id: number) => {
    const todo = todos.value.find(el => el.id === id)
    if(todo.completed){
        todo.completed = false
    } else {
        todo.completed = true
    }
}

const handleCreate = (todo: ITodo) => {
  todos.value.push(todo);
};


</script>

<template>
  <CreateComponent @create="handleCreate"/>
  <GalleryComponent :todos="todos" @delete="handleDelete" @toggleStatus="handleToggle"/>
</template>

<style scoped>
.gallery-list {
  display: flex;
  flex-direction: column;
  gap: 16px;
}
</style>
