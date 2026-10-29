The **Sphere To Helper Converter** replaces the old sphere markers of a scene with the new [HCE Marker](HCE-Marker-Helpers) helpers.

For years, Halo CE markers were made with sphere objects named with the `#` prefix. They work, but they are real geometry: they can be rendered, selected by mistake as meshes and they clutter the scene. This tool converts all of them in one click.

<br>

<p align="left">
<img width="200" height="200" alt="ICON PLACEHOLDER - Sphere To Helper Converter" src="https://placehold.co/200x200/302d41/85d2ff?text=SPHERE+TO+HELPER+ICON" />
</p>

<br>

## Features

- Finds every visible **Sphere** object whose name starts with `#`.
- Asks for confirmation, showing how many markers were found.
- Creates an **HCE Marker** helper for each sphere and keeps:
    - Name
    - Position and rotation
    - Parent (linked node)
    - Radius
- Places the new helpers in the `Markers` layer.
- Deletes the original spheres.

> [!NOTE]
> Hidden spheres and spheres without the `#` prefix are ignored. Physics mass points (`+` prefix) are not converted.

<br>

## How to Use

1. Open the scene with the old sphere markers.
2. Go to **Halo CE Toolkit -> Tools -> HCE -> Sphere to Helper Converter**.
3. Confirm the conversion.
4. A summary shows how many markers were converted.

> [!WARNING]
> The conversion can't be undone with **Ctrl+Z**. Save your scene before running it.

<br>

## Demo
> **[VIDEO PLACEHOLDER]** Record a video showing the Sphere To Helper Converter in action.

---

<br>
