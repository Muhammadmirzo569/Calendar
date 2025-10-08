<template>
  <div id="app">
    <Calendar />
    
  </div>
</template>

<script setup>
import Calendar from './components/Calendar.vue'
</script>

<style scoped>
#app {
  font-family: Arial, sans-serif;
  padding: 20px;
  background: #f1f3f5;
  min-height: 100vh;
}

.title {
  text-align: center;
  margin-bottom: 20px;
  color: #343a40;
}
</style>
