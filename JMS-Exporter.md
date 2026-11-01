**Jointed Model Skeleton (JMS)** is a text-based intermediate geometry format used by Halo's toolchain to compile models and level data into tag formats.

A JMS file stores information such as:

* Vertex positions
* Normals
* UV coordinates
* Material names
* Node hierarchy
* Marker positions
* Skinning data

The **Halo CE Max Toolkit JMS Exporter** is a complete rewrite of the original exporter developed by Adam Papamarcos, providing significant improvements in performance, stability, and scene validation.

<p align="left">
<img width="200" height="200" alt="jms_file" src="https://github.com/user-attachments/assets/55c6bf50-468e-49c5-86bb-9c7d479f70c5" />
</p>

---

# Features

## Accurate Export Data

The exporter extracts all required scene data from the 3ds Max scene and converts it to the JMS format.

Supported data includes:

**Geometry**
* Vertex positions
* Normals calculated from smoothing groups
* **Explicit normals** (Edit Normals) when the mesh has no smoothing groups
* Vertex welding: duplicated vertices are merged, so files are smaller (about 57% fewer vertices on the cyborg model)
* Vertex weights
* UV coordinates

**Nodes**
* Node hierarchy
* Node positions and rotations

Valid node prefixes:

```
b
b_
bip01
bone
frame
```

**Markers**
* Marker positions and rotations

Supported prefixes:

  - Standard Markers: `#`
  - Pathfinding spheres and mass point physics: `+`

**Regions**
* Region assignments based on scene organization using `Named Selection Sets`

**Materials**
* Material names
* Bitmap paths

---

## Scene Validation

The exporter includes a validation system that detects common issues before export.

Multiple validation errors can be reported simultaneously in the interface.

Supported checks include:

<details>
<summary>Validation 1 - Multiple or Missing Root Nodes</summary>

<img width="501" height="276" src="https://github.com/user-attachments/assets/e0a6cd95-caad-444a-a111-870af8f174f8" />
<img width="320" height="172" src="https://github.com/user-attachments/assets/e1de22f7-93c8-445d-99cb-e5b1b6962959" />

</details>

<details>
<summary>Validation 2 - Geometry Linked to Markers</summary>

<img width="439" height="198" src="https://github.com/user-attachments/assets/8aff2f53-0201-4d64-9d39-1f4cabbc66c4" />

</details>

<details>
<summary>Validation 3 - Geometry Without Materials</summary>

<img width="321" height="225" src="https://github.com/user-attachments/assets/409df4e1-4720-4a9b-86db-eb26dd0bd637" />

</details>

<details>
<summary>Validation 4 - Invalid Material IDs</summary>

<img width="405" height="198" src="https://github.com/user-attachments/assets/ce84759d-03b2-455e-9496-02afe22482de" />

</details>

<details>
<summary>Validation 5 - Markers Linked to Nodes Without Geometry</summary>

<img width="496" height="213" src="https://github.com/user-attachments/assets/7425c7bb-63d0-4f86-b775-9c5036208c13" />

</details>

<details>
<summary>Validation 6 - Visible Geometry Linked to Invalid Nodes</summary>

<img width="500" height="185" src="https://github.com/user-attachments/assets/d208d9e0-5517-4257-ae90-bcc74be896cd" />

</details>

---

## Supported Object Types

The exporter works directly with several object types in 3ds Max.

Supported objects:
* **Editable Poly** (no conversion to Editable Mesh required)
* **CAT objects**
* **Biped objects**
* **Helper-based markers** ([HCE Marker / HCE Physics](HCE-Marker-Helpers))

Markers based on spheres are also supported, but they will be deprecated in future updates. Convert them with the [Sphere To Helper Converter](Sphere-To-Helper-Converter).

Collision and structure BSP exports avoid common **open-edge errors** by using `editable poly` objects.

---

## Performance Optimizations

The exporter includes several optimizations designed to improve performance when exporting large scenes.

### Batched File Writing

Batched file writing significantly improves export speeds.

Example benchmarks:

| Model                       | Export Time             |
| --------------------------- | ----------------------- |
| Cyborg (all LODs)           | **1.1 s** vs **8.92 s** |
| Large model (~60k polygons) | **15.8 s** vs **50 s**  |

### LuaJIT Writer (6.0.0)

Since version 6.0.0 the JMS vertices are built and the file is written with LuaJIT (see [Generic Parser](Generic-Parser#jms-and-jma-files)), and the scene is read with undo turned off. The files written are the same as before.

Explicit normals are also read through the 3ds Max **.NET API**, which copies the normals of the whole mesh at once instead of one vertex at a time. Exporting with explicit normals is now much faster than before.

| Model | Before | Now |
|-------|--------|-----|
| 33k-vertex JMS | 10.4 s | **1.9 s** |

### Processing Improvements

* Improved memory management for large scenes
* Skin weights are **pre-cached** for faster processing
* More reliable bone assignment during export

<details>
<summary>Example Log Output</summary>

```css
=== EXPORT SCENE DATA ===
[TIMESTAMP] Node extraction: 1 ms (3 nodes)
[TIMESTAMP] Marker extraction: 1 ms (5 markers)
[TIMESTAMP] Shader extraction: 96 ms (15 shaders)
[TIMESTAMP] Region extraction: 4 ms (3 regions)

[TIMESTAMP] Geometry breakdown (3 objects):
[TIMESTAMP]     Vertex creation: 616 ms
[TIMESTAMP]     Normal calculation: 1022 ms
[TIMESTAMP]     Skinning: 317 ms
[TIMESTAMP]     Triangle creation: 7314 ms

[TIMESTAMP] Geometry extraction: 8562 ms (82772 vertices, 59148 triangles)

TOTAL TIME: 8736 ms
```

</details>

---

## Regions Workflow

The exporter supports assigning regions using **Named Selection Sets**.

<details>
<summary>Regions Workflow Example</summary>

https://github.com/user-attachments/assets/80fc2d90-c03f-4fdf-b5cf-eddaacb1f3bd

</details>
<br>

Partial support also exists for **multi-region meshes** using face selection.

Limitations:

* Only works on meshes linked to a **single node**
* Not supported for meshes using a **Skin modifier**

---

## Extended Metadata

The exporter writes **Extended Metadata** to JMS files to preserve additional mesh information that is not stored in the standard JMS format.

Currently this includes:
* **Smoothing groups**

This allows the **JMS Importer** to reconstruct the original shading of the mesh when the file is re-imported into 3ds Max.

- Controlled by **Include Extended Metadata** in [Settings](Settings) (enabled by default).
- Skipped automatically when the mesh has no smoothing groups (explicit normals).

-> See [**Extended Metadata**](Extended-Metadata) for a full description of the metadata format.

---

## How to Use

1. Make sure the scene has one root node with a valid prefix, and that every visible mesh has a material.
2. Go to **Halo CE Toolkit -> Export -> Jointed Model Skeleton (JMS)**.
3. Choose a save location and filename.
4. If the validation finds problems, they are listed in a dialog. Fix them and export again.

> [!TIP]
> Run the [Bone Weight Limiter](Bone-Weight-Limiter) on skinned models before exporting, Halo CE supports 2 bones per vertex at most.

<br>