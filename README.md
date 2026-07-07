- Learn how to add camera controls to a TresJS scene using `OrbitControls`.

- `OrbitControls` from `@tresjs/cientos`

```
import { OrbitControls } from '@tresjs/cientos'
```

## Code Example

```vue
<OrbitControls />
``

Adding `OrbitControls` allows the user to interact with the camera using the mouse.

## Camera Controls

- Left Mouse Button → Rotate the camera
- Mouse Wheel → Zoom in/out
- Right Mouse Button → Pan the camera

## Animation

The torus rotates using the render loop:

```ts
onBeforeRender(({ delta }) => {
  if (torusRef.value) {
    torusRef.value.rotation.x += delta
    torusRef.value.rotation.y += delta
  }
})
```

## Key Takeaways

- `OrbitControls` is imported from `@tresjs/cientos`.
- It must be placed inside `TresCanvas`.
- `useLoop()` is used for continuous animations.

