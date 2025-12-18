<script setup>
import { ref } from 'vue'

const count = ref(0)

const increment = () => {
  count.value++
} 
const decrement = () => {
  count.value--
}
</script>


<template>
  <div>
    <h2>Compteur simple</h2>
    <p>Valeur actuelle : {{ count }}</p>
    <button v-on:click="decrement">Moins -</button>
    <button v-on:click="increment">Plus +</button>
  </div>
</template>


<style scoped>
</style>
