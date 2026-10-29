The **Tag Definition System** describes the binary layout of every Halo CE tag group in MaxScript. The [Generic Parser](Generic-Parser) reads any tag using these definitions, and the tag writer uses them to create new tags.

Before version 5.0.0, each tag had its own hand-written reader. Now one parser reads every tag, and adding support for a new tag type only needs its definition.

<br>

## Origin of the Definitions

The definitions are based on the [Gorilla](https://github.com/SnowyMouse/gorilla) tag definition dump by **SnowyMouse**, which lists every tag group with its fields, types, sizes and limits.

```
Gorilla tag definitions
        ↓
MaxScript definition files (.ms)
        ↓
Generic Parser / Tag Writer
```

All the definitions are in `engine\core\halo1\groups`, one file per tag group (for example `gbxmodel.ms` or `camera_track.ms`). Some of them include manual fixes where the original definition didn't match the real tag files.

<br>

## Definition Structure

Each definition file declares three kinds of objects, all defined in `core_defs.ms`:

| Struct | Description |
|--------|-------------|
| `tagDef` | A tag group: its FourCC, its parent group (`supergroup`) and its main block. |
| `blockDef` | A block of fields: name, size in bytes (`length`), maximum number of entries and fields. |
| `fieldDef` | A single field: name, type, size, count, allowed tag groups for references and the child block for reflexives. |

Example from `groups\camera_track.ms`:

```maxscript
cameraTrackControlpointsBlock = tagBlock \
    name:"controlPointsBlock" \
    length:60 \
    maximum:16 \
    fields:cameraTrackControlpointsFields

cameraTrackBlock = tagBlock \
    name:"cameraTrackBlock" \
    length:48 \
    maximum:1 \
    fields:cameraTrackFields

cameraTrackDef = tagDef \
    fourcc:1953653099 \
    supergroup:undefined \
    tagBlock:cameraTrackBlock
```

Field names are converted to **camelCase** so they can be used directly from MaxScript, for example `powered mass points` -> `poweredMassPoints`.

<br>

## Parent Groups

Some tag groups inherit the fields of a parent group. For example a `biped` contains the fields of `object`, then `unit`, then `biped`.

The `supergroup` of a definition points to its parent:

| Supergroup | FourCC |
|------------|--------|
| `#object` | `obje` |
| `#device` | `devi` |
| `#item` | `item` |
| `#unit` | `unit` |
| `#shader` | `shdr` |

The parser follows this chain automatically and reads the parent fields first.

<br>

## Field Types

| Category | Types |
|----------|-------|
| Integers | `int8`, `int16`, `int32`, `index`, `enum`, `bitfield` |
| Floats | `float`, `floatBounds`, `floatClamped`, `floatAngle` |
| Math | `point2d`, `point3d`, `vector2d`, `vector3d`, `euler2d`, `euler3d`, `quaternion`, `plane2d`, `plane3d`, `rectangle` |
| Text | `string` (32 bytes, null terminated), `fourcc` |
| Colors | `color`, `colorRGB`, `colorARGB` |
| References | `tagReference` (16 bytes header + path string) |
| Blocks | `block` (reflexive: 12 bytes header + entries) |
| Raw data | `tagData` (inline raw bytes) |
| Layout | `padding` |

<br>

## Tag Class Detection

The tag class is read from the tag header (bytes 36 to 39). `getTagClass` returns the FourCC string (for example `mod2` for a gbxmodel) and `getTagDefByClass` returns the matching definition.

```maxscript
local tagClass = getTagClass tagPath           -- "trak"
local tagDef   = getTagDefByClass tagClass     -- cameraTrackDef
```

<br>

## Adding Support for a New Tag

1. Make sure the definition exists in `engine\core\halo1\groups\` (all Halo CE groups are already included).
2. If the tag doesn't read correctly, compare the definition with the real tag bytes and fix it in `groups`.
3. Read it with the [Generic Parser](Generic-Parser).
4. Map the parsed data to the structs you need (see the `struct_mapper.ms` files in `engine\builders\tag\`).
5. Build the scene objects (see the `build_scene.ms` files).

---

<br>
