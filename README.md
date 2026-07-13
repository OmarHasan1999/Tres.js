# TresJS Materials

* Materials define the appearance of a 3D object.
* Every `TresMesh` requires both a **Geometry** and a **Material**.

### Common Materials

* `MeshBasicMaterial` – Unaffected by lights.
* `MeshLambertMaterial` – Basic lighting with a matte surface.
* `MeshPhongMaterial` – Supports shiny/specular highlights.
* `MeshStandardMaterial` – Physically based rendering (PBR).
* `MeshPhysicalMaterial` – Advanced PBR with transmission, clearcoat, and more.
* `MeshToonMaterial` – Cartoon/cel-shaded rendering.
* `MeshNormalMaterial` – Colors the mesh using its normal vectors (useful for debugging).
* `MeshDepthMaterial` – Colors the mesh based on depth (distance from the camera).

---

- MeshPhongMaterial
```
<TresMeshPhongMaterial color="teal" wireframe />
```
- MeshNormalMaterial
```
<TresMeshNormalMaterial color="cyan" />
```
- MeshToonMaterial
```
<TresMeshPhysicalMaterial color="teal" :roughness="0.2" />
```

---

## Notes

* Some materials require lights (e.g. Lambert, Phong, Standard, Physical, Toon).
* `MeshBasicMaterial` does **not** require lights.
* Use `wireframe` to display only the geometry edges.
