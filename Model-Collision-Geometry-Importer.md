The Model Collision Geometry Importer is a tool for 3ds Max that allows users to import collision geometry from Halo CE directly into their 3D scenes. This tool is designed to help Halo CE modders visualize and work with collision data within 3ds Max.

>The previous version relied on a lot Python modules, and what it actually did was convert the collision to **gbxmodel** and silently re-import it. That functionality was taken from Mozzarilla. \
But now the collision tag is read, parsed, and imported directly into 3ds Max with several cool features.

<br>

<p align="left">
<img width="200" height="200" alt="collision" src="https://github.com/user-attachments/assets/44fb8513-8f95-430e-a77b-3358ac1e4385" />
</p>

<br>

## Features

### Accurate geometry
- Renames objects using the convention:
    ```
    @ + regionName + permutationName + nodeName
    ```
- Links each geometry object to its corresponding node and coordinates.
- Creates **Named Selection Sets** based on region names. When you import several collision tags with the same region names, the objects are added to the existing sets.
- Removes smoothing groups.
- Prevents importing duplicated geometry on surfaces with the `two_side` flag.

### Materials
- Creates a `Multi/Sub-Object material` using only the materials actually used.
- Adds the material type to the `Multi/Sub-Object material` name like `metal_thick` `wood` `cyborg_armor` etc.
- Add symbols to material names if the geometry has flags such as  `% = two-side`, `* = two-side/invisible`, `^ = climbable` and `- = breakable`
    - Example: 
        - If a geometry piece is marked as `two-sided` in the collision tag, the importer will assign a material with the symbol that corresponds to that property: `floor_grate%`

### Additional improvements
- Imports `pathfinding spheres` as [HCE Physics](HCE-Marker-Helpers) helpers in their correct positions and radius, linked to their respective nodes.
- Collision geometry can be imported without requiring a pre-existing node hierarchy using a new node named `frame root` that is automatically created. All imported geometry will be attached to it.
  - This workflow is primarily intended for single-node collision setups or missing gbxmodel.
- Assigns a different layer for each type of object in the scene.
    - Geometry objects: **Collision Model** layer.
    - Pathfinding spheres: **Pathfinding Spheres** layer.
    - Nodes/Bones: **Nodes** layer.
    
<br>

## How to Use
1. Go to **Halo CE Toolkit -> Import -> Collision Geometry Tag**.
2. Select a `.model_collision_geometry` file.
3. The importer will automatically reconstruct the collision geometry inside the scene.

**Note:** For optimal results, you need to import the corresponding `.gbxmodel` file first, so the importer can link the collision geometry to the correct nodes and coordinates.

<br>

## Demo
> **[VIDEO PLACEHOLDER]** Record a video showing the Model Collision Geometry Importer in action.


<br>