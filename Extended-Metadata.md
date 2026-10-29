**Extended Metadata** is an optional data block written by the **Halo CE Max Toolkit** to preserve information that is not stored in the original Halo source formats.

The system is designed to extend multiple Halo asset formats while remaining fully compatible with the original toolchain.

Currently the metadata system is used for:

* **JMS** (model source files)
* **JMA** (animation source files) - planned, not implemented yet

Standard Halo tools ignore this metadata, ensuring that the files remain fully compatible with the original compilation pipeline.

Writing the metadata is controlled by **Include Extended Metadata** in [Settings](Settings) (enabled by default).

---

# JMS Extended Metadata

For model files (`.JMS`), the metadata is used to preserve mesh information that the original JMS format does not store.

Currently supported:
* **Smoothing groups**

  - Example metadata block inside a JMS file:

    ```
    1
    0
    0
    0 1 2
    
    ;### SMOOTHING GROUPS ###
    1
    1
    ```

<details> <summary>Example JSON File</summary>
<br>

- JSON structure showing how the extended metadata is stored in a structured format for easier understanding.

  ```json
  {
      "jms_extended": {
          "version": 8200,
          "checksum": 0
      },
      "nodes": {
          "count": 1,
          "items": [
              {
                  "name": "frame root",
                  "first_child_node_index": -1,
                  "next_sibling_node_index": -1,
                  "rotation": {
                      "i": 0.000000,
                      "j": 0.000000,
                      "k": 0.000000,
                      "w": 1.000000
                  },
                  "translation": {
                      "x": 0.000000,
                      "y": 0.000000,
                      "z": 0.000000
                  }
              }
          ]
      },
      "shaders": {
          "count": 1,
          "items": [
              {
                  "name": "shader_hull",
                  "path": "absolute\\path\\to\\texture\\file"
              }
          ]
      },
      "markers": {
          "count": 1,
          "items": [
              {
                  "name": "marker test",
                  "region": -1,
                  "parent_node_index": 0,
                  "rotation": {
                      "i": -0.435815,
                      "j": -0.171741,
                      "k": -0.322665,
                      "w": 0.822471
                  },
                  "translation": {
                      "x": -75.001602,
                      "y": -7.174419,
                      "z": 64.288712
                  },
                  "radius": 1.000000
              }
          ]
      },
      "regions": {
          "count": 1,
          "items": [
              {
                  "name": "region_body"
              }
          ]
      },
      "vertices": {
          "count": 3,
          "items": [
              {
                  "node0_index": 0,
                  "position": {
                      "x": -10.000000,
                      "y": 10.000000,
                      "z": 0.000000
                  },
                  "normal": {
                      "i": 0.000000,
                      "j": 0.000000,
                      "k": 1.000000
                  },
                  "node1_index": -1,
                  "node1_weight": 0.0,
                  "texture_vertex_pos": {
                      "u": 0.000000,
                      "v": 1.000000,
                      "w": 0
                  }
              },
              {
                  "node0_index": 0,
                  "position": {
                      "x": -10.000000,
                      "y": -10.000000,
                      "z": 0.000000
                  },
                  "normal": {
                      "i": 0.000000,
                      "j": 0.000000,
                      "k": 1.000000
                  },
                  "node1_index": -1,
                  "node1_weight": 0.0,
                  "texture_vertex_pos": {
                      "u": 0.000000,
                      "v": 0.000000,
                      "w": 0
                  }
              },
              {
                  "node0_index": 0,
                  "position": {
                      "x": 10.000000,
                      "y": 10.000000,
                      "z": 0.000000
                  },
                  "normal": {
                      "i": 0.000000,
                      "j": 0.000000,
                      "k": 1.000000
                  },
                  "node1_index": -1,
                  "node1_weight": 0.0,
                  "texture_vertex_pos": {
                      "u": 1.000000,
                      "v": 1.000000,
                      "w": 0
                  }
              }
          ]
      },
      "triangles": {
          "count": 1,
          "items": [
              {
                  "face_region_index": 0,
                  "face_shader_index": 0,
                  "vertex_indices": {
                      "v0": 0,
                      "v1": 1,
                      "v2": 2
                  }
              }
          ]
      },
      "smoothing_groups": {
          "triangle_count": 1,
          "items": [
              1
          ]
      }
  }
  ```
<br>
</details>
<br>

Each triangle can store a smoothing group value using the same **bit flag system used by 3ds Max**.

This allows the **JMS Importer** to reconstruct the original shading of the model when re-importing the file.

---

<br>

# JMA Extended Metadata

The metadata system is also designed to support **animation source files (`.JMA`)**.

While the standard JMA format stores node transformations, it does not store additional scene elements that may exist in a 3ds Max animation rig.

Future metadata support may include:

* Helper animations
* Controller animation data
* Additional rig information
* Animation metadata used for scene reconstruction

This would allow animations exported from 3ds Max to retain more information when re-imported into the scene.

This functionality is **planned but not yet implemented**.

---

# Compatibility

Extended Metadata is written in a way that does **not modify the original format structure**.

Standard Halo tools simply ignore the metadata block. Since the metadata is appended after the standard data, it does not affect the original compilation process.

Files containing metadata compile normally using:

* Tool
* Invader

---

# Workflow

```
3ds Max Scene
      ↓
Exporter
(writes metadata)
      ↓
Source File (.JMS / .JMA)
      ↓
Importer
(reads metadata)
      ↓
Reconstructed Scene
```

This workflow allows models and animations to be exported and re-imported without losing important scene information.
