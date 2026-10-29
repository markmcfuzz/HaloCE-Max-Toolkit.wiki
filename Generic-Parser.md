The **Generic Parser** reads any Halo CE tag file using the definitions of the [Tag Definition System](Tag-Definition-System). Every tag importer of the toolkit uses it: GBXModel, Model Collision Geometry, Physics, Camera Track, Structure BSP, shaders and the Model Animations Extractor.

Since version 5.0.0 it replaces the old per-tag readers, so a fix in the parser fixes every importer at once.

<br>

## Tag File Layout

A Halo CE tag is stored as big-endian binary data:

```
[Header - 64 bytes]
[Parent 1 tagdata]          Object fields (values, tag reference headers, block headers)
[Parent 2 tagdata]          Unit fields
[Main tag tagdata]          Biped / Weapon / etc. fields
[Tag reference paths]       Null terminated strings
[Block data]                Entries of each block, with their own paths and child blocks
```

Two things make the format tricky to read:

- **Tag reference paths** and **block entries** are stored after the fields that point to them, not next to them.
- Blocks can contain other blocks (for example `regions -> permutations -> markers`), and each entry stores its own paths and child blocks before the next entry starts.

<br>

## How It Reads a Tag

### 1. Field Data
The parser reads every field of the block in order. Simple values are read directly. For **tag references** (16 bytes) and **blocks** (12 bytes: count, offset, unused) only the header is read, and they are saved for later.

### 2. Tag Reference Paths
After the fields, the parser reads the path of each saved tag reference, as null terminated strings.

### 3. Block Entries
Then it reads the saved blocks one by one. For each entry, it reads its fields, then its tag reference paths, then its child blocks, and only then moves to the next entry. This matches how Halo CE stores the data.

### 4. Parent Groups
For tags with parent groups (for example `shader_model` inherits `shader`), the parent fields are read first, following the `supergroup` chain of the definition.

<br>

## Parsed Data

The parser returns each block entry as an array of `#(name, value, fieldDef)` tuples. Use the helpers in `read_utils.ms` to get the values:

```maxscript
local nodes = getFieldValue tagData "nodes"                  -- array of entries
local name  = getFieldValue nodes[1] "name"                  -- "frame root"
local vals  = getFieldValues nodes[1] #("translation", "rotation")
local alpha = getFieldValueNth stage "outputMapping" 2       -- second field with the same name
```

| Value | Type |
|-------|------|
| Numbers, enums, flags | integer / float |
| Points and vectors | `Point2` / `Point3` |
| Quaternions | `quat` |
| Tag references | Dictionary with `#path` and the tag class |
| Blocks | Array of entries |

<br>

## API

### `readRootTagData`

Reads a tag without parent groups, for example `model_collision_geometry`, `physics`, `camera_track` or `scenario_structure_bsp`.

```maxscript
local f = fopen tagPath "rb"
setCurrentFileHandle f
fseek f 64 #seek_set    -- skip the tag header

local tagData = readRootTagData tagDef.tagBlock
fclose f
```

### `readTagWithParents`

Reads a tag with its parent groups, for example shaders. Returns one entry per group, from the top parent to the main tag:

```maxscript
local parsed = readTagWithParents shaderModelDef printParents:false printMain:false
-- #(#(shaderEntry, shaderDef), #(shaderModelEntry, shaderModelDef))
```

### `readTag`

Reads a single block definition. It's what `readRootTagData` uses internally.

<br>

## Performance Options

Big tags like a gbxmodel or a structure BSP contain blocks that an importer doesn't need. These options avoid reading them:

| Option | Description |
|--------|-------------|
| `skipBlocks:#(...)` | Skips whole blocks by name, jumping over their bytes without reading them. They are returned as empty arrays. |
| `readOnlyBlocks:#(...)` | Reads only the listed blocks. Blocks before the last listed one are skipped, and everything after it is not read at all. |
| `subBlockSkips:#(#(parent, #(children)))` | Skips specific child blocks inside a given parent block only. |

Examples:

```maxscript
-- GBXModel Importer with "Skip Uncompressed Vertices" enabled
readRootTagData gbxmodelDef.tagBlock skipBlocks:#("uncompressedVertices")

-- Structure BSP Importer: only the blocks it uses, and no BSP tree data
readRootTagData bspDef.tagBlock \
    readOnlyBlocks:#("collisionMaterials", "collisionBsp", "lightmaps", "clusterPortals", "markers") \
    subBlockSkips:#(#("collisionBsp", #("bsp3dNodes", "planes", "leaves")))
```

### Raw Data Fields
Some blocks store raw bytes inline (`tagData` fields). The parser records their size and jumps over them at the right moment, so the next blocks are read from the correct position.

<br>

## MCC Tags

Tags extracted from MCC store a memory pointer in tag references (`pathPtr > 0`), while Halo CE source tags store `0`. In both cases the paths are stored after the fields, so the parser reads them the same way.

<br>

## Tag Writer

The toolkit also includes a generic **tag writer** (`engine\core\halo1\writer.ms`) that writes a tag from a definition and data in the same format. It is used by the [Camera Track Exporter](Camera-Track-Exporter).

---

<br>
