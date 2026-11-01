This page describes how the **Halo CE Max Toolkit** interacts with the Halo asset pipeline.

The toolkit integrates **Autodesk 3ds Max scenes**, **Halo source formats**, and **Halo tag files**, allowing assets to move between these systems.

The toolkit supports both **traditional Halo source pipelines** and **direct tag generation**, as well as importing assets back into 3ds Max for editing and reconstruction.

---

# Source File Pipeline

The primary workflow exports source files used by the Halo toolchain.

3ds Max scenes can be exported to Halo source formats such as **JMS** and **JMA**. These files can then be compiled into game tags using standard Halo build tools.

```
3ds Max Scene
↓
Exporter
↓
Source File (.JMS / .JMA)
↓
Toolchain
(Tool / Invader)
↓
Game Tag
```

This pipeline follows the traditional Halo asset workflow used for compiling assets into the game.

The exporter can also write **extended metadata**, which preserves additional scene information that is not stored in the original source formats.

---

# Direct Tag Generation

Some tools in the toolkit can generate Halo tags directly without requiring intermediate source files.

This is currently used for:

- **Camera tracks**, written with `invader-edit` ([Camera Track Exporter](Camera-Track-Exporter)).
- **Shader tags**, created from GlyphFX materials with `invader-edit` ([Shaders Exporter](Shaders-Exporter)).

```
3ds Max Scene
↓
Exporter
↓
Tag File
(camera_track / shader_*)
```

This workflow bypasses the traditional Halo source file pipeline.

---

# Import Pipeline

The toolkit can import Halo assets back into **3ds Max**.

Supported imports include both **tag files** and **source formats**.

```
Tag File
or
Source File (.JMS / .JMA)
↓
Importer
↓
Scene Reconstruction
↓
3ds Max Scene
```

During this process, the toolkit reconstructs scene information such as:

- Mesh geometry
- Skeleton hierarchies
- Markers
- Materials
- Animation data

This allows Halo assets to be inspected, edited, or converted within 3ds Max.

Tag importers read the tag files with the [Generic Parser](Generic-Parser), which runs in LuaJIT for speed. JMS and JMA files are also read and written with Lua. The shaders referenced by models and levels are rebuilt as [GlyphFX](GlyphFX-Shaders) materials.

---

# Tag to Source Extraction

Compiled animation tags can be converted back to source files without 3ds Max scenes:

```
.model_animations
↓
Model Animations Extractor
↓
Source Files (.JMA / .JMO / .JMR / ...)
```

See [Model Animations Extractor](Model-Animations-To-Source).

---

# Round-Trip Workflow

The toolkit supports a **round-trip workflow**, allowing assets to move between **3ds Max**, **Halo source files**, and **Halo tags**.

```
3ds Max Scene
↓
Export Source Files
↓
Halo Toolchain
↓
Game Tags
↓
Import Back to 3ds Max
↓
Reconstructed Scene
```

This workflow allows assets to be exported, compiled, and later re-imported while preserving important scene data.

Round-trip editing is particularly useful when working with existing Halo assets that need to be modified or analyzed.

---

# Supported Pipeline Formats

The following table summarizes how different formats interact with the toolkit.

Format | Import | Export | Notes
------ | ------ | ------ | ------
JMS | Yes | Yes | Supports Extended Metadata
JMA family (JMA, JMO, JMR, JMM, JMT, JMW, JMZ) | Yes | Yes | Can be retargeted and renamed in batch
GBXModel Tag (and Xbox Model Tag) | Yes | No | Imported for scene reconstruction, with GlyphFX materials
Model Collision Geometry Tag | Yes | No | Imported for scene reconstruction
Physics Tag | Yes | No | Imported for scene reconstruction
Scenario Structure BSP Tag | Yes | No | Imported for scene reconstruction, with GlyphFX materials
Model Animations Tag | Yes (as JMA family) | No | Extracted to source files
Camera Track Tag | Yes | Yes | Can be generated directly and imported
Shader Tags | Yes (as materials) | Yes | Exported from GlyphFX materials with invader-edit