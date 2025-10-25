<template>
    <div>
      <h1>Dashboard</h1>
      <RouterLink :to="{name:'/profesor/'}">Ir a profesores</RouterLink>
      <RouterLink :to="{name:'/profesor/[id]',params:{id:5}}">Ir al profesor 5</RouterLink>
    </div>
  </template>
  
  <script setup lang="ts">
  </script>
  
  <style scoped>
  </style>
