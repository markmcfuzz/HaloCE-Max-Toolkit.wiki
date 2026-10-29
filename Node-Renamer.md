The **Node Renamer** batch-renames the nodes of JMA-family and JMS source files, so animations and models from other games or tools follow the Halo CE naming conventions.

It works on whole folders at once and never touches the original files: the renamed copies are written to a separate output folder.

>_Porting a skeleton usually means renaming the same nodes in dozens of animation files. With this tool you rename them all in one go, with a preview before anything is written._

<br>

<p align="left">
<img width="200" height="200" alt="ICON PLACEHOLDER - Node Renamer" src="https://placehold.co/200x200/302d41/85d2ff?text=RENAMER+ICON" />
</p>

<br>

## Features

### Supported Files

| Type | Extensions |
|------|------------|
| Animations | `.JMA`, `.JMM`, `.JMO`, `.JMR`, `.JMT`, `.JMW`, `.JMZ` |
| Models | `.JMS` (multi-line format and old single-line format) |

### Rename Modes

| Mode | Example |
|------|---------|
| **Add prefix** | `pelvis` -> `bip01 pelvis` (prefix: `bip01 `) |
| **Replace prefix** | `b_pelvis` -> `frame pelvis` (old prefix: `b_`, new prefix: `frame `) |
| **Find / Replace** | `l_hand` -> `l hand` (find: `_`, replace with: ` `) |

Options:
- **Ignore case:** matches the text without caring about upper or lower case.
- **Skip names that have it** (Add prefix only): names that already start with the prefix are left as they are, so running the tool twice does not add the prefix twice.

> [!TIP]
> Spaces count. If you want `bip01 pelvis`, the prefix is `bip01 ` with a space at the end. The preview shows the names in quotes, so trailing spaces are easy to see.

### Preview

- Choose any of the files found in the input folder and see each node with its new name before writing anything.
- Shows how many nodes will change and any problem that would make the file be skipped.

### Validation

Files that Tool would reject are **skipped** and reported:
- Empty node names.
- Names longer than **31 characters** (Halo CE string fields are 32 bytes, null terminated).
- Names with tabs or characters that can't be written to the file.
- Duplicated node names (case insensitive).

The tool also warns when the files in the folder don't share the same node list, since all the files of one model should use the same nodes.

### Safe Output

- Only the node names are rewritten. Markers, vertices and keyframes reference nodes by index, so the rest of the file is copied exactly as it was.
- The node list checksum is not changed.
- The output folder must be different from the input folder. By default it is a `converted` subfolder inside the input folder.
- With **Include subfolders**, the folder structure is kept in the output.

<br>

## How to Use

1. Go to **Halo CE Toolkit -> Tools -> HCE -> Node Renamer**.
2. In **Input Folder**, choose the folder with your source files.
    - Enable **Include subfolders** to search inside subfolders.
    - Choose the file types: **Animations** and/or **Models (JMS)**.
3. In **Rename**, choose the mode and type the text.
4. Check the result in **Preview**.
5. In **Output Folder**, keep `converted` or choose another folder.
6. Press **Rename Files**.

A summary shows the number of files written, the number of nodes renamed and the skipped files. Details are printed in the MaxScript Listener.

<br>

## Example

Rename a Blender-style skeleton (`b_pelvis`, `b_spine`, ...) to Halo CE style (`frame pelvis`, `frame spine`, ...):

1. Mode: **Replace prefix**
2. Old prefix: `b_`
3. New prefix: `frame `
4. Press **Rename Files**.
5. To change the remaining underscores (`frame l_hand` -> `frame l hand`), run the tool again with the `converted` folder as input, mode **Find / Replace**, find `_` and replace with ` `.

<br>

## Demo
> **[VIDEO PLACEHOLDER]** Record a video showing the Node Renamer in action.

---

<br>
