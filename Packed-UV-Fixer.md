The **Packed UV Fixer** fixes the UVs of **Halo Campaign Evolved** models that use horizontally packed textures.

These models use textures made of several square images packed side by side in a horizontal strip, but their UVs are stored in "image" units: U runs from `0` to `N` instead of `0` to `1`. Once imported into 3ds Max, the textures look stretched or repeated. This tool scales the U coordinates of each material so the textures map correctly.

<br>

<p align="left">
<img width="200" height="200" alt="ICON PLACEHOLDER - Packed UV Fixer" src="https://placehold.co/200x200/302d41/85d2ff?text=UV+ICON" />
</p>

<br>

## Features

### U Scale Modes

The U coordinates of each material ID are scaled from `U = 0`. The V coordinates are not changed.

| Mode | Factor |
|------|--------|
| **From the texture (height / width)** | Uses the size of the material's bitmap. A strip of 4 square images is 4 times wider than tall, so the factor is `1/4`. |
| **From the UV range (1 / tiles used)** | Uses the number of `0..1` tiles the UVs cover in U. |
| **Manual factor** | Uses the factor you type. |

### Smart UV Editing

- Edits the UVs of the topmost **Unwrap UVW** modifier on the selected map channel, or the base **Editable Mesh / Editable Poly** when there is none.
- Modifiers above them, like **Skin**, are kept.
- Works per material ID, so each material uses its own texture size.
- **Skip material IDs already within 0-1 in U** (enabled by default) leaves materials that are already correct untouched, so running the tool twice does not break the UVs.

### Analyze Before Fixing

**Analyze Selection** reports, for each material ID:
- The U range of its UVs.
- The texture name and size.
- The factor that will be applied, or why it will be skipped.

<br>

## How to Use

1. Import the model and select its meshes.
2. Go to **Halo CE Toolkit -> Tools -> CER -> Packed UV Fixer**.
3. Choose the **U Scale** mode and the **Map channel** (usually `1`).
4. Press **Analyze Selection** and check the report.
5. Press **Fix UVs**.

> [!NOTE]
> The **From the texture** mode needs the materials to have a bitmap assigned (in the diffuse slot or any other slot) and the texture file must exist on disk.

<br>

## Demo
> **[IMAGE PLACEHOLDER]** Before and after comparison of a Halo Campaign Evolved model.

> **[VIDEO PLACEHOLDER]** Record a video showing the Packed UV Fixer in action.

---

<br>
