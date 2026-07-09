<template>
        <TresGroup
        :position="[0, -1, -3]"
        :rotation="[0, Math.PI / 2, 0]"
        :scale="[1, 1, 1]"
        >
        <primitive v-if="rig" :object="rig" />
        </TresGroup>
        <TresAmbientLight :intensity="2" />
        <TresDirectionalLight :position="[3, 3, 3]" :intensity="3" />
</template>

<script setup>
import { computed, watch, ref } from 'vue'
import { useGLTF, useAnimations } from '@tresjs/cientos'
import { LoopRepeat } from 'three'

// useGLTF loads the .glb file and returns:
// - state: the loaded model data
// - nodes: all objects inside the model
const { state, nodes } = useGLTF('/Adventurer.glb')

watch(state, (value) => {
  console.log(value.animations)
})

// Step 2: Get all animations from the model
const animations = computed(() => {
  if (!state.value) return []
  return state.value.animations
})

// The RIG is the skeleton/root object of the character.
const rig = computed(() => nodes.value.RootNode)

// Step 4: Connect animations to the rig
// useAnimations creates animation actions that can
// be played, paused, faded, or stopped.
const { actions } = useAnimations(animations, rig)

const currentAction = ref(null)

watch(nodes, (value) => {
  console.log(value)
  console.log(Object.keys(value))
})

watch(state, (value) => {
  console.log(value)
})

// Step 5: Play the idle animation when the model is loaded
watch(actions, (newActions) => {
  if (!newActions) return

  transitionTo('CharacterArmature|Idle')

  // setTimeout(() => {
  //   transitionTo('CharacterArmature|Walk')
  //   transitionTo('CharacterArmature|Run')
  //   transitionTo('CharacterArmature|Wave')
  // }, 2000)

  const idle = newActions['CharacterArmature|Idle']

  if (!idle) return

  currentAction.value = idle

  idle
    .reset()
    .setLoop(LoopRepeat, Infinity)
    .fadeIn(0.3)
    .play()
})

// Step 6: Create a function to transition between animations
function transitionTo(animationName, duration = 0.5) {
  const nextAction = actions.value?.[animationName]

  if (!nextAction) return

  currentAction.value?.fadeOut(duration)

  nextAction
    .reset()
    .setLoop(LoopRepeat, Infinity)
    .fadeIn(duration)
    .play()

  currentAction.value = nextAction
}

</script>


<style lang="css">
    
</style>