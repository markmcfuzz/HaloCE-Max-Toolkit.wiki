**Jointed Model Animation (JMA)** is a text-based intermediate animation format used by Halo's toolchain to compile animations into tag formats.

A JMA file stores information such as:

* Frame count and frame rate
* Node hierarchy
* Transform data for each node per frame (position, rotation, scale)
* Actor name metadata
* Node checksum for validation

The **Halo CE Max Toolkit JMA Exporter** provides a complete animation export solution with support for multiple skeleton types, automatic node hierarchy sorting, and performance optimizations.

<p align="left">
<img width="200" height="200" alt="jma_file" src="https://github.com/user-attachments/assets/9d95d583-df57-4633-9024-5a5891e8cbd4" />
</p>

---

# Features

## Accurate Export Data

The exporter extracts all required animation data from the 3ds Max scene and converts it to the JMA format.

Supported data includes:

**Animation Keyframes**
* Position (translation) keyframes for each node
* Rotation (quaternion) keyframes for each node
* Scale (uniform) keyframes for each node
* Frame-by-frame transform data

**Node Hierarchy**
* Automatic node hierarchy sorting using depth-first traversal
* First child index calculation
* Next sibling index calculation
* Node checksum written as `0`, so Tool never rejects the animation for a checksum mismatch

**Coordinate Conversion**
* Automatic conversion from 3ds Max coordinate system to Halo coordinate system
* Quaternion negation for rotation (i, j, k components)
* Position unit conversion
* Proper parent-space transform extraction

**Supported Skeleton Types**
* Standard 3ds Max bones
* **Biped** objects (full support)
* **CAT** objects (Character Animation Toolkit)
* Objects with valid node prefixes:

```
b
b_
bip01
bone
frame
```

---

## Multiple Animation Format Support

The exporter supports all Halo animation file formats through the save dialog:

| Animation Type | Output Format | Description |
|----------------|---------------|-------------|
| **REPLACEMENT** | `.JMR` | Replacement animations |
| **OVERLAY** | `.JMO` | Overlay animations (additive) |
| **BASE** with **DX_DY** | `.JMA` | Standard animation with XY root motion |
| **BASE** with **DX_DY_DYAW** | `.JMT` | Animation with XY root motion + yaw |
| **BASE** with **DX_DY_DZ_DYAW** | `.JMZ` | Animation with XYZ root motion + yaw |
| **BASE** world-relative | `.JMW` | World-relative animation |
| **BASE** no frame info | `.JMM` | Simple animation without root motion |

All formats use the same internal structure and differ only in how they are processed by the game engine.

---

## Scene Validation

The exporter includes validation to detect common issues before export.

Supported checks include:

<details>
<summary>Validation 1 - Missing or Multiple Root Nodes</summary>

The exporter validates that exactly one root node exists in the scene.

**Error conditions:**
* No visible root node found in scene
* Multiple root nodes detected (only one allowed)

