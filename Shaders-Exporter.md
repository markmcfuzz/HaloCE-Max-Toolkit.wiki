The **Shaders Exporter** creates Halo CE shader tags directly from the [GlyphFX](GlyphFX-Shaders) materials in your 3ds Max scene.

You set up the look of a model in the viewport with GlyphFX DirectX materials, and the exporter writes one shader tag per material, with all its maps, colors, flags and functions already filled in.

>_Until now, shaders had to be built by hand in Guerilla after the model was finished. With this tool, the material you see in the viewport is the shader you get in the game._

<br>

<p align="left">
<img width="200" height="200" alt="ICON PLACEHOLDER - Shaders Exporter" src="https://placehold.co/200x200/302d41/85d2ff?text=SHADERS+ICON" />
</p>

<br>

## Requirements

- **invader-edit.exe** from [Invader](https://github.com/SnowyMouse/invader). It is not shipped with the toolkit.
  - Set its path in **Halo CE Toolkit -> Settings -> General Settings -> External Tools**.
- A **Multi/Sub-Object material** with `gfx` in its name (for example `cyborg gfx`).
- Its sub-materials must be **DirectX Shader** materials using a GlyphFX `.fx` effect.

> [!TIP]
> The [GBXModel Importer](GBXModel-Importer) and the [Structure BSP Importer](Structure-BSP-Importer) already create GlyphFX materials when **Use GlyphFX Shaders** is enabled. Rename the Multi/Sub-Object material to include `gfx` and you can export those shaders back as tags.

<br>

## Features

### Shader Type Detection

The shader type of each sub-material is taken from its `.fx` effect file:

| GlyphFX effect | Shader tag |
|----------------|------------|
| `shader_model.fx` | `.shader_model` |
| `shader_model_extended.fx` | `.shader_model_extended` |
| `shader_environment.fx` | `.shader_environment` |
| `shader_transparent_chicago.fx` | `.shader_transparent_chicago` |
| `shader_transparent_generic.fx` | `.shader_transparent_generic` |
| `shader_transparent_glass.fx` | `.shader_transparent_glass` |
| `shader_transparent_meter.fx` | `.shader_transparent_meter` |
| `shader_transparent_plasma.fx` | `.shader_transparent_plasma` |
| `shader_transparent_water.fx` | `.shader_transparent_water` |

You can also force the type with a **FourCC tag** in the material name, for example `armor #soso`. The tag is removed from the file name (`armor #soso` -> `armor.shader_model`).

| FourCC | Shader tag |
|--------|------------|
| `#soso` | `shader_model` |
| `#sose` | `shader_model_extended` |
| `#senv` | `shader_environment` |
| `#schi` | `shader_transparent_chicago` |
| `#scex` | `shader_transparent_chicago_extended` |
| `#sotr` | `shader_transparent_generic` |
| `#sgla` | `shader_transparent_glass` |
| `#smet` | `shader_transparent_meter` |
| `#spla` | `shader_transparent_plasma` |
| `#swat` | `shader_transparent_water` |

> [!IMPORTANT]
> `shader_transparent_chicago_extended` uses the same effect as `shader_transparent_chicago`, so it **needs** the `#scex` tag in the material name. If the FourCC does not match the effect file, the material is skipped.

### Bitmap References

Bitmap references are taken from the texture paths of each material. Everything up to the `data` folder and the file extension are removed:

```
D:\halo\data\test\bitmaps\a.png  ->  test\bitmaps\a
```

> [!NOTE]
> Textures must be inside a `data` folder. The bitmap tags themselves are not created, only the references.

### Tag Generation

- Writes every field that has a tag equivalent: maps, colors, flags, functions, animation periods, map stages and more.
- Viewport-only parameters (lights, debug mode, preview colors) are ignored.
- Existing tags with the same name are **overwritten**.
- If two materials would create the same tag, the second one is skipped and reported.
- Tags are written to the folder you choose, which must be **inside a `tags` folder**. Missing folders are created automatically.
- The last output folder is remembered.

### Feedback

- The dialog lists every sub-material with the tag it will create, or the reason it will be skipped:
  - `empty slot`
  - `not a DirectX material`
  - `effect is not a GlyphFX shader`
  - `#fourcc does not match the effect`
  - `empty material name`
- After the export, a summary shows the number of tags created, the output folder, the time, and any failures or warnings.
- Errors and warnings are always shown, even when **Show Completion Task Dialogs** is disabled.

<br>

## How to Use

1. Set the path to `invader-edit.exe` in **Halo CE Toolkit -> Settings**.
2. Make sure your model uses a Multi/Sub-Object material with `gfx` in its name, with GlyphFX DirectX materials as sub-materials.
3. Go to **Halo CE Toolkit -> Export -> Shaders**.
4. Choose the material in **Multi/Sub-Object material**. Press **Refresh** if you changed the scene while the dialog was open.
5. Select the shaders to build in the list (**Select All** / **Select None**).
6. In **Output**, choose a folder inside your `tags` directory, for example `tags\characters\cyborg\shaders`.
7. Press **Build Shader Tags**.

<br>

## Troubleshooting

### "invader-edit.exe was not found"
Set the path in **Halo CE Toolkit -> Settings -> External Tools**.

### "No Multi/Sub-Object material with 'gfx' in its name was found in the scene"
Rename your Multi/Sub-Object material so it contains `gfx`, for example `cyborg gfx`.

### "The folder must be inside a 'tags' directory"
Choose an output folder inside the `tags` folder of your Halo CE project.

### A material is skipped
Check the reason shown next to it in the list. Most of the time the sub-material is not a DirectX Shader, or the `.fx` file is not a GlyphFX effect.

<br>

## Demo
> **[VIDEO PLACEHOLDER]** Record a video showing the Shaders Exporter in action.

---

<br>
