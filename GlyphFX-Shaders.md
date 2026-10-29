**GlyphFX** is a set of HLSL shaders that recreate the Halo CE shading system inside 3ds Max, using the **DirectX Shader** material.

It is included in the toolkit as a submodule, and it is used automatically by the importers to show models and levels in the viewport much closer to how they look in the game.

-> [**GlyphFX repository**](https://github.com/markmcfuzz/GlyphFX)

<br>

<p align="left">
<img width="200" height="200" alt="GlyphFX" src="https://raw.githubusercontent.com/markmcfuzz/GlyphFX/main/img/GlyphFxLogo.png" />
</p>

<br>

## Supported Shaders

| Shader Type | Effect file | Status |
|---|---|---|
| `shader_environment` | `shader_environment.fx` | Done |
| `shader_model` | `shader_model.fx` | Done |
| `shader_model_extended` | `shader_model_extended.fx` | In progress |
| `shader_transparent_chicago` | `shader_transparent_chicago.fx` | Done |
| `shader_transparent_chicago_extended` | `shader_transparent_chicago.fx` | Done |
| `shader_transparent_generic` | `shader_transparent_generic.fx` | Done |
| `shader_transparent_glass` | `shader_transparent_glass.fx` | Done |
| `shader_transparent_meter` | `shader_transparent_meter.fx` | Done |
| `shader_transparent_plasma` | `shader_transparent_plasma.fx` | Done |
| `shader_transparent_water` | `shader_transparent_water.fx` | Done |

> [!NOTE]
> `shader_model_extended` (`sose`) is the extended `shader_model` used by Ringworld, based on the OpenSauce model extension: normal maps, specular color map, specular lighting and a second detail map.

<br>

## Toolkit Integration

| Tool | What it does with GlyphFX |
|------|---------------------------|
| [GBXModel Importer](GBXModel-Importer) | Creates a GlyphFX material for each shader of the model, with the values and maps from the shader tag. |
| [Structure BSP Importer](Structure-BSP-Importer) | Creates a GlyphFX material for each shader of the level render geometry. |
| [Shaders Exporter](Shaders-Exporter) | Creates shader tags from GlyphFX materials (the inverse process). |

The materials are created only when **Use GlyphFX Shaders** is enabled in [Settings](Settings) (enabled by default). When disabled, or when the shader type is not supported, a Standard material with the base map is used instead.

<br>

## 3ds Max Configuration

> [!IMPORTANT]
> This step is needed for the shaders to look correct in 3ds Max.
> 1. Go to **File -> Preferences -> Gamma and LUT** and disable **Enable Gamma/LUT Correction**.
> 2. For rendering, press **F10** to open the Render Setup, go to the **Renderer** tab and select **Quicksilver Hardware Renderer**.

> [!WARNING]
> For **3ds Max 2025 and later**, go to **Rendering -> Color Management**, set `Color Management Mode` to **Unmanaged**, click **Save As System Defaults**, close and restart 3ds Max.

<br>

## Requirements

- 3ds Max 2023 or later.
- A DirectX 11 compatible GPU.
- The viewport in **Standard**, **High Quality** or **DX Mode** shading.

<br>

## Using GlyphFX by Hand

You can also use the `.fx` files in your own materials:

1. Open the **Slate Material Editor** (`M` key).
2. Right-click and select **Materials -> General -> DirectX Shader**.
3. Click the `.fx` file slot and browse to the effect, for example:
    ```
    %APPDATA%\Autodesk\ApplicationPlugins\HCEMaxToolkit\engine\shaders\GlyphFX\src\fx\shader_model.fx
    ```
4. Assign your textures and set the values to match your tag.

> [!TIP]
> - Use the **Debug Mode** parameter to inspect individual texture channels in the viewport.
> - To export the material as a shader tag later, put it inside a Multi/Sub-Object material with `gfx` in its name and use the [Shaders Exporter](Shaders-Exporter).

<br>

## Preview

The **cyborg** model in 3ds Max. Left: GlyphFX with `shader_model.fx` and `shader_transparent_chicago.fx`. Right: Standard materials (base map only).

<p align="center">
<img src="https://raw.githubusercontent.com/markmcfuzz/GlyphFX/main/img/c_shader_trans.png" alt="Cyborg with GlyphFX" width="45%"/>
<img src="https://raw.githubusercontent.com/markmcfuzz/GlyphFX/main/img/c_no_shader_trans.png" alt="Cyborg with Standard materials" width="45%"/>
</p>

---

<br>
