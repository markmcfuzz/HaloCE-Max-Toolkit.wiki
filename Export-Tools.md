# JMS Exporter
### New code
> After many modified versions of Adam Papamarcos' JMS Exporter that we have been using for many years, I have now done a complete rewrite from scratch with significant performance and stability improvements.

## Features
- Accurate export:
  - Geometry.
  - Normals based on smoothing groups.
  - Vertex weights.
  - UV export.
  - Node hierarchy.
  - Node positions/rotations.
  - Markers positions/rotations.
  - Regions. 
  - Materials.
- Validations for common export issues with detailed error reporting.
- Supports exporting directly from `Editable Poly` objects without conversion to `Editable Mesh`.
  - Even for collision geometry and structure bsp _open-edge_ errors will no longer appear.
- Optimized file writing with batched output.
- Improved memory management for complex scenes.
- Skin weight data is now pre-cached for faster processing and more reliable bone assignments.
- **8× faster** on typical models (e.g., cyborg model with all LODs: **1.1 s** vs **8.92 s**).
- **3.3× faster** on large models (e.g., 60K-polygon models: **~15 s** vs **50 s**).
- **New regions workflow:**
  - Supports `Named Selection Sets` for region assignment.
  - Face-based region selection remains fully compatible.