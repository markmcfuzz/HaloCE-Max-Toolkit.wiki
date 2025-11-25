# GBX/Model Importer
### New code
> We had been using Adam Papamarcos's GBXmodel importer for almost the entire history of modding.
> Now the code has been written from scratch for a more direct pipeline; just find your file and you're good to go!
## Features
- Accurate geometry.
- Accurate vertex weights.
- Accurate UV's.
- Import all objects.
- Renames objects as `regionName + permutationName + levelLOD`
- Links each geometry to the first node.
- Creates a Multi/Sub-Object material using only the materials actually used and with the shadersnames.
- Asigns a different layer each type objects in scene (nodes, markers, geometry)
- Improved import speed.
- Support models with multi-regions (different regions assigned to different faces of the same sealed-object)

