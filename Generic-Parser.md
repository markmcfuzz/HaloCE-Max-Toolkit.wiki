The **Generic Parser** reads any Halo CE tag file using the definitions of the [Tag Definition System](Tag-Definition-System). Every tag importer of the toolkit uses it: GBXModel (PC `gbxmodel` and Xbox `model`), Model Collision Geometry, Physics, Camera Track, Structure BSP, shaders and the Model Animations Extractor.

Since version **6.0.0** the parser is written in **Lua** and runs with **LuaJIT**, a very fast Lua compiler that is shipped with the toolkit. It replaces the MAXScript parser used from 5.0.0 to 5.8.0. JMS and JMA files are also read and written with Lua now.

<br>

## Why Lua

MAXScript reads binary files value by value, which is slow on big tags. LuaJIT loads the whole file in memory and reads the values directly from it, so imports and exports are much faster.

Some results from the 6.0.0 changelog, on a 33k-vertex JMS:

| Task | Before (MAXScript) | Now (LuaJIT) |
|------|--------------------|--------------|
| JMS export | 10.4 s | 1.9 s |
| JMS import, scene build | 5.4 s | 1.1 s |

The files written are the same as before: the Lua code rounds numbers like MAXScript does, so the JMS and JMA files match the old ones byte for byte.

<br>

## How It Works

3ds Max starts LuaJIT in the background for each import. Lua reads the tag and writes only the data the importer needs to a small binary file, which MAXScript then reads to build the scene.

```
3ds Max (MAXScript)                         LuaJIT
-------------------                         ------
import_gbxmodel.ms
  luaExportTag "gbxmodel" ...    ->   run.lua bridge.tag export gbxmodel <tag> <out.bin>
                                        tag_reader.lua reads the tag with the JSON definitions
                                        importers\gbxmodel.lua writes what Max needs
  lua_reader.ms reads out.bin    <-   %TEMP%\hce_gbxmodel.bin
  build_scene.ms builds the scene
```

