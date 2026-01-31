This page provides an overview of the Import tag tools for 3ds Max. More tools will be added soon.

**Content:**
- [GBX/Model Importer](#gbxmodel-importer)
    - [Features](#features)
    - [How to Use](#how-to-use)
    - [Demo](#demo)
- [Collision Importer](#collision-importer)
    - [Features](#features-1)
- [Physics Importer](#physics-importer)
    - [Features](#features-2)
- [JMS Importer](#jms-importer)
    - [Features](#features-3)

<br>

# GBX/Model Importer
The GBX/Model Importer is a tool for 3ds Max that allows users to import Halo CE GBX/Model files directly into their 3D scenes. This tool is designed to facilitate the workflow of Halo CE modders by providing an efficient way to visualize and manipulate game assets within 3ds Max.

>_We had been using Adam Papamarcos's GBXmodel importer for almost the entire history of modding. Now the code has been written from scratch for a more direct pipeline; just locate your file, open it and you're good to go!_

<br>

<p align="left">
<img width="200" height="200" alt="gbx" src="https://github.com/user-attachments/assets/e712222a-3616-49c6-b001-f1dab9a2f537" />
</p>

<br>

## Features

### 1. Accurate geometry.
- Read the compressed vertex data from the **GBX/Model** file and decompress it to reconstruct the original geometry.
- Support for multiple levels of detail **(LODs)** within a single model.
- Partially support models with multi-regions (different regions assigned to different faces of the same sealed-object).<br>
_Note: This only will works with models linked into a single node, **NOT** with skinned models._<br><br>
  <details> <summary>3d Model</summary>
  <img width="700" height="700" alt="cyborg_2" src="https://github.com/user-attachments/assets/e9f3577c-f9e1-48ad-a539-1ac816e8d73f" />
  </details>

### 2. Accurate vertex weights.
- Properly assign vertex weights to bones for accurate skinning and animation.
  
  <details> <summary>Skinning</summary>
  <img alt="vertex_weight" src="https://github.com/user-attachments/assets/7288d1a8-af5b-49cb-a9c3-f9aab0746cc3" />
  </details>

  <details> <summary>Animation</summary>

  - cyborg.model_animations
      - `stand unarmed move-front.JMA` <br><br>

  <img alt="wal_cycle" src="https://github.com/user-attachments/assets/5f91ddc4-7b84-4539-9516-f34abbf1fdbb" />
  </details>

### 3. Accurate UV's.
- Import UV coordinates for proper texture mapping.
  <details> <summary>UV Mapping</summary>

  - `assault_rifle` from [Geometry Definition Department](https://x.com/GeoDefDep) <br><br>
  <img width="900" height="900" alt="uvs_ar" src="https://github.com/user-attachments/assets/7572321c-a0cb-4095-a818-9c43c7d3c199" />
  </details>

### 4. Accurate Bones and Markers.
- Import in the correct position/rotation and hierarchy all bones and marker objects.

### 5. Objects and Regions.
- Renames imported geometries using the convention `regionName` + `permutationName` + `levelLOD` <br> _Example:_ `cyborg __base superhigh`
- Links each geometry to the first node.
- Creates regions using `Named Selection Sets` and assigns objects to their corresponding region.
  <details> <summary>Regions</summary>

  - `Named Selection Sets` <br><br>
  <img width="416" height="276" alt="image" src="https://github.com/user-attachments/assets/f7ef1ba6-2542-4000-9852-b6d65fa8db3d" />
  </details>

### 6. Material assignment.
- Creates a Multi/Sub-Object material using only the materials actually used by the model and with the proper shaders names. (Old bluestreak script creates a Multi/Sub-Object with 10 materials by default).

### 7. Automatic texture assignment.
- Automatically applies textures based on the bitmap's path defined in the shader.
    - Shaders supported: 
      - `shader_model`
      - `shader_transparent_chicago`
      - `shader_transparent_chicago_extended`
      - `shader_transparent_generic`
      - `shader_transparent_meter`
      - `shader_transparent_glass`
      - `shader_transparent_water`
    - The tool looks for the textures inside your project's [**data**](https://c20.reclaimers.net/general/mod-tools/#files-overview) folder.
    - If the required textures are missing, a checker pattern will be assigned as a placeholder.
        - Currently supports `.tif`, `.png`, `.bmp`, `.dds` and `.tga` formats.
  - Example: 
    - If the shader references `tags\bitmaps\mytexture`, the tool will search for `data\bitmaps\mytexture.tif/png/dds/tga` in your project directory.<br><br>
  
  <details> <summary>Textures</summary>

  - `assault_rifle` from [Geometry Definition Department](https://x.com/GeoDefDep) <br><br>
  <img alt="uvs_ar" src="https://github.com/user-attachments/assets/dc039967-61e6-4c60-8190-7bc8ac4b3c5f" />
  </details>

### 8. Additional improvements.
- Asigns a different layer for each type objects in scene.
    - Geometry objects are placed in the ***Geometry Model*** layer.
    - Materials appear in the **Markers** layer.
    - Nodes/Bones appear in the **Nodes** layer.
- Improved import speed.
- Convert into **bones** the nodes with the prefix:
  - `b`
  - `b_`
  - `bone`
  - `frame`
  - `bip01`
- Convert into unique **helpers** the markers with prefix `#` symbol.

<br>

## How to Use

1. Go to **Halo CE Toolkit → Import → GBXModel Tag**.
2. Select a `.gbxmodel` file.
3. The importer will:
    - Create nodes, markers and materials.
    - Rebuild geometry from regions.
    - Assign materials.
    - Search and apply textures automatically.

<br>

## Demo
https://github.com/user-attachments/assets/7fcea31b-6c63-4705-a10c-544d554c78de

***

<br>

# Collision Importer

The Model Collision Geometry Importer is a tool for 3ds Max that allows users to import collision geometry from Halo CE directly into their 3D scenes. This tool is designed to help Halo CE modders visualize and work with collision data within 3ds Max.

>The previous version relied on a lot Python modules, and what it actually did was convert the collision to **gbxmodel** and silently re-import it. That functionality was taken from Mozzarilla. \
But now the collision tag is readed, parsed, and imported directly into 3ds Max with several cool features.

<br>

<p align="left">
<img width="200" height="200" alt="collision" src="https://github.com/user-attachments/assets/44fb8513-8f95-430e-a77b-3358ac1e4385" />
</p>

<br>

## Features
### 1. Accurate geometry.
- Renames imported objects as `@ + regionName` + `permutationName` + `nodeName`
- Links each geometry piece to its respective node.
- Removes smoothing groups.

### 2. Material assignment.
- Creates a Multi/Sub-Object material using only the materials actually used.
- Materials are serialized by color and with their corresponding names.
- Adds the material type to the Multi/Sub-Object material name like `metal_thick` `wood` `cyborg_armor` etc.
- Imports Halo CE material symbols if the geometry has flags such as  `% = two-side` `! = invisible` `^ = climbable` `breakable`
    - Example: 
        - If a geometry piece is marked as `two-sided` in the collision tag, the importer will assign a material the simbol to corresponds to that property: `floor_grate%`

### 3. Additional improvements.
- Imports pathfinding spheres in their correct positions, radius and linked to their respective nodes.

***
<br>

# Physics Importer

The Physics Importer is a tool for 3ds Max that allows users to import physics data from Halo CE directly into their 3D scenes. This tool is designed to help Halo CE modders visualize and work with physics data within 3ds Max.

<br>

<p align="left">
<img width="200" height="200" alt="physics" src="https://github.com/user-attachments/assets/667362ad-bb4c-44f7-831e-3f36fe89f013" />
</p>

<br>

## Features
### 1. Accurate Mass Points
- Create spheres for each mass point readed in the correct positions.
- Uses **forward/up** vectors from physics data for proper mass points rotation.
- Links spheres to `frame` `b_` and `bip01` nodes if existing in the scene. 
  - if not detected nodes in the scene, it will also import the mass points in their respective positions and rotations.
- Visual distinction by friction type: `Orange = Point`, `Cyan = Forward`, `Magenta = Left` , `Green = Up`

  <details> <summary>Physics</summary>
  
  - Imported tags:
    - `pelican.gbxmodel`
    - `pelican.physics` <br><br><br>

  <img width="700" height="469" alt="pelican_physics" src="https://github.com/user-attachments/assets/3752f212-38fb-4cee-a6ec-0fb834df04f9" />
  </details>

### 2. Custom Attributes Panel 
- Complete mass point data display in Modify panel including `name`, `node index`, `linked node`, `powered mass point reference`, `mass/density` values, and `friction properties`.

  <details> <summary>Modify Panel</summary>
  
  - Custom Attributes: <br><br>

  <img alt="modify_panel" src="https://github.com/user-attachments/assets/de22d368-2e0b-4d22-aec5-94583bb93f9a" />
  </details>

# JMS Importer

> - I'm focusing on adding a `JMS Importer` with a high level of accuracy and fidelity to the original JMS files, this is only possible with [Extended Metadata](#2-read-extended-metadata)
<br>

> If the JMS file does not contain `Extended Metadata`, the model will be imported without smoothing groups. Since the mesh is welded, it will appear overly smooth, similar to plasticine.
Materials will be assigned a checker texture by default.


<br>

<p align="left">
<img width="200" height="200" alt="jms_file" src="https://github.com/user-attachments/assets/55c6bf50-468e-49c5-86bb-9c7d479f70c5" />
</p>

<br>

## Features

### 1. Accurate Import Data
- **Geometry:**
  - Build meshes by regions.
    - Renamed meshes with the convention `regionName` + `jmsFileName` (e.g., `cyborg __base superhigh`).
    - Assign meshes to a `Named Selection Sets` based on their region names.
    - Assign meshes to a `Geometry Model` layer.
    - Welded vertices.
    - Apply original smoothing groups. Only works with [Extended Metadata](#2-extended-metadata)
    - Correct bone weights and assignments for skin modifiers.
    - Linked meshes to the root node.
- **Nodes:**
  - Hierarchy.
  - Position/Rotation.
  - Assign nodes to a `Nodes` layer.
- **Markers:**
  - Position/Rotation
  - Assign markers to a `Markers` layer.
  - When they contain the word `mp` in their name, markers are named with the prefix `+` used for physics mass points. Standard markers use the prefix `#`.
- **Regions:**
  - Create `Named Selection Sets` based on region names.
- **Materials:**
  - Create a Multi/Sub-Object material with only the required number of sub-materials, and rename them based on the shader names.
- **Shader Texture Paths:** 
  - Only works with [Extended Metadata](#2-read-extended-metadata)
    - Apply absolute bitmap paths to materials.
    - Support for multiple texture formats: `.tif`, `.png`, `.bmp`, `.tga`, and `.dds`.

### 2. Read Extended Metadata
> Extended metadata is additional information stored in JMS files that goes beyond the basic geometry data. This metadata can include details such as texture paths, smoothing groups, and other attributes that help preserve the original appearance and structure of 3D models when they are imported and exported.

- **Shader/Bitmap Paths**
  - After triangle data + blank space.
  - Now each shader in the JMS file can have an associated bitmap path that specifies the location of the texture file used by that shader.
    - These paths are typically absolute paths pointing to the texture files on the user's system.
  - Support for both **Physical Material** and **Standard Material** types in 3ds Max. 
    - The exporter extracts the bitmap paths from the materials assigned to the model's faces.
- **Smoothing Groups**
  - After blank space in last bitmap path.
  - First data is the number of triangles in the model.
  - Then, for each triangle, a smoothing group value is written.
  - Each triangle in the JMS file can have an associated smoothing group value, which is an integer representing the smoothing group to which that triangle belongs. (this value is a bit flag)
  - The exporter retrieves the smoothing group information from the mesh faces in 3ds Max and includes it in the JMS file.

<details> <summary>Example Files</summary>

- **Sample Extended Metadata in `.JMS` File**

[jms_extended_example.JMS.txt](https://github.com/user-attachments/files/24978847/jms_structure_extended_example.JMS.txt)

  ```
  1
  0
  0
  0 1 2
  
  ;### SHADER/BITMAP PATHS ###
  shader_hull
  absolute\bitmap\path
  
  ;### SMOOTHING GROUPS ###
  1
  1
  ```
- **Sample Extended Metadata in `.json` File**

[jms_structure_extended.json](https://github.com/user-attachments/files/24978713/jms_structure_extended.json)

[jms_extended_example.json](https://github.com/user-attachments/files/24978844/jms_structure_extended_example.json)

  ```json
      "triangles": {
      "count": 1,
      "items": [
          {
              "face_region_index": 0,
              "face_shader_index": 0,
              "vertex_indices": {
                  "v0": 0,
                  "v1": 1,
                  "v2": 2
              }
          }
      ]
  },
  "shader_bitmap_paths": {
      "items": [
          {
              "shader_name": "shader_hull",
              "bitmap_path": "absolute\\bitmap\\path"
          }
      ]
  },
  "smoothing_groups": {
      "triangle_count": 1,
      "items": [
          1
      ]
  }
  ```
  </details>

### 3. Fast Processing
- **Read and Import**
  - In a model with 7215 triangles: 
    - Import time is around `1.83 seconds` vs `7.38 seconds` with the **JMS Importer by LaikaGlove**.

> - This ensures that when the JMS files are re-imported, they retain important information for accurate reconstruction of the scene.
> - The JMS files still compiling correctly with tool/invader, meta data doesn't affect the compatibility.

