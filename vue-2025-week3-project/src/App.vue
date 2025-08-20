<script setup>
import { RouterLink, RouterView } from 'vue-router';

</script>

<template>
  <div class="container">

    <RouterLink to="/home">Home</RouterLink> |
    <RouterLink to="/about">About</RouterLink> |
    <RouterLink to="/week1">第一週作業</RouterLink> |
    <RouterLink to="/week2">第二週作業</RouterLink> |
    <RouterLink to="/week3">第三週作業</RouterLink> |
    
    <RouterView />
  </div>
</template>

<style scoped></style>
