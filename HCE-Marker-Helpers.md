The toolkit adds two custom **helper objects** to 3ds Max to represent Halo CE markers, physics mass points and pathfinding spheres: **HCE Marker** and **HCE Physics**.

They replace the old workflow of using sphere objects as markers. Helpers are not rendered, have no geometry, and show their real radius in the viewport, 1:1 with Halo CE.

<br>

<p align="left">
<img width="200" height="200" alt="ICON PLACEHOLDER - HCE Marker Helpers" src="https://placehold.co/200x200/302d41/85d2ff?text=HELPERS+ICON" />
</p>

<br>

## Where to Find Them

**Create panel -> Helpers -> Halo CE -> HCE Marker | HCE Physics**

> **[IMAGE PLACEHOLDER]** Screenshot of the Create panel with the Halo CE helpers category.

<br>

## HCE Marker

Used for standard markers (`#` prefix), for example `#primary trigger`, `#head` or `#left hand`.

| Parameter | Description |
|-----------|-------------|
| **Name** | Type the marker name and press **Enter**. The `#` prefix is added automatically (`marker_01` -> `#marker_01`). |
| **Radius** | Marker radius in world units, 1:1 with Halo CE. |
| **Color** | Wire color of the helper. |

Displayed as a box with axis tripod, so the marker rotation is easy to see.

<br>

## HCE Physics

Used for physics mass points and pathfinding spheres (`+` prefix), for example `+mass point front` or `+pathfinding sphere`.

| Parameter | Description |
|-----------|-------------|
| **Name** | Type the name and press **Enter**. The `+` prefix is added automatically (`masspoint_01` -> `+masspoint_01`). |
| **Radius** | Sphere radius in world units, 1:1 with Halo CE. |
| **Color** | Wire color of the helper. |

Displayed as a sphere with the real radius.

<br>

## Toolkit Support

| Tool | Support |
|------|---------|
| [GBXModel Importer](GBXModel-Importer) | Creates markers as **HCE Marker** helpers. |
| [Model Collision Geometry Importer](Model-Collision-Geometry-Importer) | Creates pathfinding spheres as **HCE Physics** helpers. |
| [Structure BSP Importer](Structure-BSP-Importer) | Creates BSP markers as **HCE Marker** helpers. |
| [JMS Importer](JMS-Importer) | Creates markers as **HCE Marker** helpers (`#` or `+` prefix). |
| [JMS Exporter](JMS-Exporter) | Exports both helpers as markers. Sphere markers are still supported. |
| [Sphere To Helper Converter](Sphere-To-Helper-Converter) | Converts old sphere markers into **HCE Marker** helpers. |

<br>

## Naming Rules

| Prefix | Meaning |
|--------|---------|
| `#` | Standard marker |
| `+` | Physics mass point or pathfinding sphere |

> [!NOTE]
> Markers with the `+` prefix must be linked to a node that has geometry, otherwise the [JMS Exporter](JMS-Exporter) will report it.

---

<br>
