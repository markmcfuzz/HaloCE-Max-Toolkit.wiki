# Halo CE Max Toolkit Wiki

Welcome to the Halo CE Max Toolkit Wiki, a suite of tools for 3ds Max designed for importing, visualizing, and working with Halo CE engine data. \
Here you'll find detailed documentation on each tool, its functions, and how to use them within your Halo CE content creation workflow.
<br>

## Index:
### 1. [History](#history)
### 2. [Development RoadMap](#development-roadmap-1)
### 3. [Export Tools](https://github.com/markmcfuzz/HaloCE-Max-Toolkit/wiki/Export-Tools)
- [JMS Exporter](https://github.com/markmcfuzz/HaloCE-Max-Toolkit/wiki/Export-Tools#jms-exporter)
### 4. [Import Tools](https://github.com/markmcfuzz/HaloCE-Max-Toolkit/wiki/Import-Tools)
- [GBX/Model Importer](https://github.com/markmcfuzz/HaloCE-Max-Toolkit/wiki/Import-Tools#gbxmodel-importer)
- [Collision Importer](https://github.com/markmcfuzz/HaloCE-Max-Toolkit/wiki/Import-Tools#collision-importer)
- [Physics Importer](https://github.com/markmcfuzz/HaloCE-Max-Toolkit/wiki/Import-Tools#physics-importer)
- [JMS Importer](https://github.com/markmcfuzz/HaloCE-Max-Toolkit/wiki/Import-Tools#jms-importer)
### 5. [Advanced Users](https://github.com/markmcfuzz/HaloCE-Max-Toolkit/wiki/Advanced-Users)
<br><br>
---
<br>
<p align="center">
  <img width="512" height="512" alt="hcemtk" src="https://github.com/user-attachments/assets/89d87dd5-e73d-42ff-b87b-804a7fc2fd06" />
</p>
<br>

## History
> This project was born out of a personal need. As **Blender** has gradually become the standard tool for <br> 
many Halo modders, it also offers a fairly robust and modern toolset. 
>
> However, for those of us who still use **3ds Max**, even today we often had to rely on the old import/export <br> 
script suite known as [**Bluestreak**](https://c20.reclaimers.net/h1/community-tools/bluestreak/), and in some cases, a third-party scripts.
> 
> While Bluestreak was used for many years throughout the history of Halo CE modding, by today’s standards <br> 
it is quite slow, lacks many features, and has been fragmented into several modified versions by different users, <br> 
preventing the existence of a single “definitive” version.
>
> At first, this project started as a modification of the Bluestreak and other community scripts to integrate them <br> 
into the 3ds Max toolbar system, but I soon realized that this would only continue to perpetuate the use of outdated <br> 
tools without offering anything truly compelling.
>
> With all of this in mind, I decided to **rewrite** a new set of tools that could do everything Bluestreak does — **but better**. <br>
This time, with many improvements and new tools for importing additional tag types.
>
> I also designed a new workflow integrated directly into the 3ds Max menu and toolbar system, <br> 
allowing the tools to be accessed natively instead of being run as standalone scripts. <br> 
This alone saves a significant amount of time.
>
> Development has taken about a 4 months maybe a little more. It has been a challenging process, but I am happy with the results so far.
>
> The Toolkit is not complete yet. I hope to finish it sometime in 2026, but there are no guarantees.

- _Mark_
<br>

## Project Objective

> - Create a more convenient and streamlined workflow for _Halo CE modders_ who are **3ds Max users**.
>
> - Provide a set of tools that simplify common tasks such as importing/exporting tags and source files with high performance and reliability.
>
> - Saving time and effort for modders by automating repetitive tasks and providing easy access to essential functions directly within 3ds Max.
<br>

## Development Roadmap

### Tag Files
- Import
  - [x] GBX/Model
    - [x] Read Shader Modules
      - [x] `shader_model`
      - [x] `shader_transparent_chicago`
      - [x] `shader_transparent_chicago_extended`
      - [x] `shader_transparent_generic`
      - [x] `shader_transparent_glass`
      - [x] `shader_transparent_meter`
      - [x] `shader_transparent_water`
      - [ ] `shader_transparent_plasma`
      - [ ] `shader_environment`
  - [x] Model Collision Geometry
  - [x] Physics
  - [x] Camera Track
    - [ ] `Use 3ds Max Cameras`
  - [ ] Model Animation
  - [ ] Scenario Structure BSP
  - [ ] Scenario
  - [ ] Objects
    - `weapon`
    - `equipment`
    - `garbage`
    - `scenery`
    - `biped`
    - `vehicle`
    - `equipment`
    - `device machine`
    - `sound scenery`
    - `light fixture`
- Export
  - [x] Camera Track

### Source Files
- Import
  - [x] Jointed Model Animation (JMA)
  - [x] Import (JMS)
    - [x] `Extended Metadata`
    - [ ] `Support JMS from other Halo games`

- Export
  - [x] Jointed Model Skeleton (JMS)
    - Extended Metadata
      - [x] `Bitmap Paths`
      - [x] `Smoothing Groups`
  - [x] Jointed Model Animation (JMA)

### Tools Planned
- [ ] CE Shader to Max Material
- [ ] FP/IK Utility
- [ ] Character IK Utility
- [ ] Organize alphabetically sub-materials from Multi/Sub-Obj