The **Camera Track Exporter** allows you to export camera paths from **3ds Max** directly into Halo CE `.camera_track` tag files.

This tool converts the control point objects of the scene into camera track control points with position and orientation data. No source file is needed: the tag is written directly with `invader-edit.exe`.

>_Camera tracks define the path and orientation of the camera used by units, for example the third person camera of a vehicle. This exporter provides a direct pipeline from 3ds Max to create these camera paths for your Halo CE projects._

<br>

<p align="left">
<img width="200" height="200" alt="trak" src="https://github.com/user-attachments/assets/7abfee07-4493-4847-93dd-2afbcff4d27f" />
</p>

<br>

## Features

### Control Point Export
- Exports position and orientation data from the `control_point_*` objects of the scene.
- Supports up to **16 control points** per camera track.
- Automatic unit conversion from Max units to Halo world units.
- Quaternion-based orientation for accurate camera rotation.

### Scene-Based Workflow
- Uses pyramid objects as control points, the same ones created by the [Camera Track Importer](Camera-Track-Importer) and the [Camera Track Builder](Camera-Track-Builder).
- Simple naming convention: `control_point_00`, `control_point_01`, etc.
- Position and rotation are taken directly from the object transforms.

### Data Validation
- Validates control point count (minimum 1, maximum 16 points).
- Ensures all required data is present before export.
- Provides clear error messages for troubleshooting.
- Prevents invalid tag creation.

### Tag Generation
- Creates `.camera_track` tag files with `invader-edit.exe`, in a single call.
- Positions and orientations are written with 9 decimals, so the 32-bit float values are kept exactly.
- Ready to use in your unit tags.

<br>

## Requirements

- `invader-edit.exe` from [Invader](https://github.com/SnowyMouse/invader). It is not shipped with the toolkit.
- Set its path in [Settings](Settings) -> **External Tools**.

> [!NOTE]
> Before version 6.0.0 the tag was written by the toolkit's own MAXScript tag writer. It was removed together with the MAXScript tag parser (see [Generic Parser](Generic-Parser)).

<br>

## How to Use

### Setup

Choose the method that fits your project:

- **From a spline (recommended):** draw the camera path and generate the control points with the [Camera Track Builder](Camera-Track-Builder).
- **From an existing tag:** import a `.camera_track` with the [Camera Track Importer](Camera-Track-Importer) and edit the control points.
- **By hand:** create **Pyramid** objects and name them following the pattern:
    ```
    control_point_00
    control_point_01
    control_point_02
    ...
    ```

Then position and rotate each control point:
- **Position** determines where the camera will be located.
- **Rotation** determines which direction the camera faces. The pyramid tip is where the camera is pointing.

### Export

1. Go to **Halo CE Toolkit -> Export -> Camera Track Tag**
2. Select a save location and filename.
3. The exporter will:
    - Gather all `control_point_*` objects from the scene.
    - Validate the data (maximum 16 points).
    - Convert positions and rotations to Halo format.
    - Write the `.camera_track` tag file with `invader-edit.exe`.

### Notes

- **Maximum Control Points:** Camera tracks support up to 16 control points. If more are found, only the first 16 are exported.
- **Naming Convention:** Every object named `control_point_*` is exported, so remove or rename any extra control points before exporting.
- **Coordinate System:** The exporter handles the Max to Halo coordinate conversion automatically.
- **File Extension:** The `.camera_track` extension is added automatically if not present.

<br>

## Technical Details

### Data Structure

Each control point contains:
- **Position (vector3d):** X, Y, Z coordinates in Halo world units
- **Orientation (quaternion):** Camera rotation as I, J, K, W quaternion values

### Unit Conversion

```maxscript
-- Position: Max units -> Halo world units
haloPosition = maxPosition / 100.0

-- Orientation: Max rotation -> Halo quaternion
haloQuat = quat (-maxRot.x) (-maxRot.y) (-maxRot.z) maxRot.w
```

<br>

## Troubleshooting

### "No control points detected!"

**Cause:** No objects matching the `control_point_*` naming pattern exist in the scene.

**Solution:**
- Generate them with the [Camera Track Builder](Camera-Track-Builder), or
- Create Pyramid objects and name them `control_point_00`, `control_point_01`, etc.

### More than 16 control points

**Cause:** More than 16 control points detected in the scene. Only the first 16 are exported and a warning is printed in the MaxScript Listener.

**Solution:**
- Remove the extra control points, or
- Rename them to exclude them from export, or
- Split the path into multiple camera track files.

### "invader-edit.exe is not set"

**Cause:** The path to `invader-edit.exe` is missing in the settings.

**Solution:**
- Go to **Halo CE Toolkit -> Settings**, and in **External Tools** browse for `invader-edit.exe` with the `...` button.

### "Export Failed"

**Cause:** Data validation failed, or `invader-edit.exe` couldn't write the tag. The message shows the error returned by invader-edit.

**Solution:**
- Enable the [Logger](Logger-System) and check the MaxScript Listener for detailed error messages.
- Ensure you have write permissions for the output directory.

<br>

## Example Workflow

1. **Plan your camera path** - Draw a spline around the unit (for example a circle around a vehicle).
2. **Generate the control points** - Use the [Camera Track Builder](Camera-Track-Builder) with **Create camera animation** enabled.
3. **Preview** - Scrub the timeline to check the path. The preview camera moves from one control point to the next every 5 frames.
4. **Tweak** - Move or rotate the control points by hand if needed, and press **Rebuild Camera** in the builder to update the preview.
5. **Export** - Run the Camera Track Exporter from the toolkit menu.
6. **Test in-game** - Reference the tag in your unit and test it in the game.

<br>

## FAQ

**Q: Can I animate the control points?**  
A: No. The animation of the preview camera is only a reference, aligned with each control point every 5 frames. The exporter only captures the position and rotation of each control point at the time of export.

**Q: What's the difference between control points and keyframes?**  
A: Control points define the camera path. The game interpolates between them, similar to keyframe animation.

**Q: Can I use cameras instead of pyramid objects?**  
A: The exporter reads any object named `control_point_*`, but pyramids are recommended because their tip shows where the camera is pointing.

**Q: How do I preview the camera path in Max?**  
A: Enable **Create camera animation** in the [Camera Track Builder](Camera-Track-Builder), or import the tag with the [Camera Track Importer](Camera-Track-Importer). Viewport 3 is set to the preview camera automatically.

---

<br>
