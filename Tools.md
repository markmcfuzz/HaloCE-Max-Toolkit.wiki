This page provides an overview of the Import tag tools for 3ds Max. More tools will be added soon.

**Content:**
- [GBX/Model Importer](#gbxmodel-importer)
    - [Features](#features)
    - [Q&A](#qa)

<br><br>

# GBX/Model Importer
The GBX/Model Importer is a tool for 3ds Max that allows users to import Halo CE GBX/Model files directly into their 3D scenes. This tool is designed to facilitate the workflow of Halo CE modders by providing an efficient way to visualize and manipulate game assets within 3ds Max.

>_We had been using Adam Papamarcos's GBXmodel importer for almost the entire history of modding. Now the code has been written from scratch for a more direct pipeline; just find your file and you're good to go!_

<br>

<p align="left">
<img width="200" height="200" alt="gbx" src="https://github.com/user-attachments/assets/e712222a-3616-49c6-b001-f1dab9a2f537" />
</p>

## Features
### 1. Accurate geometry.
- Read the compressed vertex data from the **GBX/Model** file and decompress it to reconstruct the original geometry.
- Support for multiple levels of detail **(LODs)** within a single model.
- Support models with multi-regions (different regions assigned to different faces of the same sealed-object)<br><br>
  <details> <summary>3d Model</summary>
  <img width="700" height="700" alt="cyborg_2" src="https://github.com/user-attachments/assets/e9f3577c-f9e1-48ad-a539-1ac816e8d73f" />
  </details>

### 2. Accurate vertex weights.
- Properly assign vertex weights to bones for accurate skinning and animation.
  
  <details> <summary>Skinning</summary>
  <img width="1100" height="550" alt="vertex_weight" src="https://github.com/user-attachments/assets/7288d1a8-af5b-49cb-a9c3-f9aab0746cc3" />
  </details>

  <details> <summary>Animation</summary>

  - cyborg.model_animations
      - `stand unarmed move-front.JMA` <br><br>

  <img width="480" height="480" alt="wal_cycle" src="https://github.com/user-attachments/assets/5f91ddc4-7b84-4539-9516-f34abbf1fdbb" />
  </details>

### 3. Accurate UV's.
- Import UV coordinates for proper texture mapping.
  <details> <summary>UV Mapping</summary>

  - `assault_rifle` from [Geometry Definition Department](https://x.com/GeoDefDep) <br><br>
  <img width="900" height="900" alt="uvs_ar" src="https://github.com/user-attachments/assets/7572321c-a0cb-4095-a818-9c43c7d3c199" />
  </details>

### 4. Nodes conversion.
- Convert to **bones** the nodes with the name `bip01`
- Convert to **spheres** the nodes with names `b_`, or `frame`
### 5. Import all objects.
- Renames objects as `regionName` + `permutationName` + `levelLOD`
- Links each geometry to the first node.
### 6. Material assignment.
- Creates a Multi/Sub-Object material using only the materials actually used and with the proper shaders names.
### 7. Automatic texture assignment.
- Automatically applies textures based on the bitmap's path defined in the shader.
    - The tool looks for the textures inside your project's [**data**](https://c20.reclaimers.net/general/mod-tools/#files-overview) folder.
    - If the required textures are missing, a checker pattern will be assigned as a placeholder.
        - Currently supports `.tif` and `.png` formats.
  - Example: 
    - If the shader references `tags\bitmaps\mytexture`, the tool will search for `data\bitmaps\mytexture.tif/png` in your project directory.<br><br>
  
  <details> <summary>Textures</summary>

  - `assault_rifle` from [Geometry Definition Department](https://x.com/GeoDefDep) <br><br>
  <img width="800" height="359" alt="uvs_ar" src="https://github.com/user-attachments/assets/dc039967-61e6-4c60-8190-7bc8ac4b3c5f" />
  </details>




### 8. Additional improvements.
- Asigns a different layer for each type objects in scene.
    - Geometry objects are placed in the ***Geometry Model*** layer.
    - Materials appear in the **Markers** layer.
    - Nodes/Bones appear in the **Nodes** layer.
- Improved import speed.

## How to Use

1. Go to **Halo CE Toolkit → Import → GBXModel Tag**.
2. Select a `.gbxmodel` file.
3. The importer will:
    - Create nodes and markers and materials.
    - Rebuild geometry from regions.
    - Assign materials.
    - Search and apply textures automatically.

## Demo Video
https://github.com/user-attachments/assets/48c7e9f3-880e-4dc2-bce2-d8ed7a888a99
