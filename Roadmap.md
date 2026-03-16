# Development Roadmap

This page outlines the current direction of the **Halo CE Max Toolkit**.

---

## Current Focus

- Improving the animation pipeline
    - Extended metadata support
        - Additional rig information
            - Helper animations
            - Controller animation data
- Support for import `scenario_structure_bsp`
- Include example models for scale reference that can be imported into 3ds Max with a new utility tool.
    - This would be a simple tool that imports a set of reference models with correct scaling, such as a player model, vehicle, and weapon.

---

## Planned Features

- **Create tags** directly from 3ds Max.
    - Only tested with `.camera_track` tag so far, but the goal is to support more tag types in the future.
        - Planned tags include objects like:
            - `.biped`
            - `.scenario`
            - `.scenery`
            - `.sky`
            - `.device_machine`
            - `.weapon`
- **Halo CE shaders** conversion into 3ds Max materials.
    - This would allow for more accurate previews of how models will look in-game when working in 3ds Max.
    - Using OSL shaders might be a good option for this.
- **Lightmap generation**
    - Implementing a lightmap baking system within 3ds Max to generate lightmaps for static geometry.
    - This would allow for better lighting previews and more efficient workflows when working with static models.

---

## Long-Term Goals
- Support for other Halo games JMS formats, such as Halo 2 and Halo 3. 
- Integrate QT interfaces for some tools.