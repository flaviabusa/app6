<script setup>
  import { ref } from 'vue'
  const tarefas = ref([
  'Seminário Geografia', 'Seminário Português', 'Avaliação Matemática', 'Avaliação Física', 'Folder Sociologia'
  ])
  const novaTarefa = ref('')

  function addTarefa (){
    tarefas.value.push(novaTarefa.value);
    novaTarefa.value = '';
  }

</script>

<template>
  <div class="container">
    <h1>Lista de Tarefas</h1>
    <ul>
      <li v-for="tarefa in tarefas" :key="tarefa">
        {{ tarefa }}
      </li>
    </ul>
    <p>Insira uma nova tarefa: 
      <input v-model="novaTarefa" type="text"> 
      <button @click="addTarefa">Add</button>
    </p>
  </div>
</template>

<style scoped>
</style>
