The **Structure BSP Importer** allows you to import Halo CE `.scenario_structure_bsp` tags directly into a **3ds Max scene**.

This tool reconstructs the collision geometry, render geometry, portals, fog planes, weather polyhedra and markers of a level, so you can inspect, edit or rebuild a BSP inside 3ds Max.

>_Before this importer, the only way to get a level back into 3ds Max was through third-party converters that lost most of the level data. Now the tag is read and parsed directly, and every part of the BSP lands in its own object, layer and material._

<br>

<p align="left">
<img width="200" height="200" alt="ICON PLACEHOLDER - Structure BSP Importer" src="https://placehold.co/200x200/302d41/85d2ff?text=BSP+ICON" />
</p>

<br>

## Features

### Collision Geometry

Reads the BSP collision data (vertices, edges and surfaces) and builds solid meshes from the edge structure stored in the tag.

Surfaces are split into separate meshes by type:

| Mesh | Contents |
|------|----------|
| `level_collision <bspName>` | Single-sided surfaces. Backface culling is enabled. |
| `level_collision special <bspName>` | Surfaces with special flags (`%`, `*`, `^`, `-`). Duplicated back faces are detected and removed before the mesh is built. |
| `level_collision +sky <bspName>` | Sky surfaces, using the `+sky` material. |

### Collision Materials

Generates a **Multi/Sub-Object material** from the tag's collision materials.

- Slot 1 is always reserved for **`+sky`** (semi-transparent blue).
- The remaining slots use the shader name of each collision material, with the HEK surface symbols added from the surface flags:

    | Symbol | Meaning |
    |--------|---------|
    | `%` | Two-sided surface |
    | `*` | Two-sided + invisible |
    | `^` | Climbable surface |
    | `-` | Breakable surface |

- Each material slot gets a **unique color** based on its name, so surfaces are easy to tell apart in the viewport.
- Each collision mesh gets a compact material with only the slots it uses.

### Render Geometry

Reads the render vertices (position, normal and UV) from the `lightmaps` block. There are two import modes, set in [Settings](Settings):

**Merged Mode** _(**Merge Render Geometry** enabled, default)_
- All clusters are joined into a single mesh named `level_render <bspName>`.
- One `main <bspName>` Multi/Sub-Object material is built, with 5 reserved special slots followed by the shader slots:

    | Slot | Material |
    |------|----------|
    | 1 | `+sky` |
    | 2 | `+portal` |
    | 3 | `+exactportal` |
    | 4 | `+weatherpoly` |
    | 5 | `+unused` |

- **Symbol restoration:** render materials are matched against the collision materials. If a collision material with the same name exists, its symbol (`%`, `^`, etc.) is restored on the render material.
- **Render-only detection:** materials with no collision counterpart get the `!` (render only) symbol automatically.

**Per-Cluster Mode** _(**Merge Render Geometry** disabled)_
- Each lightmap cluster becomes its own mesh named `cluster_N <bspName>`.
- Each cluster has its own Multi/Sub-Object material with only the shaders it uses.

> [!TIP]
> - Cluster seams are not welded on import. Convert the render mesh to **Editable Poly** and weld the vertices with a `0.001` threshold, normals are preserved.
> - Use **Merge Render Geometry** to work with a single mesh and a single material, which is closer to how the level was originally built.

### Shaders and Textures

Render materials are built from the shader tags referenced by the BSP:
- With **Use GlyphFX Shaders** enabled, each material is a **DirectX Shader** with the matching [GlyphFX](GlyphFX-Shaders) effect (`shader_environment`, `shader_model`, `shader_transparent_*`, etc.) and the values from the shader tag.
- With it disabled, a **Standard material** is created with the base map from the `data` folder.
- If a texture is missing, a checker pattern is assigned as a placeholder.

### Portals
Builds the cluster portals from the `clusterPortals` block.
- Each portal becomes a mesh named `portal_N`.
- Material: semi-transparent green (`+portal`).
- All portals are linked to a `/Portal` container.

### Fog Planes
Builds the fog planes from the `fogPlanes` block.
- Each plane becomes a mesh named `fog_plane_N`.
- Material: semi-transparent orange (`+unused$`).
- All fog planes are linked to a `/Fog Plane` container.

### Weather Polyhedra
Rebuilds the weather polyhedra from their plane definitions.
- Each polyhedron becomes a closed mesh named `weather_polyhedra_N`.
- The faces are found by intersecting the planes, so the result matches the volume used by the game.
- Material: semi-transparent red (`+weatherpoly`).
- All weather polyhedra are linked to a `/Weather Polyhedra` container.

### Markers
Creates an [HCE Marker](HCE-Marker-Helpers) helper for each entry in the BSP `markers` block.
- Each marker keeps its name, position and rotation from the tag.
- All markers are linked to a `/Markers` container.

### Layers
All imported objects are placed in a layer hierarchy under `BSP Scene`:

| Layer | Contents |
|-------|---------|
| `BSP Scene` | Parent layer and containers |
| `BSP Collision` | Collision meshes |
| `BSP Render` | Render geometry |
| `BSP Portals` | Portals |
| `BSP Fog Planes` | Fog planes |
| `BSP Weather Polyhedra` | Weather polyhedra |
| `BSP Markers` | Markers |

### Scene Organization

- Collision and render meshes are linked to a **`/BSP`** container.
- Every container is linked to the **`frame`** node, which is created if it does not exist.
- Containers use wire colors that match their material colors, so they are easy to find in the viewport.

<br>

## Settings

Open **Halo CE Toolkit -> Settings** to choose which parts of the BSP are imported. See [Settings](Settings) for the full list.

| Setting | Default | Description |
|---------|---------|-------------|
| **Merge Render Geometry** | On | Joins all lightmap clusters into one mesh (`level_render`) with one material. |
| **Single-Sided Collision Mesh** | Off | Imports the single-sided collision mesh. |
| **Sky Collision Mesh** | On | Imports the sky collision mesh. |
| **Special Collision Mesh** | Off | Imports the special (`%`, `*`, `^`, `-`) collision mesh. |
| **Portals** | On | Imports the portals. |
| **Fog Planes** | On | Imports the fog planes. |
| **Weather Polyhedra** | On | Imports the weather polyhedra. |
| **Markers** | On | Imports the BSP markers. |

<br>

## How to Use

1. Go to **Halo CE Toolkit -> Import -> Structure BSP Tag**
2. Select a `.scenario_structure_bsp` file
3. The importer will automatically reconstruct the BSP inside the scene.

> [!NOTE]
> Keep the `tags` and `data` folders of your Halo CE project in the same parent folder, so the importer can find the shader tags and textures.

<br>

## Demo
> **[VIDEO PLACEHOLDER]** Record a video showing the Structure BSP Importer in action.

---

<br>
