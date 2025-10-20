<script setup lang="ts">
import { ref } from "vue";
import Container from "../components/Container.vue";
import type { ITodo } from "../types/todos";
let form = ref({
  title: "",
  description: "",
  completed: false,
  id: "",
});

const emit = defineEmits<{
  (e: "create", todo: ITodo): void;
}>();

const handleSubmit = () => {
  if (!form.value.title) return;
  const todo = {
    ...form.value,
    id: Date.now() + Math.floor(Math.random() * 1000),
  };
  emit("create", todo);

  form.value.title = "";
  form.value.description = "";
  form.value.completed = false;
};
</script>
<script lang="ts">
export default {};
</script>

<template>
  <section>
    <Container>
      <form @submit.prevent="handleSubmit">
        <div class="form-wrapper">
          <label>
            Title:
            <input type="text" name="title" v-model="form.title" />
          </label>
          <label>
            Description:
            <input type="text" name="description" v-model="form.description" />
          </label>
          <label>
            <input type="checkbox" name="completed" v-model="form.completed" />
          </label>
          <button type="submit">Create</button>
        </div>
      </form>
    </Container>
  </section>
</template>

<style scoped>
section {
  padding: 32px 0;
}

form {
  border-radius: 8px;
  background: white;
  padding: 16px;
  width: 364px;
  box-sizing: border-box;
  margin: 0 auto;
}
.form-wrapper {
  display: flex;
  flex-direction: column;
  max-width: 360px;
  margin: 0 auto;
  gap: 12px;
  padding: 16px;
}

input[type="text"],
input[type="checkbox"] {
  padding: 6px 8px;
  font-size: 14px;
  border: 1px solid #ccc;
  border-radius: 4px;
  width: 100%;
}

input[type="checkbox"] {
  width: 16px;
  height: 16px;
}

button {
  padding: 8px 16px;
  font-size: 14px;
  border: none;
  border-radius: 4px;
  background-color: #1e90ff;
  color: #fff;
  cursor: pointer;
  transition: background-color 0.2s ease;
}

button:hover {
  background-color: #0c71c3;
}

/* Стили для label */
label {
  display: flex;
  flex-direction: column;
  font-size: 14px;
  color: #333;
}
</style>
