# Export Tools

This section documents the tools used to export data from **Autodesk 3ds Max** into Halo Custom Edition source and tag formats.

These exporters convert scene data such as geometry, nodes, markers, and animation into intermediate files that can be compiled into Halo tags using tools such as **Tool** or **Invader**. Or can create Halo tags in the case of the Camera Track Exporter.

---

## Available Exporters

### JMS Exporter

Exports **Jointed Model Skeleton (`.JMS`)** files from a 3ds Max scene.

The exporter supports geometry, node hierarchy, markers, vertex weights, materials, and regions, and can also write **Extended Metadata** to preserve additional mesh information such as smoothing groups.

➡ [JMS Exporter](JMS-Exporter)

---

### JMA Exporter

Exports **Jointed Model Animation (`.JMA`)** files from animation data in a 3ds Max scene.

Supports exporting animation transforms for nodes and can be used to generate animation source files for Halo models.

➡ [JMA Exporter](JMA-Exporter)

---

### Camera Track Exporter

Exports **camera track animation data** from 3ds Max scenes for use in Halo camera track tags.

This allows camera paths created in 3ds Max to be converted into Halo-compatible camera track data.

➡ [Camera Track Exporter](Camera-Track-Exporter)
