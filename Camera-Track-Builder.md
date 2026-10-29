The **Camera Track Builder** generates the camera control points of a `.camera_track` from a **spline**.

Draw the path the camera should follow, pick it, and the tool creates evenly spaced control points along it, all looking at the center of the path. The result is ready to be exported with the [Camera Track Exporter](Camera-Track-Exporter).

>_Placing and rotating every control point by hand is slow and hard to get smooth. With a spline, a circle around a vehicle takes a few seconds._

<br>

<p align="left">
<img width="200" height="200" alt="ICON PLACEHOLDER - Camera Track Builder" src="https://placehold.co/200x200/302d41/85d2ff?text=TRACK+BUILDER+ICON" />
</p>

<br>

## Features

### Path Spline
- Any **shape** can be used as the path: circles, arcs, ellipses, rectangles, lines or custom splines.
- **Spline index:** chooses which spline to use when the shape has more than one.
- Closed splines (and open splines whose ends touch) are detected automatically, so the first and last points don't overlap.

### Camera Points
- **Camera points:** from `2` to `16` points (the maximum supported by a camera track).
- Points are evenly spaced along the length of the spline.
- **Radial offset:** moves every point away from (positive) or towards (negative) the aim center.
- **Reverse direction:** inverts the order of the points along the spline.

### Aim

Each control point looks at the aim center. The horizon is always kept level, like a real camera.

| Look at | Description |
|---------|-------------|
| **Curve center (best-fit circle)** | Finds the center of the circle that best fits the spline. Exact for arcs and circles; symmetric shapes (rectangles, ellipses) use their middle; straight lines use their centroid. |
| **Spline pivot** | Uses the pivot of the spline object. |
| **Bounding box center** | Uses the center of the spline bounding box. |
| **Custom object** | Uses the position of an object you pick (for example a vehicle). |

### Output
- Control points are created as pyramids named `control_point_00`, `control_point_01`, etc., in the `Camera Control Points` layer, the same as the [Camera Track Importer](Camera-Track-Importer).
- **Delete existing camera points** (enabled by default) removes every `control_point_*` object before generating the new ones.
- **Create camera animation** creates the preview camera (`camera_track_cam`), its target and the `camera_track_dummy`, animated along the points every 5 frames.
- **Rebuild Camera** deletes the existing preview camera and animates a new one along the `control_point_*` objects in the scene. Use it after moving or rotating the points by hand.
- Both actions can be undone with **Ctrl+Z**.

> [!WARNING]
> The [Camera Track Exporter](Camera-Track-Exporter) exports **every** `control_point_*` object in the scene. If there are other control points in the scene, the tool warns you after generating.

<br>

## How to Use

1. Create a spline for the camera path, for example a **Circle** around the vehicle.
2. Select it and go to **Halo CE Toolkit -> Tools -> HCE -> Camera Track Builder**. The selected spline is picked automatically, or use **Pick Path Spline**.
3. Set the number of **Camera points**, the **Radial offset** and the direction.
4. Choose what the points **Look at**.
5. Enable **Create camera animation** if you want to preview the path.
6. Press **Generate Camera Points**.
7. Tweak the points by hand if needed and press **Rebuild Camera** to update the preview.
8. Export with **Halo CE Toolkit -> Export -> Camera Track Tag**.

<br>

## Demo
> **[VIDEO PLACEHOLDER]** Record a video showing the Camera Track Builder in action.

---

<br>
