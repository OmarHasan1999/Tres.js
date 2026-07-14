<template>
  <TresCanvas v-bind="gl">
    <TresPerspectiveCamera :position="[5,5,5]"/>
    <PorscheCar />
    <OrbitControls />
    <TresAmbientLight :intensity="1" />
    <TresSpotLight
        :position="[0,15,0]"
        :angle="0.3"
        :penumbra="1"
        :intensity="200"
        cast-shadow
    />
    <TresAmbientLight :intensity="0.5" />
    <ContactShadows
        :position-y="-1.16"
        :blur="3.5"
        :resolution="512"
        :opacity="1"
    />

    <Suspense>
        <Environment 
          :frames="Infinity" 
          preset="sunset" 
          background 
          :blur="1" 
          :resolution="256"
        >
          <Lightformers />
        </Environment>
    </Suspense>

  </TresCanvas>
</template>

<script setup>
import PorscheCar from './PorscheCar.vue'
import Lightformers from './Lightformers.vue'
// import { Vector3 } from 'three'
import { TresCanvas } from '@tresjs/core'
import { OrbitControls, Environment, ContactShadows } from '@tresjs/cientos'
const gl = {
  clearColor: 'black',
  powerPreference: 'high-performance',
  shadowMapType: 'PCFSoftShadowMap',
}

</script>

<style>
html,
body,
#app {
  width: 100%;
  height: 100%;
  margin: 0;
  padding: 0;
}
</style>