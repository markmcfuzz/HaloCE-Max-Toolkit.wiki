The **Model Animations Extractor** allows you to extract animation data from Halo CE `.model_animations` tag files and convert them into source animation files (`.JMA`, `.JMO`, `.JMR`, `.JMM`, `.JMT`, `.JMZ`, `.JMW`).

This tool reads the binary tag data and reconstructs complete animation sequences with proper node hierarchy, keyframes, and root motion data.

>_This tool extracts animations directly from compiled tag files, making it possible to recover source animation data for modding purposes without requiring the original Max scene files._

<br>

<p align="left">
<img width="200" height="200" alt="ICON PLACEHOLDER - Model Animations Extractor" src="https://placehold.co/200x200/302d41/85d2ff?text=ANIM+EXTRACTOR+ICON" />
</p>

<br>

## Features

### Multiple Animation Format Support

Automatically detects and exports the correct animation format based on the animation type and frame info:

| Animation Type | Output Format | Description |
|----------------|---------------|-------------|
| **REPLACEMENT** | `.JMR` | Replacement animations |
| **OVERLAY** | `.JMO` | Overlay animations (additive) |
| **BASE** with **DX_DY** | `.JMA` | Standard animation with XY root motion |
| **BASE** with **DX_DY_DYAW** | `.JMT` | Animation with XY root motion + yaw |
| **BASE** with **DX_DY_DZ_DYAW** | `.JMZ` | Animation with XYZ root motion + yaw |
| **BASE** world-relative | `.JMW` | World-relative animation |
| **BASE** no frame info | `.JMM` | Simple animation without root motion |

### Node Flag System

- Efficiently handles **animated** vs **static** node components.
- Supports up to **64 nodes** with individual flags for:
  - Translation animation
  - Rotation animation
  - Scale animation
- Static components use default values, reducing file size.

### Accurate Frame Data

- Reads rotation data as **normalized quaternions** (i, j, k, w).
- Supports **compressed** animation data: compressed rotations are decompressed and the keyframes are interpolated to rebuild every frame.
- Reads translation data in proper **Max units** (x 100 conversion).
- Reads scale data as **uniform scale values**.
- Preserves exact timing and frame rates.

### Root Motion Support

Extracts and accumulates per-frame root motion deltas for base animations:

- **Δx, Δy** - Horizontal translation deltas
- **Δz** - Vertical translation delta
- **Δyaw** - Rotation delta around vertical axis

Root motion is automatically applied to the root node (node 1) during extraction, creating seamless looping animations.

### Overlay Composition

Overlay animations (`.JMO`) require special handling:

- **Automatically finds matching idle base animation** by name.
- **Composes overlay deltas** with the idle rest pose.
- **Component-specific composition rules**:
  - **Translation**: Adds overlay delta to idle position
  - **Rotation**: Multiplies overlay quaternion with idle rotation
  - **Scale**: Multiplies overlay factor with idle scale
- Ensures overlays export as **absolute keyframes** ready for use.
- This allows accurate overlay animations.


### Frame Count Conventions

- **BASE/REPLACEMENT**: Appends an extra frame at the end with accumulated frame-info offset for seamless looping.
- **OVERLAY**: Prepends the idle base pose as frame 0 to provide a reference rest pose.

### Skeleton Reconstruction

- Rebuilds complete **node hierarchy** with proper parent-child relationships.
- Preserves **node names** and **indices**.
- Maintains **sibling relationships** for correct skeleton structure.

<br>

## How to Use

1. Go to **Halo CE Toolkit -> Tools -> HCE -> Model Animations Extractor**
2. Select a `.model_animations` tag file from your tags directory
3. Choose an output directory for the extracted animation files
4. The tool will automatically:
   - Detect each animation type
   - Apply the correct file extension
   - Export all animations with proper keyframe data

<br>

## Output Format

Each exported animation file is a plain text JMA-format file with three sections:

### Header
```
16392           <- version
30              <- frameCount (actual frames + 1)
30              <- frame rate (fps)
1               <- actor names index
unnamedActor    <- actor name
44              <- node count
0               <- node list checksum
```

### Node List
One entry per node with name and hierarchy information:
```
frame bone24    <- node name
2               <- first child node index (-1 = none)
-1              <- next sibling node index (-1 = none)
```

### Keyframes
One block of node data per frame, with three lines per node:
```
x    y    z         <- translation (tab-separated, 6 decimal places)
i    j    k    w    <- rotation quaternion (i,j,k,w order)
s                   <- uniform scale
```

<br>

## Technical Details

### Tag Binary Structure

The tool reads `.model_animations` files with this structure:

```
[ 64-byte BLAM header ]
[ Parsed tag block    ]  <- Tag metadata starts here
[ Raw data section    ]  <- Sequential animation blobs
```

Each animation has three contiguous data sections:

```
[ frameInfo   ]  frameInfoSize bytes    <- Root motion deltas
[ defaultData ]  defaultDataSize bytes  <- Static node values
[ frameData   ]  frameDataSize bytes    <- Per-frame animated values
```

### Data Flow

Since version 6.0.0 the whole extraction runs in LuaJIT (`lua\importers\model_animations.lua`): the tag is read with the [Generic Parser](Generic-Parser), the JMA-family files are written by Lua, and 3ds Max only reads a short summary with the messages to log. The files are the same as the ones written by the previous MAXScript extractor.

```
.model_animations (binary)
        |
        |-- Read the tag with the Generic Parser (LuaJIT)
        |-- Get the offset and size of each data blob
        |
        +-- For each animation:
            |-- Read frame info (root motion)
            |-- Read default data (static components)
            |-- Read frame data (animated components / decompress)
            |-- [For overlays] Compose with idle base
            |-- Build keyframes with accumulated root motion
            +-- Write JMA text file
```

<br>

## Demo
> **[VIDEO PLACEHOLDER]** Record a video showing the Model Animations Extractor in action.

---

<br>
