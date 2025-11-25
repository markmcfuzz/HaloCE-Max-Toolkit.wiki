# Model Collision Geometry Importer

>The previous version relied on a lot Python modules, and what it actually did was convert the collision to **gbxmodel** and silently re-import it. That functionality was taken from Mozzarilla. \
But now the collision tag is readed, parsed, and imported directly into 3ds Max with several cool features.

## Features
- Accurate geometry.
- Renames objects as `@ + regionName + permutationName` + `nodeName`.
- Links each geometry piece to its respective node.
- Removes smoothing groups.
- Creates a Multi/Sub-Object material using only the materials actually used.
- Materials are serialized by color and with their corresponding names.
- Adds the material type to the Multi/Sub-Object material name (metal thick, wood, etc.).
- Imports Halo CE material symbols if the geometry has flags such as two-side, invisible, climbable, or breakable.
- Imports pathfinding spheres in their correct positions and linked to their respective nodes.