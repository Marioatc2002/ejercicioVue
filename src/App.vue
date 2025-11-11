<script setup>
import { ref, computed } from 'vue'

const estaEncendido = ref(false)

function toggleFoco() {

  estaEncendido.value = !estaEncendido.value
}

const busqueda = ref('')


const estudiantes = ref([
  { id: 1, firstName: "Lucía", lastName: "García", grade: 92 },
  { id: 2, firstName: "Mateo", lastName: "Hernández", grade: 78 },
  { id: 3, firstName: "Sofía", lastName: "Martínez", grade: 85 },
  { id: 4, firstName: "Diego", lastName: "López", grade: 67 },
  { id: 5, firstName: "Valentina", lastName: "Pérez", grade: 95 },
  { id: 6, firstName: "Daniel", lastName: "Ramírez", grade: 88 },
  { id: 7, firstName: "Camila", lastName: "Torres", grade: 73 },
  { id: 8, firstName: "Alejandro", lastName: "Flores", grade: 100 },
  { id: 9, firstName: "Isabella", lastName: "Ruiz", grade: 81 },
  { id: 10, firstName: "Sebastián", lastName: "Gómez", grade: 60 }
])

// propiedad COMPUTADA para filtrar la tabla

const estudiantesFiltrados = computed(() => {
  if (busqueda.value === '') {
    return estudiantes.value
  }
  const busquedaMinusculas = busqueda.value.toLowerCase()
  return estudiantes.value.filter(estudiante => 
    estudiante.firstName.toLowerCase().includes(busquedaMinusculas)
  )
})

</script>

<template>
  <h1>Ejercicio 1: El Foco</h1>
  
  <div class="foco-container">
    <img v-if="estaEncendido" src="/foco-on.png" alt="Foco encendido">
    <img v-else src="/foco-off.png" alt="Foco apagado">
  </div>
  
  <button @click="toggleFoco">Encender / Apagar</button>

  <hr>

  <h1>Ejercicio 2: Filtro de Estudiantes</h1>

  <input 
    type="text" 
    v-model="busqueda" 
    placeholder="Filtrar por nombre..."
  >

  <table class="student-table">
    <thead>
      <tr>
        <th>ID</th>
        <th>Nombre</th>
        <th>Apellido</th>
        <th>Calificación</th>
      </tr>
    </thead>
    <tbody>
      <tr 
        v-for="estudiante in estudiantesFiltrados" 
        :key="estudiante.id"
        
        :class="{ 'reprobado': estudiante.grade < 70 }"
      >
        <td>{{ estudiante.id }}</td>
        <td>{{ estudiante.firstName }}</td>
        <td>{{ estudiante.lastName }}</td>
        <td>{{ estudiante.grade }}</td>
      </tr>
    </tbody>
  </table>

</template>

<style>

body {
  font-family: sans-serif;
  padding: 20px;
}

h1 {
  margin-top: 40px;
}


.foco-container img {
  width: 100px;
  height: 100px;
  display: block;
  margin: 10px 0;
}

button {
  padding: 8px 12px;
  font-size: 16px;
  cursor: pointer;
}


input[type="text"] {
  width: 100%;
  padding: 8px;
  font-size: 16px;
  margin-bottom: 20px;
  box-sizing: border-box; 
}

.student-table {
  width: 100%;
  border-collapse: collapse;
}

.student-table th,
.student-table td {
  border: 1px solid #ccc;
  padding: 10px;
  text-align: left;
}

.student-table th {
  background-color: #f4f4f4;
}


.student-table tr.reprobado {
  background-color: #ffcccc; 
  color: #a60000;
  font-weight: bold;
}
</style>