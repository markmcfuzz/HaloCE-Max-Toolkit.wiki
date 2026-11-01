The **Tag Definition System** describes the binary layout of every Halo CE tag group as **JSON** files. The [Generic Parser](Generic-Parser) reads any tag using these definitions.

Since version **6.0.0** the definitions are JSON files read by Lua. They replace the MAXScript definition files (`.ms`) used from 5.0.0 to 5.8.0. One parser reads every tag, and adding support for a new tag type only needs a Lua importer, because the definitions of all Halo CE tag groups are already included.

<br>

## Origin of the Definitions

The definitions were dumped from the Halo CE **MCC** `tool.exe` (see `dumped_from` and `dumped_at` in `_meta.json`), so they list every tag group with the same fields, types, sizes and limits that the official tools use.

```
Halo CE MCC tool.exe
        ->
JSON definition files (one per tag group)
        ->
tag_defs.lua (compiles the field offsets)
        ->
tag_reader.lua (Generic Parser)
```

All the definitions are in `engine\lua\tags\definitions`:

- `_meta.json`: the tag index and general information.
- One file per tag group (83 groups), for example `gbxmodel.json` or `camera_track.json`.

<br>

## _meta.json

| Key | Description |
|-----|-------------|
| `tag_index` | FourCC -> group name, for example `"mod2": "gbxmodel"` or `"mode": "model"`. The parser uses it to find the definition of a tag from its header. |
| `game`, `dumped_from`, `dumped_at` | Where the definitions come from. |
| `element_labels`, `string_text` | Display information from the official tools. The parser doesn't use them. |

<br>

## Group File Structure

Each group file describes the tag group, its blocks and the structs of their entries:

| Key | Description |
|-----|-------------|
| `name` | Group name, for example `camera_track`. |
| `tag` | Group FourCC, for example `trak`. |
| `version` | Tag version. |
| `parent_tag` | Parent group, as a name (`unit`) or a FourCC (`obje`). Only on groups with a parent. |
| `block` | The main block (the whole tag). |
| `blocks` | Every block: its struct and its maximum number of entries (`max_count`). |
| `structs` | Every struct: its size in bytes and its fields in order. |
| `arrays` | Fixed-size arrays of structs: the struct and the `count`. |
| `enums_flags` | Option names of enums and flags. |

Example from `camera_track.json` (shortened):

```json
{
    "name": "camera_track",
    "tag": "trak",
    "version": 2,
    "block": "camera_track_block",
    "blocks": {
        "camera_track_block": {
            "max_count": 1,
            "struct": "camera_track_block_struct"
        },
        "camera_track_control_point_block": {
            "max_count": 16,
            "struct": "camera_track_control_point_block_struct"
        }
    },
    "structs": {
        "camera_track_block_struct": {
            "size": 48,
            "fields": [
                { "type": "long_flags", "name": "flags", "definition": "flags" },
                { "type": "block", "name": "control points", "definition": "camera_track_control_point_block" },
                { "type": "pad", "name": "8*sizeof(long)", "definition": 32 },
                { "type": "terminator", "name": null }
            ]
        },
        "camera_track_control_point_block_struct": {
            "size": 60,
            "fields": [
                { "type": "real_vector_3d", "name": "position" },
                { "type": "real_quaternion", "name": "orientation" },
                { "type": "pad", "name": "8*sizeof(long)", "definition": 32 },
                { "type": "terminator", "name": null }
            ]
        }
    }
}
```

The `definition` of a field depends on its type: the name of the block, struct or array for those types, the number of bytes for `pad` and `skip`, and the name in `enums_flags` for enums and flags.

<br>

## Field Names

The parser uses the field names as they are in the definition, cleaned up:

- Text after `#` (description) or `:` (units) is removed.
- The `*`, `^` and `!` markers are removed.
- Spaces at the start and end are removed.

For example `base map u-scale*#0 defaults to 1` becomes `base map u-scale`.

When two fields of the same struct have the same name, the second one gets a number: `flags`, `flags 2`. Fields without a name are called `field_<offset>`.

The shader data sent to 3ds Max uses **camelCase** names (`map u-scale` -> `mapUScale`), because the shader resolver reads them with `getFieldValue` like the old MAXScript parser did.

