<template>
  <RouterView />

    <Lights_Shadows />
</template>

<script setup>
import { RouterView } from 'vue-router'
import Lights_Shadows from './components/Lights_Shadows.vue'

</script>

<style>

html, body, #app {
  margin: 0;
  padding: 0;
  width: 100%;
  height: 100%;
}
</style>
