This page outlines the current direction of the **Halo CE Max Toolkit**.

For the full list of changes of each version, see the [**CHANGELOG**](https://github.com/markmcfuzz/HaloCE-Max-Toolkit/blob/main/CHANGELOG.md).

---

## Recently Completed

- **LuaJIT tag reading** (6.0.0): every tag importer, the shader reader and the Model Animations Extractor read tags with Lua, and JMS / JMA files are read and written with Lua. Imports and exports are much faster. See [Generic Parser](Generic-Parser).
- **Xbox `.model` tags** in the GBXModel Importer, and new importer settings to choose what to import.
- **Scenario Structure BSP** importer.
- **GlyphFX** shaders: Halo CE shaders recreated as DirectX materials in 3ds Max, used by the GBXModel and Structure BSP importers.
- **Shaders Exporter**: shader tags created from GlyphFX materials.
- **Settings** window.
- **Retargeting** tool to transfer animations between different skeletons.
- **Camera Track Builder** to generate camera tracks from a spline.
- **Node Renamer**, **Bone Weight Limiter** and **Packed UV Fixer** tools.
- Support for **3ds Max 2027**.

---

## Current Focus

- Improving the animation pipeline
    - Extended metadata support
        - Additional rig information
            - Helper animations
            - Controller animation data
- Finishing `shader_model_extended` in GlyphFX.
- Include example models for scale reference that can be imported into 3ds Max with a new utility tool.
    - This would be a simple tool that imports a set of reference models with correct scaling, such as a player model, vehicle, and weapon.

---

## Planned Features

- **Create more tags** directly from 3ds Max.
    - Planned tags include objects like:
        - `.biped`
        - `.scenario`
        - `.scenery`
        - `.sky`
        - `.device_machine`
        - `.weapon`
- **Scenario** importer.
- **Lightmap generation**
    - Implementing a lightmap baking system within 3ds Max to generate lightmaps for static geometry.
    - This would allow for better lighting previews and more efficient workflows when working with static models.
- More tools for other games in the **Tools** menu (the menu is already split by game: `HCE`, `CER`).

---

## Long-Term Goals
- Support for other Halo games JMS formats, such as Halo 2 and Halo 3.
- Integrate QT interfaces for some tools.
