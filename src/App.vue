<template>
  <RouterView />

    <TheGeometries />
</template>

<script setup>
import { RouterView } from 'vue-router'
import TheGeometries from './components/TheGeometries.vue'

</script>

<style>

html, body, #app {
  margin: 0;
  padding: 0;
  width: 100%;
  height: 100%;
}
</style>
