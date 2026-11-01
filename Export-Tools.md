# Export Tools

This section documents the tools used to export data from **Autodesk 3ds Max** into Halo Custom Edition source and tag formats.

These exporters convert scene data such as geometry, nodes, markers, and animation into intermediate files that can be compiled into Halo tags using tools such as **Tool** or **Invader**. The Camera Track Exporter and the Shaders Exporter create Halo tags directly.

---

## Available Exporters

### JMS Exporter

Exports **Jointed Model Skeleton (`.JMS`)** files from a 3ds Max scene.

The exporter supports geometry, node hierarchy, markers, vertex weights, materials, and regions, and can also write **Extended Metadata** to preserve additional mesh information such as smoothing groups.

-> [JMS Exporter](JMS-Exporter)

---

### JMA Exporter

Exports **Jointed Model Animation (`.JMA`)** files from animation data in a 3ds Max scene.

Supports exporting animation transforms for nodes and can be used to generate animation source files for Halo models.

-> [JMA Exporter](JMA-Exporter)

---

### Camera Track Exporter

Exports **camera track** tags directly from the control points of a 3ds Max scene, using `invader-edit`.

This allows camera paths created in 3ds Max to be converted into Halo-compatible camera track data.

-> [Camera Track Exporter](Camera-Track-Exporter)

---

### Shaders Exporter

Creates **shader tags** from the GlyphFX materials of a Multi/Sub-Object material with `gfx` in its name, using `invader-edit`.

-> [Shaders Exporter](Shaders-Exporter)
