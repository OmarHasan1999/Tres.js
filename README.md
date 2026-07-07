- Learn how to animate 3D objects in TresJS using the render loop.

- `useLoop()`
  - Accesses the render loop inside `TresCanvas`.

- `onBeforeRender()`
  - Executes a callback before every rendered frame.
  - Used to update objects continuously.

- Template Refs
  - Used `ref<THREE.Mesh | null>()` to get direct access to the Three.js mesh.

## Animations Implemented

### Rotation

```ts
cubeRef.value.rotation.x += delta
cubeRef.value.rotation.z += delta
```

- `delta` is the time elapsed since the previous frame.
- Using `delta` makes the animation frame-rate independent.

### Floating Animation

```ts
cubeRef.value.position.y += Math.sin(elapsed) * 0.01
```

- `elapsed` is the total elapsed time.
- `Math.sin()` creates a smooth up-and-down movement.

### Scaling Animation

```ts
cubeRef.value.scale.set(
  Math.sin(elapsed) * 2,
  Math.sin(elapsed) * 2,
  Math.sin(elapsed) * 2
)
```

## APIs Used

- `TresCanvas`
- `TresMesh`
- `TresBoxGeometry`
- `TresMeshNormalMaterial`
- `useLoop()`
- `onBeforeRender()`
