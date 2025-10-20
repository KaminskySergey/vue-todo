<script setup lang="ts">

import { RouterLink, RouterView } from 'vue-router'
</script>
<template>
  <header>
    <div class="header-container">
      <div class="wrapper">
        
        <nav>
          <RouterLink to="/">Home</RouterLink>
        </nav>
      </div>
    </div>
  </header>

  <main>
    <RouterView />
  </main>
  
</template>

<style scoped>
header {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 64px;
  background-color: black;
  color: white;
  z-index: 1000;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.header-container {
  max-width: 1280px;
  margin: 0 auto;
  padding: 0 16px; 
  height: 100%;
  display: flex;
  align-items: center;
}

.wrapper {
  display: flex;
  width: 100%;
  justify-content: space-between; 
  align-items: center;
  gap: 24px;
}

nav {
  display: flex;
  gap: 16px;
}

nav a {
  color: white;
  text-decoration: none;
  padding: 0.5rem 1rem;
  border-radius: 4px;
  transition: background-color 0.2s;
}

nav a:hover {
  background-color: #555;
}

nav a.router-link-exact-active {
  background-color: #007bff;
  color: white;
}

main {
  padding-top: 64px;
}
</style>
