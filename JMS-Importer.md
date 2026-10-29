The **JMS Importer** allows you to import Halo `.JMS` source files directly into **Autodesk 3ds Max**.

The importer reconstructs the original scene structure with high accuracy, including geometry, nodes, markers, regions, and materials. When available, it can also read **Extended Metadata** written by the JMS exporter to restore additional mesh information such as smoothing groups.

> If a JMS file does **not** contain Extended Metadata, the model will still import correctly with explicit normals and without welding vertices.

<br>

<p align="left">
<img width="200" height="200" alt="jms_file" src="https://github.com/user-attachments/assets/55c6bf50-468e-49c5-86bb-9c7d479f70c5" />
</p>

<br>

## Features

### Accurate Import Data

The importer reconstructs the main structural elements of the JMS file inside the 3ds Max scene.

**Geometry**
* Builds meshes grouped by regions
* Renames meshes using the convention
  `regionName + jmsFileName`
  - Example: `cyborg __base superhigh`
* Assigns meshes to **Named Selection Sets** based on region names
* Places meshes inside the `Geometry Model` layer
* Uses **explicit normals** when no extended metadata is present
* Supports **welded vertices** (when metadata is available)
* Restores **original smoothing groups** when Extended Metadata is present
* Applies correct **bone weights** for Skin modifier
* Links meshes to the **root node**

**Nodes**
* Reconstructs node hierarchy
* Restores node position and rotation
* Places nodes in a `Nodes` layer

**Markers**
* Restores marker position and rotation as [HCE Marker](HCE-Marker-Helpers) helpers
* Places markers in a `Markers` layer
* Automatically renames markers based on naming conventions:
  * `+` prefix for physics mass points (markers containing `mp` in the name)
  * `#` prefix for standard markers

**Regions**
* Creates **Named Selection Sets** based on region names

**Materials**
* Creates a **Multi/Sub-Object material**
* Generates only the required number of sub-materials
* Renames sub-materials based on shader names
* Adds special symbols for collision materials

**Shader Texture Paths**
* Applies **absolute bitmap paths** to materials
* Supports multiple texture formats:

```
.tif
.png
.bmp
.tga
.dds
```

## Extended Metadata Support

The importer supports **JMS Extended Metadata**, which allows the reconstruction of additional mesh information that is not present in the standard JMS format.

When metadata is available the importer can restore:

* Original smoothing groups
* Welded vertex information
* Additional triangle attributes used for accurate reconstruction

-> See [**Extended Metadata**](Extended-Metadata) for the full format specification.

---

## Performance

The importer is optimized for fast parsing and scene reconstruction.

Example test case:

Model with **7215 triangles**

| Importer                         | Import Time   |
| -------------------------------- | ------------- |
| Halo CE Max Toolkit JMS Importer | ~1.8 seconds  |
| JMS Importer by LaikaGlove       | ~8.63 seconds |

---

## Compatibility

The JMS Importer works with:
- JMS files created with `fbx-to-jms` from H1A Tool
- JMS created with Blender `Halo-Asset-Blender-Development-Toolset`
- JMS files from some bluestreak JMS Exporter versions (not guaranteed to work with all versions)
- JMS files created with ``Halo CE Max Toolkit JMS Exporter`` (with Extended Metadata support)
- Old **single-line** JMS files (tab-separated). The format is detected automatically, no conversion needed.
- Models that combine smoothing groups and explicit normals (one method per region). If both methods are used in the same region, the explicit normals are discarded.

## Reusing Nodes and Markers

When the scene already has nodes or markers with the same names as the file (for example when importing several LODs or permutations of the same model), the importer can reuse them instead of creating duplicates:
- A dialog asks if you want to reuse the existing skeleton and markers.
- Markers that already exist are not created again.
- Controlled by **Reuse Existing Nodes** and **Reuse Existing Markers** in [Settings](Settings). When **Show Completion Task Dialogs** is disabled, they are reused without asking.

## How to Use
1. Go to **Halo CE Toolkit -> Import -> Jointed Model Skeleton (JMS)**.
2. Select a `.JMS` file.
3. The importer will automatically reconstruct the model inside the scene.

<br>

## Demo
> **[VIDEO PLACEHOLDER]** Record a video showing the JMS Importer in action.

