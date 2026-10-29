The **Retargeting** tool transfers animations between two different skeletons, even when their bone names, bone axes or rest poses are different.

A typical use is moving first person animations from the arms of another Halo game (Reach, Halo 4, Halo 5, Infinite) to the Halo CE first person arms, but it works with any pair of rigs, for example two different Halo CE characters.

>_Retargeting by hand means fixing every bone, of every frame, of every animation. Here you map the bones once, save it as a preset, and convert a whole folder of animations in one click._

<br>

<p align="left">
<img width="200" height="200" alt="ICON PLACEHOLDER - Retargeting" src="https://placehold.co/200x200/302d41/85d2ff?text=RETARGET+ICON" />
</p>

<br>

## Features

### Works With Different Rigs
- Both rigs only need to be in their **bind pose** to capture the rest pose. They don't need to look alike or be in the same place.
- Each bone's rest offset is found by building the same reference frame on both rigs (bone direction + palm normal), so different bone axes and rest poses are handled automatically.
- Target **bone lengths are kept**, so the target rig never stretches.

### Bone Mapping
- **Auto Map** pairs the bones by name.
- Fix any pair by hand: select a bone in the list and choose its **Source bone**.
- **Adjust (deg)** X/Y/Z rotates a bone after the retarget. It works like rotating it in `Local` space, useful for thumbs and fingers.
- **Swap Source / Target** inverts the direction with the same mapping, for example to go from Halo CE back to the original rig.

### Hand IK and Translations
- **Match hand positions (IK):** moves the arms so the middle knuckles of the target land on the source knuckles. This keeps the hands on the weapon, for example on the magazine during reloads.
- **Shoulder reach:** if a hand can't reach its target, the shoulder slides towards it up to this distance (`0` = never).
- **Copy bone translations:** bones that the source animation moves (for example the animated shoulders of newer Halo games) move the same way on the target.

### Camera Motion Removal
- **Remove camera motion** takes each pose relative to a camera node (`b_camera_control` by default), like a fixed first person camera.
- It is ignored if the animation doesn't have that node.

### Weapons
- Weapons follow the target hand if they are **linked to it before capturing** the rest pose.
- Weapon nodes must stay unmapped (`-`) and have the same names as the weapon nodes in the animation.

