This page lists the currently supported features of the **Halo CE Max Toolkit**.

---

# Tag Import Support

Feature | Status
------- | ------
GBXModel | Full Support (also Xbox `.model` tags)
Collision Geometry | Full Support
Physics | Full Support
Camera Track | Full Support
Scenario Structure BSP | Full Support
Model Animations | Full Support (extracted to source files)
Scenario | Planned

---

# Tag Export Support

Feature | Status
------- | ------
Camera Track | Full Support (requires `invader-edit`)
Shaders | Full Support (requires `invader-edit`)
Objects (`biped`, `scenery`, `weapon`, etc.) | Planned

---

# Shader Support

Shader Type | Import (GlyphFX) | Export (Shaders Exporter)
----------- | ---------------- | -------------------------
shader_environment | Full Support | Full Support
shader_model | Full Support | Full Support
shader_model_extended | In Progress | Full Support
shader_transparent_chicago | Full Support | Full Support
shader_transparent_chicago_extended | Full Support | Full Support (needs `#scex`)
shader_transparent_generic | Full Support | Full Support
shader_transparent_glass | Full Support | Full Support
shader_transparent_meter | Full Support | Full Support
shader_transparent_plasma | Full Support | Full Support
shader_transparent_water | Full Support | Full Support

See [GlyphFX Shaders](GlyphFX-Shaders) and [Shaders Exporter](Shaders-Exporter).

---

# Source File Support

Format | Import | Export | Notes
------ | ------ | ------ | ------
JMS | Full Support | Full Support | Supports Extended Metadata and the old single-line format
JMA family (JMA, JMO, JMR, JMM, JMT, JMW, JMZ) | Full Support | Full Support | Version 16392

---

# Tools

Tool | Status
---- | ------
[Sphere To Helper Converter](Sphere-To-Helper-Converter) | Full Support
[Model Animations Extractor](Model-Animations-To-Source) | Full Support
[Node Renamer](Node-Renamer) | Full Support
[Bone Weight Limiter](Bone-Weight-Limiter) | Full Support
[Retargeting](Retargeting) | Full Support
[Camera Track Builder](Camera-Track-Builder) | Full Support
[Packed UV Fixer](Packed-UV-Fixer) | Full Support
[Coplanar Checker](Coplanar-Checker) | Full Support

---

# Extended Metadata Support

Metadata Feature | Status
--------------- | ------
Smoothing Groups | Full Support
Animation Metadata | Planned

---

# 3ds Max Versions

Version | Status
------- | ------
2023 - 2027 | Supported
2022 and older | Not officially supported