<br>

## Parent Groups

Some tag groups inherit the fields of a parent group. For example a `biped` contains the fields of `object`, then `unit`, then `biped`.

`parent_tag` points to the parent group:

| Parent | FourCC |
|--------|--------|
| `object` | `obje` |
| `device` | `devi` |
| `item` | `item` |
| `unit` | `unit` |
| `shader` | `shdr` |

The parent fields are stored as a `struct` field at the start of the main struct. For example the first field of `shader_model` is `shader`, which holds all the fields of the `shader` group. When a struct, block or array is not found in a group, it is searched in the parent, then in the parent of the parent, and so on.

<br>

## Field Types

| Category | JSON types | Size (bytes) |
|----------|------------|--------------|
| Integers | `char_integer`, `short_integer`, `long_integer` | 1, 2, 4 |
| Enums | `char_enum`, `short_enum`, `long_enum` | 1, 2, 4 |
| Flags (unsigned) | `byte_flags`, `word_flags`, `long_flags` | 1, 2, 4 |
| Block indexes | `char_block_index`, `short_block_index`, `long_block_index` | 1, 2, 4 |
| Integer colors | `rgb_color`, `argb_color` | 4 |
| Floats | `real`, `real_fraction`, `angle` | 4 |
| 2 floats | `real_point_2d`, `real_vector_2d`, `real_euler_angles_2d`, `real_bounds`, `angle_bounds`, `fraction_bounds` | 8 |
| 3 floats | `real_point_3d`, `real_vector_3d`, `real_euler_angles_3d`, `real_plane_2d`, `real_rgb_color`, `real_hsv_color` | 12 |
| 4 floats | `real_quaternion`, `real_plane_3d`, `real_argb_color`, `real_ahsv_color` | 16 |
| 2 shorts | `point_2d`, `short_bounds` | 4 |
| 4 shorts | `rectangle_2d` | 8 |
| Text | `string` (null terminated) | 32 |
| Tag group | `tag` (FourCC) | 4 |
| References | `tag_reference` (path stored in the tail) | 16 |
| Blocks | `block` (entries stored in the tail) | 12 |
| Raw data | `data` (bytes stored in the tail) | 20 |
| Nesting | `struct`, `array` | size of the struct, or count x size |
| Layout | `pad`, `skip` | `definition` |
| No data | `explanation`, `custom`, `terminator` | 0 |

See [Generic Parser](Generic-Parser#parsed-data) for the Lua value of each type.

<br>

## Compiling and Checks

`tag_defs.lua` loads a group file the first time it is needed and compiles each struct into a list of fields with their byte offsets. The result is cached, so each struct is compiled only once per run.

While compiling, the field sizes of every struct must add up to its declared `size`. If they don't, it fails right away with an error like `struct <group>/<struct>: fields add up to <n> bytes but definition says <size>`, instead of reading wrong values later.

`validateAll` compiles every struct of every group and returns the list of errors (empty when everything is correct):

```lua
local tagDefs = require "tags.tag_defs"
local defs = tagDefs.open()
for _, err in ipairs(defs:validateAll()) do
    print(err)
end
```

<br>

## Tag Class Detection

The tag class is read from the tag header (bytes 36 to 39):

- In Lua, the parser looks up the FourCC in `tag_index` to find the definition.
- In MAXScript, `getTagClass` (`shared\utils\tag_utils.ms`) returns the FourCC string, so a tool can check the tag type before calling Lua:

```maxscript
local tagClass = getTagClass tagPath    -- "mod2" (gbxmodel) or "mode" (Xbox model)
```

<br>

## Adding Support for a New Tag

1. The definition is already in `engine\lua\tags\definitions\` (all Halo CE groups are included).
2. Write a Lua importer in `engine\lua\importers\` that writes the data you need (see [Writing an Importer](Generic-Parser#writing-an-importer)).
3. Write a `lua_reader.ms` in `engine\builders\tag\<tag>\` that reads it with `luaExportTag`, in the same order.
4. Build the scene objects (see the `build_scene.ms` files).
5. If a tag fails with `definition does not match tag`, compare the definition with the real tag bytes and fix the JSON file.

---

<br>
