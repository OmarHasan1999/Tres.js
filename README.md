## Loading a 3D Model with TresJS

## Steps

### 1. Load the GLTF model
   - state: the loaded model data
   - nodes: all objects inside the model

```js
import { useGLTF } from '@tresjs/cientos'

const { state, nodes } = useGLTF('/Adventurer.glb')
```

---

### 2. Get the model animations

```js
const animations = computed(() => state.value.animations ?? [])
```

---

### 3. Get the model's root object ( skeleton )

```js
const rig = computed(() => nodes.value.RootNode)
```

> **Note:** Depending on the model, the root object may be `Rig`, `RootNode`, or another node.

---

### 4. Bind the animations to the model

```js
import { useAnimations } from '@tresjs/cientos'

const { actions } = useAnimations(animations, rig)
```

---

### 5. Render the model

```vue
<primitive
  v-if="rig"
  :object="rig"
/>
```

---

### 6. Add lights

```vue
<TresAmbientLight :intensity="2" />

<TresDirectionalLight
  :position="[3, 3, 3]"
  :intensity="3"
/>
```

---

### 7. Play the default animation

```js
transitionTo('CharacterArmature|Idle')
```


## Notes
* Every GLTF model has a different hierarchy.
