The **Coplanar Checker** shows, directly in the viewport, which faces of a mesh are truly coplanar and which ones are only *nearly* coplanar.

Nearly coplanar faces are one of the most common causes of errors when compiling collision and structure BSP geometry (for example `nearly coplanar surfaces` warnings in Tool). They are very hard to see by eye, because the faces look flat. This utility makes them obvious.

<br>

<p align="left">
<img width="200" height="200" alt="ICON PLACEHOLDER - Coplanar Checker" src="https://placehold.co/200x200/302d41/85d2ff?text=COPLANAR+ICON" />
</p>

<br>

## Features

### Visual Feedback
- Assigns a temporary DirectX material (`Halo CE Coplanar Checker`) to the selected objects.
- Each face is colored (red, green, blue) based on its orientation.
- The color is very sensitive to small changes in the face normal:
    - Faces that are **exactly coplanar** show the **same color**.
    - Faces that are **nearly coplanar** show **different colors**, even if they look flat.

### Safe Material Swap
- The original materials are stored while the checker is active.
- Turning the checker off restores the original material of each object.
- Works with one or several objects at the same time. The panel shows how many of the selected objects have the checker applied.

<br>

## How to Use

1. Select one or more objects.
2. Go to **Command Panel -> Utilities -> Halo CE Toolkit**.
3. Enable **Check Coplanar Surfaces**.
4. Look for areas that should be flat but show different colors, and fix them (for example by welding vertices or flattening the faces).
5. Disable **Check Coplanar Surfaces** to restore the original materials.

> **[IMAGE PLACEHOLDER]** Screenshot of the Halo CE Toolkit rollout in the Utilities panel.

> [!NOTE]
> The checker uses a DirectX 11 shader. The viewport must be in a mode that supports DirectX Shader materials (Standard, High Quality or DX Mode).

<br>

## Demo
> **[IMAGE PLACEHOLDER]** Example of a mesh with nearly coplanar faces highlighted.

> **[VIDEO PLACEHOLDER]** Record a video showing the Coplanar Checker in action.

---

<br>
