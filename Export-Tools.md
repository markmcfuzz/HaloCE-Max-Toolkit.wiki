# JMS Exporter
Jointed Model Skeleton (JMS) is text-based intermediate geometry file format used when importing levels and other models into Halo's tag formats. The file contains information such as vertices, normals, material names, UV coordinates, markers coordinates and rigging.

> After many modified versions of Adam Papamarcos' JMS Exporter that we have been using for many years, I have now done a complete rewrite from scratch with significant performance and stability improvements.

<br>

<p align="left">
<img width="200" height="200" alt="jms_file" src="https://github.com/user-attachments/assets/55c6bf50-468e-49c5-86bb-9c7d479f70c5" />
</p>

## Features

### 1. Accurate Export Data
- Geometry (vertex information)
- Normals based on smoothing groups
- Vertex weights
- UV coordinates
- Node hierarchy
- Node positions and rotations
  - Valid prefixes: `b`, `b_`, `bip01`, `bone`, `frame`
- Marker positions and rotations
  - Valid prefixes: 
    - Standard Markers: `#`
    - Pathfinding spheres and mass point physics: `+`
- Regions
- Material names
- Bitmap Paths

### 2. Validations
- Detailed error reporting for common export issues.
- Multiple validation errors in the same text box.
  <details> <summary>Validation 1: Check for just one valid root node.</summary>
  <br>

  <img width="501" height="276" alt="image" src="https://github.com/user-attachments/assets/e0a6cd95-caad-444a-a111-870af8f174f8" /><br>
  <img width="320" height="172" alt="image" src="https://github.com/user-attachments/assets/e1de22f7-93c8-445d-99cb-e5b1b6962959" />
  </details>

  <details> <summary>Validation 2: Check for geometry linked to markers.</summary>
  <br>

  <img width="439" height="198" alt="image" src="https://github.com/user-attachments/assets/8aff2f53-0201-4d64-9d39-1f4cabbc66c4" />
  </details>

  <details> <summary>Validation 3: Check for geometry without materials.</summary>
  <br>

  <img width="321" height="225" alt="image" src="https://github.com/user-attachments/assets/409df4e1-4720-4a9b-86db-eb26dd0bd637" />
  </details>

  <details> <summary>Validation 4: Check for invalid material IDs in multi-sub-object materials.</summary>
  <br>
  
  <img width="405" height="198" alt="image" src="https://github.com/user-attachments/assets/ce84759d-03b2-455e-9496-02afe22482de" />
  </details>
  
  <details> <summary>Validation 5: Check for markers linked to nodes without geometry.</summary>
  <br>
  
  <img width="496" height="213" alt="image" src="https://github.com/user-attachments/assets/7425c7bb-63d0-4f86-b775-9c5036208c13" />
  </details>

  <details> <summary>Validation 6: Check for visible geometry linked to valid nodes.</summary>
  <br>
  
  <img width="500" height="185" alt="image" src="https://github.com/user-attachments/assets/d208d9e0-5517-4257-ae90-bcc74be896cd" />
  </details>

### 3. Object Types
- Supports exporting directly from **Editable Poly** objects - no manual conversion to **Editable Mesh** required.
  - Even collision geometry and structure BSP exports avoid _open-edge_ errors.
  - `CAT Object`
  - `Marker Helper-based`
    - _Markers based on spheres are still supported._

### 4. Optimizations
- Batched file writing for improved export speeds.
  - **8× faster** on typical models (e.g., cyborg with all LODs: **1.1 s** vs **8.92 s**).
  - **3.3× faster** on large models (e.g., ~60k polygons: **15.8 s** vs **50 s**).
  <br>

  <details> <summary>Log File</summary>
  <br>

	```css
	=== EXPORT SCENE DATA ===
	[TIMESTAMP] Node extraction: 1 ms (3 nodes)
	[TIMESTAMP] Marker extraction: 1 ms (5 markers)
	[TIMESTAMP] Shader extraction: 96 ms (15 shaders)
	[TIMESTAMP] Region extraction: 4 ms (3 regions)
	[TIMESTAMP]     Pre-calculation cache: 34 ms
	[TIMESTAMP]     Pre-calculation cache: 291 ms
	[TIMESTAMP]     Pre-calculation cache: 30 ms
	[TIMESTAMP] Geometry breakdown (3 objects):
	[TIMESTAMP]     Region mapping: 17 ms
	[TIMESTAMP]     Material mapping: 278 ms
	[TIMESTAMP]     Vertex creation: 616 ms
	[TIMESTAMP]     Normal calculation: 1022 ms
	[TIMESTAMP]     Skinning: 317 ms
	[TIMESTAMP]     Triangle creation: 7314 ms
	[TIMESTAMP] Geometry extraction: 8562 ms (82772 vertices, 59148 triangles)
	TOTAL TIME: 8736 ms
	=============================
	
	=== WRITING JMS FILE ===
	[INFO] Writing header...
	[INFO] Writing nodes...
	[INFO] Writing shaders...
	[INFO] Writing markers...
	[INFO] Writing regions...
	[INFO] Writing vertices...
	[INFO] Writing triangles...
	[INFO] Writing extended metadata...
	[INFO]     Version: 8200
	[INFO]     Nodes: 3
	[INFO]     Shaders: 15
	[INFO]     Markers: 5
	[INFO]     Regions: 3
	[INFO]     Vertices: 82772
	[INFO]     Triangles: 59148
	TOTAL WRITE TIME: 7083 ms
	=============================
	```

  </details>

- Improved memory management for complex scenes.
- Skin weights are now pre-cached for faster processing and more reliable bone assignment.

### 5. New Regions Workflow
- Supports **Named Selection Sets** for region assignment.
  <details> <summary>Regions Workflow</summary>
  <br>

  https://github.com/user-attachments/assets/80fc2d90-c03f-4fdf-b5cf-eddaacb1f3bd
  </details>

- Partially support for selected face region aka multi-region on single sealed models. It only works on models that are linked to a single node. It does not work on models with a Skin modifier and will not be supported.

### 6. Export Extended Metadata
> Extended metadata is additional information stored in JMS files that goes beyond the basic geometry data. This data can include more details from the model, like smoothing groups and other attributes that help preserve the original appearance and structure of 3D models when they are imported and exported.

- **Smoothing Groups**
  - After blank space in last bitmap path.
  - First data is the number of triangles in the model.
  - Then, for each triangle, a smoothing group value is written.
  - Each triangle in the JMS file can have an associated smoothing group value, which is an integer representing the smoothing group to which that triangle belongs. (this value is a bit flag)
  - The exporter retrieves the smoothing group information from the mesh faces in 3ds Max and includes it in the JMS file.
  
<details> <summary>Example Files</summary>
<br>

**Extended Metadata in `.JMS` File**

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
<br>

**Extended Metadata in `.json` File**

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
