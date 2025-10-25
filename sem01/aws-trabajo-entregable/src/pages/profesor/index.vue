<template>
  <div>
    <h1>Profesores</h1>
    <RouterLink :to="{name:'/'}">
      Ir al dashboard
    </RouterLink>
    <ul>
      <li v-for="pro in profesores" :key="pro.id">
        {{ pro.id }} - {{ pro.name }}
      </li>
    </ul>
  </div>
</template>

<script setup lang="ts">
import { supabase } from '@/lib/supabaseClient';
import { ref } from 'vue';

const profesores = ref();

(async()=>{
  const {data,error}= await supabase.from ('profesor').select()
  if (error) console.log(error)
  profesores.value= data
  console.log(data)
})()
</script>

<style scoped>
</style>