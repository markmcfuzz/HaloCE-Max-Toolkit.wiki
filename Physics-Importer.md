The Physics Importer is a tool for 3ds Max that allows users to import physics data from Halo CE directly into their 3D scenes. This tool is designed to help Halo CE modders visualize and work with physics data within 3ds Max.

<br>

<p align="left">
<img width="200" height="200" alt="physics" src="https://github.com/user-attachments/assets/667362ad-bb4c-44f7-831e-3f36fe89f013" />
</p>

<br>

## Features

### Accurate Mass Points
- Creates a sphere for each mass point in its correct position and radius.
- Fast import.
- Uses **forward/up** vectors from physics data for proper mass points rotation.
- Links spheres to their nodes if they exist in the scene.
  - If no nodes are found in the scene, the mass points are still imported in their positions and rotations.
- Names each sphere with the `+` prefix (for example `+mass point front`).
- Places the spheres in the `Physics` layer.
- Visual distinction by **friction type**: `Orange = Point`, `Cyan = Forward`, `Rose = Left`, `Green = Up`, `Yellow = Unknown`
  - Imported tags:
    - `pelican.gbxmodel`
    - `pelican.physics` <br><br><br>
  <img width="700" height="469" alt="pelican_physics" src="https://github.com/user-attachments/assets/3752f212-38fb-4cee-a6ec-0fb834df04f9" />

### Custom Attributes Panel
- Complete mass point data display in Modify panel including `name`, `node index`, `linked node`, `powered mass point reference`, `mass/density` values, and `friction properties`.
  - Custom Attributes: <br><br>
  <img alt="modify_panel" src="https://github.com/user-attachments/assets/de22d368-2e0b-4d22-aec5-94583bb93f9a" />

<br>

## How to Use
1. Go to **Halo CE Toolkit -> Import -> Physics Tag**.
2. Select a `.physics` file.
3. The importer will automatically create spheres for each mass point in the correct positions and rotations, and link them to their respective nodes if existing in the scene.

<br>

## Demo
> **[VIDEO PLACEHOLDER]** Record a video showing the Physics Importer in action.

---