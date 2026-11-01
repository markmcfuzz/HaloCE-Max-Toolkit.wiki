The **JMA Importer** allows you to import Halo animation files (`.JMA`, `.JMO`, `.JMR`, `.JMM`, `.JMT`, `.JMW`, `.JMZ`) directly into **Autodesk 3ds Max**.

The importer reads animation data and applies it to existing nodes in the scene, creating keyframes for position, rotation, and scale transforms.

> The importer works with existing scene nodes. Ensure your skeleton/rig is already loaded in the scene before importing animation data.

<br>

<p align="left">
<img width="200" height="200" alt="jma_file" src="https://github.com/user-attachments/assets/9d95d583-df57-4633-9024-5a5891e8cbd4" />
</p>

<br>

## Features

### Animation Application

The importer applies animation keyframes to scene nodes based on the JMA file data.

**Keyframe Application**
* Creates keyframes for **position** (translation)
* Creates keyframes for **rotation** (orientation)
* Creates keyframes for **scale** (uniform scaling)
* Applies keyframes for all frames in the animation
* Removes the keys left by a previous import before applying the new animation, so bones don't glitch between frames
* Sets animation range automatically
* Sets frame rate from file data
* Moves the time slider to frame 0 after importing

**Coordinate Conversion**
* Automatic conversion from Halo coordinate system to 3ds Max
* Quaternion conversion (negates i, j, k components)
* Applies transforms in **parent space** for correct hierarchy behavior

**Node Matching**
* Matches animation nodes to scene nodes by name
* Continues import even if some nodes are missing
* Warns about missing nodes
* Applies animation to all matched nodes

**Visible Nodes Only**
* Hidden nodes are skipped silently and keep their current animation
* Hide the bones you don't want to animate to import only part of an animation, for example the upper body only (see [Example 2](#example-2-partial-import-upper-body-only))

---

## Multiple Format Support

The importer supports all Halo animation file formats:

| Animation Type | Output Format | Description |
|----------------|---------------|-------------|
| **REPLACEMENT** | `.JMR` | Replacement animations |
| **OVERLAY** | `.JMO` | Overlay animations (additive) |
| **BASE** with **DX_DY** | `.JMA` | Standard animation with XY root motion |
| **BASE** with **DX_DY_DYAW** | `.JMT` | Animation with XY root motion + yaw |
| **BASE** with **DX_DY_DZ_DYAW** | `.JMZ` | Animation with XYZ root motion + yaw |
| **BASE** world-relative | `.JMW` | World-relative animation |
| **BASE** no frame info | `.JMM` | Simple animation without root motion |

All formats are imported identically - the extension determines how the engine uses the animation, not how it's imported.

---

## Missing Node Handling

The importer gracefully handles missing nodes in the scene.

**Workflow:**

1. Importer reads all node names from the JMA file
2. Checks which nodes exist in the current scene
3. If missing nodes are found:
    - Shows a warning dialog listing missing nodes (up to 10 displayed)
    - Asks if you want to continue with partial import
    - If you proceed, applies animation only to existing nodes

**Example warning:**

```
Warning: The following nodes were not found in the scene:

    - spine3
    - l_finger_index2
    - r_finger_index2
    ... and 5 more

Animation will only be applied to existing nodes.
Proceed with import?
```

This allows you to:
* Import animations onto simplified rigs (fewer bones)
* Import partial animations (e.g., upper body only)
* Test animations on modified skeletons

---
## Technical Details

### Frame Range and Timing

The importer automatically configures timing settings based on the JMA file.

**Automatic Configuration:**
* Sets **animation range** from `0` to `frameCount - 1`
* Sets **frame rate** from file data (typically 30 fps)
* Creates keyframes at integer frame indices (0, 1, 2, etc.)

**Example:**
* JMA file with 90 frames at 30 fps
* Animation range set to: `0` to `89`
* Frame rate set to: `30 fps`
* Total duration: `3 seconds`

---

### Transform Application

The importer applies transforms in **parent coordinate space** to maintain correct hierarchy behavior.

### Position (Translation)

Keyframes are created on the **position controller**:
```maxscript
in coordsys parent sceneNode.position = nodeTranslation
```

### Rotation (Orientation)

Rotation is converted from Halo quaternions and applied to the **rotation controller**:
```maxscript
-- Convert: negate i, j, k components
nodeRotation = quat -haloRot.x -haloRot.y -haloRot.z haloRot.w
in coordsys parent sceneNode.rotation = nodeRotation
```

### Scale

Scale is converted from uniform float to Point3:
```maxscript
nodeScale = [scale, scale, scale]
in coordsys parent sceneNode.scale = nodeScale
```

---

## Performance

The importer is optimized for fast animation application.

**Example import times:**

| Animation Type           | Frame Count | Import Time |
| ------------------------ | ----------- | ----------- |
| Simple walk cycle        | 30 frames   | ~0.5 s      |
| Complex character action | 90 frames   | ~1.3 s      |
| Full cinematic sequence  | 300 frames  | ~3.5 s      |

Performance scales linearly with frame count and node count.

---

## Extended Metadata Support

JMA files don't support **Extended Metadata** yet. It is planned for a future update to restore helper and controller animations.

-> See [**Extended Metadata**](Extended-Metadata) for details.

---

## Compatibility

The JMA Importer works with:
* JMA files exported from `Halo CE Max Toolkit`
* JMA files exported from `Halo Asset Blender Development Toolset`
* JMA files extracted with `Model Animations to Source` tool from `Halo CE Max Toolkit`
* JMA files from other Halo titles as long as they have compatible structure (tested up to Halo 4)
* JMA files converted with the [Retargeting](Retargeting) tool
* JMA files renamed with the [Node Renamer](Node-Renamer)