**Requirements:**
* Root node must be visible (not hidden)
* Root node must have no parent, or be the only node linked to a helper container (see [Root Nodes Linked to Helpers](#root-nodes-linked-to-helpers))
* Root node must use a valid node prefix (`b`, `b_`, `bone`, `frame`, `bip01`)

**Example error message:**
```
No valid root node found.

A root node must exist and be visible.
Root nodes must have a prefix: 'b', 'b_', 'bone', 'frame', or 'bip01'
```

</details>

<details>
<summary>Validation 2 - No Animation Keyframes Detected</summary>

The exporter validates that animation data exists in the scene.

**Error conditions:**
* Animation range has only one frame
* No keyframes detected on any visible nodes

**Requirements:**
* At least one node must have position, rotation, or scale keyframes
* Animation range must span multiple frames
* Biped and CAT objects are automatically considered animated
* Animated helpers (splines, dummies, points) also count as animation

**Example error message:**
```
No animation keyframes detected.

At least one node must have animation keyframes (position, rotation, or scale).
Animation range: frames 0 to 90
```

</details>

---

## Root Nodes Linked to Helpers

The root node can be linked to a **helper object** (Editable Spline, Dummy or Point) instead of having no parent.

This is useful to fix animations that are oriented in the wrong direction without editing their keyframes:

1. Create an **Editable Spline** (recommended), Dummy or Point.
2. Link the root node to it.
3. Rotate the helper until the animation faces the right direction.
4. Export. The helper's rotation is **baked** into the root node of every frame.

**Requirements:**
* The root node must be the only visible node linked to the helper.
* The helper must be visible.

---

## Animation Sources

The exporter reads the final transform of each node at every frame, so animations driven by other objects export correctly:
* Keyframes on the nodes
* Helpers (Dummies, Points, Splines)
* IK solvers and constraints (for example **Link Constraint**)
* Biped and CAT controllers

---

## Hierarchy Sorting and Indexing

The exporter uses an advanced hierarchy sorting algorithm that ensures correct node ordering for the JMA format.

### Depth-First Traversal

Nodes are collected using depth-first traversal with hierarchy depth prefixes:

1. Start at root node (depth 1)
2. For each node, create a prefix: `depth + nodeName`
   - Example: `01pelvis`, `02spine1`, `02l_thigh`
3. Recursively collect all children
4. Sort all nodes alphabetically by prefixed name

This ensures:
* Hierarchical ordering is preserved
* Children always come after their parent
* Siblings are sorted alphabetically within the same level

### Index Calculation

For each node, the exporter calculates:

**First Child Index**
* Index of the first child in the sorted node array
* `-1` if the node has no children

**Next Sibling Index**
* Index of the next sibling (same parent) in the sorted array
* `-1` if the node is the last child or has no parent

These indices enable the game engine to reconstruct the hierarchy from a flat node list.

---

## Transform Extraction

The exporter extracts transforms in **parent space** with proper coordinate conversion.

### Standard Objects

For regular 3ds Max objects:
* Position extracted using `in coordsys parent obj.pos`
* Rotation extracted using `in coordsys parent obj.rotation`
* Scale averaged for uniform scale value

### Biped Objects

Biped objects require special handling:
* Uses `biped.getTransform` to read transform data
* Creates temporary helper meshes for parent-space calculation
* Applies coordinate conversion (negates quaternion x, y, z)
* Handles root biped objects differently from child objects

### CAT Objects

CAT objects use specialized extraction functions:
* `getCATRotationQuat` for rotation data
* `getCATTranslation` for position data
* Handles CAT-specific transform behavior

---

## Performance Optimizations

The exporter includes performance improvements for faster animation processing.

**Optimizations include:**
* Pre-cached node hierarchy (collected once, used for all frames)
* Sorted child indices to avoid repeated lookups
* Efficient quaternion conversion
* Minimal memory allocation during frame processing

**Example export times:**

| Animation Type           | Frame Count | Export Time |
| ------------------------ | ----------- | ----------- |
| Simple walk cycle        | 30 frames   | ~0.2 s      |
| Complex character action | 90 frames   | ~0.5 s      |
| Full cinematic sequence  | 300 frames  | ~1.5 s      |

---

## Extended Metadata Support

JMA files don't support **Extended Metadata** yet. Support for helper and controller animation data is planned.

-> See [**Extended Metadata**](Extended-Metadata) for details.

---

## How to Use

### Setup

1. Ensure your scene has a valid skeleton hierarchy:
    - One root node with a valid prefix (`b`, `b_`, `bone`, `frame`, `bip01`)
    - All nodes properly parented
    - Nodes visible (not hidden)

2. Create animation keyframes:
    - Animate position, rotation, and/or scale for nodes
    - Set animation range to desired frame range
    - Ensure frame rate is set correctly (typically 30 fps)

### Export

1. Go to **Halo CE Toolkit -> Export -> Jointed Model Animation (JMA)**
2. Select the desired animation format from the file type dropdown
3. Choose a save location and filename
4. The exporter will:
    - Validate the scene
    - Extract node hierarchy
    - Process all frames in the animation range
    - Write the animation file

### Notes

* **Frame Rate**: The exporter uses the current 3ds Max frame rate setting. Ensure this matches your target frame rate (usually 30 fps).
* **Animation Range**: Only frames within the active animation range are exported.
* **Hidden Nodes**: Hidden nodes are excluded from export.
* **Transform Space**: All transforms are automatically converted to parent space.

---

## File Structure Overview

A JMA file contains:

```
16392             -- JMA version
90                -- Frame count
30                -- Frame rate
0                 -- Actor names index
<actor name>      -- Actor name string
32                -- Node count
3134139825        -- Node checksum

-- Node list (hierarchy)
pelvis
-1                -- First child index
-1                -- Next sibling index

spine1
1                 -- First child index (spine2 at index 1)
2                 -- Next sibling index (l_thigh at index 2)

-- Transform data per frame
0.000000  0.000000  0.000000    -- Translation (x, y, z)
0.000000  0.000000  0.000000  1.000000  -- Rotation (i, j, k, w)
1.000000  -- Scale

[repeated for each node, each frame]
```

---

## Troubleshooting

### "No valid root node found"

**Cause:** No root node exists in the scene, or root node is hidden.

**Solution:**
* Ensure you have exactly one root node
* Verify the root node has no parent, or is the only node linked to a helper
* Check that the root node is visible
* Ensure the root node has a valid prefix (`b`, `b_`, `bone`, `frame`, `bip01`)

### "Multiple root nodes found"

**Cause:** More than one node without a parent exists in the scene.

**Solution:**
* Identify all root-level nodes
* Parent extra nodes to the main skeleton root
* Hide nodes that should not be exported

### "No animation keyframes detected"

**Cause:** No keyframes found on any nodes.

**Solution:**
* Add keyframes to at least one node (position, rotation, or scale)
* Verify animation range spans multiple frames
* Check that animated nodes are visible
* For Biped and CAT, ensure animation controllers are active

### Export runs but animation doesn't play correctly

**Cause:** Incorrect transform space or coordinate conversion.

**Solution:**
* Verify parent-child relationships are correct
* Check node hierarchy in the JMA file
* Ensure no nodes have unusual transform controllers
* Test with a simple animation first

---

## FAQ

**Q: What's the difference between JMA and JMO files?**  
A: The file extension indicates how the animation is applied in-game. JMA is the base animation, JMO is an overlay that blends with the base, and JMR replaces specific nodes. The export process is identical.

**Q: Can I export multiple animations as separate files?**  
A: Yes, set different animation ranges and export each separately, or use animation layers if your rig supports them.

**Q: Does the exporter support IK controllers?**  
A: The exporter reads the final transform result, so IK controllers work as long as they produce valid position and rotation data.

**Q: What frame rate should I use?**  
A: Halo CE typically uses 30 fps for animations. Match your 3ds Max frame rate to this value.

**Q: Can I export facial animations?**  
A: Yes, as long as facial bones are part of the main node hierarchy with valid prefixes.

**Q: Why do I need a node checksum?**  
A: The node checksum ensures the skeleton structure matches between the model and animation. Mismatches will cause import errors in Tool. To avoid this issue, the exporter set the checksum to 0.

---

<br>
