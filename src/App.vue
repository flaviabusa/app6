<script setup>
  import { ref } from 'vue'
  const tarefas = ref([
  'Seminário Geografia', 'Seminário Português', 'Avaliação Matemática', 'Avaliação Física', 'Folder Sociologia'
  ])
  const novaTarefa = ref('')
  const aviso = ref(false)
  const alteracao = ref(-1)

  function addTarefa (){
    if(novaTarefa.value.trim().length < 5){
      aviso.value = true;
    }
    else{
      if(alteracao.value == -1){
        tarefas.value.push(novaTarefa.value);
        novaTarefa.value = '';
      }
      else{
        tarefas.value.splice(alteracao.value, 1, novaTarefa.value);
        novaTarefa.value = '';
        alteracao.value = -1;
      }
      
    }
    
  }

  function deleteTarefa(item){
    const posicao = tarefas.value.indexOf(item);
    tarefas.value.splice(posicao, 1);
  }

  function editarTarefa(item){
    alteracao.value = tarefas.value.indexOf(item);
    novaTarefa.value = item;
  }

</script>

<template>
  <div class="container">
    <h1>Lista de Tarefas</h1>
    <p>Insira uma nova tarefa: 
      <input type="text" v-model="novaTarefa" @keyup.enter="addTarefa" @input="novaTarefa.length < 5 ? aviso = true : aviso = false"> 
      <button @click="addTarefa">Add</button>
    </p>
    <div v-show="aviso" class="aviso">Digite ao menos 5 caracteres!</div>
    <ul>
      <li v-for="tarefa in tarefas" :key="tarefa">
        {{ tarefa }}
        <span>
          <a href="#" @click.prevent="editarTarefa(tarefa)">Editar</a>
          <a href="#" @click.prevent="deleteTarefa(tarefa)">Delete</a>
        </span>
      </li>
    </ul>
    <button @click="tarefas.sort((a, b) => a.localeCompare(b, 'pt-BR'))">
    Ordenar
    </button>
  </div>
  
</template>

<style scoped>
.aviso{
  background-color: red;
  color: white;
}
</style>