> [!NOTE]
> Only JMA version `16392` is supported. Files with another version are rejected and the error is printed in the MaxScript Listener.

Since version 6.0.0, JMA-family files are read with LuaJIT (see [Generic Parser](Generic-Parser#jms-and-jma-files)). A value that is not a number stops the import, and the error shows its line number in the file.

---

## How to Use

### Setup

1. **Load the skeleton/rig** into your scene:
   - Import the model/skeleton using the JMS Importer or GBXModel Importer.
   - Or load an existing rigged character
   - Ensure node names match those in the JMA file

2. **Select animation file**:
   - Go to **Halo CE Toolkit -> Import -> Jointed Model Animation (JMA)**
   - Browse to a `.JMA` (or `.JMO`, `.JMR`, etc.) file
   - Click Open

### Import Process

1. The importer validates the file and reads animation data
2. If missing nodes are detected, a warning is shown
3. You choose whether to proceed with partial import
4. Animation is applied to all matched nodes
5. Animation range and frame rate are set automatically

### Result

After import:
* Keyframes are created on all matched nodes
* Timeline shows the animation range
* You can scrub the timeline to preview the animation
* Animation controllers contain the keyframe data

---

## Troubleshooting

### "Failed to read animation file"

**Cause:** File is corrupted, not a valid JMA file, or unsupported version.

**Solution:**
* Check the MaxScript Listener: the error shows the line number of the bad value, or the unsupported version
* Verify the file is a valid JMA/animation file
* Check file is not zero bytes or truncated
* Try opening in a text editor to verify structure
* Re-export from source if possible

### "No animation applied"

**Cause:** No nodes in the scene match names in the JMA file.

**Solution:**
* Import the model/skeleton first using JMS Importer
* Verify node names match the names in the file
* Check that nodes are not hidden
* Look at MaxScript Listener for missing node warnings

### "Animation applied but looks incorrect"

**Cause:** Skeleton structure or scale mismatch.

**Solution:**
* Ensure the skeleton matches the animation (same node hierarchy)
* Check node checksum matches between model and animation
* Verify model was imported with correct scale
* Check for non-uniform parent scales causing issues

### "Warning: Missing nodes"

**Cause:** Scene has fewer nodes than the animation file.

**Solution:**
* This is often expected when using simplified rigs
* Click "Yes" to proceed with partial import
* Animation will apply to existing nodes
* Missing node animation data is skipped

### "Import cancelled by user"

**Cause:** You clicked "No" on the missing nodes warning.

**Solution:**
* Click "Yes" to proceed with partial import
* Or import the full skeleton first, then retry animation import

---

## Workflow Examples

### Example 1: Full Animation Import

1. Import skeleton: **Halo CE Toolkit -> Import -> GBX-Model Tag / Jointed Model Skeleton (JMS)**
2. Select `cyborg.gbxmodel/JMS`
3. Import animation: **Halo CE Toolkit -> Import -> Jointed Model Animation (JMA)**
4. Select `stand unarmed idle.JMA`
5. Animation applies to all nodes automatically
6. Preview in viewport

### Example 2: Partial Import (Upper Body Only)

1. Import skeleton: **Halo CE Toolkit -> Import -> GBX-Model Tag / Jointed Model Skeleton (JMS)**
2. Select `elite.gbxmodel/JMS`
3. Import animation: **Halo CE Toolkit -> Import -> Jointed Model Animation (JMA)**
4. Select `stand pistol idle.JMA`
5. Select all bones and delete keyframes from 1 onwards, leaving only keyframe 0 for idle pose.
6. Hide pelvis down hierarchy in the scene (e.g., `bip01 pelvis`, `bip01 l thigh`, `bip01 r thigh` etc)
7. Import animation: **Halo CE Toolkit -> Import -> Jointed Model Animation (JMA)**
8. Select `stand pistol throw-grenade.JMA`
9. Animation only applies to unhidden nodes
10. Preview in viewport - upper body animates while legs remain idle, allowing you to mix and match animations.

---

## FAQ

**Q: Do I need the model imported before importing animation?**  
A: Yes. The importer applies keyframes to existing scene nodes. Import the skeleton with the GBXModel Importer or the JMS Importer first.

**Q: Can I import multiple animations into one scene?**  
A: You can import one animation at a time. Each import removes the existing keyframes of the visible matched nodes and applies the new ones. To work with multiple animations, save separate scene files or use animation layers.

**Q: What if node names don't match exactly?**  
A: The importer matches by name. Rename the nodes in your scene to match the JMA file, rename the nodes of the files with the [Node Renamer](Node-Renamer), or use the [Retargeting](Retargeting) tool if the skeletons are different.

**Q: Will this work with Biped or CAT rigs?**  
A: Yes, as long as the node names match. The importer applies transforms to any scene object.

**Q: Can I import animation on a subset of nodes?**  
A: Yes. The importer will apply animation to all matched nodes and skip missing ones.

**Q: How do I preview the animation?**  
A: Scrub the timeline in 3ds Max viewport or press Play. The animation is now part of your scene's animation controllers.

**Q: What's the difference between importing JMA vs JMO?**  
A: The importer treats them identically. The extension determines how the game engine uses them (base vs overlay), not how they're imported.

**Q: Can I edit the animation after import?**  
A: Yes. Keyframes are standard 3ds Max keyframes. You can edit, add, or delete keyframes using standard animation tools.

---

<br>
