The **Settings** window lets you configure the importers, exporters and general behavior of the toolkit without editing any file by hand.

Every change is saved instantly to `config.ini`, and it is used the next time you run a tool.

<br>

<p align="left">
<img width="200" height="200" alt="ICON PLACEHOLDER - Settings" src="https://placehold.co/200x200/302d41/85d2ff?text=SETTINGS+ICON" />
</p>

<br>

## How to Open

Go to **Halo CE Toolkit -> Settings**.

<br>

> **[IMAGE PLACEHOLDER]** Screenshot of the HCE Toolkit Settings window.

<br>

## Import Settings

### GBX/Model Importer

| Setting | Default | Description |
|---------|---------|-------------|
| **Nodes** | On | Creates the model nodes. If disabled, markers and skinning use a matching skeleton already in the scene. |
| **Markers** | On | Imports the markers of every region permutation. |
| **Geometry** | On | Imports the render geometry with its materials and skinning. |
| **Reuse Existing Nodes** | On | Reuses a skeleton in the scene with the same node names and hierarchy as the model. Disabled when **Nodes** is off. |
| **Reuse Existing Markers** | On | Reuses markers in the scene with the same name as the imported markers. Disabled when **Markers** is off. |
| **Node Prefix** | Empty | Replaces the node prefix of the tag (text up to the first space or `_`), for example `bone` turns `b_gun` into `bone gun`. Empty keeps the tag names. |

See [GBXModel Importer](GBXModel-Importer) for details.

> [!NOTE]
> The **Skip Uncompressed Vertices** option was removed in version 6.0.0. The importer now always uses the compressed vertices when a part has both, and imports parts that only have uncompressed vertices.

### Collision Importer

No options yet.

### JMS Importer

| Setting | Default | Description |
|---------|---------|-------------|
| **Reuse Existing Nodes** | On | Reuses the nodes already in the scene when they have the same names as the file. Only works when the scene has the same bone hierarchy. |
| **Reuse Existing Markers** | On | Reuses the markers already in the scene when they have the same names as the file. |

### JMA Importer

No options yet.

### Scenario Structure BSP

| Setting | Default | Description |
|---------|---------|-------------|
| **Merge Render Geometry** | On | Joins all clusters into one mesh and one Multi/Sub-Object material. Can be slower on big levels. |
| **Single-Sided Collision Mesh** | Off | Imports the single-sided collision mesh, used for most of the level collision. |
| **Sky Collision Mesh** | On | Imports the sky collision mesh. |
| **Special Collision Mesh** | Off | Imports the collision with special properties: two-sided, breakable, invisible and climbable. |
| **Portals** | On | Imports the portals used for visibility. |
| **Fog Planes** | On | Imports the fog planes. |
| **Weather Polyhedra** | On | Imports the weather polyhedra. |
| **Markers** | On | Imports the BSP markers, used by Sapien when **snap to markers** is enabled. |

See [Structure BSP Importer](Structure-BSP-Importer) for details.

### Camera Track

| Setting | Default | Description |
|---------|---------|-------------|
| **Keyframe Animation** | On | Creates the camera and its keyframe animation along the control points. If disabled, only the control points are imported. |

<br>

## Export Settings

### JMS/JMA Exporter

| Setting | Default | Description |
|---------|---------|-------------|
| **Include Extended Metadata** | On | Writes the smoothing groups as [Extended Metadata](Extended-Metadata) at the end of the JMS file. JMA files do not support extended metadata yet. |

<br>

## General Settings

### Visual

| Setting | Default | Description |
|---------|---------|-------------|
| **Use GlyphFX Shaders** | On | Builds [GlyphFX](GlyphFX-Shaders) DirectX materials from the shader tag data when the shader type is supported. If disabled, Standard materials with the base map are used. |

### Feedback

| Setting | Default | Description |
|---------|---------|-------------|
| **Show Completion Task Dialogs** | On | Shows a dialog when a task finishes. Errors and warnings are always shown. |

When this option is disabled, the [JMS Importer](JMS-Importer) and the [GBXModel Importer](GBXModel-Importer) also reuse existing nodes and markers without asking (if **Reuse Existing Nodes / Markers** are enabled).

### External Tools

| Setting | Description |
|---------|-------------|
| **invader-edit.exe** | Path to `invader-edit.exe`, used by the [Shaders Exporter](Shaders-Exporter) and the [Camera Track Exporter](Camera-Track-Exporter). Invader is not shipped with the toolkit. Use the `...` button to browse for it. |

### Developer

| Setting | Default | Description |
|---------|---------|-------------|
| **Enable Debug Logging** | Off | Prints detailed logs in the MaxScript Listener. Can slow down the tools. |
| **Save Log File** | Off | Saves the log output to a file. Can slow down the tools. |

See [Logger System](Logger-System) for details.

<br>

## config.ini

All settings are stored in:

```
Documents\HCE Max Toolkit\config.ini
```

The file is created with default values the first time the toolkit is loaded. You can also edit it by hand; some advanced options (like log levels or the log file path) are only available there.

| Section | Keys |
|---------|------|
| `[import_gbxmodel]` | `import_nodes`, `import_markers`, `import_geometry`, `reuse_existing_nodes`, `reuse_existing_markers`, `node_prefix` |
| `[import_collision]` | `import_pathfinding_spheres` |
| `[import_jms]` | `reuse_existing_nodes`, `reuse_existing_markers` |
| `[import_structure_bsp]` | `merge_all_clusters`, `import_single_sided_coll_mesh`, `import_sky_coll_mesh`, `import_special_coll_mesh`, `import_portals`, `import_fog_planes`, `import_weather_polyhedra`, `import_markers` |
| `[import_camera_track]` | `import_camera_animation` |
| `[export_jms_jma]` | `export_extended_metadata` |
| `[visual]` | `use_directx_materials` |
| `[paths]` | `invader_edit_path` |
| `[feedback]` | `show_completion_dialogs` |
| `[logger]` | `enable_logging`, `debug`, `info`, `warning`, `error`, `default`, `trace`, `enable_save_log_file`, `log_file` |

Values use `1` for enabled and `0` for disabled, except `node_prefix` and the paths, which are text.

> [!TIP]
> If something goes wrong with your settings, close 3ds Max, delete `config.ini` and open 3ds Max again. A new file with the default values will be created.

---

<br>
