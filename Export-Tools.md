# JMS Exporter

> After many modified versions of Adam Papamarcos' JMS Exporter that we have been using for many years, I have now done a complete rewrite from scratch with significant performance and stability improvements.

## Features

### 1. Accurate Export Data
- Geometry  
- Normals based on smoothing groups  
- Vertex weights  
- UV coordinates  
- Node hierarchy  
- Node positions and rotations  
- Marker positions and rotations  
- Regions  
- Materials  

### 2. Validations
- Detailed error reporting for common export issues.

### 3. Object Types
- Supports exporting directly from **Editable Poly** objects - no manual conversion to **Editable Mesh** required.
  - Even collision geometry and structure BSP exports avoid _open-edge_ errors.

### 4. Optimizations
- Batched file writing for improved export speeds.
  - **8× faster** on typical models (e.g., cyborg with all LODs: **1.1 s** vs **8.92 s**).
  - **3.3× faster** on large models (e.g., ~60k polygons: **15 s** vs **50 s**).
```re
=== JMS EXPORT PERFORMANCE ===
Node extraction: 1 ms (3 nodes)
Marker extraction: 0 ms (5 markers)
Shader extraction: 90 ms (15 shaders)
Region extraction: 4 ms (3 regions)
    Pre-calculation cache: 257 ms
    Pre-calculation cache: 270 ms
    Pre-calculation cache: 233 ms
  Geometry breakdown (3 objects):
    Region mapping: 19 ms
    Material mapping: 160 ms
    Vertex creation: 203 ms
    Normal calculation: 1505 ms
    Skinning: 228 ms
    Triangle creation: 2668 ms
Geometry extraction: 3867 ms (177444 vertices, 59148 triangles)
TOTAL TIME: 3976 ms
=============================

=== WRITING JMS FILE ===
JMS file written successfully
    Version: 8200
    Nodes: 3
    Shaders: 15
    Markers: 5
    Regions: 3
    Vertices: 177444
    Triangles: 59148
    Write time: 10953 ms
```
- Improved memory management for complex scenes.
- Skin weights are now pre-cached for faster processing and more reliable bone assignment.

### 5. New Regions Workflow
- Supports **Named Selection Sets** for region assignment.
  <details> <summary>Regions Workflow</summary>
  <br>

  https://github.com/user-attachments/assets/80fc2d90-c03f-4fdf-b5cf-eddaacb1f3bd
  </details>

- Traditional face-based region selection remains fully compatible.
