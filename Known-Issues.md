This page lists the current known issues and limitations of the **Halo CE Max Toolkit**, with workarounds when there is one.

If you find a problem that is not listed here, please report it in the [**GitHub Issues**](https://github.com/markmcfuzz/HaloCE-Max-Toolkit/issues) section. Enabling the [Logger](Logger-System) and attaching the log file helps a lot.

---

## General

### 3ds Max versions older than 2023
The toolkit is built and tested for **3ds Max 2023 to 2027**. Older versions are not officially supported and may fail to load some tools.

### GlyphFX materials look too bright or washed out
3ds Max applies gamma correction to DirectX Shader materials.

**Workaround:** disable **Gamma/LUT Correction**, and on 3ds Max 2025 and later also set **Color Management** to **Unmanaged**. See [GlyphFX Shaders](GlyphFX-Shaders#3ds-max-configuration).

### Textures are not found on import
The importers look for textures in the `data` folder next to your `tags` folder, replacing `tags` with `data` in the path.

**Workaround:** keep the standard Halo CE project structure (`HaloCE\tags` and `HaloCE\data`), with the textures in the same relative path as their bitmap tags. Missing textures are shown with a checker pattern.

---

## Importers

### GBXModel Importer: some MCC models import with missing parts
Some MCC models only have uncompressed vertices in some parts (for example the cyborg `fp.gbxmodel`).

**Workaround:** disable **Skip Uncompressed Vertices** in [Settings](Settings).

### GBXModel Importer: smoothing groups
Compiled models don't store smoothing groups. The importer uses the explicit normals of the tag instead, so the shading is correct, but the faces have no smoothing groups.

### Structure BSP Importer: cluster seams
Render clusters are not welded on import, so there are open edges between clusters.

**Workaround:** convert the render mesh to Editable Poly and weld the vertices with a `0.001` threshold. Normals are preserved.

### Structure BSP Importer: big levels
**Merge Render Geometry** can be slow on big levels. Disable it in [Settings](Settings) to import one mesh per cluster.

### JMA Importer: only version 16392
The importer only reads JMA-family files with version `16392`. Files with other versions are rejected with an error in the MaxScript Listener.

### JMA Importer: node names must match exactly
Animations are applied by node name. Nodes with a different name, or hidden nodes, are skipped.

**Workaround:** rename the nodes with the [Node Renamer](Node-Renamer) or use the [Retargeting](Retargeting) tool for different skeletons.

---

## Exporters

### JMS Exporter: multi-region meshes
Regions by face selection only work on meshes linked to a **single node** and without a **Skin** modifier.

**Workaround:** use one object per region with **Named Selection Sets**.

### JMS Exporter: explicit normals are slower
Exporting with explicit normals (no smoothing groups) takes about two thirds more time than exporting with smoothing groups.

### JMS Exporter: mixing smoothing groups and explicit normals
If one region uses both smoothing groups and explicit normals, the explicit normals are discarded on re-import. Use only one method per region.

### JMA Exporter: node checksum
The node list checksum is always written as `0`, so Tool doesn't reject the animation for a checksum mismatch.

### JMA Exporter: Extended Metadata
JMA files don't support [Extended Metadata](Extended-Metadata) yet.

### Camera Track Exporter: maximum 16 control points
A camera track supports up to 16 control points. If there are more `control_point_*` objects in the scene, only the first 16 are exported.

### Shaders Exporter: invader-edit is required
The [Shaders Exporter](Shaders-Exporter) needs `invader-edit.exe`, which is not shipped with the toolkit. Bitmap tags are not created, only their references.

---

## Tools

### Sphere To Helper Converter: no undo
The conversion can't be undone with **Ctrl+Z**. Save the scene before running it.

### Retargeting: live preview has no undo
Changes made by **Live preview** can't be undone. Save the preset before tuning.

---

<br>
