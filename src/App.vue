<template>
  <RouterView />

  <TresCanvas clearColor="#82DBC5">
    <TresPerspectiveCamera/>
    <CubeRotate />
  </TresCanvas>
</template>

<script setup lang="ts">
import CubeRotate from './components/CubeRotate.vue'
import { RouterView } from 'vue-router'
import { TresCanvas } from '@tresjs/core'

</script>

<style>

html, body, #app {
  margin: 0;
  padding: 0;
  width: 100%;
  height: 100%;
}
</style>
