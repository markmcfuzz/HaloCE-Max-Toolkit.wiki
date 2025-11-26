# GBX Model Importer
> We had been using Adam Papamarcos's GBXmodel importer for almost the entire history of modding.
> Now the code has been written from scratch for a more direct pipeline; just find your file and you're good to go!

**FEATURES**
- Accurate geometry.
- Accurate vertex weights.
- Accurate UV's.
- Import all objects.
- Renames objects as `regionName` + `permutationName` + `levelLOD`
- Links each geometry to the first node.
- Creates a Multi/Sub-Object material using only the materials actually used and with the shadersnames.
- Asigns a different layer for each type objects in scene (nodes, markers, geometry)
- Improved import speed.
- Support models with multi-regions (different regions assigned to different faces of the same sealed-object)
- Automatically apply textures (from your *data* folder) according to the shader, if you don't have any textures in that path, a checker will be assigned. Supports `.tif` / `.png`

https://github.com/user-attachments/assets/48c7e9f3-880e-4dc2-bce2-d8ed7a888a99

