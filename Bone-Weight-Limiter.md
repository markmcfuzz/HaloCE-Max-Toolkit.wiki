The **Bone Weight Limiter** reduces every vertex of a skinned model to a maximum of **2 bone influences**, as required by Halo CE.

Models from other games or rigged in other tools often have 3 or 4 bones per vertex. Tool can't compile them correctly, and fixing the weights by hand takes hours. This tool fixes them all at once and tries to keep the deformation as close as possible to the original.

<br>

<p align="left">
<img width="200" height="200" alt="ICON PLACEHOLDER - Bone Weight Limiter" src="https://placehold.co/200x200/302d41/85d2ff?text=WEIGHTS+ICON" />
</p>

<br>

## Features

### Second Bone Modes

Each vertex keeps its **heaviest bone** (the main bone). The second bone is chosen with one of these modes:

**Related to the main bone (hierarchy)** _(recommended)_
- The second bone is the heaviest of the vertex bones that is the **parent or a child** of the main bone.
- If there is none, the heaviest bone in the **same chain** (ancestor or descendant) is used.
- If there is none, the next heaviest bone is used.
- The weight of each removed bone is **transferred** to the kept bone closest to it in the hierarchy (the main bone on a tie).

This keeps the deformation natural at joints, for example an elbow stays between the upper arm and the forearm instead of picking an unrelated bone.

**Second largest weight**
- Keeps the 2 heaviest bones and scales their weights so they add up to 1.

### Analyze Before Fixing

- **Analyze Selection** reports, for each object, how many vertices have more than 2 bones and the maximum number of bones found.
- With one object selected, the affected vertices are selected in the Skin modifier, so you can see where they are.

### Fix

- **Limit to 2 Bones** rewrites the weights of every vertex with more than 2 bones.
- Weights are normalized.
- **Set Skin bone limit to 2** (enabled by default) also sets the Skin `Bone Affect Limit` to 2, so later weight painting keeps 2 bones per vertex.
- With one object selected, the changed vertices are selected in the Skin modifier.
- Some sample weight changes are printed in the MaxScript Listener (before -> after).
- The operation can be undone with **Ctrl+Z**.

<br>

## How to Use

1. Select one or more objects with a **Skin** modifier.
2. Go to **Halo CE Toolkit -> Tools -> HCE -> Bone Weight Limiter**.
3. Press **Analyze Selection** to see how many vertices need fixing.
4. Choose the **Second Bone** mode.
5. Press **Limit to 2 Bones**.

> [!NOTE]
> With the hierarchy mode, the bones of the Skin modifier must exist in the scene. Bones that can't be found are treated as unrelated and reported in the MaxScript Listener.

<br>

## Demo
> **[VIDEO PLACEHOLDER]** Record a video showing the Bone Weight Limiter in action.

---

<br>
