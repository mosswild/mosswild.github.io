---
title: Creative & Maker Software Stack (and FOSS Alternatives)
date: 2026-12-13
tags:
  - software
  - foss
  - cad
  - maker-workflow
  - video-editing
  - digital-garden
status: evergreen
---
This is an inventory of the software I currently use on my Mac and maybe some FOSS alternatives that are popping up frequently these days through the use of AI.

My current creative, CAD, and fabrication workflow relies on a mix of open-source and proprietary tools across 3D modeling, 2D vector prep, laser/CNC toolpath generation, and video editing. 

Below is a snapshot of my active daily drivers alongside the free and open-source software (FOSS) alternatives in the Rust-based **ArtCraft** (`storytold`) ecosystem and established open-source projects—weighing what each option gains or gives up in real-world use.

## Stack Overview & Trade-offs

| Domain | Current Tool | FOSS Alternative(s) | Advantages Over Current Tool | Trade-offs & Limitations |
| :--- | :--- | :--- | :--- | :--- |
| **2D Vector & Layout** | **Affinity Designer** | **VectorCraft** (ArtCraft)<br>**Inkscape** | • **Open & scriptable:** VectorCraft uses a documented JSON native format (`.vectorcraft`), first-class SVG/PDF export, exact curve booleans, and an MCP/CLI control channel.<br>• **Cross-platform & web:** Runs natively on macOS/Linux/Windows and in the browser via WebAssembly.<br>• **Inkscape:** Mature SVG standard with extensive laser-cutting and plotting extensions. | • **Early maturity:** VectorCraft is under active development, with occasional quirks in pattern editing and pen curves compared to mature suites.<br>• **Print & hybrid polish:** Neither matches Affinity Designer's GPU responsiveness, CMYK/spot print prep, or seamless vector/pixel persona switching. |
| **Video Editing** | **DaVinci Resolve** | **FilmCraft** (ArtCraft)<br>**Kdenlive** | • **No feature paywalls:** Fully open-source (MIT/Apache-2.0) with no paid Studio tier gating hardware-accelerated codecs or noise reduction.<br>• **Lightweight & agent-ready:** FilmCraft is pure Rust with CLI and MCP automation support; Kdenlive runs with low hardware overhead on Linux and macOS. | • **Early alpha stability:** FilmCraft has active issue trackers for timeline zoom glitches, incomplete workspace layouts, and codec edge cases.<br>• **Missing finishing suites:** Neither approaches Resolve's node-based color grading, Fairlight audio mixing, or Fusion VFX. |
| **3D Parametric CAD** | **SolidCraft** *(FOSS)* | **FreeCAD** (v1.0+) | • **Mature geometry kernel:** Built on OpenCascade (OCCT), handling complex fillets, chamfers, and lofted surfaces more reliably.<br>• **Integrated workbenches:** Includes native 2D technical drawings (TechDraw), FEM simulation, and built-in CAM/CNC toolpaths. | • **Steeper UX:** Disjointed workbench switching and a heavier interface compared to SolidCraft's streamlined feature timeline.<br>• **Desktop-only:** No lightweight browser/WebAssembly build. |
| **2D Drafting & CAM** | **Rayforge** *(FOSS)* | **CADCraft** (ArtCraft) | • **Dedicated 2D drafting & batching:** AutoCAD-style command-line 2D drafting plus `cadcraft-cli` for scripted DWG/DXF conversions before importing geometry into Rayforge. | • **Geometry only:** CADCraft strictly handles 2D CAD drafting—it has no laser/CNC toolpath generation, camera alignment, or machine G-code control. |

## Workflow Notes

* **Where my current stack already wins:** **SolidCraft** and **Rayforge** are already open-source and fit together cleanly for parametric parts, laser cutting, and CNC jobs. **Affinity Designer** and **DaVinci Resolve** remain much faster and more reliable for intricate multi-artboard layouts, color grading, and high-bitrate B-roll timelines.
* **Where the new Rust/ArtCraft tools fit best:** Rather than full replacements today, **VectorCraft** and **CADCraft** (`cadcraft-cli`) work well as lightweight, scriptable sidecars—especially for automated SVG/DXF cleanup, batch format conversion, or MCP-driven geometry generation feeding into Rayforge.

## Personal Notes

### Affinity Designer

* Originally chose Affinity because of its one-time purchase model at a time when most creative software was moving to subscriptions—bought both Affinity and Affinity 2.
* The company has since shifted to offering its entire software suite for free.
