The **Camera Track Exporter** allows you to export camera animation paths from **3ds Max** directly into Halo CE `.camera_track` tag files.

This tool converts scene pyramid objects into camera control points with position and orientation data.

>_Camera tracks define the path and orientation of cameras during movement view used in units (vehicles). This exporter provides a direct pipeline from 3ds Max to create these animation paths for your Halo CE maps._

<br>

<p align="left">
<img width="200" height="200" alt="trak" src="https://github.com/user-attachments/assets/7abfee07-4493-4847-93dd-2afbcff4d27f" />
</p>

<br>

## Features

### Control Point Export
- Exports position and orientation data from scene pyramid objects.
- Supports up to **16 control points** per camera track.
- Automatic unit conversion from Max units to Halo world units.
- Quaternion-based orientation for accurate camera rotation.

### Scene-Based Workflow
- Uses standard 3ds Max pyramid objects as control points.
- Simple naming convention: `control_point_01`, `control_point_02`, etc.
- Position and rotation are extracted directly from pyramid transforms.
- Visual feedback in viewport during setup.

### Data Validation
- Validates control point count (maximum 16 points).
- Ensures all required data is present before export.
- Provides detailed error messages for troubleshooting.
- Prevents invalid tag creation.

### Unit Conversion
- Automatically converts Max scene units to Halo world units.
- Position scaling: divides by 100 (1 Halo unit = 100 Max units).
- Proper quaternion conversion for rotations.
- Ensures accurate in-game placement.

### Tag Generation
- Creates properly formatted `.camera_track` tag files.
- Compatible with Halo CE mod tools and custom tools.
- Includes reflexive structure for control points.
- Ready for immediate use in scenario editing.

<br>

## How to Use

### Setup

1. Create **Pyramid** objects in your scene at desired camera positions or import a `camera_track` tag and edit the scene.
2. Ensure each pyramid following the pattern name:
    ```
    control_point_01
    control_point_02
    control_point_03
    ...
    ```
3. Position and rotate each pyramid to define the camera path and orientation.
    - Pyramid tip is where the camera is pointing.
    - **Position** determines where the camera will be located.
    - **Rotation** determines which direction the camera faces.

### Export

1. Go to **Halo CE Toolkit → Export → Camera Track**
2. Select a save location and filename.
3. The exporter will:
    - Gather all `control_point_*` pyramids from the scene.
    - Validate the data (maximum 16 points).
    - Convert positions and rotations to Halo format.
    - Write the `.camera_track` tag file.

### Notes

- **Maximum Control Points:** Camera tracks support up to 16 control points. If more are found, only the first 16 will be exported.
- **Naming Convention:** Pyramids must be named `control_point_XX` where XX is a number. The wildcard pattern `control_point_*` is used to find all valid pyramids.
- **Coordinate System:** The exporter handles Max-to-Halo coordinate conversion automatically.
- **File Extension:** The `.camera_track` extension is automatically added if not present.

<br>

## Technical Details

### Data Structure

Each control point contains:
- **Position (vector3d):** X, Y, Z coordinates in Halo world units
- **Orientation (quaternion):** Camera rotation as W, X, Y, Z quaternion values

### Unit Conversion

```maxscript
-- Position: Max units → Halo world units
haloPosition = maxPosition / 100.0

-- Orientation: Max rotation → Halo quaternion
haloQuat = quat (-maxRot.x) (-maxRot.y) (-maxRot.z) maxRot.w
```

### Validation Rules

- Minimum 1 control point required
- Maximum 16 control points supported
- All pyramid must have valid transforms
- Position and rotation data must be finite values

<br>

## Troubleshooting

### "No control points found in scene!"

**Cause:** No pyramids matching the `control_point_*` naming pattern exist in the scene.

**Solution:**
- Create Pyramid objects.
- Name them `control_point_01`, `control_point_02`, etc.
- Ensure pyramids are not hidden or frozen.

### "Too many control points"

**Cause:** More than 16 control points detected in the scene.

**Solution:**
- Remove extra control points, or
- Rename extra points to exclude them from export, or
- Split into multiple camera track files.

### "Export Failed"

**Cause:** Data validation failed or file write error.

**Solution:**
- Check listener for detailed error messages.
- Verify helpers have valid positions and rotations.
- Ensure write permissions for the output directory.
- Check for sufficient disk space.

<br>

## Example Workflow
**Update ASAP** 
- The workflow requires a tool to create from scratch the pyramid objects, spline for path, and camera for preview. This is planned but not yet implemented. Still need to define if I will use spline presets with minimum 3 points up to 16. 
- For now I recomment to use an existing `camera_track` tag as a template, import it into the scene, and edit the pyramid objects to fit your desired path. The exporter will read the updated positions and rotations from the pyramids and generate a new tag file. 

1. **Plan your camera path** - Sketch out the cinematic sequence every 5 frames.
2. **Create pyramid objects** - Place pyramid at key positions along the path.
3. **Name sequentially** - Rename as `control_point_01`, `control_point_02`, etc.
4. **Set rotations** - Rotate each pyramid to face the desired direction.
5. **Preview** - Scrub timeline or use preview tools to check the path.
6. **Export** - Run the Camera Track Exporter from the toolkit menu.
7. **Test in-game** - Import the tag into your map and test the cinematic.

<br>

## FAQ

**Q: Can I animate the control points?**  
A: No, animation is for the dummy object and only for reference, aligning with every control point at every 5 frames. The exporter only captures the static position and rotation of each control point at the time of export.

**Q: What's the difference between control points and keyframes?**  
A: Control points define the camera path. The game interpolates between them during playback, similar to keyframe animation.

**Q: Can I use cameras instead of pyramid objects?**  
A: The exporter specifically looks for pyramid named `control_point_*`.

**Q: How do I preview the camera path in Max?**  
A: You need to set up the viewport with the camera to visualize the path.

---

<br>
