# GBX/Model Importer
The **GBXModel Importer** allows you to import Halo CE `.gbxmodel` files directly into a **3ds Max scene**.

This tool reconstructs geometry, bones, regions, materials, and textures to accurately represent the original in-game model.

>_We had been using Adam Papamarcos's GBXmodel importer for almost the entire history of modding. Now the code has been written from scratch for a more direct pipeline; just locate your file, open it and you're good to go!_

<br>

<p align="left">
<img width="200" height="200" alt="gbx" src="https://github.com/user-attachments/assets/e712222a-3616-49c6-b001-f1dab9a2f537" />
</p>

<br>

## Features

### Accurate Geometry
- Reads vertex data from the **GBX/Model** file.
- Reconstructs original geometry.
- Supports all **LODs**.
- Accurate **Explicit Normals**.

  <img width="500" height="500" alt="cyborg_2" src="https://github.com/user-attachments/assets/e9f3577c-f9e1-48ad-a539-1ac816e8d73f" />

### Vertex Weights

- Assigns vertex weights to bones.
- Preserves skinning and animation compatibility.
    - <img alt="vertex_weight" src="https://github.com/user-attachments/assets/7288d1a8-af5b-49cb-a9c3-f9aab0746cc3" />
  
- cyborg.model_animations
    - `stand unarmed move-front.JMA` <br><br>
  <img alt="wal_cycle" src="https://github.com/user-attachments/assets/5f91ddc4-7b84-4539-9516-f34abbf1fdbb" />


### UV Coordinates
* Imports UV coordinates for proper texture mapping.

  - `assault_rifle` from [**Geometry Definition Department**](https://x.com/GeoDefDep) <br><br>
  <img width="700" height="700" alt="uvs_ar" src="https://github.com/user-attachments/assets/7572321c-a0cb-4095-a818-9c43c7d3c199" />

### Bones and Markers
* Rebuilds node hierarchy with proper parent-child relationships, positions and rotations.
* Restores marker positions and rotations.

### Objects and Regions

* Renames objects using the convention:
```
regionName + permutationName + levelLOD
```

Example:
```
cyborg __base superhigh
```

* Creates **Named Selection Sets** for each region.
  - `Named Selection Sets` <br><br>
  <img width="416" height="276" alt="image" src="https://github.com/user-attachments/assets/f7ef1ba6-2542-4000-9852-b6d65fa8db3d" />

### Materials
* Generates a **Multi/Sub-Object material** with only required shaders.

### Automatic texture assignment

The importer searches the [**data**](https://c20.reclaimers.net/general/mod-tools/#files-overview) folder of your Halo project and automatically assigns textures based on shader paths.

Supported formats:

```
.tif
.png
.bmp
.dds
.tga
```
- If the required textures are missing, a checker pattern will be assigned as a placeholder.
    - Example: If the shader references `tags\bitmaps\mytexture`, the tool will search for `data\bitmaps\mytexture.tif/png/dds/tga/bmp` in your project directory.<br><br>
    - `assault_rifle` from [**Geometry Definition Department**](https://x.com/GeoDefDep) <br><br>
  <img alt="uvs_ar" src="https://github.com/user-attachments/assets/dc039967-61e6-4c60-8190-7bc8ac4b3c5f" />

### Additional Features
- Asigns a different layer for each type objects in scene.
    - Geometry objects are placed in the ***Geometry Model*** layer.
    - Markers appear in the **Markers** layer.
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

1. Go to **Halo CE Toolkit → Import → GBXModel Tag**
2. Select a `.gbxmodel` file
3. The importer will automatically reconstruct the model inside the scene.

<br>

## Demo
https://github.com/user-attachments/assets/7fcea31b-6c63-4705-a10c-544d554c78de

---

<br>