1. MAXScript runs `engine\runtime\bin\luajit.exe` with `lua\run.lua`, through `luaRun` in `shared\utils\lua_bridge.ms`. The process has no window. Anything Lua prints goes to the log, and an error stops the import and is shown in the log.
2. `bridge.tag export` reads the tag and checks that the importer accepts its tag group.
3. The importer (`lua\importers\<name>.lua`) writes its data to `%TEMP%\hce_<name>.bin`.
4. The `lua_reader.ms` of the importer (`builders\tag\<name>\`) reads that file in the same order and returns MAXScript structs. The file is deleted after reading.

<br>

## Tag File Layout

A Halo CE tag is stored as big-endian binary data:

```
[Header - 64 bytes]       Group FourCC at byte 36, version at byte 56, "blam" at byte 60
[Main element]            Fixed part: values, tag reference headers, block headers, data headers
[Tail of main element]    Tag reference paths, raw data and child blocks, in field order
```

Every element (the main one and each block entry) has the same shape:

- A **fixed part**, with the same size for every entry of the same block.
- A **tail** after it, with the paths of its tag references, the bytes of its data fields and the entries of its child blocks, in the order of the fields.

When a block has several entries, the fixed parts of all entries come first, and then the tail of each entry, one after the other. Child blocks can have their own children (for example `regions -> permutations -> markers`), and each tail contains all of them before the next tail starts.

<br>

## How It Reads a Tag

### 1. Header
The whole file is loaded in memory. The parser checks the `blam` signature and looks up the group FourCC in `_meta.json` (for example `mod2` -> `gbxmodel`).

### 2. Fixed Part
Every field is read at its byte offset, which comes from the definitions. Simple values are read directly. For **tag references** only the tag group is read, for **blocks** the entry count, and for **data** fields the size in bytes.

### 3. Tail
Then the tail is read in field order:

- **Tag references:** the path, using the length stored in the tag reference. The path must end with a zero byte.
- **Data:** the bytes are not copied. The field keeps their position and size in the file.
- **Blocks:** the fixed parts of all entries, then the tail of each entry.

### 4. End Check
The read must end exactly at the end of the file. If it doesn't, the definition doesn't match the tag and the import stops with an error, instead of building a broken model.

### Parent Groups
For tags with a parent group, the parent fields are stored as the first field of the main element. For example a `shader_model` starts with a `shader` field that holds all the fields of `shader`. The parser reads it like any other field, and the definitions of the parent are found through the `parent_tag` chain (see [Tag Definition System](Tag-Definition-System#parent-groups)).

<br>

## Parsed Data

`tagReader.readFile` returns a Lua table:

| Key | Description |
|-----|-------------|
| `group` | Group name, for example `gbxmodel`. |
| `fourcc` | Group FourCC, for example `mod2`. |
| `version` | Tag version from the header. |
| `root` | The main element, with every field by name. |
| `rootStruct` | The compiled definition of the main element (field order, names and types). |
| `warnings` | List of warnings, for example blocks with more entries than the stock limit. |
| `bytes` | The whole file. Data fields point into it. |

Fields are read by the name they have in the definition, in lowercase and with spaces:

```lua
local tagDefs = require "tags.tag_defs"
local tagReader = require "tags.tag_reader"

local defs = tagDefs.open()
local tag = tagReader.readFile(defs, [[D:\HaloCE\tags\vehicles\warthog\warthog.camera_track]])

for i, point in ipairs(tag.root["control points"]) do
    local p = point["position"]
    print(i, p[1], p[2], p[3])
end
```

| Field type | Lua value |
|------------|-----------|
| Integers, enums, flags, block indexes | number |
| Reals, angles, fractions | number |
| Points, vectors, bounds, planes, quaternions, float colors | list of 2, 3 or 4 numbers |
| Integer colors (`rgb_color`, `argb_color`) | number |
| `string` | text (up to 32 characters) |
| `tag` | FourCC text, for example `"bitm"`, or `nil` when empty |
| `tag_reference` | `{ group = "bitm", path = "levels\\test\\bitmaps\\a" }` |
| `block` | list of entries |
| `data` | `{ offset, size }` into `tag.bytes` |
| `struct` | one element |
| `array` | list of elements |

### Raw Data
`tagReader.openBytes(tag.bytes, offset)` returns a reader for the bytes of a data field, with `beI16`, `beFloat`, `leU16`, `leI32`, `leFloat` and `seek`. The Model Animations Extractor uses it for the frame data, which is stored little-endian.

<br>

## Errors and Warnings

The parser stops with a clear message instead of reading wrong data:

| Message | Cause |
|---------|-------|
| `not a Halo tag file (no 'blam' signature)` | The file is not a tag. |
| `unknown tag group '...'` | The FourCC is not in `_meta.json`. |
| `... runs past end of file at 0x... (desync)` | A path, data field or block goes past the end of the file. |
| `block '...' has invalid count ...` | Negative entry count: the tag is corrupt or the reading is out of sync. |
| `tag read ended at byte ... but file has ... bytes` | The definition doesn't match the tag. |
| `importer '...' does not read ... tags` | The tag group is not one the importer supports. |

A block with more entries than the stock limit is only a **warning**, printed in the log, because modded tags often go over the limits.

In 3ds Max the error appears in the MaxScript Listener and the log as `Lua bridge.tag.export failed: <message>`. Enable the [Logger](Logger-System) to see it.

<br>

## MCC and Xbox Tags

- Tags extracted from **MCC** store a memory pointer in tag references, while Halo CE source tags store `0`. The parser uses the path length instead of the pointer, so both are read the same way.
- Xbox **`model`** tags (`mode`) use the same importer as `gbxmodel`. They are the same as a `gbxmodel` without the part-local node table.

<br>

## Importers

Each Lua importer reads one or more tag groups and writes the data its 3ds Max builder needs:

| Lua importer | Tag groups | Used by |
|--------------|------------|---------|
| `gbxmodel.lua` | `gbxmodel`, `model` | [GBXModel Importer](GBXModel-Importer) |
| `model_collision_geometry.lua` | `model_collision_geometry` | [Model Collision Geometry Importer](Model-Collision-Geometry-Importer) |
| `physics.lua` | `physics` | [Physics Importer](Physics-Importer) |
| `camera_track.lua` | `camera_track` | [Camera Track Importer](Camera-Track-Importer) |
| `scenario_structure_bsp.lua` | `scenario_structure_bsp` | [Structure BSP Importer](Structure-BSP-Importer) |
| `shader.lua` | All 10 shader groups | Materials of the GBXModel and Structure BSP importers |
| `model_animations.lua` | `model_animations` | [Model Animations Extractor](Model-Animations-To-Source) (writes the JMA-family files directly) |

The shader importer reads all the shaders of a model in a single LuaJIT run, using a list of tag paths (`luaExportTags`). A shader that fails is reported and skipped, and the rest are still imported.

### Writing an Importer

A Lua importer is a table with the tag groups it reads, a format version and a `write` function:

```lua
-- lua\importers\physics.lua (simplified)
local physics = {group = "physics", version = 1}

function physics.write(root, output, options, tag)
    output:floats({root["mass"], root["density"]})
    local points = root["mass points"]
    output:int(#points)
    for _, point in ipairs(points) do
        output:string(point["name"])
        output:floats(point["position"])
    end
end

return physics
```

The MAXScript side reads the values in the same order:

```maxscript
local f = luaExportTag "physics" 1 tagPath   -- importer name and format version
if f == undefined then return undefined      -- the error is already in the log

local mass = readFloat f
local density = readFloat f
local points = for i = 1 to (luaReadInt f) collect
(
    local pointName = readString f
    local position = luaReadPoint3 f
    #(pointName, position)
)
luaCloseExport f "physics"
```

The exchange file (`lua\bridge\maxbin.lua`) is little-endian: 32-bit integers, 32-bit floats and strings that end with a zero byte. It starts with the importer name and version, and `luaOpenOutput` checks them, so a Lua importer and its `lua_reader.ms` can't get out of sync without an error. `lua_bridge.ms` has readers for every common value: `luaReadInt`, `luaReadPoint2`, `luaReadPoint3`, `luaReadQuat`, `luaReadColor`, `luaReadARGB`, `luaReadTagRef` and `luaReadTuples`.

<br>

## JMS and JMA Files

JMS and JMA-family files are also read and written with Lua (`lua\bridge\jms.lua`, `lua\bridge\jma.lua` and `lua\formats\`), with the same rules as the old MAXScript code:

- The files written are the same as before.
- A value that is not a number stops the import with its line number, for example `line 120: 'abc' is not a number`.
- JMA-family files must be version `16392`.

The [JMS Exporter](JMS-Exporter) also sends the scene meshes to Lua, which builds the JMS vertices and writes the file.

<br>

## Folder Layout

```
engine\
|-- runtime\bin\           luajit.exe, lua51.dll
|-- lua\
|   |-- run.lua            Entry point: luajit run.lua <module> <function> [arguments...]
|   |-- bridge\            tag.lua, jms.lua, jma.lua, maxbin.lua (exchange with 3ds Max)
|   |-- tags\              tag_reader.lua, tag_defs.lua, json.lua, definitions\*.json
|   |-- importers\         One Lua importer per tag, shared\ helpers
|   +-- formats\           jms.lua, jma.lua, jms_mesh.lua, max_numbers.lua
|-- shared\utils\
|   +-- lua_bridge.ms      luaRun, luaExportTag and the readers / writers
+-- builders\tag\<tag>\
    |-- lua_reader.ms      Reads the Lua output
    +-- build_scene.ms     Builds the scene
```

### Running from a Terminal

The Lua code can be run without 3ds Max, which helps to test a tag:

```bat
cd HCEMaxToolkit\engine
runtime\bin\luajit.exe lua\run.lua bridge.tag export physics "D:\HaloCE\tags\vehicles\warthog\warthog.physics" out.bin
```

Errors are printed with exit code `1`.

<br>

## Writing Tags

The MAXScript tag writer was removed together with the MAXScript parser. Tags are now written with `invader-edit.exe` (set its path in [Settings](Settings) -> **External Tools**):

- [Camera Track Exporter](Camera-Track-Exporter)
- [Shaders Exporter](Shaders-Exporter)

---

<br>
