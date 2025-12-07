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
- Improved memory management for complex scenes.
- Skin weights are now pre-cached for faster processing and more reliable bone assignment.

### 5. New Regions Workflow
- Supports **Named Selection Sets** for region assignment.
  <details> <summary>Regions Workflow</summary>
  <br>

  https://github.com/user-attachments/assets/80fc2d90-c03f-4fdf-b5cf-eddaacb1f3bd
  </details>

- Traditional face-based region selection remains fully compatible.
