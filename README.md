# TresJS Lights & Shadows

Lights are essential to illuminate the scene and reveal the details of 3D objects, while Shadows add depth, realism, and ground the objects in the 3D space.

---

## Common Lights in TresJS

* **TresAmbientLight** – Illuminates all objects in the scene equally from all directions. (Does not cast shadows).
* **TresDirectionalLight** – Mimics sunlight. Light rays travel in parallel lines. (Supports high-quality shadows).
* **TresHemisphereLight** – A light source positioned directly above the scene, with color fading from the sky color to the ground color.
* **TresPointLight** – Mimics a light bulb. Radiates light in all directions from a single point.
* **TresSpotLight** – Mimics a flashlight or spotlight. Projects light in a cone shape.
* **TresRectAreaLight** – Emits light from a rectangular plane (useful for realistic window or softbox lighting).

---

## Shadows

To make shadows work in a 3D scene, three components must work together:

1.  **The Light (Caster):** Must have the ability to cast shadows.
2.  **The Object (Caster):** Must cast a shadow when light hits it.
3.  **The Floor/Wall (Receiver):** Must be able to receive and display the shadow.

---

## Code Examples

### 1. Basic Directional Light with Shadows
```
<TresDirectionalLight
  cast-shadow
  :position="[5, 8, 3]"
  :args="['white', 2]"
  :shadow-mapSize-width="2048"
  :shadow-mapSize-height="2048"
  :shadow-camera-near="0.1"
  :shadow-camera-far="100"
  :shadow-radius="10"
/>
```

### 2. Mesh Casting Shadow (Box)
```
<TresMesh cast-shadow>
  <TresBoxGeometry :args="[2, 2, 2]" />
  <TresMeshStandardMaterial color="white" />
</TresMesh>
```

### 3. Mesh Receiving Shadow (e.g., The Floor)
```
<TresMesh :rotate-x="-Math.PI / 2" receive-shadow>
  <TresPlaneGeometry :args="[15, 15]" />
  <TresMeshStandardMaterial color="white" />
</TresMesh>
```

---

### Notes & Tips
- Performance: Shadow maps are expensive. Using :shadow-mapSize-width="2048" provides a perfect balance between sharp shadows and smooth performance.

- No Shadow Lights: AmbientLight and HemisphereLight cannot cast shadows.

- Required Materials: Shadows only show up on materials that react to light (e.g., MeshStandardMaterial, MeshPhongMaterial). They will not show up on MeshBasicMaterial.


