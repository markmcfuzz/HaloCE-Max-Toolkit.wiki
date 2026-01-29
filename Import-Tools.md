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





