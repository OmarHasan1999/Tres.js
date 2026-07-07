<template>
    <div>
        <TresMesh ref="cubeRef" :position="[0, 0, 0]">
            <TresBoxGeometry :args="[1, 1, 1]"/>
            <TresMeshNormalMaterial />
        </TresMesh>
    </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import { useLoop } from '@tresjs/core'

const { onBeforeRender } = useLoop()
const cubeRef = ref<THREE.Mesh | null>(null)

onBeforeRender(({delta, elapsed}) => {
    if (cubeRef.value) {
    cubeRef.value.rotation.x += delta
    cubeRef.value.rotation.z += delta

    cubeRef.value.position.y += Math.sin(elapsed) * 0.01
    cubeRef.value.scale.set(
        Math.sin(elapsed) * 2,
        Math.sin(elapsed) * 2,
        Math.sin(elapsed) * 2
    )
  }
})
</script>

<style lang="css">
    
</style>