### Scene and Batch Retarget
- **Retarget Scene Animation** retargets the animation currently in the scene onto the target rig.
- **Live preview** re-runs the scene retarget every time you change an **Adjust** value, so you can tune thumbs and fingers by eye (changes made by the live preview can't be undone).
- **Retarget Folder** converts every JMA-family file (`.JMA`, `.JMM`, `.JMO`, `.JMR`, `.JMT`, `.JMW`, `.JMZ`) of a folder. No rig needs to be in the scene for this step.

### Halo CE File Names
With **Halo CE file names** enabled, first person animations are renamed to the stock Halo CE names, so the folder compiles as it is:

| Halo Reach / 4 / 5 / Infinite | Halo CE |
|---|---|
| `first_person ready_initial`, `ready` | `first-person ready%0`, `ready%1` |
| `first_person reload_empty` | `first-person reload-empty` |
| `first_person reload_full` | `first-person reload-full` |
| `first_person fire_1 var1`, `var2`... | `first-person fire-1%0`, `fire-1%1`... |
| `first_person melee_strike_1`, `_2` | `first-person melee%0`, `melee%1` |
| `first_person posing var1`, `var2` | `first-person posing%0`, `posing%1` |
| `first_person throw_grenade` | `first-person throw-grenade` |
| `first_person moving` | `first-person moving` |

Rules:
- `first_person` becomes `first-person`, and the `_` of the action become `-`.
- Variants are numbered `%0`, `%1`, `%2`... in order.
- An action with a single file has no `%`.
- `ready_initial` is the first `ready` variant (`%0`); the normal `ready` and its variants continue from `%1`.
- Only actions that exist in Halo CE are renamed: `idle`, `ready`, `fire-1`, `fire-2`, `reload-empty`, `reload-full`, `melee`, `throw-grenade`, `moving`, `overlays`, `o-h-exit`, `o-h-s-enter`, `overcharged`, `overcharged-jitter`, `overheated`, `overheating`, `posing`, `enter`, `exit-empty`, `exit-full` and `throw-overheated`.
- Everything else (sprint, slide, vault, `precision`, `relaxed`...) is saved in a `not_in_halo_ce` subfolder, outside the folder you compile.

### Presets
- The mapping, adjustments, options and captured rest pose are saved as a preset.
- Presets are stored in `Documents\HCE Max Toolkit\retarget_presets\`.
- The last preset is loaded automatically when the tool opens.

<br>

## How to Use

This example moves first person animations from the arms of a newer Halo game to the Halo CE first person arms.

### What You Need
- The source animations as JMA-family files.
- The source arms as a rig in 3ds Max, with the same bone names as the animations (`b_l_upperarm`, `b_l_hand`...).
- The Halo CE target arms (`frame bone24`, `frame l upperarm`...).
- The weapon model you will use with the Halo CE arms, with the same node names as the weapon in the animations (`b_gun`...).

### A. Create the Preset (once per pair of rigs and weapon)

1. In a new scene, import the **source arms** in their bind pose, without animation.
    - Don't link the source weapon to them. If the source rig has `b_gun`, **Auto Map** would pair it and the weapon would stop following the animation.
2. Import the **Halo CE arms** (`frame bone24`), also in their bind pose.
    - Leave both rigs where they are after importing. They don't need to match.
3. Import the **weapon** you will use with the Halo CE arms and link its root node (`b_gun`) to `frame r wriste`. Its position doesn't matter.
4. Open **Halo CE Toolkit -> Tools -> HCE -> Retargeting**.
    - **Pick source rig:** click any bone of the source arms.
    - **Pick target rig:** click any bone of the Halo CE arms. Do it after linking the weapon, so its nodes appear in the list.
5. Press **Auto Map** and check the `target <- source` list:
    - Each Halo CE bone should have its source pair, for example `frame l wriste <- b_l_hand` or `frame l index low <- b_l_index1`.
    - The weapon nodes must stay unmapped (`-`).
6. Optional: select a bone and use **Adjust (deg)** X/Y/Z to correct it.
7. Set the **Options**:
    - **Match hand positions (IK):** enabled.
    - **Shoulder reach:** `2`.
    - **Copy bone translations:** enabled.
    - **Remove camera motion:** enabled, with the camera node of the source rig.
8. On a frame without animation, press **Capture Rest Pose**.
9. Press **Save...** to save the preset.

### B. Convert the Animations

1. Open **Retargeting**. The last preset is loaded automatically.
2. In **Batch**:
    - **Source:** the folder with the source animations.
    - **Output:** a different folder, for example the `animations` folder of the weapon in your `data` folder.
3. Keep **Halo CE file names** enabled.
4. Press **Retarget Folder**.

The log shows how many weapon nodes followed the animation in each file. If it shows 0, the weapon wasn't linked to `frame r wriste` when you captured the rest pose.

### C. Use the Animations

1. In your work scene, import the Halo CE arms and the weapon, and link `b_gun` to `frame r wriste`.
2. Import any file from the output folder with the [JMA Importer](JMA-Importer). The arms and the weapon should be in place.
3. Compile with Tool as usual.

### If You Already Have a Preset
- **Another weapon with the same arms:**
    1. Repeat step A from point 3 with the new weapon linked.
    2. Press **Capture Rest Pose** and save a preset for that weapon.
    3. Do step B.
- **Same weapon:** only do step B.

<br>

## Options

| Option | Description |
|---|---|
| **Match hand positions (IK)** | Moves the arms so the target middle knuckles land on the source ones, keeping the hands on the weapon. When disabled, only rotations are copied. |
| **Shoulder reach** | If a hand can't reach its target, the shoulder slides towards it up to this distance (`0` = never). |
| **Copy bone translations** | Bones moved by the source animation move the same way on the target. Target bone lengths are kept. |
| **Root move scale** | Scales how much the root moves compared to its bind pose. |
| **Remove camera motion** | Takes each pose relative to the camera node, like a fixed first person camera. Ignored if the animation doesn't have that node. |
| **Live preview** | After a **Retarget Scene Animation**, every change in **Adjust** re-applies the retarget to the scene instantly (no undo). |
| **Halo CE file names** | Renames the output files to the stock Halo CE first person names. |
| **Swap Source / Target** | Inverts the direction with the same preset. |

<br>

## Troubleshooting

### The weapon doesn't appear or doesn't move
- The weapon must be linked to `frame r wriste` **before** pressing **Capture Rest Pose**.
- Its nodes must be unmapped (`-`) and have the same names as in the animation.

### The hands don't reach the weapon
Check that **Match hand positions (IK)** and **Copy bone translations** are enabled, and increase **Shoulder reach**.

### A finger or the thumb doesn't match
The thumb is the bone that differs the most between rigs, because each rig rotates it differently from the palm.
1. Load an animation of the source rig in the scene.
2. Press **Retarget Scene Animation**.
3. With **Live preview** enabled, select the thumb (`..._thumb1` / `... thumb low`) and change **Adjust (deg)** until it looks right.
4. Save the preset and run the batch again.

### Warning about keyframes when capturing
The rest pose must be captured in the bind pose. Import the rigs again without animation.

<br>

## Demo
> **[VIDEO PLACEHOLDER]** Record a video showing the Retargeting tool in action.

---

<br>
