<script setup>
import { ref } from 'vue'

// Datos mock
const mockData = ref([
  { id: 1, name: 'Juan Pérez', email: 'juan@example.com', age: 25 },
  { id: 2, name: 'María García', email: 'maria@example.com', age: 30 },
  { id: 3, name: 'Carlos López', email: 'carlos@example.com', age: 28 },
  { id: 4, name: 'Ana Rodríguez', email: 'ana@example.com', age: 22 },
])
</script>

<template>
  <div class="data-display">
    <h2>Datos de Usuarios</h2>
    <ul>
      <li v-for="user in mockData" :key="user.id">
        <strong>{{ user.name }}</strong> - {{ user.email }} - Edad: {{ user.age }}
      </li>
    </ul>
  </div>
</template>

<style scoped>
.data-display {
  max-width: 600px;
  margin: 0 auto;
  padding: 20px;
}

ul {
  list-style-type: none;
  padding: 0;
}

li {
  background: #f4f4f4;
  margin: 10px 0;
  padding: 10px;
  border-radius: 5px;
}
</style>