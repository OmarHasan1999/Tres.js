<template>
        <TresMesh ref="torusRef" :position="position">
            <TresTorusKnotGeometry :args="[1, 0.4, 100, 16]"/>
            <TresMeshNormalMaterial />
        </TresMesh>
        <OrbitControls />
</template>

<script setup lang="ts">
import { ref } from 'vue'
import { useLoop } from '@tresjs/core'
import { OrbitControls } from '@tresjs/cientos'
import { Vector3 } from 'three'
import type { Mesh } from 'three'

const position = new Vector3(0, 0, 0)

const { onBeforeRender } = useLoop()
const torusRef = ref<Mesh | null>(null)

onBeforeRender(({delta}) => {
    if (torusRef.value) {
    torusRef.value.rotation.x += delta
    torusRef.value.rotation.y += delta

  }
})
</script>

<style lang="css">
    
</style>