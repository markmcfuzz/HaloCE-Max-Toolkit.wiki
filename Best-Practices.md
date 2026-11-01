This page collects recommendations to get the best results with the **Halo CE Max Toolkit**, from scene setup to export.

---

## Project Structure

- Keep the standard Halo CE folders: `tags` and `data` in the same parent folder.
  ```
  HaloCE\tags\characters\cyborg\cyborg.gbxmodel
  HaloCE\data\characters\cyborg\bitmaps\cyborg.tif
  ```
- The importers find textures by replacing `tags` with `data` in the path of the bitmap references, and the [Shaders Exporter](Shaders-Exporter) builds bitmap references from paths inside `data`.

---

## Naming

| Object | Rule | Example |
|--------|------|---------|
| Nodes | Use a valid prefix: `b`, `b_`, `bone`, `frame`, `bip01` | `frame pelvis` |
| Markers | `#` prefix | `#primary trigger` |
| Mass points / pathfinding spheres | `+` prefix | `+mass point front` |
| Collision meshes | `@` prefix | `@cyborg __base` |
| Containers | `/` prefix | `/weapons` |
| Names | 31 characters maximum | |

- Use the [Node Renamer](Node-Renamer) to fix node names in many files at once.
- Use **HCE Marker** and **HCE Physics** [helpers](HCE-Marker-Helpers) instead of spheres for markers. Convert old scenes with the [Sphere To Helper Converter](Sphere-To-Helper-Converter).

---

## Geometry

- Export directly from **Editable Poly**. There is no need to convert to Editable Mesh, and you avoid open edge errors on collision and BSP geometry.
- Use **one normals method per region**: smoothing groups or explicit normals, not both.
- Prefer **smoothing groups** when you can. Exports are faster and the shading is restored on re-import thanks to [Extended Metadata](Extended-Metadata).
- Check collision and BSP geometry with the [Coplanar Checker](Coplanar-Checker) before compiling, to avoid nearly coplanar surface errors.
- After importing a Structure BSP, weld the render mesh with a `0.001` threshold before editing it.

---

## Regions

- Assign regions with **Named Selection Sets**, one set per region name.
- Keep one object per region when possible. Face-based regions only work on meshes linked to a single node and without a Skin modifier.

---

## Skinning

- Halo CE supports **2 bones per vertex** at most. Run the [Bone Weight Limiter](Bone-Weight-Limiter) on models from other games or tools before exporting.
- Keep the Skin **Bone Affect Limit** at 2 while painting weights.

---

## Animation

- Keep **one root node**. If the animation needs to be rotated, link the root to a helper (an **Editable Spline** is recommended) and rotate the helper; the [JMA Exporter](JMA-Exporter) bakes its rotation into the animation.
- Use **30 fps**, the frame rate used by Halo CE.
- Hide the nodes you don't want to import when using the [JMA Importer](JMA-Importer), to mix animations (for example upper body only).
- Use the [Retargeting](Retargeting) tool for animations made for a different skeleton, and save a preset for each pair of rigs.

---

## Materials and Shaders

- Enable **Use GlyphFX Shaders** in [Settings](Settings) to preview the shaders as they look in the game, and configure 3ds Max as explained in [GlyphFX Shaders](GlyphFX-Shaders#3ds-max-configuration).
- Name the Multi/Sub-Object material of a model with `gfx` (for example `cyborg gfx`) if you want to export its shaders as tags.
- Name sub-materials after the shader they represent. The material name is the shader name in the JMS file.

---

## Performance

- Keep **Enable Debug Logging** and **Save Log File** disabled for regular use. Enable them only to debug a problem.
- Save the scene before a GBXModel or JMS import: imports run with undo turned off for speed, so **Ctrl+Z** doesn't remove them.
- Disable **Nodes** or **Markers** in the GBXModel importer settings when you only need the geometry of a model on a skeleton that is already in the scene.
- Disable **Show Completion Task Dialogs** if you import or export many files in a row.

---

<br>
