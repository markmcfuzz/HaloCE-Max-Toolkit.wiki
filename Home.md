# Halo CE Max Toolkit Wiki

Welcome to the **Halo CE Max Toolkit Wiki**.
<br>
<p align="center">
  <img width="512" height="512" alt="hcemtk" src="https://github.com/user-attachments/assets/89d87dd5-e73d-42ff-b87b-804a7fc2fd06" />
</p>

This wiki contains detailed documentation for each tool included in the toolkit, along with technical notes and development information.

The **Halo CE Max Toolkit** is a suite of tools for **Autodesk 3ds Max** designed to import, export, and work with **Halo Combat Evolved assets**, including tag files and source formats used in the Halo asset pipeline.

If you are looking for installation instructions, please see the repository README.

-> [**Installation Guide**](https://github.com/markmcfuzz/HaloCE-Max-Toolkit#installation)

---

# Menu Overview

After installing, the toolkit adds a **Halo CE Toolkit** menu to the 3ds Max main menu bar:

```
Halo CE Toolkit
|-- Import
|   |-- Jointed Model Skeleton (JMS)
|   |-- Jointed Model Animation (JMA)
|   |-- GBX-Model Tag
|   |-- Collision Geometry Tag
|   |-- Physics Tag
|   |-- Camera Track Tag
|   +-- Structure BSP Tag
|-- Export
|   |-- Jointed Model Skeleton (JMS)
|   |-- Jointed Model Animation (JMA)
|   |-- Camera Track Tag
|   +-- Shaders
|-- Tools
|   |-- HCE
|   |   |-- Sphere to Helper Converter
|   |   |-- Model Animations Extractor
|   |   |-- Node Renamer
|   |   |-- Bone Weight Limiter
|   |   |-- Camera Track Builder
|   |   +-- Retargeting
|   +-- CER
|       +-- Packed UV Fixer
+-- Settings
```

It also adds:
* The **Halo CE Toolkit** rollout in **Command Panel -> Utilities**, with the [Coplanar Checker](Coplanar-Checker).
* The **HCE Marker** and **HCE Physics** helpers in **Create -> Helpers -> Halo CE** (see [HCE Marker Helpers](HCE-Marker-Helpers)).

---

# Documentation

## Getting Started

* [Settings](Settings)

## Import Tools

Tools used to import Halo CE assets into 3ds Max.

* [GBXModel Importer](GBXModel-Importer)
* [Model Collision Geometry Importer](Model-Collision-Geometry-Importer)
* [Physics Importer](Physics-Importer)
* [Camera Track Importer](Camera-Track-Importer)
* [Structure BSP Importer](Structure-BSP-Importer)
* [JMA Importer](JMA-Importer)
* [JMS Importer](JMS-Importer)

## Export Tools

Tools used to export source files and tags from 3ds Max for Halo CE.

* [JMS Exporter](JMS-Exporter)
* [JMA Exporter](JMA-Exporter)
* [Camera Track Exporter](Camera-Track-Exporter)
* [Shaders Exporter](Shaders-Exporter)

## Tools

Tools for working with Halo tags, source files and 3ds Max scenes, grouped by target game.

**HCE (Halo Custom Edition)**
* [Sphere To Helper Converter](Sphere-To-Helper-Converter)
* [Model Animations Extractor](Model-Animations-To-Source)
* [Node Renamer](Node-Renamer)
* [Bone Weight Limiter](Bone-Weight-Limiter)
* [Camera Track Builder](Camera-Track-Builder)
* [Retargeting](Retargeting)

**CER (Halo Campaign Evolved)**
* [Packed UV Fixer](Packed-UV-Fixer)

## Utilities

* [Coplanar Checker](Coplanar-Checker)
* [HCE Marker Helpers](HCE-Marker-Helpers)

---

# Technical Documentation

Documentation about internal systems and formats used by the toolkit.

* [Pipeline Overview](Pipeline-Overview)
* [GlyphFX Shaders](GlyphFX-Shaders)
* [Extended Metadata](Extended-Metadata)
* [Known Issues](Known-Issues)
* [Best Practices](Best-Practices)
* [Logger System](Logger-System)
* [Tag Definition System](Tag-Definition-System)
* [Generic Parser](Generic-Parser)

---

# Project Information

* [Feature Support](Feature-Support)
* [History](History)
* [Development Roadmap](Development-Roadmap)
* [Advanced Users](Advanced-Users)

---
