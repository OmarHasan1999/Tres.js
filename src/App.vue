<template>
  <RouterView />

  <TresCanvas clearColor="#82DBC5">
    <TresPerspectiveCamera :position="position"/>
    <TorusRotate />
  </TresCanvas>
</template>

<script setup lang="ts">
import TorusRotate from './components/TorusRotate.vue'
import { RouterView } from 'vue-router'
import { TresCanvas } from '@tresjs/core'
import { Vector3 } from 'three'
const position = new Vector3(0, 0, 0)


</script>

<style>

html, body, #app {
  margin: 0;
  padding: 0;
  width: 100%;
  height: 100%;
}
</style>
