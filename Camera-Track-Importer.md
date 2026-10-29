This importer allows you to import `.camera_track` data from Halo CE tags into Autodesk 3ds Max.

This tool reads camera track **control points** and reconstructs the camera's position and orientation. It also creates a target camera and animates it based on the control points, allowing you to visualize the camera movement directly within the 3ds Max scene.

<br>

<p align="left">
<img width="200" height="200" alt="trak" src="https://github.com/user-attachments/assets/7abfee07-4493-4847-93dd-2afbcff4d27f" />
</p>

<br>

## Features

### Control Points

- Creates a pyramid object for each control point with the correct position and orientation.
  - Names them `control_point_00`, `control_point_01`, etc.
  - Assigns the pyramid objects to a `Camera Control Points` layer.
  - The pyramid tip shows where the camera is looking.

### Additional Features
- Creates a target camera (`camera_track_cam` and `camera_track_target`) with a distance of 70 and an FOV of 70, along with a dummy helper called `camera_track_dummy`
  - Assigns both to a `Camera Control Points Animation` layer
- Links the target camera to the dummy helper and creates an animation that matches the position and rotation of each pyramid object, with keyframes every 5 frames (starting at frame 0)
- Viewport configuration: Sets the viewport to display the imported target camera in Viewport 3 (bottom-left) with default shading
- The camera and its animation can be disabled with **Keyframe Animation** in [Settings](Settings), to import only the control points.
- The imported control points can be edited and exported again with the [Camera Track Exporter](Camera-Track-Exporter), or regenerated from a spline with the [Camera Track Builder](Camera-Track-Builder).

## How to Use
1. Go to **Halo CE Toolkit -> Import -> Camera Track Tag**
2. Select a `.camera_track` file
3. The importer will automatically reconstruct the control points and create the camera animation inside the scene.

<br>

## Demo
https://github.com/user-attachments/assets/fc97cc63-078d-432c-b8c1-e2b5187ba351